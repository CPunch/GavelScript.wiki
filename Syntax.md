The syntax for GavelScript is meant to be easy, and simple to understand. Some may draw connections to similar scripting languages like Lua or JavaScript. You might compare this language to both, like Lua and JavaScript had a child (but without awful nasty things like '===').

List of topics covered in this section:
- [Variables](Syntax%3A-Variables): This covers some basic datatypes and how variables work
- [Operators](Syntax%3A-Operators): +, -, /, * and other operators
- [Control statements](Syntax%3A-Control-Statements): Loops, If statements, etc.
- [Functions](Syntax%3A-Functions): Function definitions, C Functions, calling, returning, etc.
- [Data Structures](Syntax%3A-Tables): Explains how to create and use tables

## Examples

Factorial demo:
```
function fact(num)
    local total = 1
    for (var i = num; i > 1; i--) do
        total = total * i
    end
    return total
end

var x = 5
print("The factorial of ", x, " is ", fact(x))
```
> The factorial of 5 is 120.0000
