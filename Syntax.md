The syntax for GavelScript is meant to be easy, and simple to understand. Some may draw connections to a similar scripting language called Lua. This is not a coincidence, however please note that there are many differences between the two languages and are not inter-compatible.

List of topics covered in this section:
- [Variables](Syntax%3A-Variables): This covers some basic datatypes and how variables work
- [Operators](Syntax%3A-Operators): +, -, /, * and other operators
- [Functions](Syntax%3A-Functions): Function definitions, C Functions, calling, returning, etc.
- [Control statements](Syntax%3A-Control-Statements): Loops, If statements, etc.
- [Data Structures](Syntax%3A-Data-Structures): Tables :eyes:

## Examples

Factorial demo:
```
function fact(num)
    local total = 1
    for (var i = num; i > 1; i=i-1) do
        total = total * i
    end
    return total
end

var x = 5
print("The factorial of ", x, " is ", fact(x))
```
> The factorial of 5 is 120.0000
