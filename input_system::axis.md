# Usage
Construct axis object in game::your_script scope.
To get axis value call axis::state()

## Example
```c++
#include"axis.h"
input_system::axis a = input_system::axis(GLFW_KEY_UP, GLFW_KEY_DOWN);

void game::my_script::update(){

