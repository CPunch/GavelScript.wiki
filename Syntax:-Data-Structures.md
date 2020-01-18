## Tables
GavelScript has some very basic support for Tables. These function as data storage where a unique key corresponds to any GavelScript value. Currently you can only use primitive datatypes as keys, take a look at which datatypes are primitive [here](Syntax%3A-Variables).

Basic way to create an empty table is to do:
```lua
tblTest = {};
```

If you would like GavelScript to automatically populate the tables, you can do something like:
```lua
tblTest = {"hello", "world!"};
```

Now to index this crafted table you use the [] operators. GavelScript automatically makes the keys 0-(size-1) of the table! So, to get hello you would use the index 0. 
```lua
print(tblTest[0] + " " + tblTest[1]);
```
> hello world!

Now you don't just have to use numbers as keys. You can also use any other primitive datatype.

So you can do something like:
```lua
tblTest = {"hello", "world!"};
tblTest["diffKey"] = 1;
print(tblTest[tblTest["diffKey"]]);
```
> world!