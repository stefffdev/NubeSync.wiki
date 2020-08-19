By default ASP.NET Cpre WebApis only allow requests coming from the same "origin" (that means the same domain). 
When your are debugging a Blazor WebAssembly app local the server has to allow cross-origin requests. For more information on CORS see [https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-3.1](https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-3.1).

1. In the **ConfigureServices** method of the **Startup.cs** file add the following:
```C#
services.AddCors(o => o.AddPolicy("AllowedOrigins", builder =>
{
    builder.AllowAnyOrigin()
           .AllowAnyMethod()
           .AllowAnyHeader();
}));
```

2. In the **Configure** method of the same file add:
```C#
app.UseCors("AllowedOrigins");
```
Mind that this has to be added before **app.UseAuthentication();**!

This allows all calls from all origins.
