
# ***Csharp - Structs, Enumerations***
### ***What is a struct:***
![gif](https://user-images.githubusercontent.com/36276403/87549592-af8fb600-c6b6-11ea-847c-7e88b08d6397.gif)

A struct in C# is a value type that can contain data members (fields) and member functions (methods). Unlike classes, structs are typically used for lightweight objects that represent simple data structures.
```csharp
public struct Player
{
    public string name;
    public int health;
}
```
# ***Constructor***
### what is a constructor:***

A constructor is a special method in a class or struct that is called automatically when an instance of the class or struct is created. It initializes the object's state or performs any necessary setup.
```csharp
public class Player
{
    public string name;
    public int health;

    // Constructor
    public Player(string playerName, int playerHealth)
    {
        name = playerName;
        health = playerHealth;
    }
}
```
# ***Field***
### ***What is a field:***

A field is a variable that is declared within a class or struct. Fields represent the data members of an object and hold its state.
```csharp
public class Player
{
    public string name; // Field
    public int health;  // Field
}
```
# ***Property***
### ***What is a property:***

A property is a member of a class or struct that encapsulates a getter and/or setter method for accessing or modifying a private field. Properties provide a way to control access to the data stored in fields.
```csharp
public class Player
{
    private string playerName;

    // Property
    public string PlayerName
    {
        get { return playerName; }
        set { playerName = value; }
    }
}
```
# ***Enumeration***
### ***What is an enumeration and when to use them:***

An enumeration, or enum, is a distinct type in C# that consists of a set of named constants called enumerators. Enums are used to define a set of named integral constants, making the code more readable and maintainable when dealing with a fixed set of values.
```csharp
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    GameOver
}
```
# ***ToString Method***
### ***What does toString do and how to override it:***

ToString is a method defined in the System.Object class in C#. It converts an object to its string representation. You can override the ToString method in your own classes or structs to provide a custom string representation of objects.
```csharp
public class Player
{
    public string name;
    public int health;

    // Constructor
    public Player(string playerName, int playerHealth)
    {
        name = playerName;
        health = playerHealth;
    }

    // Override ToString method
    public override string ToString()
    {
        return $"Name: {name}, Health: {health}";
    }
}
```
In Unity, you can use these concepts to define custom data structures for game objects, manage game state, and provide readable representations of objects for debugging and logging purposes.