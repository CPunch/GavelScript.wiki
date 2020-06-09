Tables in GavelScript are your end-all be-all solution to storing data! 

## Creating Tables
There are multiple ways to create Tables in GavelScript.

The first and most basic way to create a table resembles an array (with an index starting at 0), and the syntax looks like:
```
var tbl = {"hello", "world", 1337}
print(tbl[0] + " " + tbl[1])
```
> hello world

The second way to create a table allows you to define both key & value pairs, which syntax looks like:
```
var tbl = {"hello":"world", 1337:"leet"}
print(tbl["hello"] + " " + tbl[1337])
```
> world leet

The third way of creating a table is actually using a combination of both! This looks like:
```
var tbl = {"hello", 1337:"world", 1337}
print(tbl[0] + " " + tbl[tbl[2]])
```
> hello world

## Getting/Setting
After creating a tbl, you'll probably want ways to get that data. '[]' is used to index a table with any datatype:
```
var tbl = {"mydata"}
print(tbl[0])
```
> mydata

After indexing, you'll be able to treat that like anyother variable and set it with the '=' operator
```
var tbl = {}
tbl["hello"] = 1
print(tbl["hello"])
```
> 1.000000

You can also easily index strings in a table using the '.' operator. This can only be done with single-word strings however.
```
var tbl = {}
tbl.test = "hello"
tbl.ok = "world
print(tbl.test + " " + tbl["ok"])
```
> hello world

## Miscellaneous
You can get the number of key/value pairs in a table with the '#' unary operator, like so:
```
var tbl = {0,1,2,3,4,5,6,7}
print(#tbl)
```
> 8