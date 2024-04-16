# Example Usage
```c++
#include<timer.h>
time::timer t; // declare timer object
t.events.subscribe([](){printf("hello world!\n");}) // set what function to call when timer finishes
t.start(5.0f) // set timer for 5 seconds
```