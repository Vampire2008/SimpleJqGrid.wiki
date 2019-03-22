Simple JqGrid using for repositoty interface `SharpRepository.IRepository<T,Tkey>` or `SharpRepository.IRepository<T>` (this is `SharpRepository.IRepository<T,int>`).

# Data model
For example we will use this class as data model:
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
    }
```

