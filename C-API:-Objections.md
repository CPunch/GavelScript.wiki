Objections in GavelScript are handled through the [GavelObjection](C-API%3A-GavelObjection) class.

When compiling a script with [GavelCompiler](C-API%3A-GavelCompiler).compile() if it returns a NULL, you know an objection was thrown. You can then use [GavelCompiler](C-API%3A-GavelCompiler).getObjection() to get the corresponding Objection.

An example of this is:
```c++
GChunk* main = compiler.compile(); // returns a NULL pointer to a GChunk
if (main == NULL) {
    std::cout << compiler.getObjection.getFormatedStreing() << std::endl; // outputs the nicely formated Objection message
}
```

While running a chunk with [GState](C-API%3A-GState).start() if it returns false, you know an objection was thrown while running a state. You can also use [GState](C-API%3A-GState).getObjection() to get the corresponding Objection.

An example of both of these working together would be:
```c++
State* state = new GState();
Gavel::lib_loadLibrary(state);
GavelCompiler compiler("a = \"HELLO WORLD\"; b = 2; print(b-a);"); // syntax is correct, however you can't subtract a [STRING] from a [DOUBLE]
GChunk* mainChunk = compiler.compile();

if (mainChunk == NULL) { // this won't happen
    std::cout << compiler.getObjection().getFormatedString() << std::endl;
    exit(0);
}

if (!state->start(mainChunk)) { // if an error occured while trying to run mainChunk on the state, 
    std::cout << state->getObjection().getFormatedString() << std::endl; // print what happened

    // garbage collect lol
    delete state;

    exit(0);
}
```
>[*] OBJECTION! in [_main] (line 1): Attempt to perform arithmetic on two different datatypes! [STRING] with [DOUBLE]