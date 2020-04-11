# Lab 1

## Simple Factory Pattern 

 
```c#
// Design Pattern : Simple factory 
public static class SimpleFactory
{
    public static CustomerBase Create(string CustType)
    {
        if (CustType=="Customer")
        {
           return new Customer();
        }
        else
        {
           return new Lead();
        }
    }
}
```

## RIP (Replace If with Polymorphism) Pattern 

Replacing if condition 
```c#
    // Design Pattern : Simple factory 
    public static class SimpleFactory
    {
        private static Dictionary<string, CustomerBase> customers = new Dictionary<string, CustomerBase>();

        static SimpleFactory()
        {
            customers.Add("Customer", new Customer());
            customers.Add("Lead Customer", new Lead());
        }

        public static CustomerBase Create(string CustType)
        {
            // Design Pattern : RIP Pattern
            return customers[CustType];
        }
    }
```

## Lazy loading

on demand loading 

```c#
    // Design Pattern : Simple factory
    public static class SimpleFactory
    {
        private static Dictionary<string, CustomerBase> customers = new Dictionary<string, CustomerBase>();

        public static CustomerBase Create(string CustType)
        {
            if (customers.Count == 0)
            {
                customers.Add("Customer", new Customer());
                customers.Add("Lead Customer", new Lead());
            }
            // Design Pattern : RIP Pattern
            return customers[CustType];
        }
    }
```

## Lazy loading with Lazy keyword

on demand loading with lazy keyword

```c#
    // Design Pattern : Simple factory
    public static class SimpleFactory
    {
        private static Lazy<Dictionary<string, CustomerBase>> customers = null;

        static SimpleFactory()
        {
            customers = new Lazy<Dictionary<string, CustomerBase>>(() => LoadCustomer());
        }

        private static Dictionary<string, CustomerBase> LoadCustomer()
        {
            Dictionary<string, CustomerBase> temp = new Dictionary<string, CustomerBase>();

            temp.Add("Customer", new Customer());
            temp.Add("Lead Customer", new Lead());

            return temp;
        }

        public static CustomerBase Create(string CustType)
        {

            // Design Pattern : RIP Pattern
            return customers.Value[CustType];
        }
    }
```
