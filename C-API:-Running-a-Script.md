To run a script, first [make sure you have the header included](C-API%3A-Setup).

Now, to run a script you'll first have to create a GState. This will hold your stack and direct your program flow. You can make a GState just like so:
```c++
GState* yaystate = new GState();
```

Now you'll need to generate the chunk for your script. This can be done easily like so:
```c++
GavelCompiler testScript(R"(
    print("Hello world!");
)");
GChunk* mainChunk = testScript.compile();
```

Okay, so now that you have a compiled GavelScript chunk, you'll need to add the base libraries to it.

```c++
Gavel::lib_loadLibrary(yaystate);
```

Then you can run it!
```c++
yaystate->start(mainChunk);
```
> Hello World!

So a full example would look like so:
```c++
#include "gavel.h"

int main {
    GState* state = new GState(); // creates the state
    
    GavelCompiler testScript(R"(
        i=0;
        while i < 10 do
            print(i);
            i=i+1;
        end
    )");
    GChunk* chunk = testScript.compile(); // compiles our script and returns a GChunk*
    
    Gavel::lib_loadLibrary(state); // load our standard library to our state.
    state->start(chunk); // run the script!
    
    return 0;
}
```
> 0.000000

> 1.000000

> 2.000000

> 3.000000

> 4.000000

> 5.000000

> 6.000000

> 7.000000

> 8.000000

> 9.000000
