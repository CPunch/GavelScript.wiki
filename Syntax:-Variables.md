Variables can be assigned to any type at any point. This is the flexability of having a dynamically-typed language. 

There are 5 main GavelScript types right now.

| DataType | Description | Primitive |
| --- | --- | --- |
| Double | This can store any double, arithmetic can also be done on these | Yes |
| String | Stores a length of characters. In the VM these are just a normal C-String. | Yes |
| Boolean | Stores true or false. Can be used in if statments for some simple control-flow | Yes |
| Table | These are the basis for data structures | No |
| C Function | These are C Functions set by your C++ program. | No |
| Objection | These are not used in the scripting environment (yet) | No |
| NULL | This is used for uninitalized variables and for functions that have no return values | No |

For example, to create a string use
```lua
stringTest = "Hello World!";
```

or maybe you wanna know the answer to life the universe and everything
```lua
doubleTest = 42;
```

There's also support for inversing double values. For example, to inverse doubleTest, just put a negative in front of the identifier.
```lua
print(-doubleTest, " ", doubleTest);
```