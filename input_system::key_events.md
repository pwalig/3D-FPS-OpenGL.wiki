# Description
A global 2D array of [[engine::event_subscription_list]]s. Indexed by `GLFW_KEY_...` or `GLFW_MOUSE_...` and `GLFW_PRESS` or `GLFW_RELEASE`.

Example: all events from `input_system::key_events[GLFW_KEY_A][GLFW_PRESS]` Will be called when `A` is pressed on the keyboard.

For handling [[engine::event_subscription_list]] refer to it's site.

Usage of this array is unadvised. Use [[input_system::key_bind]] instead.

```c++
#include "input_system.h"
```