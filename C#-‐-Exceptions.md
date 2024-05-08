![gif](https://media.giphy.com/media/fwEPVxQuugbQVmwmN9/giphy.gif)
# ***CSharp - Exceptions***
## ***Exceptions and Their Use***
### ***What are exceptions and when to use them:***

Exceptions are objects in programming that represent errors or exceptional conditions that occur during the execution of a program. They disrupt the normal flow of the program and provide a mechanism for handling errors gracefully. Exceptions are used when something unexpected happens that prevents the program from continuing normal execution, such as:

- Division by zero
- Attempting to access a resource that is not available
- File not found
- Network failure
- Invalid user input
- Purpose of catching exceptions:

The primary purpose of catching exceptions is to gracefully handle errors and exceptional conditions that may occur during program execution. By catching exceptions, you can:

- Prevent your program from crashing abruptly.
- Provide feedback to users about what went wrong.
- Log information about the error for debugging purposes.
- Take alternative actions to recover from the error and   continue program execution.

### ***How to handle exceptions:***

Exceptions are typically handled using ***try***, ***catch***, and ***finally*** blocks:
```csharp
try
{
    // Code that may throw an exception
    int result = 10 / 0;
}
catch (DivideByZeroException ex)
{
    // Handle the specific exception
    Console.WriteLine("Error: " + ex.Message);
}
finally
{
    // Cleanup code (optional)
    Console.WriteLine("Cleanup code goes here");
}
```

***try***: Encloses the code that may potentially raise an exception.

***catch***: Catches and handles the exception if it occurs. You can specify different catch blocks for different types of exceptions.

***finally***: Contains code that should be executed regardless of whether an exception occurred or not. It's used for cleanup operations like releasing resources.
How to use try, catch, finally:
```csharp
try
{
    // Code that may throw an exception
}
catch (Exception ex)
{
    // Handle the exception
}
finally
{
    // Cleanup code
}
```

Clean-up actions, such as releasing resources, should be implemented in the finally block to ensure they are executed regardless of whether an exception occurs. This ensures proper resource management and prevents resource leaks, especially in scenarios involving file I/O, database connections, or network operations.


