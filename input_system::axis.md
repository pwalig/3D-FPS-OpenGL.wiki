# Usage
Construct axis object in game::your_script scope.
To get axis value call axis::state()

## Example
```c++
#include"axis.h"
#include"time_system.h"

namespace game {
	class my_script {
	private:
		input_system::axis a = input_system::axis(GLFW_KEY_UP, GLFW_KEY_DOWN);
		float x = 0.0f;
		
		// ...
	public:
		virtual void update();
		
		// ...
	};
}

// ...

void game::my_script::update(){
	x += a.state() * (float)time::delta_time;

	// ...
}
```
