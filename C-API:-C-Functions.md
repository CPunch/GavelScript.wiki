To add your own C Function to be used in a GavelScript, you're going to add it to the enivronment of your mainChunk.

C Functions need to follow a specific function template, which is defined as so:
```c++
typedef GValue* (*GAVELCFUNC)(GState*, int);
```

Gavel C Functions also have a specific syntax. They need to return a [GValue](C-API%3A-GValue), and accept both a pointer to a the caller state ([GState](C-API%3A-GState)*) and the number of arguments passed (int). 
For example the C Function for print looks like so:
```c++
GValue* lib_print(GState* state, int args) {
    // for number of arguments, print
    for (int i = args; i >= 0; i--) {
        GValue* _t = state->getTop(i);
        std::cout << _t->toString();
    }
    std::cout << std::endl;

    // returns nothing, so return a null so the VM knows,
    return CREATECONST_NULL();
}
```

now to actually add it to the state's environment, you can use setGlobal like so:
```c++
yaystate->setGlobal("print", lib_print);
```