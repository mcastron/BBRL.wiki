In this section, we give you the keys to understand how different classes interact with one another in order to let you modify BBRL for your needs.

If you need more specific information on a given class, do not forget to check out its header. We put in a lot of efforts to allow everyone to understand the use and purpose of each method/attribute.

# Debugging mode
BBRL has a debugging mode, defined with the macro `NDEBUG`:

```cpp
... // Code compiled in both normal and debugging mode

#ifndef NDEBUG
... // Code compiled in debugging mode only
#endif

... // Code compiled in both normal and debugging mode
```

Most implemented classes have a method `void checkIntegrity() const`, the aim of which is to ensure its attributes are consistent. This method is generally called whenever a method of this class is able to modify its attributes.

In order to activate the debugging mode, you have to modify the `CMakeLists.txt` file before compiling BBRL.

```cmake
...

# ============================================================================
#	Compilation command
# ============================================================================
# ----------------------------------------------------------------------------
#	DEBUG
# ----------------------------------------------------------------------------
set(CMAKE_CXX_FLAGS "-O0 -g -Wall -W -Wextra -Wno-long-long -pedantic-errors") # <-- uncomment

# ----------------------------------------------------------------------------
#	VALGRIND
# ----------------------------------------------------------------------------
#set(CMAKE_CXX_FLAGS "-O0 -g")

# ----------------------------------------------------------------------------
#	GPROF
# ----------------------------------------------------------------------------
#add_definitions(-DNDEBUG)
#set(CMAKE_CXX_FLAGS "-O0 -pg")

# ----------------------------------------------------------------------------
#	RELEASE
# ----------------------------------------------------------------------------
#add_definitions(-DNDEBUG)            # <-- comment
#set(CMAKE_CXX_FLAGS "-g -O3 -fPIC")  # <-- comment

...
```

Note that if you want to run BBRL with `valgrind` or `gprof`, you can uncomment the corresponding line(s) before compiling  (do not try to activate several modes at the same time).


# Custom program
The necessity to write your own program based on the BBRL library can arise at some point. To this end, we included the file `src/custom.cpp`. This file is the main file of a program called `BBRL-custom`, which is built whenever you compile BBRL.

```cpp
#include <assert.h>
#include <fstream>
#include <iostream>
#include <string>
#include <vector>

#include "DDS/DDSLib.h"
#include "Utils/UtilsLib.h"

using namespace std;


int main(int, char*[])
{
     dds::init();
     
     
     /*   YOUR CODE HERE */
     
     
     //   Return
     return 0;
}
```

It is also important to note that `dds::init()` must be called before using any class/method from the `dds` namespace.
