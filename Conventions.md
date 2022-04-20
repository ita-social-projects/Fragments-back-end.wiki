# Language Conventions
Standart : https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions#layout-conventions

Use "var"

# Layout Conventions

Use default editor setings.

- && and || operators
Ex:
if ((divisor != 0)
    && (dividend / divisor > 0))
{
    Console.WriteLine("Quotient: {0}", dividend / divisor);
}

- Standard line width = 120 symbols

- Size of methods < 20

- In LinQ use extenttion methods

- Use " { } " always even 1 operator

- Remove unused usings

# Naming Convention

Main source
https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions

Naming conventions
There are several naming conventions to consider when writing C# code.

In the following examples, any of the guidance pertaining to elements marked public is also applicable when working with protected and protected internal elements, all of which are intended to be visible to external callers.

- Camel case
Use camel casing ("camelCasing") when naming private or internal fields, and prefix them with _.

When working with static fields that are private or internal, use the s_ prefix and for thread static use t_.

- Names of projects 
Will be started with word "Fragments"

Ex: Fragments.UI

- For asynchronous methods 
Will be finished with suffix Async

Ex: GetIdsAsync()

# Security Conventions

**NEVER PUSH SECRET KEYS/PASSWORDS!**
