GavelScript is a single-header-library so to add it to your project is very simple and easy to do!

First, download gavel.h in the src/ directory of the repository and include it in your main cpp file, like so
```c++
#define _GAVEL_INIT
#include "gavel.h"
```

defining _GAVEL_INIT is important, but make sure that is only defined in one cpp file! If you need to use GavelScript in other files as well, make sure to just include the file, do NOT redefine _GAVEL_INIT!

That's it! You now have access to all of GavelScripts C API!