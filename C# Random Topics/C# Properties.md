# C# Properties — Complete Notes (Beginner to Advanced)

## 1. Introduction to Properties

### What are Properties in C#?

A **Property** is a member of a class, structure, or interface that provides a controlled mechanism to access (read), modify (write), or retrieve the value of data.

Properties are generally used to expose private fields while maintaining encapsulation and data hiding.

Properties use two special accessors:

- `get` — Retrieves or reads the property value.
- `set` — Assigns or modifies the property value.

### Simple Definition (Interview)

A property in C# is a class member that provides a flexible mechanism to read, write, or compute the value of a private field using getter and setter accessors.

### Why do we need Properties?

Consider an Employee class:

```csharp
class Employee
{
    public int Age;
}
```

Usage:

```csharp
Employee emp = new Employee();

emp.Age = -25;

Console.WriteLine(emp.Age);
```

Output:

```text
-25
```

**Problems:**

1. Anyone can directly modify the field.
2. We cannot validate the assigned value.
3. Invalid data can enter the object.
4. We cannot control how the data is modified.
5. It violates the principle of data hiding.

We need a mechanism through which external classes can access data, but the class itself controls how that data is modified.

**Properties solve this problem.**

---

## 2. Understanding Fields and Properties

### What is a Field?

A field is a variable declared directly inside a class or structure that stores the object's data.

Example:

```csharp
class Employee
{
    private int age;
}
```

Here, `age` is a private field that stores the employee's age.

### What is a Property?

A property provides controlled access to the data stored in a field.

Example:

```csharp
class Employee
{
    private int age;

    public int Age
    {
        get
        {
            return age;
        }

        set
        {
            if (value > 0)
            {
                age = value;
            }
        }
    }
}
```

Here:

- `age` is the field.
- `Age` is the property.
- `get` retrieves the field value.
- `set` modifies the field value.
- `value` represents the incoming assigned value.

### Difference Between Field and Property

| Field | Property |
|---|---|
| Stores data directly | Provides controlled access to data |
| Can be public or private | Can have different accessor accessibility |
| Cannot contain custom getter/setter logic | Can contain validation and custom logic |
| Accessed directly | Accessed through get/set accessors |
| Does not support accessor modifiers | Supports accessor modifiers |
| Example: `private int age;` | Example: `public int Age { get; set; }` |

**Important:** A property is not necessarily backed by a field. It can also calculate and return a value.

---

## 3. Property Syntax and Components

General syntax:

```csharp
access_modifier data_type PropertyName
{
    get
    {
        // Return the value
    }

    set
    {
        // Assign the value
    }
}
```

Example:

```csharp
private int age;

public int Age
{
    get
    {
        return age;
    }

    set
    {
        age = value;
    }
}
```

Understanding the components:

| Component | Meaning |
|---|---|
| `public` | Property accessibility |
| `int` | Property data type |
| `Age` | Property name |
| `get` | Read accessor |
| `set` | Write accessor |
| `value` | Incoming assigned value |
| `return` | Returns the stored value |

### Property Naming Convention

Properties conventionally follow PascalCase.

```csharp
public string FirstName { get; set; }

public double AccountBalance { get; set; }
```

Fields conventionally use camelCase.

```csharp
private string firstName;

private double accountBalance;
```

---

## 4. Understanding Get Accessor

### What is get?

The `get` accessor is used to retrieve or read the value of a property.

Example:

```csharp
class Employee
{
    private int age = 25;

    public int Age
    {
        get
        {
            return age;
        }
    }
}
```

Usage:

```csharp
Employee emp = new Employee();

Console.WriteLine(emp.Age);
```

Output:

```text
25
```

### Internal Execution

When we write:

```csharp
Console.WriteLine(emp.Age);
```

Execution:

1. The `Age` property is accessed.
2. The compiler invokes the getter.
3. The getter executes.
4. `return age` returns the field value.
5. The returned value is printed.

### Important Points

- `get` is used for reading.
- It can return a value.
- Its return type must match the property's type.
- A property can have only a getter.
- A getter can contain custom logic.

---

## 5. Understanding Set Accessor

### What is set?

The `set` accessor is used to assign or modify a property's value.

Example:

```csharp
class Employee
{
    private int age;

    public int Age
    {
        get
        {
            return age;
        }

        set
        {
            age = value;
        }
    }
}
```

Usage:

```csharp
Employee emp = new Employee();

emp.Age = 25;
```

### What is the value keyword?

`value` is a contextual keyword available inside a setter. It represents the value assigned to the property.

For example:

```csharp
emp.Age = 25;
```

Conceptually, the setter receives:

```csharp
value = 25;
age = value;
```

