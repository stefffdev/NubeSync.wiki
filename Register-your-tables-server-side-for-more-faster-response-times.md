When the server is processing operations posted from the client the database table has to be resolved at runtime using reflection, which impacts performance.

Therefore all database table types can be registered at startup, so the types can be easily looked up in a dictionary and the assemblies do not have to be queried for a matching type.

```C#
public void ConfigureServices(IServiceCollection services)
{
    ...
    var nubeTableTypes = new Dictionary<string, Type>
    {
        { nameof(TodoItem), typeof(TodoItem) }
    };   
    
    services.AddTransient<IOperationService>(s => new OperationService(nubeTableTypes));
    
    ...
}