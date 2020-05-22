## Functions
Functions are defined using the `function` keyword, followed by the identifer and function signature.

Eg.
```
function testFunction(a, b, c) 
    print(a + ", " + b + ", " + c)
end

testFunction(1, 2, 4)
```
> 1, 2, 4

You can also return a value from a function using the `return` keyword.
```
function getFoo()
    return "foo!"
end

print(getFoo())
```
> foo!

## Anonymous Functions
You can also create a function without assigning it to an identifier.

To create one, just create a function without an identifier! The value of the function will be pushed instead.

Eg.
```
var i = function(x) print(x) end

i("Hello World!")
```
> Hello World!

```
var test = "ok"

function caller(func)
    func("Hello!")
end

caller(function(x) test = x end)

print(test)
```
> Hello!

 