The actual implementation is compiler-generated accessor behavior, not a separate variable declaration written by us.

### Execution Flow

1. `emp.Age = 25` is executed.
2. The setter is invoked.
3. `value` receives 25.
4. The statement `age = value` executes.
5. The field stores 25.

### Important Points

- `set` is used for writing.
- It does not have an explicit return type.
- `value` represents the assigned value.
- A setter can contain validation logic.
- A property can have only a setter, although write-only properties are uncommon.

---

## 6. Property with Validation Logic

One of the biggest advantages of properties is that we can validate data before storing it.

Example:

```csharp
class Employee
{
    private int age;

    public int Age
    {
        get
        {
            return age;
        }

        set
        {
            if (value >= 18 && value <= 60)
            {
                age = value;
            }
            else
            {
                Console.WriteLine("Invalid Age");
            }
        }
    }
}
```

Usage:

```csharp
Employee emp = new Employee();

emp.Age = 25;
Console.WriteLine(emp.Age);

emp.Age = 10;
Console.WriteLine(emp.Age);
```

Output:

```text
25
Invalid Age
25
```

Explanation:

- First assignment: 25 passes validation.
- Second assignment: 10 fails validation.
- The previous valid value remains unchanged.

**Important:** Properties allow us to enforce business rules when data is assigned.

---

## 7. Types of Properties in C#

C# supports different property implementations depending on the requirements.

### 7.1 Read-Write Property

A property containing both `get` and `set` accessors.

Example:

```csharp
class Employee
{
    private string name;

    public string Name
    {
        get
        {
            return name;
        }

        set
        {
            name = value;
        }
    }
}
```

Usage:

```csharp
Employee emp = new Employee();

emp.Name = "Rahul";

Console.WriteLine(emp.Name);
```

Both reading and writing are allowed.

### 7.2 Read-Only Property

A property containing only a getter.

Example:

```csharp
class Employee
{
    private int employeeId = 101;

    public int EmployeeId
    {
        get
        {
            return employeeId;
        }
    }
}
```

Usage:

```csharp
Employee emp = new Employee();

Console.WriteLine(emp.EmployeeId);

// Not allowed:
// emp.EmployeeId = 102;
```

**Purpose:** Allows external classes to read the data but prevents assignment through the property.

### 7.3 Write-Only Property

A property containing only a setter.

Example:

```csharp
class User
{
    private string password;

    public string Password
    {
        set
        {
            password = value;
        }
    }
}
```

Usage:

```csharp
User user = new User();

user.Password = "abc123";

// Not allowed:
// Console.WriteLine(user.Password);
```

**Note:** Write-only properties are uncommon. For sensitive operations, methods are often preferable.

### 7.4 Auto-Implemented Properties

An auto-implemented property is a property where we do not explicitly declare a backing field or write getter/setter implementation.

The compiler automatically generates a hidden backing field.

Example:

```csharp
class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public double Salary { get; set; }
}
```

Usage:

```csharp
Employee emp = new Employee();

emp.Id = 101;
emp.Name = "Rahul";
emp.Salary = 50000;

Console.WriteLine(emp.Name);
```

This is equivalent in purpose to a conventional property with a backing field and simple getter/setter logic.

**Advantages:**

1. Less code.
2. Easy to read.
3. No need to declare a backing field manually.
4. Useful when no additional validation is required.

### 7.5 Auto-Implemented Property with Private Setter

Example:

```csharp
class Employee
{
    public int EmployeeId { get; private set; }

    public string Name { get; private set; }

    public double Salary { get; private set; }
}
```

Understanding:

- `public get`: Accessible from outside the class.
- `private set`: Accessible only within the containing class.
- Compiler generates hidden backing fields.

Usage:

```csharp
Employee emp = new Employee();

// Reading is allowed
Console.WriteLine(emp.Name);

// Direct modification is not allowed
// emp.Name = "Rahul";
```

We can assign these properties through a constructor or a method inside the Employee class.

Example:

```csharp
class Employee
{
    public int EmployeeId { get; private set; }

    public string Name { get; private set; }

    public Employee(int id, string name)
    {
        EmployeeId = id;
        Name = name;
    }

    public void UpdateName(string newName)
    {
        Name = newName;
    }
}
```

Usage:

```csharp
Employee emp = new Employee(101, "Rahul");

emp.UpdateName("Amit");

Console.WriteLine(emp.Name);
```

### 7.6 Private Getter

We can also restrict the getter.

Example:

```csharp
class Employee
{
    public string Name { private get; set; }
}
```

Here, the setter is public, but the getter is private.

This is valid C#, but it is less common than a public getter with a private setter.

