> [!TIP]
> **Here will be gathered all requirements for the code base.**


### Coding conventions serve the following purposes:
- They create a consistent look to the code, so that readers can focus on content, not layout.
- They enable readers to understand the code more quickly by making assumptions based on previous experience.
- They facilitate copying, changing, and maintaining the code.They demonstrate C# best practices.

## C# Naming Convention
Please, follow the [Microsoft official code convention](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions).
 
## Here are most important requirements:
1. Use PascalCase for class and methods names
2. Use сamelCase for variables and arguments
3. PascalCase for constants (MagicConstant)
4. Private fields should be prefixed with an underscore
5. Avoid abbreviations
6. Prefix interfaces with the letter I. Even in the class name starts with I, we should keep I in the interface name, for example, IIntegrationService - interface for IntegrationService class.
7. Declare all member variables at the top of a class, with static variables at the very top
8. Use singular names for enums

## General guidelines:
1. All comments shall be written in English
2. Use XML tags for documenting types and members
3. Don't comment out code
4. Declare and initialize variables close to where they are used
5. Use a private read-only field to define injected dependencies for your class
6. Always document when a member returns a copy of a reference type or array
7. Do not change a loop variable inside a “for” loop block
8. Update loop variables close to where the loop condition is specified
9. All switch statements shall have a default label as the last case label
10. Do not make explicit comparisons to true or false
11. Avoid conditions with double negatives
12. Declare all fields (data members) private if possible
13. Prevent instantiation of a class if it contains only static members
14. Use using statements instead of fully qualified type names
15. Selection statements (if-else and switch) should be used when the control flow depends on an object's value; dynamic binding should be used when the control flow depends on the object's type
16. All variants of an overloaded method shall be used for the same purpose and have similar behavior
17. If you must provide the ability to override a method, make only the most complete overload virtual and define the other operations in terms of it
18. Use a property rather than a method when the member is a logical data member
19. Use a method rather than a property when this is more appropriate
20. Do not create a constructor that does not yield a fully initialised object
21. Use pattern matching instead of the "as" keyword
22. Use generic constraints if applicable
23. Do not ignore method results
24. Document with XML the exceptions that are explicitly thrown by a method or a property
25. Throw informational exceptions
26. Use Global Exception Handler rather than a set of try/catch blocks
27. Throw the most specific exception possible
28. Do not silently ignore exceptions
29. Throw exceptions rather than returning some kind of status value.
30. Each subscribe method must have a corresponding unsubscribe
31. Use generic event handler instances
32. Prevent passing null values for sender/object to event handler (for instance-based events)
33. Always check an event handler delegate for null
34. Use the [Flags] attribute on an enum if a bitwise operation is to be performed on the numeric values
35. Do not use literal values, either numeric or strings, in your code other than to define symbolic constants
36. Avoid boxing and unboxing of value types
37. Consider using Any() to determine whether an IEnumerable is empty