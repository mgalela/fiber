# Cara Kerja Code Fiber Framework Secara Detail

## Daftar Isi
- [1. Application Lifecycle](#1-application-lifecycle)
- [2. Request Processing Flow](#2-request-processing-flow)
- [3. Routing Mechanism](#3-routing-mechanism)
- [4. Context Management](#4-context-management)
- [5. Middleware Execution](#5-middleware-execution)
- [6. Data Binding Process](#6-data-binding-process)
- [7. Error Handling Flow](#7-error-handling-flow)
- [8. Advanced Features](#8-advanced-features)

---

## 1. Application Lifecycle

### 1.1 Initialization Phase

```go
// Step 1: Instantiate aplikasi
app := fiber.New(fiber.Config{
    CaseSensitive: true,
    StrictRouting: false,
    BodyLimit:     4 * 1024 * 1024,
})
```

**Yang Terjadi di `New()`** (`app.go:428-606`):

```go
func New(config ...Config) *App {
    // 1. Merge user config dengan default
    cfg := defaultConfig(config...)

    // 2. Buat App instance
    app := &App{
        config:    cfg,
        hooks:     newHooks(cfg),
        state:     newState(),
        stack:     make([][]*Route, len(cfg.RequestMethods)),
        treeStack: make([]map[int][]*Route, len(cfg.RequestMethods)),
    }

    // 3. Setup conversion functions
    if cfg.Immutable {
        app.toString = func(b []byte) string { return string(b) } // safe
        app.toBytes = func(s string) []byte { return []byte(s) }
    } else {
        app.toString = utils.UnsafeString // zero-alloc
        app.toBytes = utils.UnsafeBytes
    }

    // 4. Setup context pool
    app.pool.New = func() any {
        return app.newCtxFunc(app)
    }

    // 5. Setup fasthttp server
    app.server = &fasthttp.Server{
        Handler:               app.requestHandler,
        Name:                  cfg.ServerHeader,
        Concurrency:          cfg.Concurrency,
        ReadTimeout:          cfg.ReadTimeout,
        WriteTimeout:         cfg.WriteTimeout,
        // ... config lainnya
    }

    return app
}
```

---

### 1.2 Route Registration Phase

```go
app.Get("/users/:id", getUser)
app.Post("/users", createUser)
app.Use(logger.New())
```

**Yang Terjadi di Route Registration** (`app.go:1063-1152`):

```go
func (app *App) register(method, pathRaw string, handlers ...Handler) Router {
    // 1. Validasi handlers tidak kosong
    if len(handlers) == 0 {
        panic("missing handler")
    }

    // 2. Normalize path (case sensitivity, unescape)
    path := pathRaw
    if !app.config.CaseSensitive {
        path = utils.ToLower(path)
    }
    if app.config.UnescapePath {
        path = utils.UnescapePath(path)
    }

    // 3. Parse route pattern
    parser := parseRoute(path)

    // 4. Buat Route struct
    route := &Route{
        Method:      method,
        Path:        pathRaw,
        path:        path,
        Handlers:    handlers,
        Params:      parser.params,
        routeParser: parser,
        use:         method == MethodUse,
        root:        path == "/",
        star:        path == "/*" || path == "*",
    }

    // 5. Trigger OnRoute hook
    app.hooks.executeOnRouteHooks(route)

    // 6. Tambahkan ke stack
    methodInt := app.methodInt(method)
    if methodInt == -1 {
        // Method USE atau ALL - tambahkan ke semua methods
        for m := range app.stack {
            app.stack[m] = append(app.stack[m], route)
        }
    } else {
        app.stack[methodInt] = append(app.stack[methodInt], route)
    }

    // 7. Mark routes as needing refresh
    app.routesRefreshed = false

    return app
}
```

**Route Pattern Parsing** (`path.go:188-350`):

```go
// Pattern: /users/:id<int>/posts/:slug?/*rest
// Detection path: /use (3 chars untuk hashing)

func parseRoute(pattern string) routeParser {
    parser := routeParser{
        segs: make([]*routeSegment, 0),
        params: make([]string, 0),
    }

    // Split pattern by '/'
    parts := strings.Split(pattern, "/")

    for _, part := range parts {
        if part == "" {
            continue
        }

        seg := &routeSegment{}

        // Check untuk parameter
        if part[0] == ':' {
            // Required parameter: :id
            seg.IsParam = true
            seg.ParamName = extractParamName(part)

            // Check untuk constraint: :id<int>
            if strings.Contains(part, "<") {
                seg.Constraints = parseConstraints(part)
            }

            // Check untuk optional: :slug?
            if strings.HasSuffix(part, "?") {
                seg.IsOptional = true
            }

            parser.params = append(parser.params, seg.ParamName)

        } else if part[0] == '*' || part[0] == '+' {
            // Wildcard: *rest atau +required
            seg.IsGreedy = true
            seg.IsParam = true
            seg.ParamName = part[1:]
            seg.IsOptional = (part[0] == '*')

            parser.params = append(parser.params, seg.ParamName)
            if part[0] == '*' {
                parser.wildCardCount++
            } else {
                parser.plusCount++
            }

        } else {
            // Literal segment: /users
            seg.Const = part
        }

        parser.segs = append(parser.segs, seg)
    }

    return parser
}
```

---

### 1.3 Startup Phase

```go
app.Listen(":3000")
```

**Yang Terjadi di `Listen()`** (`listen.go:50-80`):

```go
func (app *App) Listen(addr string, config ...ListenConfig) error {
    // 1. Startup process
    app.startupProcess()

    // 2. Parse config
    cfg := defaultListenConfig(config...)

    // 3. Trigger OnPreStartup hook
    app.hooks.executeOnListenHooks(ListenData{
        Addr:   addr,
        Config: cfg,
    })

    // 4. Print banner
    if !cfg.DisableStartupMessage {
        app.printBanner()
    }

    // 5. Trigger OnPostStartup hook
    app.hooks.executeOnPostStartupHooks()

    // 6. Start services
    for _, service := range app.config.Services {
        if err := service.Start(context.Background()); err != nil {
            return err
        }
    }

    // 7. Create listener
    ln, err := net.Listen(cfg.ListenerNetwork, addr)
    if err != nil {
        return err
    }

    // 8. Serve requests
    return app.server.Serve(ln)
}
```

**Startup Process** (`app.go:608-680`):

```go
func (app *App) startupProcess() {
    app.mutex.Lock()
    defer app.mutex.Unlock()

    // 1. Sudah dijalankan? Skip
    if app.routesRefreshed {
        return
    }

    // 2. Process mounted sub-apps
    app.mountStartupProcess()

    // 3. Generate AUTO HEAD routes untuk setiap GET route
    if !app.config.DisableHeadAutoRegister {
        app.ensureAutoHeadRoutes()
    }

    // 4. Build optimized route tree
    app.buildTree()

    // 5. Mark as refreshed
    app.routesRefreshed = true
}
```

**Build Route Tree** (`app.go:682-780`):

```go
func (app *App) buildTree() {
    // Untuk setiap HTTP method
    for methodInt := range app.stack {
        // Initialize tree map untuk method ini
        app.treeStack[methodInt] = make(map[int][]*Route)

        // Untuk setiap route dalam stack
        for _, route := range app.stack[methodInt] {
            // Hitung detection path (3 karakter pertama)
            detectionPath := getDetectionPath(route.path)

            // Hash detection path
            hash := hashPath(detectionPath)

            // Tambahkan route ke bucket yang sesuai
            app.treeStack[methodInt][hash] = append(
                app.treeStack[methodInt][hash],
                route,
            )
        }
    }
}

func getDetectionPath(path string) string {
    // Ambil max 3 karakter
    if len(path) > 3 {
        return path[:3]
    }
    return path
}

func hashPath(path string) int {
    // Simple hash untuk bucketing
    if len(path) == 0 {
        return 0
    }

    h := 0
    for i := 0; i < len(path); i++ {
        h = h*31 + int(path[i])
    }
    return h
}
```

---

## 2. Request Processing Flow

### 2.1 Request Handler Entry Point

**Request Arrives** → `app.requestHandler()` (`app.go:782-850`):

```go
func (app *App) requestHandler(rctx *fasthttp.RequestCtx) {
    // 1. Acquire context dari pool
    var c CustomCtx
    if app.hasCustomCtx {
        c = app.AcquireCtx(rctx).(CustomCtx)
    } else {
        c = app.pool.Get().(*DefaultCtx)
        c.(*DefaultCtx).reset(rctx)
    }

    // 2. Execute handler chain
    var err error
    if app.hasCustomCtx {
        _, err = app.nextCustom(c)
    } else {
        _, err = app.next(c.(*DefaultCtx))
    }

    // 3. Handle error jika ada
    if err != nil {
        if errHandler := app.config.ErrorHandler; errHandler != nil {
            _ = errHandler(c, err)
        } else {
            _ = app.defaultErrorHandler(c, err)
        }
    }

    // 4. Release context ke pool
    app.ReleaseCtx(c)
}
```

---

### 2.2 Context Acquisition & Reset

**Acquire Context** (`ctx.go:800-830`):

```go
func (app *App) AcquireCtx(rctx *fasthttp.RequestCtx) Ctx {
    // Get dari pool
    c := app.pool.Get().(*DefaultCtx)

    // Reset untuk request baru
    c.reset(rctx)

    return c
}

func (c *DefaultCtx) reset(rctx *fasthttp.RequestCtx) {
    // Reset fields
    c.fasthttp = rctx
    c.indexRoute = -1
    c.indexHandler = 0
    c.matched = false
    c.route = nil

    // Parse method
    c.methodInt = c.app.methodInt(
        utils.UnsafeString(rctx.Request.Header.Method()),
    )

    // Parse path
    c.pathOriginal = utils.UnsafeString(rctx.URI().Path())
    c.path = c.app.getBytes(c.pathOriginal)

    // Path normalization
    if !c.app.config.CaseSensitive {
        c.path = utils.ToLowerBytes(c.path)
    }
    if c.app.config.UnescapePath {
        c.path = utils.UnescapePathBytes(c.path)
    }

    // Detection path untuk routing (3 chars)
    if len(c.path) > maxDetectionPaths {
        c.detectionPath = c.path[:maxDetectionPaths]
    } else {
        c.detectionPath = c.path
    }

    // Hash detection path
    c.treePathHash = hashPath(
        utils.UnsafeString(c.detectionPath),
    )

    // Reset parameter values
    for i := range c.values {
        c.values[i] = ""
    }
}
```

---

### 2.3 Handler Chain Execution

**Next Handler** (`router.go:112-200`):

```go
func (app *App) next(c *DefaultCtx) (bool, error) {
    methodInt := c.methodInt
    treeHash := c.treePathHash

    // 1. Get route tree untuk method ini
    tree, ok := app.treeStack[methodInt][treeHash]
    if !ok {
        // Fallback ke bucket 0 jika tidak ada match
        tree = app.treeStack[methodInt][0]
    }

    // 2. Loop mulai dari route terakhir
    for c.indexRoute < len(tree)-1 {
        // Increment index
        c.indexRoute++

        // Get route
        route := tree[c.indexRoute]

        // Skip mounted apps
        if route.mount {
            continue
        }

        // 3. Match route dengan path
        detectionPathStr := utils.UnsafeString(c.detectionPath)
        pathStr := utils.UnsafeString(c.path)

        if !route.match(detectionPathStr, pathStr, &c.values) {
            continue
        }

        // Skip non-use routes jika flag aktif
        if c.skipNonUseRoutes && !route.use {
            continue
        }

        // 4. Route matched!
        c.route = route
        if !route.use {
            c.matched = true
        }

        // 5. Execute handler chain
        for c.indexHandler < len(route.Handlers) {
            // Get current handler
            handler := route.Handlers[c.indexHandler]

            // Increment untuk next call
            c.indexHandler++

            // Execute handler
            err := handler(c)

            // Return jika error atau tidak ada Next()
            if err != nil {
                return c.matched, err
            }

            // Jika handler tidak call Next(), stop di sini
            // (indexHandler sudah increment, jadi akan skip remaining)
        }

        // Reset handler index untuk route berikutnya
        c.indexHandler = 0
    }

    // 6. No route matched
    if !c.matched {
        // Check apakah method ada untuk path berbeda
        if app.hasMethodForPath(c.path, methodInt) {
            return false, NewError(StatusMethodNotAllowed, "Method Not Allowed")
        }
        return false, NewError(StatusNotFound, "Not Found")
    }

    return c.matched, nil
}
```

---

## 3. Routing Mechanism

### 3.1 Route Matching Algorithm

**Match Function** (`router.go:65-110`):

```go
func (r *Route) match(detectionPath, path string, params *[maxParams]string) bool {
    // 1. Root check
    if r.root && len(detectionPath) == 1 && detectionPath[0] == '/' {
        return true
    }

    // 2. Wildcard check
    if r.star {
        // Capture everything setelah '/'
        if len(path) > 1 {
            params[0] = path[1:]
        } else {
            params[0] = ""
        }
        return true
    }

    // 3. Parameter route
    if len(r.Params) > 0 {
        return r.routeParser.getMatch(detectionPath, path, params, r.use)
    }

    // 4. Middleware (prefix match)
    if r.use {
        plen := len(r.path)

        if r.root {
            // Root middleware: match semua path
            if detectionPath != "" && detectionPath[0] == '/' {
                return true
            }
        } else if len(detectionPath) >= plen && detectionPath[:plen] == r.path {
            // Prefix match dengan boundary check
            if hasPartialMatchBoundary(detectionPath, plen) {
                return true
            }
        }
    }

    // 5. Exact match
    if len(r.path) == len(detectionPath) && detectionPath == r.path {
        return true
    }

    return false
}
```

**Boundary Check untuk Middleware** (`router.go:202-220`):

```go
func hasPartialMatchBoundary(path string, plen int) bool {
    // Middleware /api harus match:
    // - /api/users ✓ (boundary: '/')
    // - /api ✓ (exact)
    // - /apiusers ✗ (no boundary)

    if len(path) == plen {
        // Exact match
        return true
    }

    // Check karakter setelah prefix
    nextChar := path[plen]
    return nextChar == '/' || nextChar == '.'
}
```

---

### 3.2 Parameter Extraction

**Get Match dengan Parameter** (`path.go:352-520`):

```go
func (p *routeParser) getMatch(detectionPath, path string, params *[maxParams]string, isUse bool) bool {
    var i, j, paramIndex int

    // Loop setiap segment
    for segIndex, seg := range p.segs {
        // Literal segment
        if !seg.IsParam {
            constLen := len(seg.Const)

            // Match literal
            if j+constLen > len(path) {
                return false
            }
            if path[j:j+constLen] != seg.Const {
                return false
            }

            j += constLen
            continue
        }

        // Parameter segment
        if seg.IsGreedy {
            // Wildcard: capture sisanya
            if j < len(path) {
                captured := path[j:]

                // Validate constraints
                if !seg.validateConstraints(captured) {
                    return false
                }

                params[paramIndex] = captured
            } else if !seg.IsOptional {
                return false
            } else {
                params[paramIndex] = ""
            }

            paramIndex++
            break // greedy consumes rest

        } else {
            // Regular param: capture until next '/'
            start := j
            for j < len(path) && path[j] != '/' {
                j++
            }

            if start == j {
                // Empty param
                if !seg.IsOptional {
                    return false
                }
                params[paramIndex] = ""
            } else {
                captured := path[start:j]

                // Validate constraints
                if !seg.validateConstraints(captured) {
                    return false
                }

                params[paramIndex] = captured
            }

            paramIndex++
        }
    }

    // Untuk middleware, bisa match prefix
    if isUse {
        return true
    }

    // Untuk route biasa, harus exact match
    return j == len(path)
}
```

---

### 3.3 Constraint Validation

**Validate Constraints** (`path.go:120-186`):

```go
func (seg *routeSegment) validateConstraints(value string) bool {
    if len(seg.Constraints) == 0 {
        return true
    }

    for _, constraint := range seg.Constraints {
        switch constraint.Name {
        case "int":
            // Integer constraint
            if _, err := strconv.Atoi(value); err != nil {
                return false
            }

        case "bool":
            // Boolean constraint
            if value != "true" && value != "false" &&
               value != "1" && value != "0" {
                return false
            }

        case "uuid":
            // UUID constraint (basic check)
            if !isValidUUID(value) {
                return false
            }

        case "regex":
            // Regex constraint dengan argument
            pattern := constraint.Args[0]
            matched, _ := regexp.MatchString(pattern, value)
            if !matched {
                return false
            }

        case "range":
            // Range constraint: range(1,10)
            val, err := strconv.Atoi(value)
            if err != nil {
                return false
            }

            min, _ := strconv.Atoi(constraint.Args[0])
            max, _ := strconv.Atoi(constraint.Args[1])

            if val < min || val > max {
                return false
            }

        default:
            // Custom constraint
            if !constraint.Checker(value) {
                return false
            }
        }
    }

    return true
}
```

---

## 4. Context Management

### 4.1 Context Lifecycle

```
Request Start
    │
    ▼
┌─────────────────┐
│ AcquireCtx()    │ ← Get dari sync.Pool
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ reset(rctx)     │ ← Initialize fields
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Handler Chain   │ ← Process request
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ ReleaseCtx()    │ ← Return ke pool
└────────┬────────┘
         │
         ▼
   Request End
```

---

### 4.2 Parameter Access

**Get Parameter** (`ctx.go:400-420`):

```go
func (c *DefaultCtx) Params(key string, defaultValue ...string) string {
    // Find parameter index
    for i, paramKey := range c.route.Params {
        if paramKey == key {
            // Return captured value
            if c.values[i] != "" {
                return c.values[i]
            }
            break
        }
    }

    // Not found, return default
    if len(defaultValue) > 0 {
        return defaultValue[0]
    }
    return ""
}

// Contoh usage:
// Route: /users/:id/posts/:postId
// Request: /users/123/posts/456
// c.Params("id") → "123"
// c.Params("postId") → "456"
```

---

### 4.3 Request Data Access

**Query Parameters** (`req.go:250-280`):

```go
func (c *DefaultReq) Query(key string, defaultValue ...string) string {
    // Get dari fasthttp QueryArgs
    value := c.fasthttp.QueryArgs().Peek(key)

    if len(value) == 0 {
        if len(defaultValue) > 0 {
            return defaultValue[0]
        }
        return ""
    }

    return c.app.toString(value)
}

// Request: /search?q=fiber&limit=10
// c.Query("q") → "fiber"
// c.Query("limit") → "10"
// c.Query("offset", "0") → "0" (default)
```

**Headers** (`req.go:180-200`):

```go
func (c *DefaultReq) Get(key string, defaultValue ...string) string {
    // Normalize key
    key = utils.ToLower(key)

    // Get dari fasthttp header
    value := c.fasthttp.Request.Header.Peek(key)

    if len(value) == 0 {
        if len(defaultValue) > 0 {
            return defaultValue[0]
        }
        return ""
    }

    return c.app.toString(value)
}

// c.Get("Content-Type") → "application/json"
// c.Get("User-Agent") → "Mozilla/5.0 ..."
```

**Body** (`req.go:50-80`):

```go
func (c *DefaultReq) Body() []byte {
    // Return raw body bytes
    return c.fasthttp.Request.Body()
}

func (c *DefaultReq) BodyParser(out any) error {
    // Delegate ke Bind system
    return c.app.Bind().Body(out)
}
```

---

### 4.4 Response Writing

**Send String** (`res.go:300-320`):

```go
func (c *DefaultRes) SendString(s string) error {
    // Set Content-Type jika belum ada
    if len(c.fasthttp.Response.Header.ContentType()) == 0 {
        c.fasthttp.Response.Header.SetContentType(MIMETextPlainCharsetUTF8)
    }

    // Write string ke response body
    c.fasthttp.Response.SetBodyString(s)

    return nil
}
```

**Send JSON** (`res.go:220-260`):

```go
func (c *DefaultRes) JSON(data any) error {
    // Set Content-Type
    c.fasthttp.Response.Header.SetContentType(MIMEApplicationJSON)

    // Marshal JSON menggunakan encoder dari config
    raw, err := c.app.config.JSONEncoder(data)
    if err != nil {
        return err
    }

    // Write ke response body
    c.fasthttp.Response.SetBody(raw)

    return nil
}

// Default JSONEncoder adalah json.Marshal
// Bisa di-override dengan jsoniter, sonic, dll
```

**Status Code** (`res.go:450-470`):

```go
func (c *DefaultRes) Status(status int) Res {
    // Set status code
    c.fasthttp.Response.SetStatusCode(status)

    return c
}

// Chaining support:
// c.Status(404).SendString("Not Found")
// c.Status(200).JSON(data)
```

---

## 5. Middleware Execution

### 5.1 Middleware Chain Flow

```
Request
    │
    ├─► Middleware 1 (Logger)
    │     ├─► Pre-process: start timer
    │     ├─► c.Next() ────┐
    │     │                │
    │     │   ┌────────────┘
    │     │   │
    │     │   ├─► Middleware 2 (Auth)
    │     │   │     ├─► Pre-process: validate token
    │     │   │     ├─► c.Next() ────┐
    │     │   │     │                │
    │     │   │     │   ┌────────────┘
    │     │   │     │   │
    │     │   │     │   ├─► Handler
    │     │   │     │   │     └─► Process request
    │     │   │     │   │
    │     │   │     │   └────────────┐
    │     │   │     │                │
    │     │   │     └─► Post-process: log user
    │     │   │
    │     │   └────────────┐
    │     │                │
    │     └─► Post-process: log duration
    │
    └─► Response
```

**Next Implementation** (`ctx.go:600-630`):

```go
func (c *DefaultCtx) Next() error {
    // indexHandler sudah di-increment di loop utama
    // Jadi Next() sebenarnya hanya return nil
    // untuk membiarkan loop lanjut ke handler berikutnya

    // Loop di app.next() akan lanjut eksekusi
    return nil
}

// Contoh middleware:
func MyMiddleware(c fiber.Ctx) error {
    // Pre-processing
    fmt.Println("Before handler")

    // Call next middleware/handler
    err := c.Next()

    // Post-processing
    fmt.Println("After handler")

    return err
}
```

---

### 5.2 Early Termination

```go
func AuthMiddleware(c fiber.Ctx) error {
    token := c.Get("Authorization")

    if token == "" {
        // Early termination - tidak call Next()
        return c.Status(401).JSON(fiber.Map{
            "error": "Unauthorized",
        })
    }

    // Validasi token
    if !validateToken(token) {
        return c.Status(401).JSON(fiber.Map{
            "error": "Invalid token",
        })
    }

    // Token valid, lanjut ke next handler
    return c.Next()
}
```

---

### 5.3 Middleware dengan State

```go
func RateLimiterMiddleware() fiber.Handler {
    // State disimpan di closure
    limiter := rate.NewLimiter(rate.Limit(100), 10)

    return func(c fiber.Ctx) error {
        if !limiter.Allow() {
            return c.Status(429).JSON(fiber.Map{
                "error": "Too many requests",
            })
        }

        return c.Next()
    }
}

app.Use(RateLimiterMiddleware())
```

---

## 6. Data Binding Process

### 6.1 Body Binding

**BodyParser Flow** (`bind.go:80-150`):

```go
func (b *Bind) Body(out any) error {
    // 1. Detect content type
    ctype := b.ctx.Get(HeaderContentType)

    // 2. Select appropriate binder
    var binder Binder
    switch {
    case strings.HasPrefix(ctype, MIMEApplicationJSON):
        binder = &jsonBinder{}

    case strings.HasPrefix(ctype, MIMEApplicationXML):
        binder = &xmlBinder{}

    case strings.HasPrefix(ctype, MIMEApplicationForm):
        binder = &formBinder{}

    case strings.HasPrefix(ctype, MIMEMultipartForm):
        binder = &formBinder{}

    default:
        // Try custom binders
        for _, custom := range b.app.customBinders {
            if custom.Accepts(ctype) {
                binder = custom
                break
            }
        }

        if binder == nil {
            return ErrUnprocessableEntity
        }
    }

    // 3. Bind data
    if err := binder.Bind(b.ctx, out); err != nil {
        if !b.dontHandleErrs {
            return NewError(StatusBadRequest, err.Error())
        }
        return err
    }

    // 4. Validate jika ada StructValidator
    if !b.skipValidation && b.app.config.StructValidator != nil {
        if err := b.app.config.StructValidator.Validate(out); err != nil {
            if !b.dontHandleErrs {
                return NewError(StatusBadRequest, err.Error())
            }
            return err
        }
    }

    return nil
}
```

**JSON Binder** (`binder/json.go`):

```go
type jsonBinder struct{}

func (b *jsonBinder) Bind(req Req, out any) error {
    // Get body
    body := req.Body()

    if len(body) == 0 {
        return errors.New("empty body")
    }

    // Unmarshal menggunakan encoder dari config
    decoder := req.App().Config().JSONDecoder
    if decoder == nil {
        decoder = json.Unmarshal
    }

    return decoder(body, out)
}

// Usage:
type User struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

var user User
if err := c.BodyParser(&user); err != nil {
    return err
}
```

---

### 6.2 Query Binding

**Query Binder** (`binder/query.go`):

```go
func (b *queryBinder) Bind(req Req, out any) error {
    // Parse struct tags
    data := make(map[string][]string)

    // Get all query parameters
    req.QueryArgs().VisitAll(func(key, value []byte) {
        k := string(key)
        v := string(value)

        data[k] = append(data[k], v)
    })

    // Map ke struct menggunakan reflection
    return mapToStruct(data, out, "query")
}

// Usage:
type SearchParams struct {
    Query  string `query:"q"`
    Limit  int    `query:"limit"`
    Offset int    `query:"offset"`
}

var params SearchParams
c.Bind().Query(&params)
// Request: /search?q=fiber&limit=10&offset=0
// params = {Query: "fiber", Limit: 10, Offset: 0}
```

---

### 6.3 Type Conversion

**Mapping Logic** (`binder/mapping.go`):

```go
func mapToStruct(data map[string][]string, out any, tag string) error {
    val := reflect.ValueOf(out)
    if val.Kind() != reflect.Ptr {
        return errors.New("out must be pointer to struct")
    }

    val = val.Elem()
    typ := val.Type()

    for i := 0; i < val.NumField(); i++ {
        field := val.Field(i)
        typeField := typ.Field(i)

        // Get tag value
        tagValue := typeField.Tag.Get(tag)
        if tagValue == "" {
            tagValue = typeField.Name
        }

        // Get data for this field
        values, ok := data[tagValue]
        if !ok || len(values) == 0 {
            continue
        }

        // Set field value dengan type conversion
        if err := setField(field, values[0]); err != nil {
            return err
        }
    }

    return nil
}

func setField(field reflect.Value, value string) error {
    switch field.Kind() {
    case reflect.String:
        field.SetString(value)

    case reflect.Int, reflect.Int64:
        num, err := strconv.ParseInt(value, 10, 64)
        if err != nil {
            return err
        }
        field.SetInt(num)

    case reflect.Bool:
        b, err := strconv.ParseBool(value)
        if err != nil {
            return err
        }
        field.SetBool(b)

    case reflect.Float64:
        f, err := strconv.ParseFloat(value, 64)
        if err != nil {
            return err
        }
        field.SetFloat(f)

    default:
        return fmt.Errorf("unsupported type: %v", field.Kind())
    }

    return nil
}
```

---

## 7. Error Handling Flow

### 7.1 Error Propagation

```
Handler Error
    │
    ▼
┌──────────────────┐
│ return err       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ app.next()       │ ← Catch error
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ ErrorHandler()   │ ← Process error
└────────┬─────────┘
         │
         ├─► Custom ErrorHandler (if configured)
         └─► Default ErrorHandler
                  │
                  ▼
            ┌──────────────┐
            │ Check mounted│
            │ sub-apps     │
            └──────┬───────┘
                   │
                   ▼
            ┌──────────────┐
            │ Set status   │
            │ Send response│
            └──────────────┘
```

**Default Error Handler** (`app.go:852-920`):

```go
func (app *App) defaultErrorHandler(c Ctx, err error) error {
    code := StatusInternalServerError
    message := err.Error()

    // Check untuk fiber.Error
    var e *Error
    if errors.As(err, &e) {
        code = e.Code
        message = e.Message
    }

    // Set Content-Type
    c.Set(HeaderContentType, MIMETextPlainCharsetUTF8)

    // Send error response
    return c.Status(code).SendString(message)
}
```

**Custom Error Handler** (`app.go`):

```go
app := fiber.New(fiber.Config{
    ErrorHandler: func(c fiber.Ctx, err error) error {
        code := fiber.StatusInternalServerError

        var e *fiber.Error
        if errors.As(err, &e) {
            code = e.Code
        }

        // Log error
        log.Printf("Error: %v", err)

        // Structured error response
        return c.Status(code).JSON(fiber.Map{
            "success": false,
            "error": fiber.Map{
                "code":    code,
                "message": err.Error(),
                "timestamp": time.Now().Unix(),
            },
        })
    },
})
```

---

### 7.2 Panic Recovery

**Recover Middleware** (`middleware/recover/recover.go`):

```go
func New(config ...Config) fiber.Handler {
    cfg := configDefault(config...)

    return func(c fiber.Ctx) error {
        defer func() {
            if r := recover(); r != nil {
                var err error

                switch v := r.(type) {
                case error:
                    err = v
                case string:
                    err = errors.New(v)
                default:
                    err = fmt.Errorf("%v", v)
                }

                // Get stack trace
                stack := debug.Stack()

                // Log panic
                log.Printf("[PANIC] %v\n%s", err, stack)

                // Return error (akan ditangkap ErrorHandler)
                _ = c.Status(500).SendString("Internal Server Error")
            }
        }()

        // Execute next handler
        return c.Next()
    }
}

// Usage:
app.Use(recover.New())
```

---

## 8. Advanced Features

### 8.1 Sub-Application Mounting

**Mount Process** (`mount.go:30-100`):

```go
func (app *App) Mount(path string, subApp *App) Router {
    // 1. Normalize path
    path = strings.TrimRight(path, "/")

    // 2. Initialize mount fields
    if app.mountFields == nil {
        app.mountFields = &mountFields{
            appList: make(map[string]*App),
        }
    }

    // 3. Register sub-app
    app.mountFields.appList[path] = subApp

    // 4. Set mount path di sub-app
    subApp.mountFields.mountPath = path

    // 5. Trigger OnMount hook
    app.hooks.executeOnMountHooks(subApp)

    // 6. Create mount route
    app.Use(path, func(c Ctx) error {
        // Modify path untuk sub-app
        originalPath := c.Path()
        c.SetPath(strings.TrimPrefix(originalPath, path))

        // Execute sub-app handler
        return subApp.requestHandler(c.RequestCtx())
    })

    return app
}

// Usage:
api := fiber.New()
api.Get("/users", getUsers)

app := fiber.New()
app.Mount("/api", api)

// Request: GET /api/users
// Path di api: /users
```

---

### 8.2 Custom Context

**Custom Context Implementation**:

```go
// 1. Define custom context
type CustomContext struct {
    fiber.DefaultCtx
    UserID string
    TenantID string
}

// 2. Implement pool
var customCtxPool = sync.Pool{
    New: func() any {
        return &CustomContext{}
    },
}

// 3. Create app dengan custom context
app := fiber.NewWithCustomCtx(fiber.Config{}, func(app *fiber.App) fiber.CustomCtx {
    ctx := customCtxPool.Get().(*CustomContext)
    return ctx
})

// 4. Release hook
app.ReleaseCtx = func(ctx fiber.CustomCtx) {
    c := ctx.(*CustomContext)
    c.UserID = ""
    c.TenantID = ""
    customCtxPool.Put(c)
}

// 5. Usage dalam handler
app.Get("/", func(c fiber.Ctx) error {
    ctx := c.(*CustomContext)
    ctx.UserID = "123"
    return ctx.SendString("Hello " + ctx.UserID)
})
```

---

### 8.3 Hooks System

**Hook Registration & Execution** (`hooks.go`):

```go
// Register hook
app.Hooks().OnRoute(func(r Route) error {
    fmt.Printf("Route registered: %s %s\n", r.Method, r.Path)
    return nil
})

app.Hooks().OnListen(func(data ListenData) error {
    fmt.Printf("Server listening on %s\n", data.Addr)
    return nil
})

// Execution (internal)
func (h *Hooks) executeOnRouteHooks(route Route) {
    for _, hook := range h.onRoute {
        _ = hook(route)
    }
}
```

**Available Hooks:**
- `OnRoute` - Route didaftarkan
- `OnName` - Route diberi nama
- `OnGroup` - Group dibuat
- `OnMount` - Sub-app mounted
- `OnListen` - Server mulai listen
- `OnPreStartup` - Sebelum startup message
- `OnPostStartup` - Setelah startup message
- `OnPreShutdown` - Sebelum shutdown
- `OnPostShutdown` - Setelah shutdown
- `OnFork` - Prefork process

---

### 8.4 Flash Messages

**Flash Message Flow** (`redirect.go:50-120`):

```go
// Set flash message
func (c *DefaultCtx) RedirectWithFlash(location string, messages map[string]string) error {
    // 1. Encode messages
    data, _ := json.Marshal(messages)

    // 2. Set cookie dengan flag khusus
    c.Cookie(&Cookie{
        Name:     flashCookieName,
        Value:    base64.URLEncoding.EncodeToString(data),
        Path:     "/",
        MaxAge:   1, // Expire setelah 1 detik
        HTTPOnly: true,
    })

    // 3. Redirect
    return c.Redirect(location)
}

// Get flash messages
func (c *DefaultCtx) FlashMessages() map[string]string {
    // 1. Get cookie
    cookie := c.Cookies(flashCookieName)
    if cookie == "" {
        return nil
    }

    // 2. Decode
    data, _ := base64.URLEncoding.DecodeString(cookie)

    // 3. Unmarshal
    var messages map[string]string
    _ = json.Unmarshal(data, &messages)

    // 4. Clear cookie
    c.ClearCookie(flashCookieName)

    return messages
}

// Usage:
app.Post("/login", func(c fiber.Ctx) error {
    // ... validate credentials ...

    return c.RedirectWithFlash("/dashboard", fiber.Map{
        "success": "Login successful!",
    })
})

app.Get("/dashboard", func(c fiber.Ctx) error {
    messages := c.FlashMessages()
    // messages["success"] = "Login successful!"

    return c.Render("dashboard", fiber.Map{
        "flash": messages,
    })
})
```

---

## Kesimpulan

Fiber framework bekerja dengan:

1. **Efficient Request Processing**: Pool-based context management, zero-allocation conversions
2. **Smart Routing**: Tree-based bucketing dengan constraint validation
3. **Flexible Middleware**: Chain of responsibility dengan pre/post processing
4. **Auto Data Binding**: Type-safe unmarshaling dari berbagai sumber
5. **Comprehensive Error Handling**: Structured error propagation dengan custom handlers
6. **Extensibility**: Hooks, custom contexts, custom binders, sub-apps

Dengan memahami cara kerja internal ini, developer dapat:
- Menulis code yang optimal untuk framework
- Debug dengan lebih efektif
- Extend framework sesuai kebutuhan
- Avoid common pitfalls (context lifetime, unsafe pointers)
