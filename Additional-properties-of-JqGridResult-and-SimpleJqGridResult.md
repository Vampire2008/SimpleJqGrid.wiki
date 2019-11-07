`JqGridResult` and `SimpleJqGridResult` object instance has additional properties that can be setted while object creation or after.

### IsPagingEnabled
Type: `bool`

Default: `false`

Enable paggination support.

### IsSortingEnabled
Type: `bool`

Default: `false`

Enable sorting support.

### ParametersNames
Type: `Lib.Web.Mvc.JqGridFork.JqGridParametersNames`

Default: `Lib.Web.Mvc.JqGridFork.JqGridRequest.ParameterNames`

JqGrid parameter names that uses to parse JqGrid request for this controller action. See `prmNames` option of JqGrid.

### JsonReader
Type: `Lib.Web.Mvc.JqGridFork.JqGridJsonReader`

Default: `Lib.Web.Mvc.JqGridFork.JqGridResponse.JsonReader`

JqGrid json reader that used to create response for JqGrid for this controller action. See `jsonReader` option of JqGrid.

### JsonRequestBehavior
Type: `System.Web.Mvc.JsonRequestBehavior`

Default: `System.Web.Mvc.JsonRequestBehavior.DenyGet`

Passed to property `JsonRequestBehavior` of `JsonResult`.