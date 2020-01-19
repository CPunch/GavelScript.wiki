Chunks can also be serialized into a stream of binary data. This can be accomplished using the [GavelSerializer and GavelDeserializer](C-API%3A-GSerialize) classes. For example, 

```c++
GavelCompiler testScript(R"(
    function fact(i) 
        if (i == 0) then
            return 1;
        end
        return i*fact(i-1);
    end

    x = 5;
    print("The factorial of ", x, " is ", fact(x));
)");
GState* yaystate = new GState();
GChunk* mainChunk = testScript.compile();


// testing the deserializer!!
GavelSerializer testSerializer;
std::vector<BYTE> data = testSerializer.serialize(mainChunk);
GavelDeserializer testDeserializer(data);
mainChunk = testDeserializer.deserialize();

// loads print
Gavel::lib_loadLibrary(yaystate);

// runs the script
yaystate->start(mainChunk);
```

This will output "The factorial of 5 is 120".