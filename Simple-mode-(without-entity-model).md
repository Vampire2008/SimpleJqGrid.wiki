This mode works like IEnumerabe as repository but required only row model. Row model must implements `ISimpleJqGridRow<TKey>` or `ISimpleJqGridRow` (`Tkey` is `int`) interface.

Example:
```csharp
public class OrderRow : ISimpleJqGridRow
    {
        //This property is required. It will be used as id of row in JqGrid
        //But rendering is not required. So I marked it with this attribute
        [ScaffoldColumn(false)]
        public int Id { get; set; } 

        [JqGridColumnEditable]
        public string Name { get; set; }

        [JqGridColumnFormatter(JqGridColumnPredefinedFormatters.Number, DecimalSeparator = ",")]
        [JqGridColumnEditable]
        [JqGridColumnSearchable(false)]
        public decimal Price { get; set; }

        [JqGridColumnEditable]
        [JqGridColumnSearchable(false)]
        public int Quantity { get; set; }

        [DisplayName("Product")]
        [JqGridColumnEditable(EditType = JqGridColumnEditTypes.Select)]
        [JqGridColumnFormatter(JqGridColumnPredefinedFormatters.Select)]
        [JqGridColumnSearchable(false)]
        public int ProductId { get; set; }

        [JqGridColumnEditable(DateValidation = true, DateFormat = "d.m.Y")]
        [JqGridColumnFormatter(JqGridColumnPredefinedFormatters.Date, OutputFormat = "d.m.Y")]
        [JqGridColumnSearchable(false)]
        public DateTime Date { get; set; }
    }
```

Then make controller action:
```csharp
public ActionResult Grid()
{
    IEnumerable<OrderRow> rows = GetSomeRows();
    return new SimpleJqGridResult<OrderRow>(rows);
}
```

`SimpleJqGridResult` has all parameters for actions except `getIdFunc`. In add operation function recomended set Id property of row model that passed to function for setting row id on grid.
