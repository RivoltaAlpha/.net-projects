Why Use ASP.NET Core Web API Controllers for Your Platform?
You get structured routing and clean separation of concerns.
You can easily apply authorization, validation, and filters.
It’s scalable and maintainable — perfect for your creative social platform.
You can expose endpoints that your React frontend will consume via HTTP.

dotnet new webapi --use-controllers -o WriteUpsApi // Create a new web API project and open it in Visual Studio Code.
cd WriteUpsApi
dotnet add package Microsoft.EntityFrameworkCore.InMemory
code .

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package NSwag.AspNetCore
```

A controller is a public class with one or more public methods known as actions. The actions are exposed as HTTP endpoints via routing. So an HTTP GET request to https://localhost:{PORT}/weatherforecast causes the Get() method of the WeatherForecastController class to be executed.

![alt text](architecture.png)

```csharp
[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
```

[ApiController] enables opinionated behaviors that make it easier to build web APIs. Some behaviors include parameter source inference, attribute routing as a requirement, and model validation error-handlingenhancements.

[Route] defines the routing pattern [controller]. The controller's name (case-insensitive, without the Controller suffix) replaces the [controller] token. This controller handles requests to https://localhost:{PORT}/weatherforecast.

Build the web API project
Run the following command to build the app:

```bash
dotnet build
```

The build succeeds with no warnings. If the build fails, check the output for troubleshooting information.