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

## Physical Decoupling of Domain 

Implementing interfacae 

![Lab2](Assets/1.Decoupling.png) 

Replacing CustomrBase to ICustomer

```c#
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
            temp.RegisterType<ICustomer, Customer>("Customer");
            temp.RegisterType<ICustomer, Lead>("Lead Customer");
            return temp;
        }

        public static ICustomer Create(string CustType)
        {
            return customers.Value.Resolve<ICustomer>(CustType);
        }
    }
```

## Strategy Design Pattern

Strategy design pattern which helps to select algorithms on runtime

### Step 1:

Created IValidation

```c#
    public interface ICustomer
    {
        // ...

        //void Validate();
    }

    public interface IValidation<T>
    {
        void Validate(T customer);
    }
```

### Step 2:

Created CustomerValidatin and LeadValidation class

```c#
    public class CustomerValidationAll : IValidation<ICustomer>
    {
        public void Validate(ICustomer customer)
        {
            if (customer.CustomerName.Length == 0)
            {
                throw new Exception("Customer Name is required");
            }
            if (customer.PhoneNumber.Length == 0)
            {
                throw new Exception("Phone number is required");
            }
            if (customer.BillAmount > 0)
            {
                throw new Exception("Bill is required");
            }
            if (customer.BillDate >= DateTime.Now)
            {
                throw new Exception("Bill date  is not proper");
            }
            if (customer.Address.Length == 0)
            {
                throw new Exception("Address is required");
            }
        }
    }

    public class LeadValidation : IValidation<ICustomer>
    {
        public void Validate(ICustomer customer)
        {
            if (customer.CustomerName.Length == 0)
            {
                throw new Exception("Customer Name is required");
            }
            if (customer.PhoneNumber.Length == 0)
            {
                throw new Exception("Phone number is required");
            }
        }
    }
```

### Step 3:

Modified in CustomerBase class

```c#
  public class CustomerBase : ICustomer
    {
        private IValidation<ICustomer> validation = null;
        public CustomerBase(IValidation<ICustomer> obj)
        {
            validation = obj;
        }
        public string CustomerName { get; set; }
        public string PhoneNumber { get; set; }
        public decimal BillAmount { get; set; }
        public DateTime BillDate { get; set; }
        public string Address { get; set; }
        public virtual void Validate()
        {
            // "this" is for passing current object
            validation.Validate(this);
        }
    }

    public class Customer : CustomerBase
    {
        // base is for calling parent class
        public Customer(IValidation<ICustomer> obj): base (obj)
        {

        }
    }

    public class Lead : CustomerBase
    {
        public Lead(IValidation<ICustomer> obj) : base(obj)
        {

        }
    }
```

### Step 4: 

Implement in factory class

```c#
    public static class SimpleFactory
    {
        // ...
        private static IUnityContainer LoadCustomer()
        {
            UnityContainer temp = new UnityContainer();
            temp.RegisterType<ICustomer, Customer>("Customer", 
                new InjectionConstructor(new CustomerValidationAll()));
            temp.RegisterType<ICustomer, Lead>("Lead Customer",
                new InjectionConstructor(new LeadValidation()));
            return temp;
        }
        // ...
    }
```

![Lab2](Assets/2.Validation.png) 