From past pages you should have seen that all operations (add, edit, delete) returns object `OperationResult`.
It has two field: `bool Success` and `string Message`. It uses in predefined functions in JqGrid. And this object has implicit conversion from bool. It returns this object with Success as bool value and empty message.

After operation completed `JqGridResult` can returns JSON object of `OperationResult` or simple status code response (except success add operation, it always returns JSON response, that contains the row id).

First we must enable JSON response for operations:
```csharp
public ActionResult Grid()
{
    SomeEfDbContext ctx = new SomeEfDbContext();
    //For example now using Repository based on Enitity Framework
    SharpRepository.EfRepository<Order> repository = new EfRepository<Order>(ctx);
    return new JqGridResult<OrderRow,Order>(repository)
    {
        EnableAddJsonResponse = true,
        EnableEditJsonResponse = true,
        EnableDeleteJsonResponse = true,
        //also we can change default error messages:
        AddErrorMessage = "Add failed",
        EditErrorMessage = "Edit failed",
    	DeleteErrorMessage = "Delete failed"
    };
}
```
When JSON response is enabled, `JqGridResult` will be always return JSON response with status code 200.

Simple JqGrid has predefined JavaScript functions for automaticaly process JSON result.

To generate this functions use this extension methods in html section `<script>`:


```razor
<script>
    //Generates after submit function for form editing
    @grid.GetJavaScriptFormAfterSubmitFunction()

    //Generates success and after save functions for inline editing
    @grid.GetJavaScriptInlineFunctions()
</script>
```

This methods use Id of Grid to generate names. Also you can specify `prefix` parameter to generate another functions for current grid.
Also this methods acceps names of custom functions. Custom functions invokes before end of function. Original parameters are passed to custom fuctions and additional parameter result of extention fuction. If custom function returns a value, that value will pass to return of extension function.

After generation function we have to set up grid to use this function. For using function we have to use extension methods on `JqGridHelper` object.

```csharp
//Sets the AfterSubmit function for operations
//Use after adding Navigator
public static JqGridHelper<T> UseFormEditingScripts<T>(
    this JqGridHelper<T> helper, //JqGridHelper object
    bool add = true, //Set AfterSubmit function for add operation, needs to be seted AddActionOptions in navigator
    string addPrefix = "", 
    bool edit = true, //Set AfterSubmit function for edit operation, needs to be seted edit action options in navigator
    string editPrefix = "", 
    bool delete = true, //Set AfterSubmit function for delete operation, needs to be seted delete action options in navigator
    string deletePrefix = "")
    
//Sets AfterSave and SuccessFunc functions for operations
//Use after adding Inline Navigator
public static JqGridHelper<T> UseInlineEditingScripts<T>(
    this JqGridHelper<T> helper, //JqGridHelper object
    bool add = true, //Sets AfterSave and SuccessFunc functions for add operation
    string addPrefix = "", 
    bool edit = true, //Sets AfterSave and SuccessFunc functions for edit operation
    string editPrefix = "")
```

Example 1. Simple
```razor
@{
    JqGridHelper<OrderRow> grid = new JqGridHelper<OrderRow>(new JqGridOptions("Grid") {
        ...
    })
    .Navigator(new JqGridNavigatorOptions(),
        addActionOptions: new JqGridNavigatorEditActionOptions(),
        editActionOption: new JqGridNavigatorEditActionOptions(),
        deleteActionOptions: new JqGridNavigatorDeleteActionOptions())
    .UseFormEditingScripts()
    .InlineNavigator()
    .UseInlineEditingScripts();
}

@grid.GetHtml()

<script>
     @grid.GetJavaScriptFormAfterSubmitFunction()

     @grid.GetJavaScriptInlineFunctions()

     $(() => {
         @grid.GetJavaScript()
     });
</script>
```

Example 2. Use custom functions and prefixes.
```razor
@{
    JqGridHelper<OrderRow> grid = new JqGridHelper<OrderRow>(new JqGridOptions("Grid") {
        ...
    })
    .Navigator(new JqGridNavigatorOptions(),
        addActionOptions: new JqGridNavigatorEditActionOptions(),
        editActionOption: new JqGridNavigatorEditActionOptions(),
        deleteActionOptions: new JqGridNavigatorDeleteActionOptions())
    .UseFormEditingScripts()
    .InlineNavigator()
    .UseInlineEditingScripts(addPrefix: "add");
}

@grid.GetHtml()

<script>
    function myAfterSubmitFunc(response, postdata, oper, result) {
        if (result[0] && !someCheck(response))
            result[0] = false;
        return result;
    }

    @grid.GetJavaScriptFormAfterSubmitFunction(customAfterSubmitFunction: "myAfterSubmitFunc")

    function myAfterSaveForAddOperation(rowid,response) {
        someMagic();
    }
    
    @grid.GetJavaScriptInlineFunctions(prefix: "add", customFunctionAfterSave: "myAfterSaveForAddOperation")

    @grid.GetJavaScriptInlineFunctions()

    $(() => {
        @grid.GetJavaScript()
    });
</script>
```

In form operation we want to do some response check and turn result to false if even server returns true. We sets name of our custom function as parameter for `GetJavaScriptFormAfterSubmitFunction`.

In inline add operation we want to do some action, but this operation not to be done in inline edit operations. So we generate separate functions for add and edit operation using prefixes. First invoke `GetJavaScriptInlineFunctions` with prefix "add" generate functions with names that contains prefix. Secont invoke generate functions without prefix. In `UseInlineEditingScripts` we sets parameter `addPrefix` that indicate that JqGrid must use functions with prefix for add operations. For edit operations will be used functions without prefix.