### 7.7 Init-Only Properties

C# introduced the `init` accessor in C# 9.

It allows a property to be assigned during object initialization, but prevents ordinary reassignment after initialization.

Example:

```csharp
class Employee
{
    public int Id { get; init; }

    public string Name { get; init; }
}
```

Usage:

```csharp
Employee emp = new Employee
{
    Id = 101,
    Name = "Rahul"
};

// Not allowed after initialization:
// emp.Name = "Amit";
```

**Use case:** Objects whose values should be established during creation and remain unchanged through ordinary assignment.

---

## 8. Public Set vs Private Set

This is an important concept in C# interviews.

### Public Setter

```csharp
public string Name { get; set; }
```

Anyone who can access the property can read and modify it.

```csharp
emp.Name = "Rahul";
```

Allowed.

### Private Setter

```csharp
public string Name { get; private set; }
```

Anyone can read it, but only code within the containing class can modify it.

```csharp
Console.WriteLine(emp.Name); // Allowed

// emp.Name = "Rahul";       // Not allowed
```

However, the containing class can assign it through its constructor or methods.

### Comparison

| Operation | Public set | Private set |
|---|---|---|
| Read outside class | Yes | Yes |
| Write outside class | Yes | No |
| Read inside class | Yes | Yes |
| Write inside class | Yes | Yes |

### When should we use private set?

Use it when:

1. Data should be readable externally.
2. External code should not directly modify it.
3. Changes should happen through controlled methods.
4. The class needs to maintain business rules.

Examples:

- AccountNumber
- EmployeeId
- OrderStatus
- AccountBalance
- RegistrationDate

---

## 9. Access Modifiers on Properties

Properties support access modifiers such as:

- public
- private
- protected
- internal
- protected internal
- private protected

We can also specify different accessibility for an accessor, provided the accessor is more restrictive than the property's declared accessibility.

Example:

```csharp
class Employee
{
    public string Name { get; private set; }

    public double Salary { get; protected set; }
}
```

### Important Rules

1. A property can have a declared accessibility.
2. An individual accessor can have a more restrictive accessibility.
3. Only one accessor can have an explicit accessor accessibility modifier.
4. An accessor cannot be more accessible than its property.
5. An accessor modifier cannot be used on an interface property in the same way as a normal class property.

---

## 10. Properties and Constructors

A constructor is commonly used to initialize properties when an object is created.

Example:

```csharp
class Employee
{
    public int Id { get; private set; }

    public string Name { get; private set; }

    public double Salary { get; private set; }

    public Employee(int id, string name, double salary)
    {
        Id = id;
        Name = name;
        Salary = salary;
    }
}
```

Usage:

```csharp
Employee emp = new Employee(101, "Rahul", 50000);
```

Even though the setters are private, the constructor can assign values because it belongs to the Employee class.

**Important:** A constructor is one of the common ways to initialize properties with private setters.

---

## 11. Properties and Object Initializers

An object initializer allows us to initialize accessible properties while creating an object.

Example:

```csharp
class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public double Salary { get; set; }
}
```

Usage:

```csharp
Employee emp = new Employee
{
    Id = 101,
    Name = "Rahul",
    Salary = 50000
};
```

Object initializers use property setters.

### What if we use private set?

```csharp
class Employee
{
    public int Id { get; private set; }

    public string Name { get; private set; }
}
```

External code cannot use an ordinary object initializer to assign these properties because their setters are private.

However, a constructor can initialize them.

With `init`, external object initialization is allowed:

```csharp
class Employee
{
    public int Id { get; init; }

    public string Name { get; init; }
}
```

Usage:

```csharp
Employee emp = new Employee
{
    Id = 101,
    Name = "Rahul"
};
```

---

## 12. Computed Properties

A computed property calculates and returns a value instead of simply returning a stored field.

Example:

```csharp
class Rectangle
{
    public double Length { get; set; }

    public double Width { get; set; }

    public double Area
    {
        get
        {
            return Length * Width;
        }
    }
}
```

Usage:

```csharp
Rectangle rect = new Rectangle();

rect.Length = 10;
rect.Width = 5;

Console.WriteLine(rect.Area);
```

Output:

```text
50
```

Here:

- Length is stored.
- Width is stored.
- Area is calculated whenever accessed.
- We do not need a separate field for Area.

### Expression-Bodied Property

We can write the same property in a shorter form:

```csharp
public double Area => Length * Width;
```

This is an expression-bodied, getter-only property.

**Use case:** FullName, Age calculated from DateOfBirth, Area, TotalPrice, etc.

---

## 13. Properties vs Methods

Properties and methods are both members of a class, but they serve different purposes.

