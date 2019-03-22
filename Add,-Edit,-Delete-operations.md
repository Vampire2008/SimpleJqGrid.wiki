From past pages you should have seen that all operations (add, edit, delete) returns object `OperationResult`.
It has three field: `bool Success`, `string Message` and `object rowid`. It used in predefined functions in JqGrid. And this object has implicit conversion from bool. It returns this object with Success as bool value and empty message.
Parameter rowid used in add operation. It contains id of newly created object for rowid in the Grid.

After operation completed `JqGridResult` returns JSON object of `OperationResult`.
Simple JqGrid has predefined JavaScript functions for automaticaly process this result.

For using you must set it name from `JavaScriptExtension` class for AfterSubmit property of each action of navigator that you want to use or for SuccessFunction property of each action of inline navigator and in `<script>` section load it.
```razor
@{
    JqGridHelper<OrderRow> grid = new JqGridHelper<OrderRow>(new JqGridOptions("Grid") {
        ...
    })
    .Navigator(new JqGridNavigatorOptions(),
        addActionOptions: new JqGridNavigatorEditActionOptions { AfterSubmit = JavaScriptExtension.FormAfterSubmitFunction },
        editActionOption: new JqGridNavigatorEditActionOptions { AfterSubmit = JavaScriptExtension.FormAfterSubmitFunction },
        deleteActionOptions: new JqGridNavigatorDeleteActionOptions { AfterSubmit = JavaScriptExtension.FormAfterSubmitFunction })
    .InlineNavigator(new JqGridInlineNavigatorOptions 
    {
        AddActionOption = new JqGridInlineNavigatorAddActionOptions 
        {
             Options = new JqGridInlineNavigatorActionOptions 
             {
                 SuccessFunction = JavaScriptExtension.InlineAfterAddFunction
             }
        },
        //This is for edit
        ActionOptions = new JqGridInlineNavigatorActionOptions 
        {
             SuccessFunction = JavaScriptExtension.FormAfterSubmitFunction
        }
    });
}

@grid.GetHtml()

<script>
     @grid.GetJavaScriptFormAfterSubmitFunction()

     @grid.GetJavaScriptInlineFunctionAfterAdd()

     $(() => {
         @grid.GetJavaScript()
     });
</script>
```

Also when loading JavaScript function you can pass optional pass