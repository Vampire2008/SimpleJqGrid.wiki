Simple JqGrid using for repositoty interface `SharpRepository.IRepository<T,Tkey>` or `SharpRepository.IRepository<T>` (this is `SharpRepository.IRepository<T,int>`).

We are using model from [Base configuration page](https://github.com/Vampire2008/SimpleJqGrid/wiki/Base-configuration-for-two-models-mode). So if not read that page do it now.

Simple JqGrid uses custom action result for working with data and generate response for JqGrid.
```csharp
public class JqGridResult<T, TModel, TKey> : ActionResult
    where T : IJqGridRow<TModel, TKey>, new()
    where TModel : class, new()
```
Also it have version where TKey is `int`.
```csharp
public class JqGridResult<T, TModel> : JqGridResult<T, TModel, int>
    where T : IJqGridRow<TModel, int>, new()
    where TModel : class, new()
```

Write now action for JqGrid in controller.
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    //For example now using Repository based on Enitity Framework
    SharpRepository.EfRepository<Order> repository = new EfRepository<Order>(ctx);
    return new JqGridResult<OrderRow,Order>(repository);
}
```

And then set this action for `Url` and `EditUrl` properties in `JqGridOptions`.
```csharp
JqGridHelper<OrderRow> grid = new JqGridHelper<OrderRow>(new JqGridOptions("Grid")
{
   Url = Url.Action("Grid"),
   EditUrl = Url.Action("Grid"),
   ...
});
```

And now JqGrid can load, add, update, delete data.

Constructor required only repository. But it also have optional parameters:
 * Func<TModel, OperationResult> addFunc - set custom function for add operation
 * Func<TModel, TKey> getIdFunc - set custom function for getting Id from data model (it used for returning rowid for added row in add operation)
 * Func<TModel, OperationResult> editFunc - set custom function for edit operation
 * Func<TKey, OperationResult> delFunc - set custom function for delete operation
 * SharpRepository.ISpecification<TModel> specification - used when fetching data from Repository (it can contains for example Include operation or special selector). Please read about it on documentation for SharpRepository.

Example:
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    //For example now using Repository based on Enitity Framework
    SharpRepository.EfRepository<Order> repository = new EfRepository<Order>(ctx);
    specification.FetchStrategy.Include(o => o.Product);
    specification.Predicate = o => o.IsActive;    
    ISpecification<Order> specification = new
    return new JqGridResult<OrderRow,Order>(repository, specification: specification);
}
```