In this mode we use two models. One for store data (for example in Entity Framework) and second for displaying row in JqGrid.

First create data model.
```csharp
public class Order
   {
       //Key
       public int Id { get; set; }
       public string Name { get; set; }
       public int Quantity { get; set; }
       public decimal Price { get; set; }
       public bool IsActive { get; set; }
       //Foreign key
       public int ProductId { get; set; }
       public DateTime Date { get; set; }

       //Navigation property
       public Product Product { get; set; }
    }
```

Row model creates on rules of Lib.Web.Mvc.JqGridFork and implements interface `IJqGridRow<TModel,TKey>` or `IJqGridRow<TModel>` (this is `IJqGridRow<TModel,int>`).
Interface have following definition:
```csharp
public interface IJqGridRow<T, TKey>
    where T : class, new()
{
    TKey Id { get; set; }
    void CopyFrom(T source);
    void ApplyTo(T dest);
}
```

Write now row model for owr data model:
```csharp
public class OrderRow : IJqGridRow<Order>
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


        //This method is required for displaying data
        public void CopyFrom(Order source)
        {
            Id = source.Id;
            Name = source.Name;
            Price = source.Price;
            Quantity = source.Quantity;
            ProductId = source.Product.Id;
            Date = source.Date;
        }

        //This method is required for saving data
        public void ApplyTo(Order dest)
        {
            dest.Id = Id;
            dest.Name = Name;
            dest.Price = Price;
            dest.Quantity = Quantity;
            dest.ProductId = ProductId;
            dest.Date = Date;
        }
    }
```

Now we are ready to create action for JqGrid.