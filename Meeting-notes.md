

2017-08-14:
* Naming conventions in the code
  * We are going to use a prefix for each of our class names so the user can distinguish our classes from his own
  * Jacek is going to think of a new name, as he doesn't like the name webapp-core
* Using IDbContext and IDbContextFactory
  * Implement following classes (create interfaces in contracts assembly): 
    * IWaDbContext and WaDbContext
    * IWaTransaction and WaTransaction
    * IWaUnitOfWork and WaUnitOfWork<TDbContext> where TDbContext : IWaDbContext, new()
    * IWaRepository and WaRepository<TEntity> where TEntity : object
  * To investigate: try to use ActivatorUtilities.Instance() to create new instance of DbContext providing constructor parameters
  * 
* .Net Core version -> 2.0 came out now
* Using containers
* ToDos
  * Herbert: Split big PR in 2 separate ones; Update to 2.0; naming conventions; add build command in .travis.yml
  * Yury: Implement WaDbContext and 
  * Rurku: Implement WaTransaction and WaRepository