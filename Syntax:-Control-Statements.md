## If statements 
This lets for have some simple control flow over your script.

The syntax for the if statement looks like so
```lua
if (1 == 1) then
    // your script!!
end
```

The () are optional!
```lua
if true then
    // your script!!
end
```

Everything in between 'then' and 'end' will be executed. 

There's also some basic control flow implemented. You can use "else" to control the flow of the if statement. For example:
```lua
if false then
    print("#gavelscriptisoverparty");
else
    print("thank god this worked");
end
```

## Loops
Loops let you repeat a section of your script easily! There is currently only one type of loop implemented.

| type | Description | Example |
| ---- | ---- | ---- |
| while | repeats the script in the following scope while the boolean operation passed in () remains true | while(true) {print("infinite loop!");} |

For example, to repeat a section of your script 5 times you could do something like
```lua
i = 5;
while i > 0 do
    print(i);
    i = i - 1;
end
```