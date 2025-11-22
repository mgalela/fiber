# Design Patterns dan Interface Patterns dalam Fiber

## Daftar Isi
- [1. Golang Interface Design Patterns](#1-golang-interface-design-patterns)
- [2. Creational Patterns](#2-creational-patterns)
- [3. Structural Patterns](#3-structural-patterns)
- [4. Behavioral Patterns](#4-behavioral-patterns)
- [5. Concurrency Patterns](#5-concurrency-patterns)
- [6. Performance Patterns](#6-performance-patterns)
- [7. Best Practices](#7-best-practices)

---

## 1. Golang Interface Design Patterns

### 1.1 Interface Segregation Pattern

Fiber menggunakan **interface segregation** untuk memisahkan concerns antara request dan response.

```go
// Interface terpisah untuk Request operations
type Req interface {
    Body() []byte
    BodyParser(out any) error
    Query(key string, defaultValue ...string) string
    Params(key string, defaultValue ...string) string
    Get(key string, defaultValue ...string) string
    Cookie(key string, defaultValue ...string) string
    // ... request-specific methods
}

// Interface terpisah untuk Response operations
type Res interface {
    Send(body []byte) error
    SendString(str string) error
    JSON(data any) error
    Status(status int) Res
    Set(key, val string)
    Cookie(cookie *Cookie)
    // ... response-specific methods
}

// Ctx interface menggabungkan keduanya
type Ctx interface {
    Req  // Embedded interface
    Res  // Embedded interface

    // Context-specific methods
    Next() error
    Locals(key string, value ...any) any
    Context() context.Context
}
```

**Keuntungan:**
- Single Responsibility: Setiap interface punya satu tanggung jawab
- Testability: Mudah mock request atau response secara terpisah
- Flexibility: Bisa implement partial interface jika diperlukan

---

### 1.2 Strategy Pattern (Handler Adaptation)

Fiber menggunakan **Strategy Pattern** untuk mendukung berbagai signature handler.

```go
// Core handler type
type Handler func(Ctx) error

// Adapter functions untuk berbagai signature
func toFiberHandler(handler any) Handler {
    switch h := handler.(type) {
    // Native Fiber handler
    case func(Ctx) error:
        return h

    // Express-style dengan Req, Res
    case func(Req, Res) error:
        return func(c Ctx) error {
            return h(c, c)
        }

    // Standard net/http handler
    case http.HandlerFunc:
        return func(c Ctx) error {
            h(c.Response(), c.Request())
            return nil
        }

    // Fasthttp handler
    case func(*fasthttp.RequestCtx) error:
        return func(c Ctx) error {
            return h(c.RequestCtx())
        }

    // ... more strategies
    default:
        panic(fmt.Sprintf("unsupported handler type: %T", handler))
    }
}
```

**Keuntungan:**
- Compatibility: Support multiple handler styles
- Migration: Mudah migrate dari Express.js atau net/http
- Flexibility: Developer bebas pilih style yang disukai

---

### 1.3 Factory Pattern (Context Creation)

Fiber menggunakan **Factory Pattern** untuk context instantiation.

```go
// Factory function type
type CustomCtxFunc func(*App) CustomCtx

// Default factory
func defaultCtxFactory(app *App) CustomCtx {
    return &DefaultCtx{
        app: app,
    }
}

// Custom factory registration
func NewWithCustomCtx(config Config, ctxFunc CustomCtxFunc) *App {
    app := &App{
        config:     config,
        newCtxFunc: ctxFunc,
        hasCustomCtx: true,
    }

    // Setup pool dengan custom factory
    app.pool.New = func() any {
        return app.newCtxFunc(app)
    }

    return app
}

// Usage
app := fiber.NewWithCustomCtx(fiber.Config{}, func(app *fiber.App) fiber.CustomCtx {
    return &MyCustomContext{
        DefaultCtx: fiber.DefaultCtx{},
        CustomField: "custom",
    }
})
```

**Keuntungan:**
- Extensibility: Bisa extend context dengan fields custom
- Dependency Injection: Inject dependencies ke context
- Type Safety: Maintain type safety dengan interface

---

### 1.4 Template Method Pattern (Middleware Chain)

**Template Method Pattern** mendefinisikan skeleton algorithm (handler chain) di framework, dengan steps (middleware) yang bisa di-override.

```go
// Template algorithm di router.go
func (app *App) next(c *DefaultCtx) (bool, error) {
    // 1. Get route tree
    tree := app.getRouteTree(c)

    // 2. Loop routes
    for c.indexRoute < len(tree) {
        c.indexRoute++
        route := tree[c.indexRoute]

        // 3. Match route
        if !route.match(...) {
            continue
        }

        // 4. Execute handler chain (Template step)
        for c.indexHandler < len(route.Handlers) {
            handler := route.Handlers[c.indexHandler]
            c.indexHandler++

            // Execute (dapat di-override oleh user)
            if err := handler(c); err != nil {
                return c.matched, err
            }
        }

        c.indexHandler = 0
    }

    return c.matched, nil
}

// User-defined step
func MyMiddleware(c fiber.Ctx) error {
    // Pre-processing
    fmt.Println("Before")

    // Call next step in template
    err := c.Next()

    // Post-processing
    fmt.Println("After")

    return err
}
```

---

### 1.5 Adapter Pattern (Binder System)

**Adapter Pattern** untuk mengadaptasi berbagai format data ke Go struct.

```go
// Target interface
type Binder interface {
    Name() string
    Bind(req Req, out any) error
}

// JSON Adapter
type jsonBinder struct{}

func (b *jsonBinder) Name() string {
    return "json"
}

func (b *jsonBinder) Bind(req Req, out any) error {
    body := req.Body()
    decoder := req.App().Config().JSONDecoder
    return decoder(body, out)
}

// XML Adapter
type xmlBinder struct{}

func (b *xmlBinder) Name() string {
    return "xml"
}

func (b *xmlBinder) Bind(req Req, out any) error {
    body := req.Body()
    return xml.Unmarshal(body, out)
}

// Form Adapter
type formBinder struct{}

func (b *formBinder) Name() string {
    return "form"
}

func (b *formBinder) Bind(req Req, out any) error {
    // Parse form data & map to struct
    return parseForm(req, out)
}

// Custom Adapter registration
app.RegisterCustomBinder(&CustomBinder{})
```

**Keuntungan:**
- Extensibility: Mudah tambah format baru (MsgPack, CBOR, etc.)
- Consistency: Semua binder punya interface yang sama
- Pluggability: User bisa register custom binder

---

## 2. Creational Patterns

### 2.1 Object Pool Pattern

**Paling penting** untuk performance - reuse Context objects untuk menghindari allocation.

```go
// Pool setup di app.go
type App struct {
    pool sync.Pool
}

func New(config ...Config) *App {
    app := &App{}

    // Setup pool dengan factory
    app.pool.New = func() any {
        return &DefaultCtx{
            app: app,
        }
    }

    return app
}

// Acquire dari pool
func (app *App) AcquireCtx(rctx *fasthttp.RequestCtx) Ctx {
    c := app.pool.Get().(*DefaultCtx)
    c.reset(rctx)
    return c
}

// Release kembali ke pool
func (app *App) ReleaseCtx(c Ctx) {
    dc := c.(*DefaultCtx)

    // Reset state
    dc.route = nil
    dc.fasthttp = nil
    dc.indexRoute = -1
    dc.indexHandler = 0
    dc.matched = false

    // Clear parameter values
    for i := range dc.values {
        dc.values[i] = ""
    }

    // Return to pool
    app.pool.Put(dc)
}
```

**Performance Impact:**
- **Tanpa pooling**: ~10,000 allocs/sec untuk 10K req/sec
- **Dengan pooling**: ~100 allocs/sec (99% reduction!)

**Best Practices:**
```go
// ✅ CORRECT: Always release after use
func (app *App) requestHandler(rctx *fasthttp.RequestCtx) {
    c := app.AcquireCtx(rctx)
    defer app.ReleaseCtx(c) // Always release

    _, err := app.next(c)
    if err != nil {
        app.ErrorHandler(c, err)
    }
}

// ❌ WRONG: Storing ctx reference
var globalCtx fiber.Ctx

func handler(c fiber.Ctx) error {
    globalCtx = c // ❌ Ctx akan dirilis & reused!
    return nil
}

// ✅ CORRECT: Copy data yang dibutuhkan
func handler(c fiber.Ctx) error {
    data := make([]byte, len(c.Body()))
    copy(data, c.Body())

    go processAsync(data) // ✅ Use copied data
    return c.SendString("Processing...")
}
```

---

### 2.2 Builder Pattern (Configuration)

**Builder Pattern** untuk configurasi yang kompleks.

```go
// Config struct dengan 60+ options
type Config struct {
    ServerHeader          string
    StrictRouting         bool
    CaseSensitive         bool
    Immutable             bool
    UnescapePath          bool
    BodyLimit             int
    Concurrency           int
    Views                 Views
    ReadTimeout           time.Duration
    WriteTimeout          time.Duration
    JSONEncoder           func(any) ([]byte, error)
    JSONDecoder           func([]byte, any) error
    ErrorHandler          ErrorHandler
    StructValidator       StructValidator
    // ... 50+ more options
}

// Builder-style configuration
app := fiber.New(fiber.Config{
    AppName:       "My API",
    ServerHeader:  "Fiber",
    CaseSensitive: true,
    StrictRouting: false,
    BodyLimit:     10 * 1024 * 1024,

    ErrorHandler: func(c fiber.Ctx, err error) error {
        return c.Status(500).JSON(fiber.Map{
            "error": err.Error(),
        })
    },

    JSONEncoder: json.Marshal,
    JSONDecoder: json.Unmarshal,
})
```

**Functional Options Pattern** (alternative):

```go
// Option function type
type Option func(*App)

// Option functions
func WithCaseSensitive(val bool) Option {
    return func(app *App) {
        app.config.CaseSensitive = val
    }
}

func WithBodyLimit(limit int) Option {
    return func(app *App) {
        app.config.BodyLimit = limit
    }
}

// Constructor dengan options
func NewWithOptions(opts ...Option) *App {
    app := &App{
        config: defaultConfig(),
    }

    for _, opt := range opts {
        opt(app)
    }

    return app
}

// Usage
app := fiber.NewWithOptions(
    WithCaseSensitive(true),
    WithBodyLimit(10 * 1024 * 1024),
)
```

---

### 2.3 Singleton Pattern (Global State)

**Singleton** untuk global application state.

```go
// State adalah singleton per App instance
type State struct {
    dependencies sync.Map
}

func newState() *State {
    return &State{}
}

func (s *State) Get(key string) any {
    val, _ := s.dependencies.Load(key)
    return val
}

func (s *State) Set(key string, val any) {
    s.dependencies.Store(key, val)
}

// Usage
app := fiber.New()

// Set global state (singleton)
app.State().Set("db", dbConnection)
app.State().Set("cache", redisClient)

// Get dari mana saja
db := app.State().Get("db").(*sql.DB)
```

---

## 3. Structural Patterns

### 3.1 Composite Pattern (Route Grouping)

**Composite Pattern** untuk hierarchical route organization.

```go
// Component interface
type Router interface {
    Get(path string, handlers ...Handler) Router
    Post(path string, handlers ...Handler) Router
    Use(args ...any) Router
    Group(prefix string, handlers ...any) Router
}

// Composite: Group
type Group struct {
    prefix  string
    app     *App
    handlers []Handler
}

func (g *Group) Get(path string, handlers ...Handler) Router {
    // Combine group prefix dengan path
    fullPath := g.prefix + path

    // Combine group handlers dengan route handlers
    allHandlers := append(g.handlers, handlers...)

    return g.app.Get(fullPath, allHandlers...)
}

// Usage: Composite tree structure
app := fiber.New()

// Root
api := app.Group("/api")

// Level 1
v1 := api.Group("/v1")
v2 := api.Group("/v2")

// Level 2
users := v1.Group("/users")
posts := v1.Group("/posts")

// Leaves
users.Get("/", getAllUsers)        // /api/v1/users
users.Get("/:id", getUser)         // /api/v1/users/:id
posts.Get("/", getAllPosts)        // /api/v1/posts
posts.Get("/:id", getPost)         // /api/v1/posts/:id
```

**Keuntungan:**
- Organization: Route tersusun secara hierarchical
- Reusability: Middleware bisa diterapkan ke seluruh group
- Scalability: Mudah organize large applications

---

### 3.2 Decorator Pattern (Middleware)

**Decorator Pattern** untuk menambah functionality ke handler tanpa modify handler itu sendiri.

```go
// Base handler
func baseHandler(c fiber.Ctx) error {
    return c.SendString("Response")
}

// Decorator 1: Logger
func loggerDecorator(next fiber.Handler) fiber.Handler {
    return func(c fiber.Ctx) error {
        start := time.Now()
        err := next(c)
        log.Printf("%s %s - %v\n", c.Method(), c.Path(), time.Since(start))
        return err
    }
}

// Decorator 2: Auth
func authDecorator(next fiber.Handler) fiber.Handler {
    return func(c fiber.Ctx) error {
        token := c.Get("Authorization")
        if token == "" {
            return fiber.ErrUnauthorized
        }
        return next(c)
    }
}

// Decorator 3: Error Recovery
func recoverDecorator(next fiber.Handler) fiber.Handler {
    return func(c fiber.Ctx) error {
        defer func() {
            if r := recover(); r != nil {
                log.Printf("Panic recovered: %v", r)
                c.Status(500).SendString("Internal Server Error")
            }
        }()
        return next(c)
    }
}

// Compose decorators
decorated := recoverDecorator(
    loggerDecorator(
        authDecorator(baseHandler),
    ),
)

app.Get("/", decorated)

// Atau gunakan middleware chain (Fiber style)
app.Get("/",
    recoverMiddleware,
    loggerMiddleware,
    authMiddleware,
    baseHandler,
)
```

---

### 3.3 Facade Pattern (Context API)

**Facade Pattern** menyederhanakan complex subsystems (fasthttp) dengan API yang simple.

```go
// Complex subsystem: fasthttp.RequestCtx
type RequestCtx struct {
    Request  fasthttp.Request
    Response fasthttp.Response
    // ... 50+ fields & methods
}

// Facade: fiber.Ctx
type DefaultCtx struct {
    fasthttp *fasthttp.RequestCtx
}

// Simple facade methods
func (c *DefaultCtx) Query(key string, defaultValue ...string) string {
    // Hide fasthttp complexity
    value := c.fasthttp.QueryArgs().Peek(key)
    if len(value) == 0 && len(defaultValue) > 0 {
        return defaultValue[0]
    }
    return utils.UnsafeString(value)
}

func (c *DefaultCtx) JSON(data any) error {
    // Hide marshaling & response writing complexity
    c.fasthttp.Response.Header.SetContentType("application/json")
    raw, err := json.Marshal(data)
    if err != nil {
        return err
    }
    c.fasthttp.Response.SetBody(raw)
    return nil
}

// User sees simple API
app.Get("/", func(c fiber.Ctx) error {
    name := c.Query("name", "Guest")
    return c.JSON(fiber.Map{
        "message": "Hello " + name,
    })
})
```

**Keuntungan:**
- Simplicity: Hide fasthttp complexity
- Abstraction: User tidak perlu tahu fasthttp internals
- Migration: Mudah ganti underlying engine di masa depan

---

### 3.4 Proxy Pattern (Mount/Sub-apps)

**Proxy Pattern** untuk forward request ke sub-application.

```go
// Proxy handler
func (app *App) Mount(path string, subApp *App) Router {
    // Create proxy middleware
    app.Use(path, func(c Ctx) error {
        // Modify path untuk sub-app
        originalPath := c.Path()
        subPath := strings.TrimPrefix(originalPath, path)

        // Set modified path
        c.SetPath(subPath)

        // Forward ke sub-app (Proxy!)
        return subApp.requestHandler(c.RequestCtx())
    })

    return app
}

// Usage
api := fiber.New()
api.Get("/users", getUsers)
api.Get("/posts", getPosts)

admin := fiber.New()
admin.Get("/stats", getStats)
admin.Get("/logs", getLogs)

app := fiber.New()
app.Mount("/api", api)      // Proxy /api/* ke api app
app.Mount("/admin", admin)  // Proxy /admin/* ke admin app

// Request flow:
// GET /api/users → api.requestHandler → api routes
// GET /admin/stats → admin.requestHandler → admin routes
```

---

## 4. Behavioral Patterns

### 4.1 Chain of Responsibility (Middleware Chain)

**Chain of Responsibility** adalah pattern utama untuk middleware.

```go
// Handler interface (Responsibility)
type Handler func(Ctx) error

// Chain structure
type Route struct {
    Handlers []Handler
}

// Chain execution
func (app *App) executeChain(c *DefaultCtx, route *Route) error {
    for c.indexHandler < len(route.Handlers) {
        handler := route.Handlers[c.indexHandler]
        c.indexHandler++

        // Execute handler (can pass to next or terminate)
        if err := handler(c); err != nil {
            return err // Terminate chain
        }

        // Handler dapat call c.Next() untuk continue chain
    }
    return nil
}

// Individual handlers dalam chain
func middleware1(c fiber.Ctx) error {
    fmt.Println("Middleware 1 - Before")
    err := c.Next() // Pass ke next handler
    fmt.Println("Middleware 1 - After")
    return err
}

func middleware2(c fiber.Ctx) error {
    fmt.Println("Middleware 2 - Before")
    err := c.Next()
    fmt.Println("Middleware 2 - After")
    return err
}

func finalHandler(c fiber.Ctx) error {
    fmt.Println("Final Handler")
    return c.SendString("Response")
}

// Setup chain
app.Get("/", middleware1, middleware2, finalHandler)

// Output:
// Middleware 1 - Before
// Middleware 2 - Before
// Final Handler
// Middleware 2 - After
// Middleware 1 - After
```

**Early Termination:**
```go
func authMiddleware(c fiber.Ctx) error {
    token := c.Get("Authorization")

    if token == "" {
        // Terminate chain (tidak call Next)
        return c.Status(401).JSON(fiber.Map{
            "error": "Unauthorized",
        })
    }

    // Continue chain
    return c.Next()
}
```

---

### 4.2 Observer Pattern (Hooks)

**Observer Pattern** untuk subscribe to application events.

```go
// Subject
type Hooks struct {
    onRoute        []OnRouteHandler
    onListen       []OnListenHandler
    onShutdown     []OnShutdownHandler
    // ... more event types
}

// Observer interface
type OnRouteHandler func(Route) error
type OnListenHandler func(ListenData) error

// Subscribe (Register observer)
func (h *Hooks) OnRoute(handler OnRouteHandler) {
    h.onRoute = append(h.onRoute, handler)
}

func (h *Hooks) OnListen(handler OnListenHandler) {
    h.onListen = append(h.onListen, handler)
}

// Notify observers
func (h *Hooks) executeOnRouteHooks(route Route) {
    for _, handler := range h.onRoute {
        _ = handler(route)
    }
}

// Usage
app := fiber.New()

// Subscribe to events
app.Hooks().OnRoute(func(r fiber.Route) error {
    fmt.Printf("Route registered: %s %s\n", r.Method, r.Path)
    return nil
})

app.Hooks().OnListen(func(data fiber.ListenData) error {
    fmt.Printf("Server listening on %s\n", data.Addr)
    return nil
})

app.Hooks().OnShutdown(func() error {
    fmt.Println("Server shutting down...")
    cleanupResources()
    return nil
})
```

---

### 4.3 Command Pattern (Route Registration)

**Command Pattern** untuk encapsulate route registration.

```go
// Command interface
type RouteCommand interface {
    Execute() Router
}

// Concrete command
type AddRouteCommand struct {
    app      *App
    method   string
    path     string
    handlers []Handler
}

func (cmd *AddRouteCommand) Execute() Router {
    return cmd.app.register(cmd.method, cmd.path, cmd.handlers...)
}

// Invoker methods
func (app *App) Get(path string, handlers ...any) Router {
    adaptedHandlers := adaptHandlers(handlers)
    cmd := &AddRouteCommand{
        app:      app,
        method:   MethodGet,
        path:     path,
        handlers: adaptedHandlers,
    }
    return cmd.Execute()
}

// Chaining support
app.Get("/users", getUsers).Name("users.index")
app.Post("/users", createUser).Name("users.create")
```

---

### 4.4 Strategy Pattern (Route Matching)

**Strategy Pattern** untuk berbagai matching strategies.

```go
// Strategy interface
type MatchStrategy interface {
    Match(detectionPath, path string, params *[maxParams]string) bool
}

// Exact match strategy
type ExactMatchStrategy struct {
    pattern string
}

func (s *ExactMatchStrategy) Match(detectionPath, path string, params *[maxParams]string) bool {
    return s.pattern == path
}

// Wildcard match strategy
type WildcardMatchStrategy struct{}

func (s *WildcardMatchStrategy) Match(detectionPath, path string, params *[maxParams]string) bool {
    if len(path) > 1 {
        params[0] = path[1:]
    } else {
        params[0] = ""
    }
    return true
}

// Parameter match strategy
type ParamMatchStrategy struct {
    parser routeParser
}

func (s *ParamMatchStrategy) Match(detectionPath, path string, params *[maxParams]string) bool {
    return s.parser.getMatch(detectionPath, path, params, false)
}

// Route uses strategy
type Route struct {
    strategy MatchStrategy
}

func (r *Route) match(detectionPath, path string, params *[maxParams]string) bool {
    return r.strategy.Match(detectionPath, path, params)
}
```

---

## 5. Concurrency Patterns

### 5.1 Worker Pool Pattern (Connection Handling)

Fasthttp (underlying engine) menggunakan **Worker Pool** untuk handle concurrent connections.

```go
// Simplified worker pool concept
type WorkerPool struct {
    workers    int
    maxWorkers int
    taskQueue  chan *fasthttp.RequestCtx
}

func (wp *WorkerPool) Start() {
    for i := 0; i < wp.workers; i++ {
        go wp.worker()
    }
}

func (wp *WorkerPool) worker() {
    for rctx := range wp.taskQueue {
        // Process request
        app.requestHandler(rctx)
    }
}

func (wp *WorkerPool) Submit(rctx *fasthttp.RequestCtx) {
    // Non-blocking submit
    select {
    case wp.taskQueue <- rctx:
        // Submitted
    default:
        // Queue full, spawn temporary worker
        if wp.workers < wp.maxWorkers {
            wp.workers++
            go wp.worker()
            wp.taskQueue <- rctx
        } else {
            // Reject request
            rctx.Error("Too Many Requests", 429)
        }
    }
}
```

**Configuration:**
```go
app := fiber.New(fiber.Config{
    Concurrency: 256 * 1024, // Max workers
})
```

---

### 5.2 Mutex Pattern (Thread-Safe State)

**Mutex Pattern** untuk protect shared state.

```go
// State dengan sync.Map (lock-free untuk read-heavy)
type State struct {
    dependencies sync.Map
}

func (s *State) Get(key string) any {
    val, _ := s.dependencies.Load(key)
    return val
}

func (s *State) Set(key string, val any) {
    s.dependencies.Store(key, val)
}

// Route refresh dengan mutex
type App struct {
    mutex           sync.Mutex
    routesRefreshed bool
}

func (app *App) startupProcess() {
    app.mutex.Lock()
    defer app.mutex.Unlock()

    if app.routesRefreshed {
        return
    }

    // Build route tree (critical section)
    app.buildTree()
    app.routesRefreshed = true
}
```

---

### 5.3 Pipeline Pattern (Request Processing)

**Pipeline Pattern** untuk sequential processing stages.

```go
// Pipeline stages
type PipelineStage func(*DefaultCtx) error

func (app *App) processPipeline(c *DefaultCtx) error {
    stages := []PipelineStage{
        app.parseRequest,
        app.matchRoute,
        app.executeHandlers,
        app.writeResponse,
    }

    for _, stage := range stages {
        if err := stage(c); err != nil {
            return err
        }
    }

    return nil
}

// Individual stages
func (app *App) parseRequest(c *DefaultCtx) error {
    // Parse method, path, headers
    return nil
}

func (app *App) matchRoute(c *DefaultCtx) error {
    // Find matching route
    return nil
}

func (app *App) executeHandlers(c *DefaultCtx) error {
    // Run handler chain
    return nil
}

func (app *App) writeResponse(c *DefaultCtx) error {
    // Flush response
    return nil
}
```

---

## 6. Performance Patterns

### 6.1 Zero-Copy Pattern

**Zero-Copy** menggunakan unsafe pointers untuk avoid allocation.

```go
import "unsafe"

// Zero-copy string to bytes
func UnsafeBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

// Zero-copy bytes to string
func UnsafeString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b))
}

// Usage dalam Fiber
func (c *DefaultCtx) Query(key string) string {
    value := c.fasthttp.QueryArgs().Peek(key)

    // Zero-copy conversion
    return c.app.toString(value) // Could be UnsafeString
}

// Config option
app := fiber.New(fiber.Config{
    Immutable: false, // Enable unsafe (zero-copy)
})

app := fiber.New(fiber.Config{
    Immutable: true, // Disable unsafe (safe but slower)
})
```

**Trade-offs:**
- **Performance**: ~30% faster, zero allocation
- **Safety**: Requires careful lifetime management
- **Use Case**: High-performance APIs dengan controlled lifetime

---

### 6.2 Lazy Initialization Pattern

**Lazy Initialization** untuk defer expensive operations.

```go
type DefaultCtx struct {
    fasthttp   *fasthttp.RequestCtx
    bind       *Bind // Not initialized
    redirect   *Redirect
    baseURI    string
}

// Lazy initialization
func (c *DefaultCtx) Bind() *Bind {
    if c.bind == nil {
        c.bind = &Bind{
            ctx:  c,
            app:  c.app,
        }
    }
    return c.bind
}

func (c *DefaultCtx) BaseURL() string {
    if c.baseURI == "" {
        // Lazy compute
        c.baseURI = c.Scheme() + "://" + c.Host()
    }
    return c.baseURI
}
```

---

### 6.3 Flyweight Pattern (Route Tree Bucketing)

**Flyweight Pattern** untuk share data antar routes dengan prefix yang sama.

```go
// Intrinsic state: Shared prefix
type routeBucket struct {
    prefix string        // Shared
    hash   int          // Shared
    routes []*Route     // Shared reference
}

// Extrinsic state: Route-specific
type Route struct {
    Path     string
    Handlers []Handler
    Params   []string
}

// Tree structure sharing prefixes
treeStack := make([]map[int][]*Route, methodCount)

// Routes dengan prefix sama share bucket
treeStack[MethodGet][hash("/api")] = []*Route{
    {Path: "/api/users"},
    {Path: "/api/posts"},
    {Path: "/api/comments"},
}

// Memory saved: Prefix "/api" stored once, not 3 times
```

---

## 7. Best Practices

### 7.1 Interface Design Best Practices

```go
// ✅ DO: Small, focused interfaces
type Validator interface {
    Validate(any) error
}

type JSONEncoder interface {
    Encode(any) ([]byte, error)
}

// ❌ DON'T: God interfaces
type Everything interface {
    Validate(any) error
    Encode(any) ([]byte, error)
    Decode([]byte, any) error
    Transform(any) any
    // ... 20 more methods
}

// ✅ DO: Accept interfaces, return structs
func ProcessData(validator Validator, data any) error {
    return validator.Validate(data)
}

func NewValidator() *DefaultValidator {
    return &DefaultValidator{}
}

// ❌ DON'T: Return interfaces when not needed
func NewValidator() Validator { // Locks implementation
    return &DefaultValidator{}
}
```

---

### 7.2 Context Lifecycle Best Practices

```go
// ✅ DO: Copy data untuk async processing
func (c fiber.Ctx) error {
    body := make([]byte, len(c.Body()))
    copy(body, c.Body())

    go func() {
        process(body) // Safe
    }()

    return c.SendString("Processing...")
}

// ❌ DON'T: Use ctx in goroutine
func (c fiber.Ctx) error {
    go func() {
        time.Sleep(1 * time.Second)
        c.SendString("Done") // ❌ Ctx already released!
    }()
    return nil
}

// ✅ DO: Use Immutable mode jika perlu
app := fiber.New(fiber.Config{
    Immutable: true, // All data copied
})

// ❌ DON'T: Store ctx reference
var globalCtx fiber.Ctx

func handler(c fiber.Ctx) error {
    globalCtx = c // ❌ Will be reused!
    return nil
}
```

---

### 7.3 Error Handling Best Practices

```go
// ✅ DO: Return errors, let ErrorHandler process
func handler(c fiber.Ctx) error {
    user, err := getUser(id)
    if err != nil {
        return fiber.NewError(404, "User not found")
    }
    return c.JSON(user)
}

// ❌ DON'T: Handle errors inline (inconsistent)
func handler(c fiber.Ctx) error {
    user, err := getUser(id)
    if err != nil {
        return c.Status(404).JSON(fiber.Map{
            "error": "User not found",
        })
    }
    return c.JSON(user)
}

// ✅ DO: Use custom ErrorHandler
app := fiber.New(fiber.Config{
    ErrorHandler: func(c fiber.Ctx, err error) error {
        code := fiber.StatusInternalServerError
        var e *fiber.Error
        if errors.As(err, &e) {
            code = e.Code
        }

        return c.Status(code).JSON(fiber.Map{
            "error": err.Error(),
            "code":  code,
        })
    },
})
```

---

### 7.4 Middleware Design Best Practices

```go
// ✅ DO: Configuration-based middleware
func RateLimiter(config RateLimiterConfig) fiber.Handler {
    // Setup phase (runs once)
    limiter := rate.NewLimiter(config.Rate, config.Burst)

    return func(c fiber.Ctx) error {
        // Request phase (runs per request)
        if !limiter.Allow() {
            return fiber.ErrTooManyRequests
        }
        return c.Next()
    }
}

// ❌ DON'T: Global state in middleware
var requestCount int // ❌ Race condition!

func CounterMiddleware(c fiber.Ctx) error {
    requestCount++ // ❌ Not thread-safe!
    return c.Next()
}

// ✅ DO: Use closure untuk state
func CounterMiddleware() fiber.Handler {
    var mu sync.Mutex
    var count int

    return func(c fiber.Ctx) error {
        mu.Lock()
        count++
        mu.Unlock()
        return c.Next()
    }
}
```

---

## Kesimpulan

Fiber framework mengimplementasikan berbagai design patterns untuk mencapai:

### Interface Patterns:
- ✅ **Interface Segregation**: Req/Res separation
- ✅ **Facade**: Simple API over fasthttp
- ✅ **Adapter**: Multi-format binders
- ✅ **Strategy**: Pluggable components

### Creational Patterns:
- ✅ **Object Pool**: Context reuse (99% allocation reduction)
- ✅ **Factory**: Custom context creation
- ✅ **Builder**: Flexible configuration

### Structural Patterns:
- ✅ **Composite**: Hierarchical route groups
- ✅ **Decorator**: Middleware chaining
- ✅ **Proxy**: Sub-app mounting

### Behavioral Patterns:
- ✅ **Chain of Responsibility**: Middleware execution
- ✅ **Observer**: Hook system
- ✅ **Template Method**: Handler chain skeleton

### Performance Patterns:
- ✅ **Zero-Copy**: Unsafe pointers untuk performance
- ✅ **Lazy Initialization**: Defer expensive operations
- ✅ **Flyweight**: Share common data

Dengan memahami pattern-pattern ini, developer dapat:
- 📖 Membaca & memahami Fiber source code
- 🔧 Extend framework dengan pattern yang konsisten
- ⚡ Menulis aplikasi yang optimal
- 🐛 Debug dengan lebih efektif
