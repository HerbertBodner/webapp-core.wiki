
2017-08-21:
* Follow up from last time (create tasks)
  * Mismatches with Namespaces
  * Locking of dictionary (or ConcurrentDictionary)
  * Transactions: expose nested transactions via UoW (check internet)
  * CI tool: we can use "AppVeyor" to do builds; create NuGet packages is easier (Yury)
  * Add all Repository classes to the IoC container
  * Remove the WacDbContext class
  * Code coverage tracking (investigation task)
  * Meeting notes in Google doc
* BaseControllers for WebApi (Listing and Editing)
* Unit tests
* ErrorHandling in WebApi
* Enable Logging in the framework
* Different Middlewares for Asp.Net Core applications 
* Template management

2017-08-14:
* Naming conventions in the code
  * We are going to use a prefix for each of our class names so the user can distinguish our classes from his own
  * Jacek is going to think of a new name, as he doesn't like the name webapp-core
* Using IDbContext and IDbContextFactory
  * Implement following classes (create interfaces in contracts assembly): 
    * IWacDbContext and WacDbContext
    * IWacTransaction and WacTransaction
    * IWaUnitOfWork and WacUnitOfWork<TDbContext> where TDbContext : IWacDbContext, new()
    * IWacRepository and WacRepository<TEntity> where TEntity : object
  * To investigate: try to use ActivatorUtilities.Instance() to create new instance of DbContext providing constructor parameters
  * 
* .Net Core version -> 2.0 came out now
* Using containers
* ToDos
  * Herbert: Split big PR in 2 separate ones; Update to 2.0; naming conventions; add build command in .travis.yml
  * Yury: Implement WacDbContext and WacUnitOfWork
  * Rurku: Implement WacTransaction and WacRepository