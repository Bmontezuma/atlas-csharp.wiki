# ***Csharp - Classes and Namespaces***
![gif](https://resources.jetbrains.com/help/img/idea/2023.3/cl_namespace_snippets.animated.gif)
### ***How to document C\# code with XML comments***
C# supports XML documentation comments, which are used to generate documentation for code elements like classes, methods, properties, etc. You can add XML comments by starting with three forward slashes (***///***) above the code element you want to document.
```csharp
/// <summary>
/// Represents a player character.
/// </summary>
public class Player : MonoBehaviour
{
    // Class implementation
}
```

### ***Object-Oriented Programming (OOP)***
Object-Oriented Programming is a programming paradigm based on the concept of "objects", which can contain data in the form of fields (properties) and code in the form of methods. OOP emphasizes modularity, encapsulation, inheritance, and polymorphism.
```csharp
// Player class representing a player character
public class Player : MonoBehaviour
{
    // Fields
    private string playerName;
    private int playerHealth;

    // Constructor
    public Player(string name, int health)
    {
        playerName = name;
        playerHealth = health;
    }

    // Methods
    public void Attack()
    {
        // Attack logic
    }
}
```

### ***Namespace***
A namespace in C# is a named scope that contains a set of related classes, structs, interfaces, enums, and delegates. It helps in organizing and grouping related code elements.
```csharp
namespace MyGame
{
    // Class and other code here
}
```

### ***Class***
A class in C# is a blueprint or template for creating objects. It defines the structure and behavior of objects by specifying fields, properties, methods, and other members.
```csharp
public class Player : MonoBehaviour
{
    // Class implementation
}
```

# ***Objects and Instances***
An object is an instance of a class. It represents a real-world entity and encapsulates data and behavior. An instance is a specific occurrence of an object created using the class blueprint.
```csharp
Player player1 = new Player();
Player player2 = new Player();
```

### ***Difference between a Class and an Object or Instance***
A class is a blueprint or template for creating objects, while an object is an instance of a class. A class defines the structure and behavior of objects, while objects represent specific instances of the class.

### ***Field***
A field in C# is a variable that is declared within a class or struct. It represents the data members of an object and holds its state.

### ***Constructor***
A constructor is a special method in a class or struct that is called automatically when an instance of the class or struct is created. It initializes the object's state or performs any necessary setup.
```csharp
public Player(string name, int health)
{
    playerName = name;
    playerHealth = health;
}
```

### ***Property***
A property in C# provides a flexible mechanism to read, write, or compute the value of a private field. It encapsulates access to the field and allows for more control over data access.
```csharp
public string PlayerName
{
    get { return playerName; }
    set { playerName = value; }
}
```

### ***How to use get and set***
The get and set accessors are used to define properties in C#. The get accessor is used to return the property value, and the set accessor is used to assign a new value to the property.
```csharp
private int playerHealth;

public int PlayerHealth
{
    get { return playerHealth; }
    set { playerHealth = value; }
}
```

When to use a Constructor and when to use a Property
Use a constructor to initialize object state or perform setup tasks when an object is created. Use a property to encapsulate access to a private field and control read/write operations on that field.

### ***'this' Keyword***
The this keyword in C# refers to the current instance of a class. It is used to access members of the current object within its methods and constructors.
```csharp
public class Player : MonoBehaviour
{
    public void SetName(string name)
    {
        this.playerName = name;
    }
}
```

### ***Method***
A method in C# is a code block that defines a specific behavior or action. It is declared within a class or struct and can be called to perform a task.
```csharp
public void Attack()
{
    // Attack logic
}
```

### ***Access Modifiers***
Access modifiers in C# specify the accessibility or visibility of classes, methods, properties, and other members. They control which code can access the member.
```csharp
public class Player : MonoBehaviour
{
    public string playerName; // Public field
    private int playerHealth; // Private field
}
```

### ***Static Class***
A static class in C# is a class that cannot be instantiated and can only contain static members. It is used to organize utility methods or constants that do not depend on instance data.
```csharp
public static class GameManager
{
    public static void GameOver()
    {
        // Game over logic
    }
}
```

### ***Static Member***
A static member in C# belongs to the type itself rather than to instances of the type. It can be accessed using the type name rather than an object instance.
```csharp
public class Player : MonoBehaviour
{
    public static int playerCount;
}
```

### ***Encapsulation***
Encapsulation is the bundling of data and methods that operate on the data into a single unit called a class. It hides the internal state of an object and only exposes necessary functionality through methods and properties.
```csharp
public class Player : MonoBehaviour
{
    private string playerName;

    public string PlayerName
    {
        get { return playerName; }
        set { playerName = value; }
    }
}
```

### ***Polymorphism***
Polymorphism is the ability of a single interface to represent multiple underlying forms. In C#, polymorphism is achieved through method overriding and method overloading.
```csharp
public class Animal
{
    public virtual void MakeSound()
    {
        Debug.Log("Animal makes a sound");
    }
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Debug.Log("Dog barks");
    }
}
```

### ***Abstraction***
Abstraction is the process of hiding the implementation details and showing only the essential features of an object. It allows for managing complexity by focusing on what an object does rather than how it does it.
```csharp
public abstract class Shape
{
    public abstract void Draw();
}

public class Circle : Shape
{
    public override void Draw()
    {
        // Draw circle logic
    }
}
```

### ***ToString Method***
ToString is a method defined in the System.Object class in C#. It converts an object to its string representation. You can override the ToString method in your own classes or structs to provide a custom string representation of objects.
```csharp
public class Player : MonoBehaviour
{
    public override string ToString()
    {
        return $"Name: {playerName}, Health: {playerHealth}";
    }
}
```

### ***Difference between a Class and a Struct***
A class is a reference type, while a struct is a value type. Classes support inheritance and are allocated on the heap, while structs do not support inheritance and are allocated on the stack or inline.
```csharp
public class Player : MonoBehaviour
{
    // Class implementation
}

public struct Point
{
    public int x;
    public int y;
}
```

When to use a Class and when to use a Struct
Use a class when you need a reference type with inheritance, polymorphism, or when you need to represent complex objects. Use a struct when you need a lightweight data structure that represents a single value type.

### ***Garbage Collection in C\#***
Garbage collection in C# is a process by which the runtime environment automatically deallocates memory that is no longer in use by the program. It helps in managing memory efficiently and avoiding memory leaks. Garbage collection in C# is performed by the Common Language Runtime (CLR) at runtime.