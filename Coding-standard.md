# [C Sharp Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

# Naming Conventions
* Use namespace qualifications.
* Qualified names can be broken after a dot (.) if they are too long for a single line.

# Layout Conventions
* Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces).
* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent.
`if ((val1 > val2) && (val1 > val3))
{
    // Take appropriate action.
}`

# Language Guidelines

## String Data Type

* Use string interpolation to concatenate short strings.
Implicitly Typed Local Variables
* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
* Do not use var when the type is not apparent from the right side of the assignment.
* Do not rely on the variable name to specify the type of the variable. It might not be correct.
* Avoid the use of var in place of dynamic.
* Use implicit typing to determine the type of the loop variable in for and foreach loops.

## Unsigned Data Type

* In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.

## Arrays

* Use the concise syntax when you initialize arrays on the declaration line.

## Other
[Delegates](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#delegates)

[try-catch and using Statements in Exception Handling](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#try-catch-and-using-statements-in-exception-handling)

[&& and || Operators](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#-and--operators)

[New Operator](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#new-operator)

[Event Handling](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#event-handling)

[Static Members](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#static-members)

[LINQ Queries](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#linq-queries)