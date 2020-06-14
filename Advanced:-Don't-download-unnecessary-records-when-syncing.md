When a client syncs changes to the server, the server marks these records as "changed" by setting the ServerUpdatedAt field, so that clients, that perform an incremental sync only download records changed since the last sync.

However, when the client which just pushed those changes does not need to download this records, because it already has the latest version in the local storage.

Therefore which every sync a "InstallationId" can be passed to the server, the server then only returns records that where changed by a different InstallationId.

The InstallationId has to be unique "per installation", that means every time the app is installed a unique guid should be created and persisted in the local storage.
We cannot use the user id for this, as one user could possibly install the same app on multiple devices and have different local caches on each device.

## Setup the InstallationId on the client
Simply pass the InstallationId to the NubeClient on creation:
```C#
_nubeClient = new NubeClient(_dataStore, configuration, installationId: "<your-unique-id>");
```

## Setup the InstallationId on the server
The server has to store the InstallationId for every operation it processes:
```C#
[HttpPost]
        public async Task<IActionResult> PostOperationsAsync(List<NubeOperation> operations)
        {
            HttpContext.VerifyUserHasAnyAcceptedScope(_authentication.ScopeRequiredByApi);
            var userId = _authentication.GetUserIdentifier(User);
            var installationId = Request.GetInstallationId();

            using Microsoft.EntityFrameworkCore.Storage.IDbContextTransaction transaction = _context.Database.BeginTransaction();

            try
            {
                operations.ForEach(o =>
                {
                    o.UserId = userId;
                    o.InstallationId = installationId;
                });

                await _operationService.ProcessOperationsAsync(_context, operations);
                transaction.Commit();
            }
            catch (Exception ex)
            {
                while (ex.InnerException != null)
                {
                    ex = ex.InnerException;
                }

                return BadRequest(ex.Message);
            }

            await _hubContext.Clients.All.SendAsync("Update", "user", "message");
            return Ok();
        }
```

When querying the database on GET requests the NubeOperationService can be utilized to filter the records before they are returned to the client:
```C#
[HttpGet]
public async Task<ActionResult<IEnumerable<Customer>>> GetItems(DateTimeOffset? laterThan)
{
    HttpContext.VerifyUserHasAnyAcceptedScope(_authentication.ScopeRequiredByApi);
    var userId = _authentication.GetUserIdentifier(User);
    var installationId = Request.GetInstallationId();

    string tableName = typeof(Customer).Name;

    if (laterThan.HasValue)
    {
        var allItems = await _context.Customers.Where(
            i => i.UserId == userId &&
            i.ServerUpdatedAt >= laterThan).ToListAsync();
        return allItems.Where(
            i => _operationService.LastChangedByOthers(_context, tableName, i.Id, installationId, laterThan.Value)).ToList();
    }
    else
    {
        return await _context.Customers.Where(i => i.UserId == userId).ToListAsync();
    }
}
```
