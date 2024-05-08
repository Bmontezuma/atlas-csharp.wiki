# ***C# - Data Structures: HashSet, Stack, Queue, LinkedList***
![gif](https://cdn.dribbble.com/users/31818/screenshots/2091618/dribbb.gif)
## ***Learning Objectives***
![pic](https://media.licdn.com/dms/image/C4D12AQEMskd8SdTISA/article-cover_image-shrink_720_1280/0/1593973946818?e=2147483647&v=beta&t=OQZ7f46qHJZdyCaM1tUqxOSED-EzaSGcU778X7Lhpk0)

### ***How to create and use arrays:***
***Arrays*** in C# are data structures that allow you to store a fixed-size collection of elements of the same type. They provide a convenient way to access and manipulate multiple values sequentially.\
Example:
```csharp
// Creating an array of integers
int[] myArray = new int[5];

// Assigning values to the array elements
myArray[0] = 10;
myArray[1] = 20;
myArray[2] = 30;
myArray[3] = 40;
myArray[4] = 50;

// Accessing array elements
int thirdElement = myArray[2]; // thirdElement will be 30
```
### ***Other Array Examples***

### ***Array Declaration:***
```csharp
// Declare an array of GameObjects
GameObject[] myGameObjects;
```
### ***Array Initialization:***
```csharp
// Initialize an array of GameObjects with a length of 5
myGameObjects = new GameObject[5];
```
### ***Assigning Values to Array Elements:***
```csharp
// Assign values to array elements
myGameObjects[0] = GameObject.Find("Cube1");
myGameObjects[1] = GameObject.Find("Cube2");
myGameObjects[2] = GameObject.Find("Cube3");
```
### ***Accessing Array Elements:***
```csharp
// Access array elements
GameObject thirdCube = myGameObjects[2]; // thirdCube will reference Cube3 GameObject
```
### ***Array Length Property:***
```csharp
// Get the length of the array
int arrayLength = myGameObjects.Length; // arrayLength will be 5
```
### ***Array Initialization with Values:***
```csharp
// Initialize an array of strings with values
string[] fruitNames = { "Apple", "Banana", "Orange" };
```
### ***Iterating Through an Array (for loop):***
```csharp
// Iterate through the array using a for loop
for (int i = 0; i < myGameObjects.Length; i++)
{
    Debug.Log("GameObject " + i + ": " + myGameObjects[i].name);
}
```
### ***Iterating Through an Array (foreach loop):***
```csharp
// Iterate through the array using a foreach loop
foreach (string fruit in fruitNames)
{
    Debug.Log("Fruit: " + fruit);
}
```
### ***Copying Arrays:***
```csharp
// Copy elements from one array to another
GameObject[] newArray = new GameObject[5];
System.Array.Copy(myGameObjects, newArray, 5);
```
### ***Sorting Arrays:***
```csharp
// Sort the elements of the array
System.Array.Sort(fruitNames);
```

### ***What are Collections in C#?***
Description: ***Collections*** in C# are specialized classes that provide dynamic data structures to store and manage groups of related objects. They offer more flexibility and functionality compared to arrays and are essential for efficient data manipulation.\
Example:
```csharp
// Using a List<T> collection
using System.Collections.Generic;

List<string> myList = new List<string>();
myList.Add("Apple");
myList.Add("Banana");
myList.Add("Orange");

// Accessing elements in the list
string secondFruit = myList[1]; // secondFruit will be "Banana"
```
### ***How to create and use hashsets:***
Description: HashSets in C# are collections that store unique elements, meaning each element can only appear once in the set. They provide fast insertion, deletion, and lookup operations, making them ideal for scenarios where uniqueness is essential.\
Example:
```csharp
// Using a HashSet<T>
HashSet<int> myHashSet = new HashSet<int>();

// Adding elements to the HashSet
myHashSet.Add(1);
myHashSet.Add(2);
myHashSet.Add(3);
myHashSet.Add(2); // This won't be added as HashSet only stores unique elements

// Checking if an element exists in the HashSet
bool containsThree = myHashSet.Contains(3); // containsThree will be true
```

### ***How to create and use stacks:***
Description: Stacks in C# are data structures that follow the Last-In-First-Out (LIFO) principle, where the last element added is the first one to be removed. They are useful for implementing features like undo functionality or handling recursive algorithms.\
Example:
```csharp
// Using a Stack<T>
Stack<string> myStack = new Stack<string>();

// Pushing elements onto the stack
myStack.Push("First");
myStack.Push("Second");
myStack.Push("Third");

// Popping elements from the stack
string topElement = myStack.Pop(); // topElement will be "Third"
```
### ***How to create and use queues:***
Description: Queues in C# are data structures that follow the First-In-First-Out (FIFO) principle, where the first element added is the first one to be removed. They are commonly used for managing tasks in a sequential manner.\
Example:
```csharp
// Using a Queue<T>
Queue<string> myQueue = new Queue<string>();

// Enqueuing elements into the queue
myQueue.Enqueue("First");
myQueue.Enqueue("Second");
myQueue.Enqueue("Third");

// Dequeuing elements from the queue
string firstElement = myQueue.Dequeue(); // firstElement will be "First"
```
### ***How to create and use linked lists:***
Description: Linked lists in C# are linear data structures composed of nodes, where each node contains a data element and a reference to the next node in the sequence. They offer efficient insertion and deletion operations, especially when dealing with large datasets.\
Example:
```csharp
// Implementing a basic singly linked list
public class ListNode
{
    public int Value;
    public ListNode Next;
}

// Using linked list nodes
ListNode node1 = new ListNode { Value = 10 };
ListNode node2 = new ListNode { Value = 20 };
ListNode node3 = new ListNode { Value = 30 };

// Connecting nodes
node1.Next = node2;
node2.Next = node3;
```
### ***How to use foreach:***
Description: The foreach loop in C# is a convenient way to iterate over elements in a collection or array without needing to know its size or use explicit indexing. It simplifies the process of traversing through data structures and performing operations on each element.\
Example:
```csharp
// Using foreach with an array
int[] numbers = { 1, 2, 3, 4, 5 };
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// Using foreach with a list
List<string> fruits = new List<string> { "Apple", "Banana", "Orange" };
foreach (string fruit in fruits)
{
    Console.WriteLine(fruit);
}
```