| Property | Method |
|---|---|
| Represents an object's data or attribute | Represents an operation or behaviour |
| Accessed like a variable | Called using parentheses |
| Uses get/set accessors | Uses method body |
| Usually used for simple access or calculation | Used for operations and actions |
| Example: `emp.Name` | Example: `emp.UpdateSalary(50000)` |

Example:

```csharp
class Employee
{
    public string Name { get; set; }

    public void UpdateName(string newName)
    {
        Name = newName;
    }
}
```

Usage:

```csharp
emp.Name = "Rahul";

emp.UpdateName("Amit");
```

**Remember:**

- Property = Represents or exposes data.
- Method = Performs an action.

---

## 14. Real-World Example: Bank Account

This example combines:

1. Auto-implemented properties.
2. Private setters.
3. Constructor initialization.
4. Encapsulation.
5. Data validation.
6. Deposit and withdrawal operations.

### Complete Code

```csharp
using System;

class BankAccount
{
    // Properties
    public int AccountNumber { get; private set; }

    public string AccountHolder { get; private set; }

    public decimal Balance { get; private set; }

    // Constructor
    public BankAccount(
        int accountNumber,
        string accountHolder,
        decimal initialBalance)
    {
        if (accountNumber <= 0)
            throw new ArgumentException("Invalid account number");

        if (string.IsNullOrWhiteSpace(accountHolder))
            throw new ArgumentException("Invalid account holder");

        if (initialBalance < 0)
            throw new ArgumentException("Invalid initial balance");

        AccountNumber = accountNumber;
        AccountHolder = accountHolder;
        Balance = initialBalance;
    }

    // Deposit
    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Invalid deposit amount");
            return;
        }

        Balance += amount;

        Console.WriteLine($"Deposited: {amount}");
    }

    // Withdraw
    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Invalid withdrawal amount");
            return;
        }

        if (amount > Balance)
        {
            Console.WriteLine("Insufficient balance");
            return;
        }

        Balance -= amount;

        Console.WriteLine($"Withdrawn: {amount}");
    }

    // Display
    public void DisplayDetails()
    {
        Console.WriteLine($"Account Number: {AccountNumber}");
        Console.WriteLine($"Account Holder: {AccountHolder}");
        Console.WriteLine($"Balance: {Balance}");
    }
}

class Program
{
    static void Main()
    {
        BankAccount account =
            new BankAccount(101, "Rahul", 10000m);

        Console.WriteLine("Initial Details:");

        account.DisplayDetails();

        Console.WriteLine("\nDeposit:");

        account.Deposit(5000m);

        Console.WriteLine("\nWithdraw:");

        account.Withdraw(2000m);

        Console.WriteLine("\nFinal Details:");

        account.DisplayDetails();

        // Not allowed:
        // account.Balance = 100000m;
        // account.AccountNumber = 102;
        // account.AccountHolder = "Amit";
    }
}
```

### Expected Output

```text
Initial Details:
Account Number: 101
Account Holder: Rahul
Balance: 10000

Deposit:
Deposited: 5000

Withdraw:
Withdrawn: 2000

Final Details:
Account Number: 101
Account Holder: Rahul
Balance: 13000
```

### Understanding the Design

```csharp
public int AccountNumber { get; private set; }

public string AccountHolder { get; private set; }

public decimal Balance { get; private set; }
```

Why use these properties?

**AccountNumber:**
- Public getter allows reading.
- Private setter prevents external modification.
- Initialized through constructor.

**AccountHolder:**
- Public getter allows reading.
- Private setter restricts direct modification.
- Changes can be introduced through controlled class methods if required.

**Balance:**
- Public getter allows reading.
- Private setter prevents arbitrary external modification.
- Deposit and Withdraw methods control balance changes.

### Why use decimal instead of double for money?

`decimal` is generally preferred for financial calculations because it represents decimal fractions more appropriately than binary floating-point types such as `double`.

For example:

```csharp
decimal balance = 10000m;
decimal deposit = 500m;

balance += deposit;
```

The `m` suffix indicates a decimal literal.

---

## 15. Properties and Encapsulation

### What is Encapsulation?

Encapsulation is an OOP principle that combines data and the methods that operate on that data into a single unit (class), while controlling access to the internal state.

Properties help implement encapsulation.

Example:

```csharp
class Employee
{
    private double salary;

    public double Salary
    {
        get
        {
            return salary;
        }

        private set
        {
            if (value > 0)
                salary = value;
        }
    }

    public void UpdateSalary(double newSalary)
    {
        Salary = newSalary;
    }
}
```

Here:

1. The actual field is private.
2. The property exposes controlled access.
3. The setter is private.
4. The public method provides controlled modification.
5. Validation protects the object's state.

