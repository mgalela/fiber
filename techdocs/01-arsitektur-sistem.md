# Arsitektur Sistem Fiber Web Framework

## Daftar Isi
- [1. Pendahuluan](#1-pendahuluan)
- [2. Model C4 Architecture](#2-model-c4-architecture)
- [3. Komponen Inti](#3-komponen-inti)
- [4. Layer Architecture](#4-layer-architecture)
- [5. Dependency Graph](#5-dependency-graph)

---

## 1. Pendahuluan

**Fiber** adalah web framework Go yang terinspirasi dari Express.js, dibangun di atas **fasthttp** untuk menghasilkan performa maksimal dengan zero-allocation promise. Framework ini dirancang untuk mempermudah pengembangan aplikasi web dengan kecepatan tinggi dan penggunaan memori yang efisien.

### Karakteristik Utama:
- **Performa Tinggi**: 5-10x lebih cepat dari stdlib net/http
- **Zero Allocation**: Menggunakan object pooling dan unsafe pointers
- **Express-like API**: Familiar bagi developer Node.js
- **Modular**: 30+ middleware siap pakai
- **Extensible**: Hook system, custom context, custom binders

### Versi & Dependencies:
- **Versi**: 3.0.0-rc.3
- **Core Dependency**:
  - `github.com/valyala/fasthttp` (HTTP engine)
  - `github.com/gofiber/utils/v2` (utility functions)

---

## 2. Model C4 Architecture

### 2.1 Context Diagram (Level 1)

```
┌─────────────────────────────────────────────────────────────┐
│                     SISTEM FIBER FRAMEWORK                   │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │                                                     │    │
│  │              Fiber Web Application                 │    │
│  │                                                     │    │
│  │  • HTTP Request/Response Handling                  │    │
│  │  • Routing & Middleware                            │    │
│  │  • Data Binding & Validation                       │    │
│  │  • Template Rendering                              │    │
│  │  • Session Management                              │    │
│  │                                                     │    │
│  └────────────────────────────────────────────────────┘    │
│           ▲                                    │             │
│           │                                    │             │
│           │                                    ▼             │
│     ┌──────────┐                        ┌──────────┐        │
│     │  Client  │                        │ External │        │
│     │  Browser │                        │ Services │        │
│     │   / API  │                        │   (DB,   │        │
│     │          │                        │  Cache)  │        │
│     └──────────┘                        └──────────┘        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Penjelasan:**
- **Client**: Browser atau HTTP client yang mengirim request
- **Fiber Application**: Sistem utama yang memproses request dan mengembalikan response
- **External Services**: Database, cache (Redis), atau service eksternal lainnya

---

### 2.2 Container Diagram (Level 2)

```
┌──────────────────────────────────────────────────────────────────────┐
│                      FIBER APPLICATION CONTAINER                      │
│                                                                       │
│  ┌─────────────┐      ┌──────────────┐      ┌──────────────┐       │
│  │    App      │─────▶│   Router     │─────▶│   Context    │       │
│  │  Instance   │      │   Engine     │      │  (Ctx Pool)  │       │
│  └─────────────┘      └──────────────┘      └──────────────┘       │
│         │                     │                      │               │
│         │                     │                      │               │
│         ▼                     ▼                      ▼               │
│  ┌─────────────┐      ┌──────────────┐      ┌──────────────┐       │
│  │   Config    │      │    Route     │      │   Request    │       │
│  │   System    │      │    Stack     │      │  /Response   │       │
│  └─────────────┘      └──────────────┘      └──────────────┘       │
│         │                     │                      │               │
│         │                     │                      │               │
│         ▼                     ▼                      ▼               │
│  ┌─────────────┐      ┌──────────────┐      ┌──────────────┐       │
│  │  Middleware │      │    Binder    │      │    Logger    │       │
│  │   System    │      │   System     │      │   System     │       │
│  └─────────────┘      └──────────────┘      └──────────────┘       │
│         │                     │                      │               │
│         └─────────────────────┴──────────────────────┘               │
│                               │                                      │
│                               ▼                                      │
│                      ┌──────────────┐                                │
│                      │   Fasthttp   │                                │
│                      │    Server    │                                │
│                      └──────────────┘                                │
│                               │                                      │
└───────────────────────────────┼──────────────────────────────────────┘
                                │
                                ▼
                        ┌──────────────┐
                        │   Network    │
                        │   (TCP/TLS)  │
                        └──────────────┘
```

**Komponen Utama:**
1. **App Instance**: Orkestrasi utama yang mengelola seluruh aplikasi
2. **Router Engine**: Mencocokkan request path dengan handler yang tepat
3. **Context Pool**: Mengelola lifecycle request/response dengan object pooling
4. **Config System**: Mengelola 60+ opsi konfigurasi
5. **Route Stack**: Menyimpan route dan middleware dalam struktur teroptimasi
6. **Middleware System**: Chain of responsibility untuk interceptor
7. **Binder System**: Data marshaling/unmarshaling otomatis
8. **Fasthttp Server**: HTTP engine yang menjadi fondasi Fiber

---

### 2.3 Component Diagram (Level 3)

#### Core Application Layer

```
┌────────────────────────────────────────────────────────────────────┐
│                         APP COMPONENT                              │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  type App struct {                                                 │
│    config          Config           // Konfigurasi aplikasi        │
│    configured      Config           // Nilai eksplisit             │
│    pool            sync.Pool        // Context object pool         │
│    server          *fasthttp.Server // HTTP server                 │
│    hooks           *Hooks           // Lifecycle callbacks         │
│    state           *State           // Global state storage        │
│    stack           [][]*Route       // Route per HTTP method       │
│    treeStack       []map[int][]*Route // Optimized route tree     │
│    customConstraints []CustomConstraint // Validator kustom        │
│    customBinders   []CustomBinder   // Data binder kustom          │
│    mountFields     *mountFields     // Sub-app mounting            │
│    tlsHandler      *TLSHandler      // TLS negotiation             │
│    handlersCount   uint32           // Jumlah handler terdaftar    │
│    routesRefreshed bool             // Flag route tree rebuild     │
│    hasCustomCtx    bool             // Custom context flag         │
│  }                                                                 │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

#### Context Component

```
┌────────────────────────────────────────────────────────────────────┐
│                       CONTEXT COMPONENT                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  type DefaultCtx struct {                                          │
│    DefaultReq        // Embedded: Request API                      │
│    DefaultRes        // Embedded: Response API                     │
│    app         *App                  // App reference              │
│    route       *Route                // Matched route              │
│    fasthttp    *fasthttp.RequestCtx  // Underlying context         │
│    bind        *Bind                 // Binding reference          │
│    redirect    *Redirect             // Redirect reference         │
│    values      [30]string            // Route parameters (max 30)  │
│    viewBindMap sync.Map              // Template bindings          │
│    path        []byte                // Normalized path            │
│    detectionPath []byte              // Route detection path       │
│    treePathHash  int                 // Path hash untuk tree       │
│    indexRoute    int                 // Current route index        │
│    indexHandler  int                 // Current handler index      │
│    methodInt     int                 // HTTP method (0-8)          │
│    matched       bool                // Route matched flag         │
│  }                                                                 │
│                                                                    │
│  Interface: Ctx                                                    │
│    - Req interface (request methods)                               │
│    - Res interface (response methods)                              │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

#### Router Component

```
┌────────────────────────────────────────────────────────────────────┐
│                        ROUTER COMPONENT                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  type Route struct {                                               │
│    Method      string      // HTTP method                          │
│    Path        string      // Original path                        │
│    Name        string      // Named route                          │
│    Params      []string    // Parameter names                      │
│    Handlers    []Handler   // Handler chain                        │
│    routeParser routeParser // Precompiled parser                   │
│    use         bool        // Middleware flag                      │
│    mount       bool        // Sub-app flag                         │
│    star        bool        // Wildcard flag                        │
│    root        bool        // Root route flag                      │
│    autoHead    bool        // Auto HEAD flag                       │
│  }                                                                 │
│                                                                    │
│  Routing Pipeline:                                                 │
│  1. Path normalization (case, trailing slash)                     │
│  2. Route registration → stack[methodInt]                          │
│  3. Tree building → treeStack[methodInt][prefixHash]               │
│  4. Request matching → linear scan dalam bucket                    │
│  5. Constraint validation                                          │
│  6. Handler execution                                              │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

### 2.4 Code Diagram (Level 4)

#### Request Flow Sequence

```
Client Request
    │
    ▼
┌───────────────────┐
│ fasthttp.Server   │
│  ListenAndServe() │
└─────────┬─────────┘
          │
          ▼
┌───────────────────────┐
│ app.requestHandler()  │
│  (rctx *RequestCtx)   │
└─────────┬─────────────┘
          │
          ├─► AcquireCtx(rctx)  ────────┐
          │                             │
          ▼                             ▼
    ┌─────────────┐              ┌──────────────┐
    │ ctx.reset() │              │ sync.Pool    │
    └─────────────┘              │ Get() / New()│
          │                      └──────────────┘
          ▼
┌──────────────────────┐
│ app.next(ctx)        │
│  atau                │
│ app.nextCustom(ctx)  │
└─────────┬────────────┘
          │
          ├─► Hitung treePathHash
          │   dari detection path
          │
          ├─► tree = treeStack[methodInt][hash]
          │
          ▼
    ┌──────────────────┐
    │ Loop route tree: │
    │  for route in    │
    │   tree {         │
    └────┬─────────────┘
         │
         ├─► route.match(detectionPath, path, &params)
         │        │
         │        ├─► root check
         │        ├─► wildcard check
         │        ├─► parameter parsing
         │        ├─► constraint validation
         │        └─► prefix match (middleware)
         │
         ├─► if match:
         │     ctx.route = route
         │     ctx.matched = true
         │
         ▼
    ┌──────────────────┐
    │ Execute Handlers │
    │ for i in route.  │
    │   Handlers {     │
    └────┬─────────────┘
         │
         ├─► handler(ctx) ──┐
         │                  │
         │                  ├─► ctx.Next() → advance handler chain
         │                  ├─► ctx.Send() → write response
         │                  ├─► ctx.JSON() → serialize & send
         │                  └─► return error → ErrorHandler
         │
         ▼
    ┌──────────────────┐
    │ Error Handling   │
    │ if err != nil {  │
    │   ErrorHandler() │
    │ }                │
    └────┬─────────────┘
         │
         ▼
    ┌──────────────────┐
    │ ReleaseCtx(ctx)  │
    │ → pool.Put(ctx)  │
    └────┬─────────────┘
         │
         ▼
    Response to Client
```

---

## 3. Komponen Inti

### 3.1 App Instance (`app.go`)

**Tanggung Jawab:**
- Inisialisasi framework dengan konfigurasi
- Mengelola route registration
- Mengelola context pool untuk recycling
- Mengelola server lifecycle (start/shutdown)
- Koordinasi middleware dan sub-apps
- Global state management

**Metode Penting:**
- `New(config ...Config)` - Constructor aplikasi
- `Listen(addr string)` - Start HTTP server
- `ListenTLS(addr, cert, key string)` - Start HTTPS server
- `Shutdown()` - Graceful shutdown
- `Get/Post/Put/Delete()` - Route registration
- `Use()` - Middleware registration
- `Group()` - Route grouping
- `Mount()` - Sub-app mounting

**Lifecycle Hooks:**
- `OnRoute` - Saat route didaftarkan
- `OnName` - Saat route diberi nama
- `OnGroup` - Saat group dibuat
- `OnMount` - Saat sub-app di-mount
- `OnListen` - Saat server mulai listen
- `OnPreStartup` / `OnPostStartup` - Sebelum/sesudah startup
- `OnPreShutdown` / `OnPostShutdown` - Sebelum/sesudah shutdown

---

### 3.2 Context (`ctx.go`, `req.go`, `res.go`)

**Tanggung Jawab:**
- Menyediakan API untuk request data (headers, params, query, body)
- Menyediakan API untuk response (status, headers, body)
- Mengelola route parameters
- Data binding otomatis
- Template rendering
- Cookie management
- Flash messages untuk redirect

**Request API (DefaultReq):**
- `Query(key)` - Query string parameter
- `Params(key)` - Route parameter
- `Body()` - Raw request body
- `BodyParser(out)` - Parse body ke struct
- `Cookie(key)` - Cookie value
- `Get(key)` - Header value
- `FormFile(key)` - File upload
- `Accepts()` - Content negotiation
- `IP()` - Client IP address
- `Host()`, `Hostname()`, `Protocol()`, `Path()`

**Response API (DefaultRes):**
- `Status(code)` - Set status code
- `Send(data)` - Send raw bytes
- `SendString(str)` - Send string
- `JSON(data)` - Send JSON
- `XML(data)` - Send XML
- `Render(name, bind)` - Template rendering
- `Redirect(location)` - HTTP redirect
- `Set(key, value)` - Set response header
- `Cookie(cookie)` - Set cookie
- `Download(file)` - File download
- `SendFile(file)` - Send file with caching

**Context Pooling:**
```go
// Acquire context dari pool
ctx := app.pool.Get().(*DefaultCtx)
ctx.reset(rctx)

// ... process request ...

// Return context ke pool
app.pool.Put(ctx)
```

---

### 3.3 Router (`router.go`)

**Tanggung Jawab:**
- Mencocokkan incoming request dengan route yang tepat
- Mendukung parameter dinamis (`:id`, `*path`, `+required`)
- Mendukung constraint validation (`<int>`, `<uuid>`, `<regex>`)
- Optimasi dengan tree-based bucketing (3-char prefix hash)
- Middleware prefix matching
- Automatic HEAD route generation

**Data Structures:**

```go
// Linear stack per HTTP method
stack [][]*Route
// stack[MethodGet] = [route1, route2, ...]

// Optimized tree dengan prefix hash
treeStack []map[int][]*Route
// treeStack[MethodGet][hash("/api")] = [route1, route2, ...]
```

**Matching Algorithm:**
1. Dapatkan method integer (GET=0, POST=1, etc.)
2. Hitung hash dari 3 karakter pertama path
3. Lookup bucket: `tree = treeStack[methodInt][hash]`
4. Linear scan dalam bucket, match dengan `route.match()`
5. Return first match atau 404

**Route Constraints:**
```go
// Integer constraint
app.Get("/users/:id<int>", handler)

// UUID constraint
app.Get("/posts/:uuid<uuid>", handler)

// Range constraint
app.Get("/api/:version<int;range(1,5)>", handler)

// Regex constraint
app.Get("/files/:name<regex([a-z]+\\.txt)>", handler)

// Custom constraint
app.RegisterCustomConstraint(&CustomConstraint{
    Name: "even",
    Checker: func(value string) bool {
        num, _ := strconv.Atoi(value)
        return num%2 == 0
    },
})
app.Get("/even/:num<even>", handler)
```

---

### 3.4 Path Parser (`path.go`)

**Tanggung Jawab:**
- Parsing route pattern menjadi segments
- Ekstraksi parameter names
- Validasi constraint syntax
- Matching runtime path dengan pattern
- Support untuk optional segments

**Route Pattern Syntax:**
- `:name` - Required parameter
- `:name?` - Optional parameter
- `*name` - Optional wildcard (greedy)
- `+name` - Required wildcard (greedy)
- `:name<constraint>` - Parameter dengan constraint

**Contoh Parsing:**
```
Pattern: /users/:id<int>/posts/:slug?/comments/*rest

Parsed Segments:
1. Const: "/users/"
2. Param: "id", Constraints: [int]
3. Const: "/posts/"
4. Param: "slug", Optional: true
5. Const: "/comments/"
6. Param: "rest", IsGreedy: true, IsOptional: true
```

---

### 3.5 Middleware System

**Tanggung Jawab:**
- Intercept request sebelum handler utama
- Modifikasi request/response
- Early termination (authentication, rate limiting)
- Cross-cutting concerns (logging, CORS, compression)

**Middleware Pattern:**
```go
func MyMiddleware(c fiber.Ctx) error {
    // Pre-processing
    start := time.Now()

    // Call next middleware/handler
    err := c.Next()

    // Post-processing
    duration := time.Since(start)
    log.Printf("Request took %v", duration)

    return err
}

app.Use(MyMiddleware)
```

**Built-in Middleware:**
- `logger` - Request/response logging
- `recover` - Panic recovery
- `cors` - Cross-Origin Resource Sharing
- `compress` - Response compression (gzip, brotli, zstd)
- `cache` - HTTP caching dengan Cache-Control
- `limiter` - Rate limiting
- `timeout` - Request timeout
- `session` - Session management
- `helmet` - Security headers
- `basicauth` - HTTP Basic Authentication
- `keyauth` - API key authentication
- `proxy` - Reverse proxy
- `static` - Static file serving
- `etag` - ETag generation
- `requestid` - Request ID injection

---

### 3.6 Binder System (`bind.go`, `binder/`)

**Tanggung Jawab:**
- Auto-marshaling request data ke Go struct
- Support multiple formats (JSON, XML, Form, Query, Header, Cookie)
- Automatic type conversion
- Optional validation integration
- Custom binder registration

**Binding Sources:**
```go
type User struct {
    Name  string `json:"name" form:"name"`
    Email string `json:"email" form:"email"`
    Age   int    `json:"age" form:"age"`
}

// JSON binding
var user User
c.Bind().Body(&user)

// Query binding
c.Bind().Query(&user)

// Header binding
c.Bind().Header(&user)

// Form binding
c.Bind().Form(&user)

// Manual validation
c.Bind().Body(&user).Validate(&user)
```

**Custom Binder:**
```go
type CustomBinder struct {
    Name string
}

func (cb *CustomBinder) Bind(req Req, out any) error {
    // Custom unmarshaling logic
    return nil
}

app.RegisterCustomBinder(&CustomBinder{Name: "custom"})
```

---

### 3.7 State Management (`state.go`)

**Tanggung Jawab:**
- Global key-value storage yang thread-safe
- Service reference storage
- Application-level configuration
- Shared data antar-request

**API:**
```go
// Set global value
app.State().Set("db", dbConnection)

// Get value
db := app.State().Get("db").(*sql.DB)

// Check existence
if app.State().Has("cache") {
    cache := app.State().Get("cache")
}

// Delete
app.State().Delete("temp")

// List all keys
keys := app.State().Keys()
```

**Use Cases:**
- Database connection pooling
- Cache client reference
- Feature flags
- Global configuration
- Service locator pattern

---

### 3.8 Service Management (`services.go`)

**Tanggung Jawab:**
- Lifecycle-aware dependency management
- Service initialization sebelum server start
- Graceful shutdown untuk cleanup
- Context-aware operations

**Service Interface:**
```go
type Service interface {
    Start(ctx context.Context) error
    String() string
    State(ctx context.Context) (string, error)
    Terminate(ctx context.Context) error
}
```

**Contoh Implementation:**
```go
type DatabaseService struct {
    conn *sql.DB
}

func (s *DatabaseService) Start(ctx context.Context) error {
    var err error
    s.conn, err = sql.Open("postgres", "...")
    return err
}

func (s *DatabaseService) Terminate(ctx context.Context) error {
    return s.conn.Close()
}

// Register service
app.AddService(&DatabaseService{})

// Services distart otomatis saat app.Listen()
```

---

## 4. Layer Architecture

### 4.1 Layering Strategy

```
┌─────────────────────────────────────────────────┐
│           APPLICATION LAYER                     │
│  • User Handlers                                │
│  • Business Logic                               │
│  • Route Definitions                            │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│           FRAMEWORK LAYER                       │
│  • Router Engine                                │
│  • Middleware Chain                             │
│  • Context Management                           │
│  • Binding System                               │
│  • Template Engine Integration                  │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│           HTTP ENGINE LAYER                     │
│  • Fasthttp Server                              │
│  • Connection Pooling                           │
│  • Request Parsing                              │
│  • Response Writing                             │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│           TRANSPORT LAYER                       │
│  • TCP/IP                                       │
│  • TLS/SSL                                      │
│  • Network I/O                                  │
└─────────────────────────────────────────────────┘
```

---

### 4.2 Cross-Cutting Concerns

```
┌─────────────────────────────────────────────────────┐
│              CROSS-CUTTING CONCERNS                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────┐  ┌──────────────┐               │
│  │   Logging    │  │   Metrics    │               │
│  └──────────────┘  └──────────────┘               │
│         │                  │                        │
│         └──────────┬───────┘                        │
│                    │                                │
│  ┌─────────────────▼──────────────┐                │
│  │      Middleware Chain          │                │
│  │  • Logger                      │                │
│  │  • Recover                     │                │
│  │  • CORS                        │                │
│  │  • Compress                    │                │
│  └─────────────────┬──────────────┘                │
│                    │                                │
│  ┌─────────────────▼──────────────┐                │
│  │      Error Handling            │                │
│  │  • Panic Recovery              │                │
│  │  • Custom ErrorHandler         │                │
│  │  • Status Code Mapping         │                │
│  └─────────────────┬──────────────┘                │
│                    │                                │
│  ┌─────────────────▼──────────────┐                │
│  │      Security                  │                │
│  │  • Authentication              │                │
│  │  • Authorization               │                │
│  │  • Input Validation            │                │
│  │  • CSRF Protection             │                │
│  └────────────────────────────────┘                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 5. Dependency Graph

### 5.1 Internal Package Dependencies

```
fiber (root)
  │
  ├─► binder/
  │     ├─► json.go
  │     ├─► xml.go
  │     ├─► form.go
  │     ├─► query.go
  │     ├─► header.go
  │     ├─► cookie.go
  │     ├─► uri.go
  │     ├─► msgpack.go
  │     ├─► cbor.go
  │     └─► mapping.go
  │
  ├─► log/
  │     ├─► default.go
  │     └─► log.go
  │
  ├─► client/
  │     ├─► client.go
  │     ├─► request.go
  │     ├─► response.go
  │     └─► hooks.go
  │
  ├─► middleware/
  │     ├─► logger/
  │     ├─► recover/
  │     ├─► cors/
  │     ├─► compress/
  │     ├─► cache/
  │     ├─► session/
  │     ├─► helmet/
  │     ├─► limiter/
  │     ├─► timeout/
  │     ├─► proxy/
  │     ├─► static/
  │     ├─► basicauth/
  │     ├─► keyauth/
  │     ├─► requestid/
  │     ├─► redirect/
  │     ├─► rewrite/
  │     ├─► etag/
  │     ├─► csrf/
  │     ├─► encryptcookie/
  │     ├─► idempotency/
  │     └─► pprof/
  │
  ├─► internal/
  │     ├─► memory/
  │     └─► schema/
  │
  └─► extractors/
        └─► (validation extractors)
```

### 5.2 External Dependencies

```
github.com/gofiber/fiber/v3
  │
  ├─► github.com/valyala/fasthttp
  │     └─► High-performance HTTP engine
  │
  ├─► github.com/gofiber/utils/v2
  │     └─► Utility functions (string conversion, etc.)
  │
  ├─► github.com/valyala/bytebufferpool
  │     └─► Buffer pooling untuk zero-allocation
  │
  └─► (optional dependencies)
        ├─► Template engines (html/template, pug, etc.)
        ├─► Session stores (Redis, Memcache, etc.)
        └─► Validation libraries (go-playground/validator)
```

---

## 6. Critical Components yang Perlu Perhatian Khusus

### 6.1 Context Pooling

**⚠️ PERHATIAN:**
- Context di-reuse antar request
- Jangan simpan reference ke `Ctx` di luar handler
- Jangan akses `Ctx` setelah `return`
- Gunakan `Immutable: true` config jika perlu lifetime panjang

**Anti-pattern:**
```go
var globalCtx fiber.Ctx // ❌ SALAH

app.Get("/", func(c fiber.Ctx) error {
    globalCtx = c // ❌ SALAH - akan berubah di request berikutnya
    return c.SendString("Hello")
})

app.Get("/async", func(c fiber.Ctx) error {
    go func() {
        time.Sleep(1 * time.Second)
        c.SendString("Done") // ❌ SALAH - ctx sudah dirilis
    }()
    return nil
})
```

**Correct Pattern:**
```go
app.Get("/async", func(c fiber.Ctx) error {
    // Copy data yang dibutuhkan
    data := c.Body()
    dataCopy := make([]byte, len(data))
    copy(dataCopy, data)

    go func() {
        time.Sleep(1 * time.Second)
        process(dataCopy) // ✅ BENAR - gunakan copy
    }()
    return c.SendString("Processing...")
})
```

---

### 6.2 Unsafe Pointers

**⚠️ PERHATIAN:**
- Fiber menggunakan `unsafe` untuk konversi string↔bytes
- Zero allocation tetapi butuh lifetime management
- Jangan modify bytes yang didapat dari `UnsafeString()`
- Gunakan `Immutable: true` untuk safety

**Internal Implementation:**
```go
// app.go
func (app *App) getString(b []byte) string {
    return app.toString(b) // bisa unsafe atau safe tergantung config
}

// Config Immutable: false (default)
toString = utils.UnsafeString // zero-allocation, unsafe

// Config Immutable: true
toString = func(b []byte) string {
    return string(b) // allocation, safe
}
```

---

### 6.3 Route Tree Building

**⚠️ PERHATIAN:**
- Tree dibangun ulang saat `startupProcess()`
- Panggilan `Listen()` memicu tree rebuild
- Jangan register route setelah `Listen()`
- Performance impact jika banyak route (>10K)

**Best Practices:**
```go
app := fiber.New()

// ✅ Register semua route sebelum Listen()
app.Get("/api/users", usersHandler)
app.Get("/api/posts", postsHandler)
// ... 1000 routes more ...

// Tree dibangun sekali di sini
app.Listen(":3000")

// ❌ Jangan register route setelah Listen()
```

---

### 6.4 Middleware Order

**⚠️ PERHATIAN:**
- Middleware dieksekusi sesuai urutan registrasi
- `Use()` sebelum route registration berlaku global
- `Use()` setelah route hanya berlaku untuk route berikutnya
- Middleware dengan `Next()` bisa pre-process dan post-process

**Order Matters:**
```go
app := fiber.New()

// 1. CORS harus sebelum route agar berlaku global
app.Use(cors.New())

// 2. Logger untuk track semua request
app.Use(logger.New())

// 3. Recover untuk panic recovery
app.Use(recover.New())

// 4. Compress untuk semua response
app.Use(compress.New())

// 5. Route-specific middleware
app.Use("/admin", adminAuth)

// 6. Routes
app.Get("/api/data", handler)
```

---

### 6.5 Error Handling

**⚠️ PERHATIAN:**
- Error dari handler propagate ke `ErrorHandler`
- Default `ErrorHandler` bisa di-override
- Panic akan ditangkap jika `recover` middleware aktif
- Error tidak boleh `nil` jika ingin trigger ErrorHandler

**Custom ErrorHandler:**
```go
app := fiber.New(fiber.Config{
    ErrorHandler: func(c fiber.Ctx, err error) error {
        code := fiber.StatusInternalServerError

        // Fiber Error
        var e *fiber.Error
        if errors.As(err, &e) {
            code = e.Code
        }

        // Log error
        log.Printf("Error: %v", err)

        // Custom error response
        return c.Status(code).JSON(fiber.Map{
            "error": true,
            "message": err.Error(),
            "code": code,
        })
    },
})
```

---

### 6.6 Memory Management

**⚠️ PERHATIAN:**
- `BodyLimit` config membatasi max request size (default: 4MB)
- `Concurrency` config membatasi koneksi simultan (default: 256K)
- `ReduceMemoryUsage` menukar CPU dengan memory
- `StreamRequestBody` untuk large file tanpa load ke memory

**Memory Optimization:**
```go
app := fiber.New(fiber.Config{
    // Untuk high-traffic dengan request kecil
    ReduceMemoryUsage: true,

    // Limit request size
    BodyLimit: 10 * 1024 * 1024, // 10MB

    // Limit concurrent connections
    Concurrency: 100000,

    // Stream large files
    StreamRequestBody: true,
})
```

---

## 7. Performance Optimization Strategies

### 7.1 Zero-Allocation Techniques

1. **Object Pooling**: `sync.Pool` untuk Context reuse
2. **Unsafe Pointers**: String/byte conversion tanpa allocation
3. **Buffer Pooling**: `bytebufferpool` untuk temporary buffers
4. **Slice Reuse**: Preallocate slices untuk route matching

### 7.2 Route Matching Optimization

1. **Tree Bucketing**: Hash 3-char prefix untuk reduce search space
2. **Linear Scan**: Simple algorithm dalam small buckets
3. **Early Exit**: Return first match, no unnecessary checks
4. **Precompiled Patterns**: Parse route pattern sekali saat registrasi

### 7.3 HTTP Engine (Fasthttp)

1. **Connection Pooling**: Reuse TCP connections
2. **Zero-copy**: Direct buffer access
3. **Optimized Parsing**: Custom HTTP parser
4. **Keep-alive**: Persistent connections

---

## Kesimpulan

Arsitektur Fiber didesain dengan prinsip:
1. **Performance First**: Zero-allocation, object pooling, unsafe pointers
2. **Developer Experience**: Express-like API, minimal boilerplate
3. **Modularity**: 30+ middleware, extensible hooks
4. **Scalability**: Tree-based routing, connection pooling
5. **Safety Options**: Immutable mode, custom contexts

Dengan memahami arsitektur ini, developer dapat:
- Menulis aplikasi yang performa optimal
- Menghindari pitfall seperti context lifetime issues
- Memanfaatkan extensibility points (hooks, custom binders)
- Melakukan troubleshooting dengan lebih efektif
