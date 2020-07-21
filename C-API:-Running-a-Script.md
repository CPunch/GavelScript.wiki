# Running scripts

Running scripts is fairly easily. First of all you'll need to setup a GState. You can use Gavel::newState() to get a new state like so:

```c++
    GState* state = Gavel::newState();
    GavelLib::loadLibrary(state); // loads standard library to the state
```

After you've grabbed a state and loaded the standard library, you'll want to actually compile your script into a GObjectFunction for the state to run!

```c++
    std::string script = "print(\"hello world!\")";

    // compile the script
    GavelParser compiler(script.c_str());
    if (!compiler.compile()) { // compiler objection was thrown
        // print objection and exit
        std::cout << compiler.getObjection().getFormatedString() << std::endl;
        exit(1);
    }

    GObjectFunction* mainFunc = compiler.getFunction();
```

After we've compiled our script, we'll pass the generated GObjectFunction to our state to run!

```c++
    if (state->start(mainFunc) != GSTATE_OK) {
        // objection occurred
        std::cout << state->getObjection().getFormatedString() << std::endl;
    }

    // after executing clean up our function and state!
    delete mainFunc;
    Gavel::freeState(state);
```

and if all is well, we should see this in our output!
> hello world!

Now, this is *with* handling all of the objections, however that isn't needed for start() if you were in a pinch.
