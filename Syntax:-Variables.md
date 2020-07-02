## Variables
Variables let you assign values to identifiers you & the computer can easily keep track of. Much like in mathematics, variables let you hold information! 

The syntax to define a variable starts with the 'var' keyword (or another scope-defining keyword which you'll read about later on), next is the identifier, then '=' and your data!

For example:
```
var x = 1
```

## Datatypes
GavelScript is a dynamically typed language, meaning that each variable can change datatypes at your command!

A full list of supported datatypes are:

| DataType | Desc | Example |
| --- | --- | --- |
| Nil | The default value for any variable, represents an unsigned variable | nil |
| Number | Any floating point number or integer | 1, 50, 3.14, 0xFF |
| Character | A single character | 'a', '1', '!' |
| Boolean | Represents True or False | true, false |
| String | A list of characters or words, used to represent text | "Hello world!" |
| Table | A data stucture where keys match values | {"Hello", "World!"} |

## Scopes

Variables in GavelScript have some interesting characteristics, while in other languages the scope of variables are calculated for you, GavelScript extends this functionality to the user. Keywords exist to let you set the scope for each variable.

A full list of scope keywords are

| Keyword | Desc |
| --- | --- |
| var | This will create the variable with the default scope depending on what scope it's defined in |
| local | Only the current scope and it's children can access this variable |
| global | Any scope in the state can access this variable |

# Locals

Locals can only be reference in their scope and children scopes. They live soley on the stack and are destroyed as soon as the scope they were defined in ends.

For example:

```
local x = 1o

do
    // this is a new scope!
    local z = x*5

    // we can still reference x because this is a child scope!
end

// This will print "Nil" because 'z' is n longer defined!
print(z)
```

# Globals

Globals can be used in any scope after it is defined. 

For example:

```
var x = "hello, "

do 
    // a new scope
    global z = x + "world!"
end

// z was defined as a global so we can still reference it!
print(z)
```