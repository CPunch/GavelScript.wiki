The syntax for GavelScript is meant to be easy, and simple to understand. Some may draw connections to a similar scripting language called Lua. This is not a coincidence, however please note that there are many differences between the two languages and are not inter-compatible.

List of topics covered in this section:
- [Variables](Syntax%3A-Variables): This covers some basic datatypes and how variables work
- [Operators](Syntax%3A-Operators): +, -, /, * and other operators
- [Functions](Syntax%3A-Functions): Function definitions, C Functions, calling, returning, etc.
- [Control statements](Syntax%3A-Control-Statements): Loops, If statements, etc.
- [Data Structures](Syntax%3A-Data-Structures): Tables :eyes:

## Examples

Factorial demo:
```lua
var i = 1000
while i > 0 do
    i = i - 1
    var z = 100
    while (z > 1) do
        z = z - 1
        var total = 1
        var x = z
        while (x > 1) do
            total = total * x
            x = x - 1
        end
    end
end
```
> The factorial of 5 is 120
