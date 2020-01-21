GValues are the base class for all datatypes in GavelScript. The type information is stored in a member called 'type.'

GValue.type will be one of these enums (GAVEL_TYPE)

| Name | Description |
| --- | --- |
| GAVEL_TNULL | This type is a representation of a None datatype |
| GAVEL_TBOOLEAN | Represents a bool value |
| GAVEL_TDOUBLE | Holds numerical values |
| GAVEL_TSTRING | Holds a std::string value |
| GAVEL_TCHUNK | A wrapper for the [GChunk](C-API%3A-GChunk) class, callable |
| GAVEL_TCFUNC | A wrapper for C Functions, callable |
| GAVEL_TTABLE | GavelScript's [basic data structure](Syntax%3A-Data-Structures) |

A basic synopsis of the GValue class:

| Member | Description |
| --- | --- |
| BYTE type | Tells the GVM what datatype it is (SEE GAVEL_TYPE), however for custom GValue types refrain from using 0-6 |
| BOOL isReference | If set to true, the GVM will disable cloning when copying this GValue to/from the stack and local storage |
| --- | --- |
| virtual bool equals(GValue*) | This method will compare the passed GValue* and return true if the two datatypes are comparable and the same |
| virtual bool lessthan(GValue*) | This method will compare the passed GValue* and return true if the passed GValue* is greater than it |
| virtual bool morethan(GValue*) | This method will compare the passed GValue* and return true if the passed GValue* is less than it |
| virtual std::string toString() | Will return a std::string representation of the GValue, eg. "3.3" |
| virtual std::string toStringDataType() | Will return a std::string representation of the data type, eg. "[DOUBLE]" |
| virtual GValue* clone() | This will clone the datatype properly |
| virtual int getHash() | This will return a hash representation of the GValue |

> NOTE: Currently GValue.getHash() is not guaranteed to be unique!

There are some very useful macros for easily turning GValues into primitive c++ datatypes.

| Type | Get Macro | Create Macro | C++ Datatype | 
| --- | --- | --- | --- |
| GAVEL_TNULL | N/A | N/A |
| GAVEL_TBOOLEAN | bool READGVALUEBOOL(GValue*) | GValue* CREATECONST_BOOL(bool) | 
| GAVEL_TDOUBLE | double READGVALUEDOUBLE(GValue*) | GValue* CREATECONST_DOUBLE(double) |
| GAVEL_TSTRING | std::string READGVALUESTRING(GValue*) | GValue* CREATECONST_STRING(std::string) |
| GAVEL_TCHUNK | [GChunk](C-API%3A-GChunk)* READGVALUECHUNK(GValue*) | GValue* CREATECONST_CHUNK([GChunk](C-API%3A-GChunk)*) |
| GAVEL_TCFUNC | [GAVELCFUNC](C-API%3A-C-Functions) READGVALUECFUNC(GValue*) | GValue* CREATECONST_CHUNK([GAVELCFUNC](C-API%3A-C-Functions)*)
