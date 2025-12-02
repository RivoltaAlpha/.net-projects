# ASP.NET Core Web API Controllers - Complete Guide

## 📋 Table of Contents
- [Why Use Web API Controllers](#why-use-web-api-controllers)
- [Project Setup](#project-setup)
- [Essential Packages](#essential-packages)
- [Understanding Controllers](#understanding-controllers)
- [Controller Attributes Explained](#controller-attributes-explained)
- [Request Lifecycle](#request-lifecycle)
- [Building Your First Controller](#building-your-first-controller)
- [Advanced Features](#advanced-features)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)

---

## Why Use Web API Controllers?

ASP.NET Core Web API Controllers provide a robust foundation for building APIs with several key advantages:

### 🎯 Structured Routing
Controllers provide a clean, organized way to define your API endpoints with predictable URL patterns. Routes are defined declaratively using attributes, making them easy to understand and maintain.

**Example:**
```csharp
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    [HttpGet("{id}")] // Maps to: api/posts/5
    public ActionResult<Post> GetById(int id) { }
}
```

### 🔒 Clean Separation of Concerns
Controllers act as a clear boundary between your HTTP layer and business logic. This separation makes your codebase:
- Easier to test
- More maintainable
- Simpler to refactor
- Better organized

### ✅ Easy Authorization, Validation, and Filters
Apply cross-cutting concerns with simple attributes:

```csharp
[Authorize] // Requires authentication
[ValidateAntiForgeryToken] // CSRF protection
[HttpPost]
public IActionResult Create([FromBody] CreatePostDto dto)
{
    // Automatic model validation
    if (!ModelState.IsValid)
        return BadRequest(ModelState);
    
    // Your logic here
}
```

### 📈 Scalable and Maintainable
Perfect for platforms that need to grow:
- **Modular structure**: Each controller handles a specific resource
- **Testable**: Controllers can be unit tested independently
- **Extensible**: Easy to add new endpoints without affecting existing ones
- **Team-friendly**: Multiple developers can work on different controllers simultaneously

### 🔗 Frontend Integration
Expose endpoints that your React (or any) frontend can consume via HTTP:

```javascript
// React frontend consuming your API
const response = await fetch('https://localhost:5001/api/posts');
const posts = await response.json();
```

---

## Project Setup

### Creating a New Web API Project

Create a new Web API project with controllers enabled:

```bash
# Create the project
dotnet new webapi --use-controllers -o WriteUpsApi

# Navigate to the project directory
cd WriteUpsApi

# Open in Visual Studio Code
code .
```

**Command Breakdown:**
- `dotnet new webapi`: Creates a new Web API project
- `--use-controllers`: Explicitly uses controller-based routing (not minimal APIs)
- `-o WriteUpsApi`: Sets the output directory name

### Project Structure

Your new project will have this structure:

```
WriteUpsApi/
├── Controllers/
│   └── WeatherForecastController.cs
├── Properties/
│   └── launchSettings.json
├── appsettings.json
├── appsettings.Development.json
├── Program.cs
└── WriteUpsApi.csproj
```

---

## Essential Packages

### Core Database Packages

Install Entity Framework Core for database operations:

```bash
# Core Entity Framework functionality
dotnet add package Microsoft.EntityFrameworkCore

# EF Core CLI tools for migrations
dotnet add package Microsoft.EntityFrameworkCore.Tools

# PostgreSQL database provider
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```

**Package Purposes:**
- **Microsoft.EntityFrameworkCore**: The main ORM (Object-Relational Mapper) for data access
- **Microsoft.EntityFrameworkCore.Tools**: Enables database migrations and scaffolding
- **Npgsql.EntityFrameworkCore.PostgreSQL**: PostgreSQL database provider (use SqlServer or Sqlite for alternatives)

### Development Packages

```bash
# In-memory database for testing/development
dotnet add package Microsoft.EntityFrameworkCore.InMemory

# API documentation and testing UI
dotnet add package NSwag.AspNetCore
```

**When to Use:**
- **InMemory**: Development, testing, prototyping (data doesn't persist)
- **NSwag**: Automatic OpenAPI/Swagger documentation generation

### Alternative Database Providers

Choose based on your needs:

```bash
# SQL Server
dotnet add package Microsoft.EntityFrameworkCore.SqlServer

# SQLite (great for development)
dotnet add package Microsoft.EntityFrameworkCore.Sqlite

# MySQL
dotnet add package Pomelo.EntityFrameworkCore.MySql
```

---

## Understanding Controllers

### What is a Controller?

A **controller** is a public class with one or more public methods known as **actions**. These actions are exposed as HTTP endpoints via routing.

**Key Concept:** When an HTTP request arrives (e.g., `GET https://localhost:5001/weatherforecast`), the routing system maps it to a controller action, which then executes and returns a response.

### Controller Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    // Action method - exposed as HTTP endpoint
    [HttpGet]
    public ActionResult<IEnumerable<Post>> GetAll()
    {
        // This executes when GET /api/posts is called
        return Ok(posts);
    }
}
```

### Request Flow

```
HTTP Request → Routing → Controller → Action Method → Response
     ↓
GET /api/posts
     ↓
PostsController.GetAll()
     ↓
JSON Response
```

---

## Controller Attributes Explained

### [ApiController] Attribute

The `[ApiController]` attribute enables opinionated behaviors that make building web APIs easier:

```csharp
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    // Controller actions here
}
```

**Automatic Features Enabled:**

#### 1. Parameter Source Inference
The framework automatically determines where parameters come from:

```csharp
[HttpGet("{id}")] // id comes from route
public ActionResult<Post> GetById(int id) { }

[HttpGet] // name comes from query string
public ActionResult<Post> GetByTitle(string title) { }

[HttpPost] // post comes from request body
public ActionResult Create(Post post) { }
```

#### 2. Automatic Model Validation
Automatically returns `400 Bad Request` for invalid models:

```csharp
public class CreatePostDto
{
    [Required]
    [StringLength(100)]
    public string Title { get; set; }
}

[HttpPost]
public ActionResult Create(CreatePostDto dto)
{
    // If dto is invalid, 400 is returned automatically
    // No need to check ModelState.IsValid manually
}
```

#### 3. Attribute Routing Required
Enforces that all actions must have explicit route definitions.

#### 4. Enhanced Error Details
Provides detailed problem details in error responses:

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["The Title field is required."]
  }
}
```

### [Route] Attribute

Defines the routing pattern for the controller:

```csharp
[Route("api/[controller]")]
public class WeatherForecastController : ControllerBase
```

**How It Works:**
- `[controller]` is a **token** that gets replaced with the controller's name
- Controller name is **case-insensitive** and **without the "Controller" suffix**
- `WeatherForecastController` → `weatherforecast`
- This controller handles requests to: `https://localhost:{PORT}/api/weatherforecast`

**Route Pattern Examples:**

```csharp
// Static route
[Route("api/weather")]

// Controller token (recommended)
[Route("api/[controller]")]

// With version
[Route("api/v1/[controller]")]

// Multiple routes
[Route("api/[controller]")]
[Route("api/weather")] // Also responds to this
```

### ControllerBase vs Controller

```csharp
// For APIs - No view support
public class PostsController : ControllerBase { }

// For MVC (views) - Includes view rendering
public class HomeController : Controller { }
```

**Use `ControllerBase` for APIs** - it's lighter and doesn't include view-related functionality you don't need.

---

## Request Lifecycle

Understanding how a request flows through your API:

```
1. HTTP Request Arrives
   ↓
2. ASP.NET Core Middleware Pipeline
   ↓
3. Routing Middleware
   - Matches URL pattern to controller/action
   ↓
4. Authorization (if [Authorize] present)
   ↓
5. Model Binding
   - Converts HTTP data to C# objects
   ↓
6. Model Validation
   - Validates based on data annotations
   ↓
7. Action Filter (if any)
   ↓
8. Controller Action Executes
   ↓
9. Action Result
   ↓
10. HTTP Response
```

### Architecture Diagram Concept

```
┌─────────────┐
│   Client    │
│  (Browser,  │
│  Mobile App)│
└──────┬──────┘
       │ HTTP Request
       ↓
┌─────────────────────────────────┐
│      ASP.NET Core Web API       │
│  ┌────────────────────────┐     │
│  │   Routing Middleware   │     │
│  └───────────┬────────────┘     │
│              ↓                   │
│  ┌────────────────────────┐     │
│  │    Controller Layer    │     │
│  │  (PostsController)     │     │
│  └───────────┬────────────┘     │
│              ↓                   │
│  ┌────────────────────────┐     │
│  │   Business Logic       │     │
│  │   (Services)           │     │
│  └───────────┬────────────┘     │
│              ↓                   │
│  ┌────────────────────────┐     │
│  │   Data Access Layer    │     │
│  │   (EF Core, DbContext) │     │
│  └───────────┬────────────┘     │
└──────────────┼──────────────────┘
               ↓
        ┌──────────────┐
        │   Database   │
        │  (PostgreSQL)│
        └──────────────┘
```

---

## Building Your First Controller

### Step 1: Create the Model

```csharp
// Models/Post.cs
namespace WriteUpsApi.Models
{
    public class Post
    {
        public int Id { get; set; }
        public string Title { get; set; } = string.Empty;
        public string Content { get; set; } = string.Empty;
        public string Author { get; set; } = string.Empty;
        public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
        public int Likes { get; set; }
    }
}
```

### Step 2: Create the Controller

```csharp
// Controllers/PostsController.cs
using Microsoft.AspNetCore.Mvc;
using WriteUpsApi.Models;

namespace WriteUpsApi.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class PostsController : ControllerBase
    {
        // In-memory storage (replace with database later)
        private static List<Post> posts = new()
        {
            new Post 
            { 
                Id = 1, 
                Title = "Getting Started with ASP.NET Core",
                Content = "ASP.NET Core is amazing...",
                Author = "John Doe",
                Likes = 42
            }
        };

        // GET: api/posts
        [HttpGet]
        public ActionResult<IEnumerable<Post>> GetAll()
        {
            return Ok(posts);
        }

        // GET: api/posts/1
        [HttpGet("{id}")]
        public ActionResult<Post> GetById(int id)
        {
            var post = posts.FirstOrDefault(p => p.Id == id);
            if (post == null)
                return NotFound(new { message = $"Post with ID {id} not found" });
            
            return Ok(post);
        }

        // POST: api/posts
        [HttpPost]
        public ActionResult<Post> Create([FromBody] Post post)
        {
            post.Id = posts.Any() ? posts.Max(p => p.Id) + 1 : 1;
            post.CreatedAt = DateTime.UtcNow;
            posts.Add(post);
            
            return CreatedAtAction(
                nameof(GetById), 
                new { id = post.Id }, 
                post
            );
        }

        // PUT: api/posts/1
        [HttpPut("{id}")]
        public IActionResult Update(int id, [FromBody] Post updatedPost)
        {
            var post = posts.FirstOrDefault(p => p.Id == id);
            if (post == null)
                return NotFound();

            post.Title = updatedPost.Title;
            post.Content = updatedPost.Content;
            post.Author = updatedPost.Author;
            
            return NoContent();
        }

        // DELETE: api/posts/1
        [HttpDelete("{id}")]
        public IActionResult Delete(int id)
        {
            var post = posts.FirstOrDefault(p => p.Id == id);
            if (post == null)
                return NotFound();

            posts.Remove(post);
            return NoContent();
        }

        // POST: api/posts/1/like
        [HttpPost("{id}/like")]
        public ActionResult<Post> LikePost(int id)
        {
            var post = posts.FirstOrDefault(p => p.Id == id);
            if (post == null)
                return NotFound();

            post.Likes++;
            return Ok(post);
        }
    }
}
```

### Step 3: Build and Run

```bash
# Build the project
dotnet build

# Run the application
dotnet run
```

**Expected Output:**
```
Building...
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:5001
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

### Step 4: Test Your API

Navigate to: `https://localhost:5001/swagger` to see your API documentation and test endpoints.

**Or use cURL:**

```bash
# Get all posts
curl https://localhost:5001/api/posts

# Get specific post
curl https://localhost:5001/api/posts/1

# Create a post
curl -X POST https://localhost:5001/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"My Post","content":"Hello World","author":"Jane"}'

# Like a post
curl -X POST https://localhost:5001/api/posts/1/like
```

---

## Advanced Features

### 1. Dependency Injection

Controllers support dependency injection for services:

```csharp
public class PostsController : ControllerBase
{
    private readonly IPostService _postService;
    private readonly ILogger<PostsController> _logger;

    public PostsController(
        IPostService postService, 
        ILogger<PostsController> logger)
    {
        _postService = postService;
        _logger = logger;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<Post>>> GetAll()
    {
        _logger.LogInformation("Fetching all posts");
        var posts = await _postService.GetAllAsync();
        return Ok(posts);
    }
}
```

### 2. Asynchronous Actions

Use async/await for database and I/O operations:

```csharp
[HttpGet]
public async Task<ActionResult<IEnumerable<Post>>> GetAll()
{
    var posts = await _context.Posts.ToListAsync();
    return Ok(posts);
}

[HttpGet("{id}")]
public async Task<ActionResult<Post>> GetById(int id)
{
    var post = await _context.Posts.FindAsync(id);
    if (post == null)
        return NotFound();
    
    return Ok(post);
}
```

### 3. Action Filters

Add cross-cutting concerns with filters:

```csharp
// Custom action filter
public class LoggingActionFilter : IActionFilter
{
    private readonly ILogger<LoggingActionFilter> _logger;

    public LoggingActionFilter(ILogger<LoggingActionFilter> logger)
    {
        _logger = logger;
    }

    public void OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation($"Executing {context.ActionDescriptor.DisplayName}");
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        _logger.LogInformation($"Executed {context.ActionDescriptor.DisplayName}");
    }
}

// Apply to controller
[ServiceFilter(typeof(LoggingActionFilter))]
public class PostsController : ControllerBase
{
    // All actions will be logged
}
```

### 4. Authorization

Protect endpoints with authorization:

```csharp
using Microsoft.AspNetCore.Authorization;

[ApiController]
[Route("api/[controller]")]
[Authorize] // All actions require authentication
public class PostsController : ControllerBase
{
    [AllowAnonymous] // Public endpoint
    [HttpGet]
    public ActionResult<IEnumerable<Post>> GetAll() { }

    [Authorize(Roles = "Admin")] // Admin only
    [HttpDelete("{id}")]
    public IActionResult Delete(int id) { }

    [Authorize(Policy = "CanEditPosts")] // Custom policy
    [HttpPut("{id}")]
    public IActionResult Update(int id, Post post) { }
}
```

### 5. Data Transfer Objects (DTOs)

Separate API models from domain models:

```csharp
// DTOs/CreatePostDto.cs
public class CreatePostDto
{
    [Required]
    [StringLength(200)]
    public string Title { get; set; }

    [Required]
    public string Content { get; set; }

    [Required]
    public string Author { get; set; }
}

// DTOs/PostResponseDto.cs
public class PostResponseDto
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }
    public string Author { get; set; }
    public DateTime CreatedAt { get; set; }
    public int Likes { get; set; }
}

// Controller using DTOs
[HttpPost]
public async Task<ActionResult<PostResponseDto>> Create(CreatePostDto dto)
{
    var post = new Post
    {
        Title = dto.Title,
        Content = dto.Content,
        Author = dto.Author,
        CreatedAt = DateTime.UtcNow
    };

    await _context.Posts.AddAsync(post);
    await _context.SaveChangesAsync();

    var response = new PostResponseDto
    {
        Id = post.Id,
        Title = post.Title,
        Content = post.Content,
        Author = post.Author,
        CreatedAt = post.CreatedAt,
        Likes = post.Likes
    };

    return CreatedAtAction(nameof(GetById), new { id = post.Id }, response);
}
```

---

## Best Practices

### 1. Use ActionResult Return Types

```csharp
// Good - Allows multiple return types
[HttpGet("{id}")]
public ActionResult<Post> GetById(int id)
{
    if (post == null)
        return NotFound(); // 404
    
    return Ok(post); // 200
}

// Better - Explicit about possible responses
[HttpGet("{id}")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public ActionResult<Post> GetById(int id) { }
```

### 2. Keep Controllers Thin

Controllers should orchestrate, not implement logic:

```csharp
// Bad - Business logic in controller
[HttpPost]
public IActionResult Create(Post post)
{
    // Validation logic
    if (string.IsNullOrEmpty(post.Title)) return BadRequest();
    if (post.Title.Length > 200) return BadRequest();
    
    // Business logic
    post.Slug = post.Title.ToLower().Replace(" ", "-");
    post.ReadingTime = CalculateReadingTime(post.Content);
    
    // Data access
    _context.Posts.Add(post);
    _context.SaveChanges();
    
    return Ok(post);
}

// Good - Delegate to services
[HttpPost]
public async Task<IActionResult> Create(CreatePostDto dto)
{
    var post = await _postService.CreateAsync(dto);
    return CreatedAtAction(nameof(GetById), new { id = post.Id }, post);
}
```

### 3. Use Proper HTTP Status Codes

```csharp
return Ok(data);                    // 200
return Created(uri, data);          // 201
return CreatedAtAction(...);        // 201 with Location header
return NoContent();                 // 204
return BadRequest(error);           // 400
return Unauthorized();              // 401
return Forbid();                    // 403
return NotFound();                  // 404
return Conflict();                  // 409
return UnprocessableEntity(error);  // 422
```

### 4. Version Your API

```csharp
[ApiController]
[Route("api/v1/[controller]")]
public class PostsController : ControllerBase { }

[ApiController]
[Route("api/v2/[controller]")]
public class PostsV2Controller : ControllerBase { }
```

### 5. Implement Pagination

```csharp
[HttpGet]
public async Task<ActionResult<IEnumerable<Post>>> GetAll(
    [FromQuery] int page = 1, 
    [FromQuery] int pageSize = 10)
{
    var posts = await _context.Posts
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();
    
    var total = await _context.Posts.CountAsync();
    
    Response.Headers.Add("X-Total-Count", total.ToString());
    Response.Headers.Add("X-Page", page.ToString());
    Response.Headers.Add("X-Page-Size", pageSize.ToString());
    
    return Ok(posts);
}
```

### 6. Add API Documentation

Configure Swagger/OpenAPI in `Program.cs`:

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo 
    { 
        Title = "WriteUps API", 
        Version = "v1",
        Description = "A creative writing platform API"
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

---

## Common Patterns

### Repository Pattern

```csharp
// Repository interface
public interface IPostRepository
{
    Task<IEnumerable<Post>> GetAllAsync();
    Task<Post?> GetByIdAsync(int id);
    Task<Post> CreateAsync(Post post);
    Task UpdateAsync(Post post);
    Task DeleteAsync(int id);
}

// Controller using repository
public class PostsController : ControllerBase
{
    private readonly IPostRepository _repository;

    public PostsController(IPostRepository repository)
    {
        _repository = repository;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<Post>>> GetAll()
    {
        var posts = await _repository.GetAllAsync();
        return Ok(posts);
    }
}
```

### Service Layer Pattern

```csharp
// Service interface
public interface IPostService
{
    Task<IEnumerable<PostDto>> GetAllPostsAsync();
    Task<PostDto?> GetPostByIdAsync(int id);
    Task<PostDto> CreatePostAsync(CreatePostDto dto);
    Task UpdatePostAsync(int id, UpdatePostDto dto);
    Task DeletePostAsync(int id);
}

// Controller using service
public class PostsController : ControllerBase
{
    private readonly IPostService _postService;

    public PostsController(IPostService postService)
    {
        _postService = postService;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<PostDto>>> GetAll()
    {
        var posts = await _postService.GetAllPostsAsync();
        return Ok(posts);
    }
}
```

---

## Troubleshooting

### Build Errors

If build fails, check:

```bash
# Clean and rebuild
dotnet clean
dotnet build

# Restore packages
dotnet restore

# Check for detailed errors
dotnet build --verbosity detailed
```

### Common Issues

**Port Already in Use:**
```bash
# Check launchSettings.json and change port
"applicationUrl": "https://localhost:5001;http://localhost:5000"
```

**Route Not Found:**
- Verify `[Route]` attribute is correct
- Check HTTP verb matches ([HttpGet], [HttpPost], etc.)
- Ensure controller inherits from `ControllerBase`
- Confirm `[ApiController]` attribute is present

**Model Validation Failing:**
- Check data annotations on your model
- Verify JSON matches expected format
- Use Swagger UI to see expected request format

---

## Summary

ASP.NET Core Web API Controllers provide a powerful, structured way to build RESTful APIs:

**Key Benefits:**
- ✅ Organized, maintainable code structure
- ✅ Built-in routing, validation, and model binding
- ✅ Easy integration with authorization and authentication
- ✅ Excellent tooling and IDE support
- ✅ Perfect for frontend applications (React, Angular, Vue)
- ✅ Scalable architecture for growing platforms

**Remember:**
- Controllers handle HTTP requests and orchestrate responses
- `[ApiController]` provides automatic behaviors
- Keep controllers thin - delegate to services
- Use DTOs to separate API contracts from domain models
- Always use async/await for I/O operations
- Implement proper error handling and status codes

---

## Next Steps

1. **Add a Database**: Replace in-memory storage with Entity Framework Core and PostgreSQL
2. **Implement Authentication**: Add JWT token authentication
3. **Add Validation**: Create custom validation attributes
4. **Write Tests**: Unit test your controllers
5. **Add Logging**: Implement structured logging
6. **Deploy**: Deploy your API to Azure, AWS, or other cloud platforms

---

## Additional Resources

- **Official Documentation**: https://learn.microsoft.com/aspnet/core/web-api
- **Controller Actions**: https://learn.microsoft.com/aspnet/core/mvc/controllers/actions
- **Routing**: https://learn.microsoft.com/aspnet/core/mvc/controllers/routing
- **Model Binding**: https://learn.microsoft.com/aspnet/core/mvc/models/model-binding

**Happy Building! 🚀**