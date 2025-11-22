# Panduan Penggunaan Fiber Framework

## Daftar Isi
- [1. Getting Started](#1-getting-started)
- [2. Routing & Handlers](#2-routing--handlers)
- [3. Middleware](#3-middleware)
- [4. Request Handling](#4-request-handling)
- [5. Response Handling](#5-response-handling)
- [6. Data Binding & Validation](#6-data-binding--validation)
- [7. Template Rendering](#7-template-rendering)
- [8. Static Files](#8-static-files)
- [9. Error Handling](#9-error-handling)
- [10. Advanced Scenarios](#10-advanced-scenarios)

---

## 1. Getting Started

### 1.1 Installation

```bash
# Install Fiber v3
go get github.com/gofiber/fiber/v3

# Install dengan middleware
go get github.com/gofiber/fiber/v3
go get github.com/gofiber/fiber/v3/middleware/logger
go get github.com/gofiber/fiber/v3/middleware/cors
```

### 1.2 Hello World

```go
package main

import (
    "github.com/gofiber/fiber/v3"
    "log"
)

func main() {
    // Create app
    app := fiber.New()

    // Define route
    app.Get("/", func(c fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })

    // Start server
    log.Fatal(app.Listen(":3000"))
}
```

### 1.3 Basic Configuration

```go
app := fiber.New(fiber.Config{
    // Server header
    ServerHeader: "Fiber",

    // App name untuk debugging
    AppName: "My App v1.0.0",

    // Case sensitive routing
    // /Foo != /foo
    CaseSensitive: false,

    // Strict routing
    // /foo != /foo/
    StrictRouting: false,

    // Body limit (default: 4MB)
    BodyLimit: 10 * 1024 * 1024,

    // Concurrency limit
    Concurrency: 256 * 1024,

    // Request timeout
    ReadTimeout:  time.Second * 10,
    WriteTimeout: time.Second * 10,
    IdleTimeout:  time.Second * 30,

    // Immutable mode (safe but slower)
    Immutable: false,

    // Enable/disable colors
    DisableStartupMessage: false,
})
```

---

## 2. Routing & Handlers

### 2.1 Basic Routes

```go
app := fiber.New()

// HTTP Methods
app.Get("/users", getUsers)
app.Post("/users", createUser)
app.Put("/users/:id", updateUser)
app.Delete("/users/:id", deleteUser)
app.Patch("/users/:id", patchUser)
app.Head("/users", headUsers)
app.Options("/users", optionsUsers)

// All methods
app.All("/api/*", func(c fiber.Ctx) error {
    return c.SendString("All methods accepted")
})

// Custom methods
app.Add([]string{"CUSTOM"}, "/endpoint", customHandler)
```

### 2.2 Route Parameters

```go
// Simple parameter
app.Get("/users/:id", func(c fiber.Ctx) error {
    id := c.Params("id")
    return c.SendString("User ID: " + id)
})
// GET /users/123 → "User ID: 123"

// Multiple parameters
app.Get("/posts/:category/:id", func(c fiber.Ctx) error {
    category := c.Params("category")
    id := c.Params("id")
    return c.SendString("Category: " + category + ", ID: " + id)
})
// GET /posts/tech/456 → "Category: tech, ID: 456"

// Optional parameter
app.Get("/files/:filename?", func(c fiber.Ctx) error {
    filename := c.Params("filename", "default.txt")
    return c.SendString("Filename: " + filename)
})
// GET /files/test.txt → "Filename: test.txt"
// GET /files → "Filename: default.txt"

// Wildcard (greedy)
app.Get("/download/*", func(c fiber.Ctx) error {
    path := c.Params("*")
    return c.SendString("Path: " + path)
})
// GET /download/images/photo.jpg → "Path: images/photo.jpg"

// Plus (required greedy)
app.Get("/static/+", func(c fiber.Ctx) error {
    path := c.Params("+")
    return c.SendFile("./public/" + path)
})
```

### 2.3 Route Constraints

```go
// Integer constraint
app.Get("/users/:id<int>", func(c fiber.Ctx) error {
    id := c.Params("id")
    return c.SendString("User ID (int): " + id)
})
// GET /users/123 ✓
// GET /users/abc ✗ (404)

// UUID constraint
app.Get("/posts/:uuid<uuid>", func(c fiber.Ctx) error {
    uuid := c.Params("uuid")
    return c.SendString("Post UUID: " + uuid)
})
// GET /posts/550e8400-e29b-41d4-a716-446655440000 ✓
// GET /posts/invalid ✗ (404)

// Range constraint
app.Get("/api/:version<int;range(1,3)>", func(c fiber.Ctx) error {
    version := c.Params("version")
    return c.SendString("API Version: " + version)
})
// GET /api/1 ✓
// GET /api/2 ✓
// GET /api/5 ✗ (404)

// Regex constraint
app.Get("/files/:name<regex([a-z]+\\.txt)>", func(c fiber.Ctx) error {
    name := c.Params("name")
    return c.SendFile("./files/" + name)
})
// GET /files/readme.txt ✓
// GET /files/README.txt ✗ (404)
// GET /files/file.pdf ✗ (404)

// Custom constraint
app.RegisterCustomConstraint(&fiber.CustomConstraint{
    Name: "even",
    Checker: func(value string) bool {
        num, err := strconv.Atoi(value)
        return err == nil && num%2 == 0
    },
})

app.Get("/even/:num<even>", func(c fiber.Ctx) error {
    return c.SendString("Even number: " + c.Params("num"))
})
// GET /even/2 ✓
// GET /even/4 ✓
// GET /even/3 ✗ (404)
```

### 2.4 Route Groups

```go
app := fiber.New()

// API v1 group
v1 := app.Group("/api/v1")

v1.Get("/users", getUsers)       // GET /api/v1/users
v1.Post("/users", createUser)    // POST /api/v1/users

// Nested groups
admin := v1.Group("/admin")

admin.Get("/stats", getStats)    // GET /api/v1/admin/stats
admin.Get("/logs", getLogs)      // GET /api/v1/admin/logs

// Group dengan middleware
api := app.Group("/api", authMiddleware)

api.Get("/profile", getProfile)  // Auth required
api.Put("/profile", updateProfile)

// Multiple middleware
secure := app.Group("/secure", authMiddleware, logMiddleware)
```

### 2.5 Named Routes

```go
// Name route
app.Get("/users/:id", getUser).Name("user.show")
app.Post("/users", createUser).Name("user.create")

// Generate URL
url, err := app.GetRoute("user.show").URL("id", "123")
// url = "/users/123"

// In handler
app.Get("/", func(c fiber.Ctx) error {
    route := c.Route()
    return c.SendString("Route name: " + route.Name)
})
```

---

## 3. Middleware

### 3.1 Built-in Middleware

#### Logger Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/logger"

app.Use(logger.New(logger.Config{
    // Format string
    Format: "[${time}] ${status} - ${latency} ${method} ${path}\n",

    // Time format
    TimeFormat: "15:04:05",

    // Time zone
    TimeZone: "Asia/Jakarta",

    // Custom output
    Output: os.Stdout,

    // Skip logging for paths
    Skip: func(c fiber.Ctx) bool {
        return c.Path() == "/health"
    },
}))
```

#### CORS Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/cors"

app.Use(cors.New(cors.Config{
    AllowOrigins: []string{"https://example.com", "https://app.com"},
    AllowMethods: []string{"GET", "POST", "PUT", "DELETE"},
    AllowHeaders: []string{"Content-Type", "Authorization"},
    AllowCredentials: true,
    MaxAge: 3600,
}))

// Simple CORS (allow all origins)
app.Use(cors.New())
```

#### Recover Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/recover"

app.Use(recover.New(recover.Config{
    EnableStackTrace: true,
    StackTraceHandler: func(c fiber.Ctx, e any) {
        log.Printf("Panic: %v\n%s", e, debug.Stack())
    },
}))
```

#### Compress Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/compress"

app.Use(compress.New(compress.Config{
    Level: compress.LevelBestSpeed, // -1 to 9
    // Available: LevelDisabled, LevelDefault, LevelBestSpeed, LevelBestCompression
}))
```

#### Cache Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/cache"

app.Use(cache.New(cache.Config{
    Expiration:   30 * time.Minute,
    CacheControl: true,

    // Storage (default: memory)
    Storage: redisStorage,

    // Skip caching
    Skip: func(c fiber.Ctx) bool {
        return c.Query("nocache") == "true"
    },

    // Cache key generator
    KeyGenerator: func(c fiber.Ctx) string {
        return c.Path()
    },
}))
```

#### Rate Limiter

```go
import "github.com/gofiber/fiber/v3/middleware/limiter"

app.Use(limiter.New(limiter.Config{
    Max:        100,               // Max requests
    Expiration: 1 * time.Minute,   // Time window

    // Key generator (default: IP)
    KeyGenerator: func(c fiber.Ctx) string {
        return c.Get("X-API-Key")
    },

    // Limit reached handler
    LimitReached: func(c fiber.Ctx) error {
        return c.Status(429).JSON(fiber.Map{
            "error": "Too many requests",
        })
    },

    // Storage
    Storage: redisStorage,
}))
```

#### Request Timeout

```go
import "github.com/gofiber/fiber/v3/middleware/timeout"

app.Use(timeout.New(func(c fiber.Ctx) error {
    // Handler code
    return c.SendString("Response within timeout")
}, 5*time.Second))
```

#### Session Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/session"

store := session.New(session.Config{
    Expiration:     24 * time.Hour,
    Storage:        redisStorage,
    KeyLookup:      "cookie:session_id",
    CookieSecure:   true,
    CookieHTTPOnly: true,
})

app.Get("/", func(c fiber.Ctx) error {
    // Get session
    sess, err := store.Get(c)
    if err != nil {
        return err
    }

    // Set value
    sess.Set("user_id", "123")

    // Get value
    userID := sess.Get("user_id")

    // Save session
    return sess.Save()
})
```

---

### 3.2 Custom Middleware

```go
// Simple middleware
func MyMiddleware(c fiber.Ctx) error {
    // Pre-processing
    start := time.Now()
    fmt.Println("Before handler")

    // Call next handler
    err := c.Next()

    // Post-processing
    duration := time.Since(start)
    fmt.Printf("Request took %v\n", duration)

    return err
}

// Middleware with configuration
func AuthMiddleware(config AuthConfig) fiber.Handler {
    // Setup phase
    if config.SecretKey == "" {
        panic("SecretKey required")
    }

    return func(c fiber.Ctx) error {
        // Request phase
        token := c.Get("Authorization")

        if !validateToken(token, config.SecretKey) {
            return c.Status(401).JSON(fiber.Map{
                "error": "Unauthorized",
            })
        }

        // Store user info in context
        c.Locals("user_id", extractUserID(token))

        return c.Next()
    }
}

// Usage
app.Use(MyMiddleware)
app.Use(AuthMiddleware(AuthConfig{
    SecretKey: "secret123",
}))
```

---

## 4. Request Handling

### 4.1 Query Parameters

```go
app.Get("/search", func(c fiber.Ctx) error {
    // Get single parameter
    query := c.Query("q")

    // Get with default value
    page := c.Query("page", "1")
    limit := c.Query("limit", "10")

    // Get all queries
    queries := c.Queries()
    // map[string]string{"q": "fiber", "page": "1"}

    return c.JSON(fiber.Map{
        "query": query,
        "page":  page,
        "limit": limit,
    })
})
// GET /search?q=fiber&page=2&limit=20
```

### 4.2 Route Parameters

```go
app.Get("/users/:id/posts/:postId", func(c fiber.Ctx) error {
    userID := c.Params("id")
    postID := c.Params("postId")

    // Get all params
    params := c.AllParams()
    // map[string]string{"id": "123", "postId": "456"}

    return c.JSON(fiber.Map{
        "user_id": userID,
        "post_id": postID,
    })
})
// GET /users/123/posts/456
```

### 4.3 Headers

```go
app.Get("/", func(c fiber.Ctx) error {
    // Get header
    contentType := c.Get("Content-Type")
    userAgent := c.Get("User-Agent")
    auth := c.Get("Authorization")

    // Get with default
    apiKey := c.Get("X-API-Key", "default-key")

    // Get all headers
    headers := c.GetReqHeaders()

    return c.JSON(fiber.Map{
        "content_type": contentType,
        "user_agent":   userAgent,
    })
})
```

### 4.4 Cookies

```go
app.Get("/", func(c fiber.Ctx) error {
    // Get cookie
    session := c.Cookies("session_id")

    // Get with default
    theme := c.Cookies("theme", "light")

    // Get all cookies
    cookies := c.Cookies()

    return c.SendString("Session: " + session)
})
```

### 4.5 Request Body

```go
app.Post("/users", func(c fiber.Ctx) error {
    // Raw body
    body := c.Body()

    // Body as string
    bodyStr := string(c.Body())

    // Parse JSON
    type User struct {
        Name  string `json:"name"`
        Email string `json:"email"`
    }

    var user User
    if err := c.BodyParser(&user); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": "Invalid JSON",
        })
    }

    return c.JSON(user)
})
```

### 4.6 File Upload

```go
// Single file
app.Post("/upload", func(c fiber.Ctx) error {
    // Get file
    file, err := c.FormFile("file")
    if err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": "No file uploaded",
        })
    }

    // Save file
    err = c.SaveFile(file, "./uploads/"+file.Filename)
    if err != nil {
        return c.Status(500).JSON(fiber.Map{
            "error": "Failed to save file",
        })
    }

    return c.JSON(fiber.Map{
        "filename": file.Filename,
        "size":     file.Size,
    })
})

// Multiple files
app.Post("/upload-multiple", func(c fiber.Ctx) error {
    form, err := c.MultipartForm()
    if err != nil {
        return err
    }

    files := form.File["files"]

    for _, file := range files {
        c.SaveFile(file, "./uploads/"+file.Filename)
    }

    return c.JSON(fiber.Map{
        "count": len(files),
    })
})
```

### 4.7 Form Data

```go
app.Post("/submit", func(c fiber.Ctx) error {
    // Get form value
    name := c.FormValue("name")
    email := c.FormValue("email")

    // Get with default
    newsletter := c.FormValue("newsletter", "false")

    // Parse to struct
    type Form struct {
        Name       string `form:"name"`
        Email      string `form:"email"`
        Newsletter bool   `form:"newsletter"`
    }

    var form Form
    if err := c.BodyParser(&form); err != nil {
        return err
    }

    return c.JSON(form)
})
```

---

## 5. Response Handling

### 5.1 Send Text

```go
app.Get("/", func(c fiber.Ctx) error {
    return c.SendString("Hello, World!")
})

// With status
app.Get("/created", func(c fiber.Ctx) error {
    return c.Status(201).SendString("Created")
})
```

### 5.2 Send JSON

```go
app.Get("/users", func(c fiber.Ctx) error {
    users := []User{
        {ID: 1, Name: "John"},
        {ID: 2, Name: "Jane"},
    }

    return c.JSON(users)
})

// With status
app.Post("/users", func(c fiber.Ctx) error {
    user := createUser()
    return c.Status(201).JSON(user)
})

// fiber.Map helper
app.Get("/", func(c fiber.Ctx) error {
    return c.JSON(fiber.Map{
        "success": true,
        "message": "Welcome",
        "data": fiber.Map{
            "version": "1.0.0",
        },
    })
})
```

### 5.3 Send XML

```go
app.Get("/users.xml", func(c fiber.Ctx) error {
    type User struct {
        XMLName xml.Name `xml:"user"`
        ID      int      `xml:"id"`
        Name    string   `xml:"name"`
    }

    user := User{ID: 1, Name: "John"}
    return c.XML(user)
})
```

### 5.4 Send File

```go
app.Get("/download", func(c fiber.Ctx) error {
    // Send file (with caching)
    return c.SendFile("./files/document.pdf")
})

// Download (force download)
app.Get("/download/:file", func(c fiber.Ctx) error {
    filename := c.Params("file")
    return c.Download("./files/" + filename)
})

// With custom filename
app.Get("/download", func(c fiber.Ctx) error {
    return c.Download("./files/report.pdf", "Monthly-Report.pdf")
})
```

### 5.5 Redirect

```go
app.Get("/old-url", func(c fiber.Ctx) error {
    return c.Redirect("/new-url")
})

// With status code
app.Get("/moved", func(c fiber.Ctx) error {
    return c.Status(301).Redirect("/permanent-location")
})

// With flash messages
app.Post("/login", func(c fiber.Ctx) error {
    // ... authenticate ...

    c.Flash("success", "Login successful!")
    return c.Redirect("/dashboard")
})
```

### 5.6 Response Headers

```go
app.Get("/", func(c fiber.Ctx) error {
    // Set header
    c.Set("X-Custom-Header", "Value")

    // Set multiple
    c.Set("X-API-Version", "1.0")
    c.Set("X-Rate-Limit", "1000")

    // Append header
    c.Append("X-Custom", "Value1")
    c.Append("X-Custom", "Value2")

    return c.SendString("OK")
})
```

### 5.7 Cookies

```go
app.Get("/set-cookie", func(c fiber.Ctx) error {
    // Simple cookie
    c.Cookie(&fiber.Cookie{
        Name:  "session_id",
        Value: "abc123",
    })

    // With options
    c.Cookie(&fiber.Cookie{
        Name:     "auth_token",
        Value:    "xyz789",
        MaxAge:   3600,
        Path:     "/",
        Domain:   "example.com",
        Secure:   true,
        HTTPOnly: true,
        SameSite: "Lax",
    })

    return c.SendString("Cookies set")
})

// Clear cookie
app.Get("/logout", func(c fiber.Ctx) error {
    c.ClearCookie("session_id")
    c.ClearCookie("auth_token")
    return c.Redirect("/")
})
```

---

## 6. Data Binding & Validation

### 6.1 JSON Binding

```go
type CreateUserRequest struct {
    Name     string `json:"name" validate:"required,min=3"`
    Email    string `json:"email" validate:"required,email"`
    Age      int    `json:"age" validate:"gte=18,lte=120"`
    Password string `json:"password" validate:"required,min=8"`
}

app.Post("/users", func(c fiber.Ctx) error {
    var req CreateUserRequest

    // Parse JSON body
    if err := c.BodyParser(&req); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": "Invalid JSON",
        })
    }

    return c.Status(201).JSON(req)
})
```

### 6.2 Query Binding

```go
type SearchQuery struct {
    Query  string `query:"q"`
    Page   int    `query:"page"`
    Limit  int    `query:"limit"`
    SortBy string `query:"sort_by"`
}

app.Get("/search", func(c fiber.Ctx) error {
    var query SearchQuery

    if err := c.Bind().Query(&query); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": "Invalid query parameters",
        })
    }

    return c.JSON(query)
})
// GET /search?q=fiber&page=1&limit=20&sort_by=date
```

### 6.3 Header Binding

```go
type APIHeaders struct {
    APIKey      string `header:"X-API-Key"`
    ContentType string `header:"Content-Type"`
    UserAgent   string `header:"User-Agent"`
}

app.Get("/", func(c fiber.Ctx) error {
    var headers APIHeaders

    if err := c.Bind().Header(&headers); err != nil {
        return err
    }

    return c.JSON(headers)
})
```

### 6.4 Form Binding

```go
type ContactForm struct {
    Name    string `form:"name"`
    Email   string `form:"email"`
    Message string `form:"message"`
    Subscribe bool `form:"subscribe"`
}

app.Post("/contact", func(c fiber.Ctx) error {
    var form ContactForm

    if err := c.Bind().Form(&form); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": "Invalid form data",
        })
    }

    return c.JSON(form)
})
```

### 6.5 Validation

```go
import "github.com/go-playground/validator/v10"

// Setup validator
validate := validator.New()

app := fiber.New(fiber.Config{
    StructValidator: &structValidator{validate: validate},
})

type structValidator struct {
    validate *validator.Validate
}

func (v *structValidator) Validate(out any) error {
    return v.validate.Struct(out)
}

// Usage
type User struct {
    Name  string `json:"name" validate:"required,min=3,max=50"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age" validate:"gte=18,lte=120"`
}

app.Post("/users", func(c fiber.Ctx) error {
    var user User

    // Parse & validate automatically
    if err := c.BodyParser(&user); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "error": err.Error(),
        })
    }

    return c.Status(201).JSON(user)
})
```

---

## 7. Template Rendering

### 7.1 HTML Template Engine

```go
import "html/template"

// Setup template engine
engine := html.New("./views", ".html")

app := fiber.New(fiber.Config{
    Views: engine,
    ViewsLayout: "layouts/main",
})

// Render template
app.Get("/", func(c fiber.Ctx) error {
    return c.Render("index", fiber.Map{
        "Title": "Home Page",
        "Message": "Welcome to Fiber",
    })
})

// Render with custom layout
app.Get("/about", func(c fiber.Ctx) error {
    return c.Render("about", fiber.Map{
        "Title": "About Us",
    }, "layouts/simple")
})
```

**Template Files:**

`views/layouts/main.html`:
```html
<!DOCTYPE html>
<html>
<head>
    <title>{{.Title}}</title>
</head>
<body>
    {{embed}}
</body>
</html>
```

`views/index.html`:
```html
<h1>{{.Title}}</h1>
<p>{{.Message}}</p>
```

### 7.2 Pass Locals to Views

```go
app := fiber.New(fiber.Config{
    Views: engine,
    PassLocalsToViews: true,
})

app.Use(func(c fiber.Ctx) error {
    // Set locals
    c.Locals("AppName", "My App")
    c.Locals("Version", "1.0.0")
    return c.Next()
})

app.Get("/", func(c fiber.Ctx) error {
    // Locals otomatis tersedia di template
    return c.Render("index", fiber.Map{
        "Title": "Home",
    })
})
```

---

## 8. Static Files

### 8.1 Static Middleware

```go
import "github.com/gofiber/fiber/v3/middleware/static"

// Serve static files
app.Use("/static", static.New(static.Config{
    Root: "./public",
}))

// With caching
app.Use("/static", static.New(static.Config{
    Root:      "./public",
    MaxAge:    3600,
    Compress:  true,
    ByteRange: true,
    Browse:    false, // Disable directory listing
}))

// Multiple static directories
app.Use("/css", static.New(static.Config{
    Root: "./assets/css",
}))

app.Use("/js", static.New(static.Config{
    Root: "./assets/js",
}))
```

### 8.2 SendFile

```go
app.Get("/images/:name", func(c fiber.Ctx) error {
    name := c.Params("name")
    return c.SendFile("./public/images/" + name)
})

// With caching config
app.Get("/downloads/:file", func(c fiber.Ctx) error {
    file := c.Params("file")

    return c.SendFile("./files/"+file, fiber.SendFile{
        Compress: true,
        ByteRange: true,
        MaxAge: 3600,
    })
})
```

---

## 9. Error Handling

### 9.1 Custom Error Handler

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
        log.Printf("[ERROR] %v", err)

        // Return JSON error response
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

### 9.2 Create Custom Errors

```go
app.Get("/users/:id", func(c fiber.Ctx) error {
    id := c.Params("id")

    user, err := getUserByID(id)
    if err != nil {
        return fiber.NewError(fiber.StatusNotFound, "User not found")
    }

    return c.JSON(user)
})

// With custom data
app.Post("/users", func(c fiber.Ctx) error {
    var user User
    if err := c.BodyParser(&user); err != nil {
        return fiber.NewError(fiber.StatusBadRequest, "Invalid request body")
    }

    if err := validateUser(user); err != nil {
        return fiber.NewError(fiber.StatusUnprocessableEntity, err.Error())
    }

    return c.Status(201).JSON(user)
})
```

### 9.3 Error Types

```go
// Common errors
return fiber.ErrBadRequest         // 400
return fiber.ErrUnauthorized       // 401
return fiber.ErrForbidden          // 403
return fiber.ErrNotFound           // 404
return fiber.ErrMethodNotAllowed   // 405
return fiber.ErrUnprocessableEntity // 422
return fiber.ErrInternalServerError // 500
return fiber.ErrServiceUnavailable  // 503

// Custom error
return &fiber.Error{
    Code:    418,
    Message: "I'm a teapot",
}
```

---

## 10. Advanced Scenarios

### 10.1 RESTful API dengan CRUD

```go
package main

import (
    "github.com/gofiber/fiber/v3"
    "github.com/gofiber/fiber/v3/middleware/logger"
    "github.com/gofiber/fiber/v3/middleware/cors"
    "github.com/gofiber/fiber/v3/middleware/recover"
)

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

var users = []User{
    {ID: 1, Name: "John", Email: "john@example.com"},
    {ID: 2, Name: "Jane", Email: "jane@example.com"},
}

func main() {
    app := fiber.New(fiber.Config{
        AppName: "User API v1.0.0",
    })

    // Middleware
    app.Use(logger.New())
    app.Use(cors.New())
    app.Use(recover.New())

    // Routes
    api := app.Group("/api/v1")

    // List users
    api.Get("/users", func(c fiber.Ctx) error {
        return c.JSON(fiber.Map{
            "success": true,
            "data":    users,
        })
    })

    // Get user
    api.Get("/users/:id<int>", func(c fiber.Ctx) error {
        id, _ := c.ParamsInt("id")

        for _, user := range users {
            if user.ID == id {
                return c.JSON(fiber.Map{
                    "success": true,
                    "data":    user,
                })
            }
        }

        return fiber.NewError(404, "User not found")
    })

    // Create user
    api.Post("/users", func(c fiber.Ctx) error {
        var user User
        if err := c.BodyParser(&user); err != nil {
            return fiber.NewError(400, "Invalid request")
        }

        user.ID = len(users) + 1
        users = append(users, user)

        return c.Status(201).JSON(fiber.Map{
            "success": true,
            "data":    user,
        })
    })

    // Update user
    api.Put("/users/:id<int>", func(c fiber.Ctx) error {
        id, _ := c.ParamsInt("id")

        var updated User
        if err := c.BodyParser(&updated); err != nil {
            return fiber.NewError(400, "Invalid request")
        }

        for i, user := range users {
            if user.ID == id {
                users[i].Name = updated.Name
                users[i].Email = updated.Email

                return c.JSON(fiber.Map{
                    "success": true,
                    "data":    users[i],
                })
            }
        }

        return fiber.NewError(404, "User not found")
    })

    // Delete user
    api.Delete("/users/:id<int>", func(c fiber.Ctx) error {
        id, _ := c.ParamsInt("id")

        for i, user := range users {
            if user.ID == id {
                users = append(users[:i], users[i+1:]...)

                return c.JSON(fiber.Map{
                    "success": true,
                    "message": "User deleted",
                })
            }
        }

        return fiber.NewError(404, "User not found")
    })

    app.Listen(":3000")
}
```

### 10.2 Authentication & Authorization

```go
import (
    "github.com/golang-jwt/jwt/v5"
    "time"
)

var secretKey = []byte("your-secret-key")

type Claims struct {
    UserID int    `json:"user_id"`
    Email  string `json:"email"`
    jwt.RegisteredClaims
}

// Generate JWT
func generateToken(userID int, email string) (string, error) {
    claims := Claims{
        UserID: userID,
        Email:  email,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
    }

    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(secretKey)
}

// Validate JWT
func validateToken(tokenString string) (*Claims, error) {
    token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (any, error) {
        return secretKey, nil
    })

    if err != nil {
        return nil, err
    }

    if claims, ok := token.Claims.(*Claims); ok && token.Valid {
        return claims, nil
    }

    return nil, errors.New("invalid token")
}

// Auth middleware
func authMiddleware(c fiber.Ctx) error {
    authHeader := c.Get("Authorization")
    if authHeader == "" {
        return fiber.NewError(401, "Missing authorization header")
    }

    // Extract token
    tokenString := strings.TrimPrefix(authHeader, "Bearer ")

    // Validate
    claims, err := validateToken(tokenString)
    if err != nil {
        return fiber.NewError(401, "Invalid token")
    }

    // Store user info in context
    c.Locals("user_id", claims.UserID)
    c.Locals("email", claims.Email)

    return c.Next()
}

// Routes
app.Post("/login", func(c fiber.Ctx) error {
    type LoginRequest struct {
        Email    string `json:"email"`
        Password string `json:"password"`
    }

    var req LoginRequest
    if err := c.BodyParser(&req); err != nil {
        return fiber.NewError(400, "Invalid request")
    }

    // Validate credentials (simplified)
    if req.Email != "user@example.com" || req.Password != "password" {
        return fiber.NewError(401, "Invalid credentials")
    }

    // Generate token
    token, err := generateToken(1, req.Email)
    if err != nil {
        return fiber.NewError(500, "Failed to generate token")
    }

    return c.JSON(fiber.Map{
        "success": true,
        "token":   token,
    })
})

// Protected route
app.Get("/profile", authMiddleware, func(c fiber.Ctx) error {
    userID := c.Locals("user_id").(int)
    email := c.Locals("email").(string)

    return c.JSON(fiber.Map{
        "user_id": userID,
        "email":   email,
    })
})
```

### 10.3 Database Integration

```go
import (
    "gorm.io/gorm"
    "gorm.io/driver/postgres"
)

// Database connection
func initDB() (*gorm.DB, error) {
    dsn := "host=localhost user=postgres password=secret dbname=myapp port=5432"
    return gorm.Open(postgres.Open(dsn), &gorm.Config{})
}

// Repository pattern
type UserRepository struct {
    db *gorm.DB
}

func (r *UserRepository) FindAll() ([]User, error) {
    var users []User
    result := r.db.Find(&users)
    return users, result.Error
}

func (r *UserRepository) FindByID(id int) (*User, error) {
    var user User
    result := r.db.First(&user, id)
    return &user, result.Error
}

func (r *UserRepository) Create(user *User) error {
    return r.db.Create(user).Error
}

func (r *UserRepository) Update(user *User) error {
    return r.db.Save(user).Error
}

func (r *UserRepository) Delete(id int) error {
    return r.db.Delete(&User{}, id).Error
}

// Main
func main() {
    // Initialize DB
    db, err := initDB()
    if err != nil {
        log.Fatal(err)
    }

    // Auto migrate
    db.AutoMigrate(&User{})

    // Create repository
    userRepo := &UserRepository{db: db}

    // Create app
    app := fiber.New()

    // Routes
    app.Get("/users", func(c fiber.Ctx) error {
        users, err := userRepo.FindAll()
        if err != nil {
            return fiber.NewError(500, err.Error())
        }
        return c.JSON(users)
    })

    app.Get("/users/:id<int>", func(c fiber.Ctx) error {
        id, _ := c.ParamsInt("id")
        user, err := userRepo.FindByID(id)
        if err != nil {
            return fiber.NewError(404, "User not found")
        }
        return c.JSON(user)
    })

    app.Post("/users", func(c fiber.Ctx) error {
        var user User
        if err := c.BodyParser(&user); err != nil {
            return fiber.NewError(400, "Invalid request")
        }

        if err := userRepo.Create(&user); err != nil {
            return fiber.NewError(500, err.Error())
        }

        return c.Status(201).JSON(user)
    })

    app.Listen(":3000")
}
```

### 10.4 WebSocket Support

```go
import "github.com/gofiber/contrib/websocket"

app.Use("/ws", func(c fiber.Ctx) error {
    if websocket.IsWebSocketUpgrade(c) {
        return c.Next()
    }
    return fiber.ErrUpgradeRequired
})

app.Get("/ws/:id", websocket.New(func(c *websocket.Conn) {
    // Get parameter
    id := c.Params("id")
    log.Printf("Client %s connected", id)

    var (
        mt  int
        msg []byte
        err error
    )

    for {
        if mt, msg, err = c.ReadMessage(); err != nil {
            log.Println("read:", err)
            break
        }

        log.Printf("recv: %s", msg)

        if err = c.WriteMessage(mt, msg); err != nil {
            log.Println("write:", err)
            break
        }
    }
}))
```

### 10.5 Graceful Shutdown

```go
func main() {
    app := fiber.New()

    // Routes
    app.Get("/", func(c fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })

    // Graceful shutdown
    c := make(chan os.Signal, 1)
    signal.Notify(c, os.Interrupt, syscall.SIGTERM)

    go func() {
        <-c
        fmt.Println("Gracefully shutting down...")
        _ = app.Shutdown()
    }()

    // Start server
    if err := app.Listen(":3000"); err != nil {
        log.Panic(err)
    }

    fmt.Println("Server stopped")
}
```

### 10.6 Testing

```go
import (
    "testing"
    "net/http/httptest"
    "github.com/stretchr/testify/assert"
)

func TestGetUsers(t *testing.T) {
    app := fiber.New()

    app.Get("/users", func(c fiber.Ctx) error {
        return c.JSON([]User{
            {ID: 1, Name: "John"},
        })
    })

    req := httptest.NewRequest("GET", "/users", nil)
    resp, _ := app.Test(req)

    assert.Equal(t, 200, resp.StatusCode)
}

func TestCreateUser(t *testing.T) {
    app := fiber.New()

    app.Post("/users", func(c fiber.Ctx) error {
        var user User
        c.BodyParser(&user)
        return c.Status(201).JSON(user)
    })

    body := strings.NewReader(`{"name":"John","email":"john@example.com"}`)
    req := httptest.NewRequest("POST", "/users", body)
    req.Header.Set("Content-Type", "application/json")

    resp, _ := app.Test(req)

    assert.Equal(t, 201, resp.StatusCode)
}
```

---

## Kesimpulan

Panduan ini mencakup berbagai skenario penggunaan Fiber framework mulai dari basic routing hingga advanced features seperti:

- ✅ RESTful API dengan CRUD operations
- ✅ Authentication & Authorization dengan JWT
- ✅ Database integration dengan GORM
- ✅ File upload & download
- ✅ Template rendering
- ✅ Middleware chaining
- ✅ WebSocket support
- ✅ Graceful shutdown
- ✅ Testing strategies

Dengan memahami berbagai use case ini, developer dapat membangun aplikasi web yang robust, scalable, dan maintainable menggunakan Fiber framework.
