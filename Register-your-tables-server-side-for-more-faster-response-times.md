When the server is processing operations posted from the client the database table has to be resolved at runtime using reflection, which impacts performance.
When a new record has to be created this is also done via reflection.

But all database tables can be registered at creation of the OperationService, so now more reflection is involved when creating new items or finding the Type of the operations.

```C#
public void ConfigureServices(IServiceCollection services)
{
    ...
    
    services.AddSingleton<IOperationService>(s => new OperationService(typeof(TodoItem)));
    
    ...
}