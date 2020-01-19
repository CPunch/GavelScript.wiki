## Arithmetic Operators
This lets you do some math to double variables. Order of operations is not yet currently available, and operators are executed from right to left. :(

There are also 4 arithmetic operators available.

| Operator | Description |
| ---- | ---- |
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |

So, some simple maths would look like
```lua
mathsTest = 3235*24;
```

If you need to specifiy order of execution for the operators, you can use () to group operators together! (However please not that PEMDAS has not been implemented yet!)
```lua
print((2 + 2) * 4);
```
> 8.00000

There's also support for inversing double values. For example, to inverse a double variable, just put a - operator in front of the identifier.
```lua
doubleTest = 20;
print(-doubleTest, " ", doubleTest);
```
> -20.00000 20.00000

You can also easily concatenate strings to other strings useing the + (Addition operator).
```lua
print("Hello W" + "orld");
```
> Hello World

If you concatenate a non-string value to a string, toString() will be called on the GValue, converting it to a string!
```lua
print("2 + 2 = " + (2 + 2));
```
> 2 + 2 = 4

## Boolean operators
This lets you ask questions and get their results. 

There are 4 main boolean operators so far.

| Operator | Description |
| ---- | ---- |
| == | Equals to |
| > | Less than |
| < | More than |
| <= | Less than or equals to |
| >= | More than or equals to |

There are also constants implemented for true in false, called "true" and "false" respectively.

So, some simple booleans would look like
```lua
boolTest = 1 == 1;
```
or even just
```lua
boolTestBetter = true;
```