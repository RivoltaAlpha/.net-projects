# REST APIs in ASP.NET Core

## Introduction

### Web Communication Basics

When you browse a webpage, web servers communicate with your browser using HTML, CSS, and JavaScript. Interactions like submitting forms or clicking buttons send information back to the web server.

Similarly, web servers can communicate with various clients (browsers, mobile devices, other servers) through **web services**. These services enable:
- API clients to communicate over HTTP
- Data exchange using formats like JSON or XML
- Single-page applications (SPAs) to perform UI logic in the browser
- Communication between systems and platforms

**Key Point:** Modern web applications increasingly rely on web APIs for client-server communication rather than traditional full-page requests.

---

## Understanding REST

### What is REST?

**Representational State Transfer (REST)** is an architectural style for building web services that leverages HTTP protocols.

REST requests are made over HTTP using the same verbs that web browsers use to interact with servers. This makes REST APIs intuitive and widely compatible across different platforms and technologies.

### REST Principles

REST is built on these foundational concepts:
- **Stateless communication**: Each request contains all information needed to process it
- **Resource-based**: Everything is treated as a resource with a unique identifier
- **Standard HTTP methods**: Uses familiar HTTP verbs for operations
- **Client-server separation**: Clear separation between client and server responsibilities

---

## HTTP Verbs Explained

REST APIs use standard HTTP methods to perform operations on resources:

| HTTP Verb | Purpose | Example |
|-----------|---------|---------|
| **GET** | Retrieve data from the web service | `GET /api/pizzas` - Get all pizzas |
| **POST** | Create a new item of data | `POST /api/pizzas` - Create a new pizza |
| **PUT** | Update an entire item of data | `PUT /api/pizzas/5` - Replace pizza with ID 5 |
| **PATCH** | Partially update an item with specific instructions | `PATCH /api/pizzas/5` - Update specific fields |
| **DELETE** | Remove an item of data | `DELETE /api/pizzas/5` - Delete pizza with ID 5 |

### Verb Usage Guidelines

- **GET**: Should be safe (no side effects) and idempotent (multiple calls return same result)
- **POST**: Creates new resources, not idempotent
- **PUT**: Idempotent - calling multiple times produces same result
- **PATCH**: Used when you only want to update specific fields rather than replacing the entire resource
- **DELETE**: Idempotent - deleting same resource multiple times has same effect

---

## RESTful API Components

APIs that adhere to REST principles are called **RESTful APIs**. They're defined through:

### 1. Base URI
The root address for your API endpoints:
```
https://api.example.com/v1
```

### 2. HTTP Methods
Standard verbs (GET, POST, PUT, PATCH, DELETE) that define the operation

### 3. Media Type
The format for data exchange:
- **JSON** (JavaScript Object Notation) - Most common
- **XML** (Extensible Markup Language) - Legacy systems
- Other formats: CSV, plain text, etc.

### 4. Resource Routing

APIs use routing to map URIs to logical code divisions. For example, a pizza API might manage:

```
/api/pizzas          - Pizza resources
/api/customers       - Customer resources
/api/orders          - Order resources
```

**Routing Example:**
```
GET    /api/pizzas              - Get all pizzas
GET    /api/pizzas/5            - Get pizza with ID 5
POST   /api/pizzas              - Create a new pizza
PUT    /api/pizzas/5            - Update pizza with ID 5
DELETE /api/pizzas/5            - Delete pizza with ID 5
```

---

## Why Use ASP.NET Core for APIs

### Unified Framework

With ASP.NET Core, you can use the same framework and patterns to build both webpages and services. This unified approach allows you to:

- **Reuse model classes** across web and API projects
- **Share validation logic** between different application types
- **Serve webpages and services side by side** in the same project
- **Maintain consistent coding patterns** throughout your application

### Example Scenario

A pizza restaurant application could have:
- A customer-facing website (web pages)
- A mobile app API (REST services)
- An admin dashboard (web pages + API)

All built within the same ASP.NET Core project, sharing the same Pizza model, validation rules, and business logic.

---

## Key Benefits

### 1. Simple Serialization

ASP.NET Core was designed for modern web experiences:
- **Automatic JSON serialization**: Endpoints automatically convert your classes to properly formatted JSON
- **No special configuration required**: Works out of the box
- **Customizable**: Adjust serialization for endpoints with unique requirements

**Example:**
```csharp
[HttpGet]
public ActionResult<IEnumerable<Pizza>> GetAll()
{
    return pizzas; // Automatically serialized to JSON
}
```

### 2. Authentication and Authorization

Built-in security features include:
- **JWT Support**: Industry-standard JSON Web Tokens (JWTs) for secure authentication
- **Policy-based authorization**: Define powerful access-control rules in code
- **Flexible security models**: Role-based, claims-based, or custom authorization

**Example:**
```csharp
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    // Only admins can delete
}
```

### 3. Routing Alongside Your Code

ASP.NET Core makes routing intuitive:
- **Inline route definitions**: Define routes and verbs using attributes
- **Automatic parameter binding**: Data from path, query string, and request body automatically bind to method parameters
- **Type-safe routing**: Compile-time checking of route parameters

**Example:**
```csharp
[HttpGet("{id}")]
public ActionResult<Pizza> GetById(int id)
{
    // 'id' automatically bound from route
}

[HttpGet]
public ActionResult<IEnumerable<Pizza>> GetByName([FromQuery] string name)
{
    // 'name' automatically bound from query string
}
```

