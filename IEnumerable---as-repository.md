This mode is similar as repository mode, but it doesn't have default implementation of add, edit and delete operation olny read operation. So if you want some of this operation you have to define them.

Action is similar as for repository mode:
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    return new JqGridResult<OrderRow,Order>(ctx.Orders.ToArray());
}
```
But in this variant only allowed read operation. If you tried for example add you recieve `FunctionMissedException`.

Operation is optional properties of constuctor:
 * Func<TModel, OperationResult> addFunc - set function for add operation
 * Func<TModel, Tkey> getIdFunc - set function for getting Id of row after add operation
 * Func<IEnumerable<TModel>, TKey, TModel> findFunc - required to find original object in collection before edit
 * Func<TModel, OperationResult> editFunc - set function for edit operation
 * Func<TKey, OperationResult> delFunc - set function for delete operation

Example:
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    return new JqGridResult<OrderRow,Order>(ctx.Orders.ToArray(),
        addFunc: o => {
            ctx.Add(o);
            ctx.SaveChanges();
            return true;
        },
        getIdFunc: 0 => o.Id,
        findFunc: (c,k) => c.Single(o => o.Id == k),
        editFunc: o => {
            if (ctx.Entry(o) == EnityState.Detached)
               ctx.Orders.Attach(o);
            ctx.Entry(0).State = EntityState.Modified;
            ctx.SaveChanges();
            return true;
        },
        deleteFunc: k => {
            ctx.Orders.Remove(ctx.Find(k));
            ctx.SaveChanges();
            return true;
        }
    );
}
```

Also constructor have optional parameter `additionalSelector`. It used if you want to filter data before read.
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    return new JqGridResult<OrderRow,Order>(ctx.Orders.ToArray(),
        additionalSelector: o => o.IsActive
    );
}
```