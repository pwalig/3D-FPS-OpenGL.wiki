# Description
Time elapsed since last frame in seconds.

Declared in time_system namespace in time_system.h file.

Meant to be read only. Modified only in main_file.cpp in main loop.

# Usage
Just read this value.

# Example
```c++
#include "time_system.h"

printf("%d\n", time_system::delta_time);
```