When the server is processing operations posted from the client the database table has to be resolved at runtime using reflection, which impacts performance.
When a new record has to be created this is also done via reflection.

To avoid this all database tables can be registered at the creation of the OperationService, so no more reflection is involved when creating new items or finding the Type of the operations.

This should speed up operation processing.

```C#
public void ConfigureServices(IServiceCollection services)
{
    ...
    
    services.AddSingleton<IOperationService>(s => new OperationService(typeof(TodoItem)));
    
    ...
}