# ***C# - if/else, loops, functions***
![gif](https://64.media.tumblr.com/df9784411d9512eb1f16e6ab076e3127/2a351666bda2e263-da/s400x600/c6caf386d9f4502b64643978822a251a18248b09.gifv)
# ***Learning Objectives***

### ***Using If, Else If, Else Statements:***
If statements in C# are similar to Python. They allow you to execute different blocks of code based on conditions. if starts the block, else if adds more conditions, and else catches anything that didn't match the previous conditions.

## ***Examples of If Statements***

### ***Checking if the player has enough coins to purchase an item***
![gif](https://media1.tenor.com/images/7db68a601d5cc4f39cb699f06ff9c3f8/tenor.gif?itemid=9665789)

```csharp
int playerCoins = 100;
int itemCost = 50;

if (playerCoins >= itemCost)
{
    Console.WriteLine("You have enough coins to purchase the item!");
}
else
{
    Console.WriteLine("Sorry, you don't have enough coins to purchase the item.");
}
```

### ***Checking if the player has enough health to continue playing***
![gif](https://media2.giphy.com/media/woNmRHtMNhWFpyZDLo/giphy.gif)

```csharp
int playerHealth = 30;

if (playerHealth > 0)
{
    Console.WriteLine("You're still alive and kicking!");
}
else
{
    Console.WriteLine("Game over! Your health has dropped to zero.");
}
```

### ***Determining the outcome of a battle based on player and enemy stats***
![gif](https://media3.giphy.com/media/s0FsE5TsEF8g8/source.gif)

```csharp
int playerAttack = 20;
int enemyDefense = 15;

if (playerAttack > enemyDefense)
{
    Console.WriteLine("You defeated the enemy!");
}
else if (playerAttack < enemyDefense)
{
    Console.WriteLine("The enemy defeated you!");
}
else
{
    Console.WriteLine("It's a draw! Neither you nor the enemy was able to defeat the other.");
}
```

### ***Checking if the player has reached a certain level to unlock a feature***
![gif](https://media1.tenor.com/images/bb49a68cafa5f616edb3bf7d7364a0a9/tenor.gif?itemid=15731385)

```csharp
int playerLevel = 10;
int requiredLevel = 15;

if (playerLevel >= requiredLevel)
{
    Console.WriteLine("Congratulations! You've unlocked the advanced feature.");
}
else
{
    Console.WriteLine("You need to reach level 15 to unlock this feature.");
}
```

### ***Checking if the player has collected all the required items to open a door***

```csharp
List<string> requiredItems = new List<string> { "key", "map", "compass" };
List<string> collectedItems = new List<string> { "key", "compass" };

if (requiredItems.All(item => collectedItems.Contains(item)))
{
    Console.WriteLine("You have all the required items to open the door!");
}
else
{
    Console.WriteLine("You're missing some items. You can't open the door yet.");
}
```
# ***Using While and For Loops:***

Loops help you execute a block of code repeatedly. while loops continue executing the block as long as the condition is true, while for loops iterate over a sequence or an iterable object.
```csharp
// Example using while loop
int count = 0;
while (count < 5)
{
    Console.WriteLine($"Count is: {count}");
    count++;
}

// Example using for loop
for (int i = 0; i < 5; i++)
{
    Console.WriteLine($"Number is: {i}");
}
```

# ***Using Break and Continue Statements:***

break is used to exit a loop prematurely, while continue skips the rest of the code inside the loop for the current iteration and moves to the next iteration.

```csharp
// Example with break statement
for (int i = 0; i < 10; i++)
{
    if (i == 5)
    {
        break;
    }
    Console.WriteLine(i);
}

// Example with continue statement
for (int i = 0; i < 10; i++)
{
    if (i % 2 == 0)
    {
        continue;
    }
    Console.WriteLine(i);
}
```

# ***Using Numeric Format Strings:***
Numeric format strings allow you to control the formatting of numbers when converting them to strings.

```csharp
double num = 3.14159;
Console.WriteLine($"The value of pi is {num:F2}");
```

# ***Declaring Methods within a Class:***

Methods in C# are functions defined within a class. They perform operations on the data attributes of the class or can be used to carry out any functionality relevant to the class.

```csharp
class MyClass
{
    public void MyMethod()
    {
        Console.WriteLine("This is a method within MyClass");
    }
}

// Example of calling the method
MyClass obj = new MyClass();
obj.MyMethod();
```

# ***Calling Public Methods from Another Class:***

In C#, classes interact with each other by calling methods defined in other classes. Public methods are accessible from outside the class, allowing other classes or code to use them.

```csharp
class MyClass
{
    public void MyMethod()
    {
        Console.WriteLine("This is a method within MyClass");
    }
}

class AnotherClass
{
    public void AnotherMethod()
    {
        MyClass obj = new MyClass();
        obj.MyMethod();
    }
}

// Example of calling the method
AnotherClass obj = new AnotherClass();
obj.AnotherMethod();
```

# ***Passing by Reference vs Passing by Value:***

In C#, when you pass a variable to a function, you can pass it by value or by reference. Passing by value makes a copy of the variable's value, while passing by reference passes a reference to the original variable.

```csharp
void PassByValue(int x)
{
    x += 1;
    Console.WriteLine($"Inside PassByValue: {x}");
}

void PassByReference(ref int x)
{
    x += 1;
    Console.WriteLine($"Inside PassByReference: {x}");
}

int a = 10;
PassByValue(a);
Console.WriteLine($"Outside PassByValue: {a}"); // Output: Outside PassByValue: 10

int b = 10;
PassByReference(ref b);
Console.WriteLine($"Outside PassByReference: {b}"); // Output: Outside PassByReference: 11
```