**Important distinction:**

- Data hiding means restricting direct access to internal data.
- Encapsulation means bundling data and related operations while controlling access.
- Properties provide a convenient mechanism for controlled access.

---

## 16. Advanced Concept: Properties Are Not Ordinary Fields

Consider:

```csharp
public string Name { get; set; }
```

This looks similar to a field, but it is not a field.

The C# compiler generates getter and setter methods behind the scenes.

Conceptually, these are represented as:

```csharp
public string get_Name()
{
    return backingField;
}

public void set_Name(string value)
{
    backingField = value;
}
```

This is a conceptual illustration of the generated accessor methods, not the exact compiler-generated source code.

### Important Differences

- A field directly represents a storage location.
- A property represents accessors.
- A property can contain custom logic.
- A property does not necessarily require a backing field.
- A property can calculate its value dynamically.

### Can Properties Be Overridden?

Yes. Properties can be virtual or abstract and can be overridden in derived classes.

Example:

```csharp
class Employee
{
    public virtual string Role
    {
        get { return "Employee"; }
    }
}

class Manager : Employee
{
    public override string Role
    {
        get { return "Manager"; }
    }
}
```

Usage:

```csharp
Employee emp = new Manager();

Console.WriteLine(emp.Role);
```

Output:

```text
Manager
```

### Abstract Properties

An abstract property declares an accessor contract without providing an implementation.

Example:

```csharp
abstract class Shape
{
    public abstract double Area { get; }
}

class Circle : Shape
{
    public double Radius { get; set; }

    public Circle(double radius)
    {
        Radius = radius;
    }

    public override double Area
    {
        get
        {
            return Math.PI * Radius * Radius;
        }
    }
}
```

An abstract property must be implemented by a concrete derived class.

---

## 17. Common Mistakes and Important Rules

### Mistake 1: Accessing a private setter externally

```csharp
public string Name { get; private set; }
```

Incorrect:

```csharp
emp.Name = "Rahul";
```

Reason: The setter is private.

### Mistake 2: Using value outside a setter

```csharp
public int Age { get; set; }
```

`value` is a contextual keyword associated with setter and init accessor implementations. It is not a normal variable available everywhere.

### Mistake 3: Forgetting to return from get

Incorrect:

```csharp
public int Age
{
    get
    {
        age = 25;
    }
}
```

A getter returning `int` must return an integer value on every valid execution path.

Correct:

```csharp
public int Age
{
    get
    {
        return age;
    }
}
```

### Mistake 4: Incorrect accessor accessibility

```csharp
private string Name { public get; set; }
```

This is invalid because an accessor cannot be more accessible than its property.

### Mistake 5: Assuming private set means read-only everywhere

Incorrect understanding:

A private setter does not mean that nobody can modify the property.

Correct understanding:

Only external code is restricted. The containing class can modify it through the private setter.

### Important Rules

1. A property can have `get`, `set`, or both.
2. A property can be read-only or write-only.
3. An auto-property does not require an explicitly declared backing field.
4. The setter receives its incoming value through the contextual keyword `value`.
5. A private setter is accessible inside the containing type.
6. A property can contain validation logic.
7. Properties can be virtual, abstract, and overridden where applicable.
8. Properties can calculate values without storing them.
9. An init-only property is assigned during initialization.
10. Properties are not ordinary fields or ordinary methods.

---

# 18. Interview Preparation — Properties in C#

## Basic Interview Questions

### Q1. What is a property in C#?

A property is a member of a class that provides a controlled way to access or modify data. It uses getter and setter accessors and is commonly used to implement encapsulation and data hiding.

### Q2. Why do we need properties?

Properties allow us to control access to class data, perform validation, restrict modification, and expose data without exposing internal fields directly.

### Q3. What is the difference between get and set?

- `get` retrieves the property value.
- `set` assigns or modifies the property value.
- The setter uses the contextual keyword `value` to receive the incoming value.

### Q4. What is an auto-implemented property?

An auto-implemented property is a property where the compiler automatically generates the backing field and accessor implementation.

Example:

```csharp
public string Name { get; set; }
```

### Q5. What is a backing field?

A backing field is the variable that stores the value associated with a property.

Example:

```csharp
private string name;

public string Name
{
    get { return name; }
    set { name = value; }
}
```

Here, `name` is the backing field.

### Q6. Can we create a property without a backing field?

Yes. We can create computed properties.

Example:

```csharp
public int Total => Price * Quantity;
```

### Q7. Can a property have only get?

Yes. It becomes a getter-only property.

### Q8. Can a property have only set?

