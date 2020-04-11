# Lab 2

## Simple Factory Pattern using DI Framework

Simple Factory Patten can be automated by usinng DI Frameworks like unity, ninject, windsor, etc

* Install Unity via nuget package manager

```c#
    // Design Pattern : Simple factory 
    public static class SimpleFactory
    {
        private static Lazy<IUnityContainer> customers = null;
        static SimpleFactory()
        {
            customers = new Lazy<IUnityContainer>(() => LoadCustomer());

        }
        private static IUnityContainer LoadCustomer()
        {
            UnityContainer temp = new UnityContainer();
            temp.RegisterType<CustomerBase, Customer>("Customer");
            temp.RegisterType<CustomerBase, Lead>("Lead Customer");
            return temp;
        }

        public static CustomerBase Create(string CustType)
        {
            // Design Pattern : RIP Pattern
            return customers.Value.Resolve<CustomerBase>(CustType);
        }
    }
```
