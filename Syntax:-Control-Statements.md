## Control Statements 
GavelScript keeps control statements as simple and familiar as possible. With control statements you can create branches of your script, and repeat sections of your script.

## If statements
With If statements you can tell your script which branch to take using conditions.

the syntax of an if statement follows:
`if` (boolean condition) `then` `end`

```
if boolValue then
    // a branch!
end
```

you can also include an else branch like so:
```
if boolValue then
    // branch if condition is true
else 
    // branch if condition is false
end
```

you can even create a conditional in the else case using elseif:
```
if boolValue then
    // branch if boolValue was true regardless of the value of boolValue2
elseif boolValue2 then // condition is only ran if boolValue was false
    // branch if boolValue was false but boolValue2 was true!
else
    // branch is only ran if both boolValue and boolValue2 were false
end
```

## While loops
With while loops you can repeat a branch *while* a condition remains true.

The syntax for while loops looks like:
`while` (boolean condition) `do` `end`

```
while true do
    print("hello!")
end
```
> hello!hello!hello!hello!hello!...

**NOTE:** Loops that always have a true condition will run *forever*!

## For loops
If you're familiar with javascript or C style for loops, GavelScript's for loops will be right at home. 

The syntax for For Loops start with the for keyword and look like:
`for (`variable definition`; `boolean condition`; `increment/decrement`) do` `end`

```
for (var i = 0; i < 10; i++) do
    print(i)
end
```
> 0123456789