Yes. It becomes a setter-only property, although this design is uncommon.

### Q9. What is the difference between public set and private set?

A public setter allows external code to modify the property. A private setter restricts modification to the containing type.

### Q10. Can we assign a property with a private setter inside a constructor?

Yes. A constructor belongs to the containing class and can access its private setter.

### Q11. What is the difference between a field and a property?

A field stores data directly, whereas a property provides controlled access to data through accessor methods.

### Q12. Are properties methods internally?

Properties are special C# members. Their getters and setters are implemented as methods in the compiled representation, but properties are not invoked using ordinary method-call syntax.

### Q13. Can properties contain validation logic?

Yes. Validation can be written inside the setter to prevent invalid values from being stored.

### Q14. What is the difference between private property and public property with private setter?

```csharp
private string Name { get; set; }
```

The property itself is private.

```csharp
public string Name { get; private set; }
```

The property is public, but its setter is private.

### Q15. What is an init-only property?

An init-only property uses the `init` accessor to allow assignment during object initialization while preventing ordinary reassignment afterwards.

---

## Intermediate Interview Questions

### Q16. What happens internally when we access a property?

The compiler invokes the property's getter or setter accessor. The getter returns a value, whereas the setter receives the assigned value and performs its implementation.

### Q17. Can a property have different access modifiers for get and set?

Yes. One accessor can have a more restrictive accessibility than the property.

Example:

```csharp
public string Name { get; private set; }
```

### Q18. Can we override properties?

Yes. Virtual properties can be overridden in derived classes.

### Q19. Can an abstract class contain abstract properties?

Yes. Abstract properties declare accessor contracts that concrete derived classes must implement.

### Q20. Can properties be static?

Yes. Static properties belong to the type rather than individual objects.

Example:

```csharp
class Company
{
    public static string CompanyName { get; set; }
}
```

Usage:

```csharp
Company.CompanyName = "ABC Ltd";

Console.WriteLine(Company.CompanyName);
```

### Q21. Can properties be indexed?

An indexer is a special property-like member that allows an object to be accessed using index notation.

Example:

```csharp
class Collection
{
    private int[] numbers = { 10, 20, 30 };

    public int this[int index]
    {
        get { return numbers[index]; }
        set { numbers[index] = value; }
    }
}
```

Usage:

```csharp
Collection c = new Collection();

Console.WriteLine(c[0]);

c[1] = 50;
```

Output:

```text
10
```

### Q22. What is an expression-bodied property?

It is a concise property syntax using the `=>` operator.

```csharp
public int Square => Number * Number;
```

### Q23. Can a property be virtual?

Yes. A virtual property allows derived classes to override its accessor implementation.

### Q24. Can we use properties in interfaces?

Yes. Interfaces can declare property contracts, which implementing classes must implement.

Example:

```csharp
interface IEmployee
{
    string Name { get; set; }
}
```

### Q25. Why is decimal preferred over double for financial properties?

Decimal represents base-10 fractional values more appropriately for financial calculations, whereas double uses binary floating-point representation and can introduce precision differences.

---

# 19. Practical Coding Interview Questions

### Question 1: Create an Employee class with private setters.

Requirements:
- EmployeeId
- Name
- Salary
- Initialize values through constructor.
- Allow external reading.
- Prevent external modification.

### Question 2: Create a BankAccount class.

Requirements:
- AccountNumber
- AccountHolder
- Balance
- Deposit()
- Withdraw()
- DisplayDetails()
- Use private setters.
- Prevent negative deposits and withdrawals.
- Prevent withdrawal beyond available balance.

### Question 3: Create a Student class.

Requirements:
- Name
- Marks
- Grade
- Marks should be between 0 and 100.
- Grade should be calculated using a computed property.

### Question 4: Create a Rectangle class.

Requirements:
- Length
- Width
- Area
- Perimeter
- Calculate Area and Perimeter using computed properties.

### Question 5: Create a Product class.

Requirements:
- ProductId
- ProductName
- Price
- Quantity
- TotalPrice
- TotalPrice should be calculated automatically.
- Prevent invalid price and quantity values.

---

# 20. Quick Revision Sheet

| Concept | Syntax |
|---|---|
| Read-write property | `public int Age { get; set; }` |
| Read-only property | `public int Age { get; }` |
| Write-only property | `public int Age { set; }` |
| Private setter | `public int Age { get; private set; }` |
| Private getter | `public int Age { private get; set; }` |
| Auto-property | `public string Name { get; set; }` |
| Init property | `public string Name { get; init; }` |
| Computed property | `public int Total => Price * Quantity;` |
| Static property | `public static int Count { get; set; }` |
| Virtual property | `public virtual int Age { get; set; }` |
| Abstract property | `public abstract int Age { get; }` |

