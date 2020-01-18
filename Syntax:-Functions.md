> NOTICE: Due to some stack limitations, you CANNOT pass more than *255-ish arguments to a C Function*, and *127-ish to a Gavel Function!* Sorry! This will probably change in the future.

This lets you call other chunks of code. There are 2 main types of functions in GavelScript

C Functions and Gavel Functions. Gavel Functions are functions that you define in your script, and the syntax to do so looks like this:
```lua
function fact(i) 
    if (i == 1)
        return i;
    return i*fact(i-1);
end

x = 5; // this is the number we use
print("The factorial of ", x, " is ", fact(5));
```

You can also use return to return a value from a funcion. Eg.
```lua
function fact(i) 
    if (i == 0) then
        return 1;
    end
    return i*fact(i-1);
end

print(fact(5));
```

C Functions are functions that are written in C/C++ and exposed to the GavelScript environment. Here are the default C Functions available

| Identifier | Description | Example |
| ---- | ---- | ---- |
| print | Prints all arguments passed into std::cout | print("hi"); |
| type | Returns a string of the datatype of the GValue passed | print(type(5)); |

So for example, calling print could be as easy as
```javascript
test = "Hello world! I am currently ";
myAge = 15+3;
print(test, myAge, " years old!");
```

Which would output:
> Hello world! I am currently 18 years old!

To see how you can add you own C Functions, look at the [C API](C-API) 