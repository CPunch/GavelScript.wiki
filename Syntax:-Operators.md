## Arithmetic Operators
These operators take two Number values and produce a Number result

| Name | Operator | Example | Result |
| --- | --- | --- | --- |
| Add | + | `1 + 2` | `3` |
| Sub | - | `1 - 2` | `-1` |
| Multiply | * | `1 * 2` | `2` |
| Divide | / | `1 / 2` | `0.5` |

Example:
```
var res = 120 / 6
print(res / 2)
```
> 10

## Equality Operators
These operators expect 2 values and produce a Boolean result

| Name | Operator | Example | Result |
| --- | --- | --- | --- |
| Equals | == | `1 == 2` | `false` |
| Not Equals | != | `1 != 2` | `true` |
| Less Than | < | `1 < 2` | `true` |
| Greater Than | > | `1 > 2` | `false` |
| Less Than or Equals | <= | `1 <= 2` | `true` |
| Greater Than or Equals | >= | `1 >= 2` | `false` |

Example:
```
var res = false == true
print(res != true)
```
> true

## Unary Operators
These take a single value.

| Name | Operator | Example | Result |
| --- | --- | --- | --- |
| Not | ! | `!true` | `false` |
| Negate | - | `-(2-3)` | `1` |

## Conditional Operators

| Name | Operator | Example | Result |
| --- | --- | --- | --- |
| And | and | `false and true` | `false` |
| Or | or | `false or true` | `true` |

Example:
```
if "hello" == "hello" and false then
    print("this won't print")
end

if "hello" == "hello" or false then
    print("Hello world!")
end
```
> Hello world!

## Misc. Operators
| Name | Operator | Description | Example |
| --- | --- | --- | --- |
| End of statment | `;` | Define an end of a statement without making a new line. | `var i = 120; print(i)` |
| Single line comment | `//` | Mark the rest of a line as a comment for the scripter. | `print("hello world!") // outputs to the screen` |