## Final Concept Summary

**Field:** Stores actual data.

**Property:** Provides controlled access to data.

**Get:** Reads the property value.

**Set:** Assigns the property value.

**Value:** Represents the incoming value inside a setter.

**Auto-property:** Compiler automatically generates the backing field and accessors.

**Private setter:** Allows reading publicly but restricts writing to the containing type.

**Init:** Allows assignment during object initialization.

**Computed property:** Calculates and returns a value instead of storing it.

**Encapsulation:** Properties help protect internal data and maintain controlled access to an object's state.

### Most Important Interview Statement

Properties in C# provide a controlled interface for accessing an object's data. They help implement encapsulation by allowing developers to expose public getters, restrict setters, perform validation, and maintain the consistency of an object's internal state.

In C#, properties have different variations depending on **when a property can be initialized and whether it can be modified after the object is created.**

For example, consider these two requirements:

1. **Initialize during object creation and modify later.**
2. **Initialize during object creation but never modify afterward.**

C# provides different property variations to handle these requirements.

# **1. All important property variations**

Let's use this class to understand each variation.

```csharp
class Employee
{
    // Properties will be added here
}
```

## **Variation 1:&#x20;**`get; set;`**&#x20;— Read and Write Property**

Object creation + Later modification

```csharp
class Employee
{
    public string Name { get; set; }
}
```

You can initialize the property during object creation using an object initializer.

```csharp
Employee emp = new Employee
{
    Name = "Rahul"
};
```

You can also modify it later.

```csharp
emp.Name = "Amit";

Console.WriteLine(emp.Name); // Amit
```

**Explanation:**

- `get` allows reading the value.
- `set` allows assigning or modifying the value.
- Object initializer can assign the value.
- You can modify the value whenever you have access to the setter.

This is a normal read-write property.

## **Variation 2:&#x20;**`get; init;`**&#x20;— Init-only Property**

Object creation only

```csharp
class Employee
{
    public string Name { get; init; }
}
```

You can initialize it during object creation:

```csharp
Employee emp = new Employee
{
    Name = "Rahul"
};
```

But you cannot modify it afterward:

```csharp
emp.Name = "Amit"; // ERROR
```

**Explanation:**

- `get` allows reading.
- `init` allows assigning during object initialization.
- After initialization is complete, external code cannot assign a new value.

This is useful when you want an object to be configurable when created but prevent its properties from being changed afterward.

## **Variation 3:&#x20;**`get; private set;`**&#x20;— Public Read, Private Write**

Object creation + Internal modification

```csharp
class Employee
{
    public string Name { get; private set; }

    public Employee(string name)
    {
        Name = name;
    }

    public void ChangeName(string name)
    {
        Name = name;
    }
}
```

Usage:

```csharp
Employee emp = new Employee("Rahul");

Console.WriteLine(emp.Name); // Rahul

emp.ChangeName("Amit");      // Allowed

emp.Name = "Raj";            // ERROR
```

**Explanation:**

- Outside the class, you can read the property.
- Outside the class, you cannot directly assign or modify it.
- Inside the class, you can modify it through the private setter.
- The constructor can initialize it.

This is useful when you want the class itself to control modifications.

## **Variation 4:&#x20;**`get;`**&#x20;— Getter-only Auto Property**

Initialize in constructor or declaration

```csharp
class Employee
{
    public string Name { get; }

    public Employee(string name)
    {
        Name = name;
    }
}
```

Usage:

```csharp
Employee emp = new Employee("Rahul");

Console.WriteLine(emp.Name); // Rahul

emp.Name = "Amit"; // ERROR
```

You can initialize a getter-only auto-property:

- At the point of declaration.
- Inside an instance constructor of the containing class.

```csharp
class Employee
{
    public string Company { get; } = "ABC Ltd";

    public string Name { get; }

    public Employee(string name)
    {
        Name = name;
    }
}
```

You cannot assign it in an ordinary method:

```csharp
public void ChangeName(string name)
{
    Name = name; // ERROR
}
```

Unlike `private set`, a getter-only auto-property cannot be reassigned in ordinary methods.

## **Variation 5:&#x20;**`get`**&#x20;with a private backing field**

This is the explicit accessor approach.

```csharp
class Employee
{
    private string name;

    public string Name
    {
        get
        {
            return name;
        }
    }

    public Employee(string name)
    {
        this.name = name;
    }
}
```

Usage:

```csharp
Employee emp = new Employee("Rahul");

Console.WriteLine(emp.Name);
```

You cannot assign through the property:

```csharp
emp.Name = "Amit"; // ERROR
```