### 4. HTTPS by Default

HTTPS is crucial for modern, professional web APIs:
- **End-to-end encryption**: Provides privacy for API communications
- **Prevents interception**: Ensures API calls aren't intercepted or altered
- **Built-in support**: ASP.NET Core provides HTTPS out of the box
- **Development certificate**: Automatically generates and imports test certificate for local development
- **Easy debugging**: Run and debug securely before publishing

**Security Benefits:**
- Protects sensitive data in transit
- Builds trust with API consumers
- Required for many modern authentication mechanisms
- Compliance with security standards

---

## Getting Started

### Prerequisites

- .NET 10 SDK installed
- Visual Studio 2025, Visual Studio Code, or any code editor
- Basic understanding of C# and HTTP concepts

### Create Your First API

```bash
# Create a new Web API project
dotnet new webapi -n PizzaApi

# Navigate to project folder
cd PizzaApi

# Run the application
dotnet run
```

### Basic API Controller Example

```csharp
using Microsoft.AspNetCore.Mvc;

namespace PizzaApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class PizzasController : ControllerBase
{
    private static List<Pizza> pizzas = new()
    {
        new Pizza { Id = 1, Name = "Margherita", Price = 9.99M },
        new Pizza { Id = 2, Name = "Pepperoni", Price = 11.99M }
    };

    // GET: api/pizzas
    [HttpGet]
    public ActionResult<IEnumerable<Pizza>> GetAll()
    {
        return pizzas;
    }

    // GET: api/pizzas/1
    [HttpGet("{id}")]
    public ActionResult<Pizza> GetById(int id)
    {
        var pizza = pizzas.FirstOrDefault(p => p.Id == id);
        if (pizza == null)
            return NotFound();
        
        return pizza;
    }

    // POST: api/pizzas
    [HttpPost]
    public ActionResult<Pizza> Create(Pizza pizza)
    {
        pizza.Id = pizzas.Max(p => p.Id) + 1;
        pizzas.Add(pizza);
        return CreatedAtAction(nameof(GetById), new { id = pizza.Id }, pizza);
    }

    // PUT: api/pizzas/1
    [HttpPut("{id}")]
    public IActionResult Update(int id, Pizza pizza)
    {
        var existing = pizzas.FirstOrDefault(p => p.Id == id);
        if (existing == null)
            return NotFound();

        existing.Name = pizza.Name;
        existing.Price = pizza.Price;
        return NoContent();
    }

    // DELETE: api/pizzas/1
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        var pizza = pizzas.FirstOrDefault(p => p.Id == id);
        if (pizza == null)
            return NotFound();

        pizzas.Remove(pizza);
        return NoContent();
    }
}

public class Pizza
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

### Test Your API

Once running, you can test your API using:
- **Swagger UI**: Navigate to `https://localhost:[port]/swagger`
- **Postman**: Popular API testing tool
- **cURL**: Command-line testing
- **Browser**: For GET requests

---

## Best Practices

### 1. Use Proper HTTP Status Codes

- **200 OK**: Successful GET, PUT, PATCH
- **201 Created**: Successful POST
- **204 No Content**: Successful DELETE or PUT with no response body
- **400 Bad Request**: Invalid client request
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Authenticated but not authorized
- **404 Not Found**: Resource doesn't exist
- **500 Internal Server Error**: Server-side error

### 2. Version Your APIs

```csharp
[Route("api/v1/[controller]")]
public class PizzasController : ControllerBase
{
    // Version 1 implementation
}
```

### 3. Use DTOs (Data Transfer Objects)

Separate your API models from your database entities:
```csharp
public class PizzaDTO
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

### 4. Implement Proper Error Handling

```csharp
[HttpGet("{id}")]
public ActionResult<Pizza> GetById(int id)
{
    try
    {
        var pizza = pizzas.FirstOrDefault(p => p.Id == id);
        if (pizza == null)
            return NotFound(new { message = "Pizza not found" });
        
        return pizza;
    }
    catch (Exception ex)
    {
        return StatusCode(500, new { message = "Internal server error" });
    }
}
```

### 5. Add API Documentation

Use Swagger/OpenAPI for automatic documentation:
```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

### 6. Implement Validation

```csharp
public class Pizza
{
    public int Id { get; set; }
    
    [Required]
    [StringLength(100)]
    public string Name { get; set; }
    
    [Range(0.01, 999.99)]
    public decimal Price { get; set; }
}
```

---

## Summary

REST APIs in ASP.NET Core provide a powerful, flexible way to build web services that can serve a wide range of clients. The framework's built-in features for serialization, authentication, routing, and HTTPS make it an excellent choice for building modern, secure APIs.

**Key Takeaways:**
- REST uses standard HTTP verbs for intuitive API design
- ASP.NET Core provides a unified framework for web and API development
- Built-in features handle common concerns like serialization, security, and routing
- HTTPS support ensures secure communication by default
- Simple to get started, powerful enough for enterprise applications

---

## Additional Resources

- **Official Documentation**: https://learn.microsoft.com/aspnet/core/web-api
- **REST API Tutorial**: https://learn.microsoft.com/training/modules/build-web-api-aspnet-core
- **ASP.NET Core Fundamentals**: https://learn.microsoft.com/aspnet/core/fundamentals

**Happy API Building! 🚀**