However, notice an important difference:

```csharp
public void ChangeName(string newName)
{
    name = newName; // Allowed
}
```

The property has no setter, but the backing field is not `readonly`. Therefore, class methods can still modify the field directly.

If you want the backing field itself to be immutable, use:

```csharp
private readonly string name;
```

Now it can be assigned in the constructor but not in ordinary methods.

# **2. Comparison: Which property allows what?**

This is the most important table for remembering the variations.

| Property declaration | Object initializer              | Constructor | Ordinary class method | Modify outside afterward    |
| -------------------- | ------------------------------- | ----------- | --------------------- | --------------------------- |
| `get; set;`          | Yes                             | Yes         | Yes                   | Yes                         |
| `get; init;`         | Yes                             | Yes         | No, through property  | No                          |
| `get; private set;`  | No, from outside                | Yes         | Yes                   | No                          |
| `get;`               | No                              | Yes         | No, through property  | No                          |
| `private set;`       | No, from outside                | Yes         | Yes                   | No                          |
| `private get; set;`  | Depends on setter accessibility | Yes         | Yes                   | Getter inaccessible outside |

**Important:** A constructor can assign getter-only auto-properties. An ordinary method cannot. A `private set` property can be assigned inside ordinary methods of its containing class.

# **3. What if I want to force initialization during object creation?**

C# provides the `required` keyword.

For example:

```csharp
class Employee
{
    public required string Name { get; set; }

    public required int Age { get; set; }
}
```

Now:

```csharp
Employee emp = new Employee
{
    Name = "Rahul",
    Age = 25
};
```

If you don't initialize a required property, the compiler reports an error:

```csharp
Employee emp = new Employee(); // ERROR: Required members not initialized
```

You can also combine `required` with `init`:

```csharp
class Employee
{
    public required string Name { get; init; }
}
```

Now the property:

- Must be initialized when creating the object.
- Can be assigned using an object initializer.
- Cannot be modified afterward.

```csharp
Employee emp = new Employee
{
    Name = "Rahul"
};

emp.Name = "Amit"; // ERROR
```

`required` controls whether initialization is mandatory. `init` controls when assignment is allowed.

# **4. Practical example: Bank Account**

Let's combine these variations in one real-world example.

```csharp
class BankAccount
{
    // Publicly readable and externally modifiable
    public string AccountHolder { get; set; }

    // Publicly readable, but assignable only during initialization
    public string AccountType { get; init; }

    // Publicly readable, but writable only inside this class
    public decimal Balance { get; private set; }

    // Publicly readable, initialized through the constructor
    public string AccountNumber { get; }

    public BankAccount(
        string accountNumber,
        string accountHolder,
        string accountType,
        decimal balance)
    {
        AccountNumber = accountNumber;
        AccountHolder = accountHolder;
        AccountType = accountType;
        Balance = balance;
    }

    public void Deposit(decimal amount)
    {
        if (amount > 0)
        {
            Balance += amount;
        }
    }
}
```

Usage:

```csharp
BankAccount account = new BankAccount(
    "ACC101",
    "Rahul",
    "Savings",
    5000
);

// get; set;
account.AccountHolder = "Amit"; // Allowed

// get; init;
account.AccountType = "Current"; // ERROR

// get; private set;
account.Balance = 10000; // ERROR

// get;
account.AccountNumber = "ACC102"; // ERROR

// Modification through class method
account.Deposit(2000); // Allowed

Console.WriteLine(account.Balance); // 7000
```

# **5. Final revision: Remember these four most important variations**

**1.&#x20;**`get; set;`

Initialize + Modify later

```csharp
public string Name { get; set; }
```

Anyone with setter access can modify it.

**2.&#x20;**`get; init;`

Initialize only during object initialization

```csharp
public string Name { get; init; }
```

Cannot be reassigned after initialization.

**3.&#x20;**`get; private set;`

Initialize + Modify inside class

```csharp
public decimal Balance { get; private set; }
```

Outside code cannot modify it directly, but class methods can.

**4.&#x20;**`get;`

Initialize in constructor or declaration

```csharp
public string AccountNumber { get; }
```

Cannot be reassigned through the property after construction.

**One interview point to remember:** `init` and `private set` are not the same.

- `init`: Assignment is allowed during object initialization, not in ordinary methods.
- `private set`: Assignment is allowed inside the containing class, including ordinary methods, but not directly from outside.

Hinglish mein: `set` means kahin se bhi modify kar sakte ho (where accessible), `init` means object banate waqt hi set kar sakte ho, `private set` means sirf class ke andar modify kar sakte ho, aur `get` means property ke through sirf read kar sakte ho.
