This class serves as a base class for:

You should not use `physics::collider` but rather one of the above instead.

# Usage
Declare collider in a script scope.

Construct it's object with right parameters.

Subscribe to it's collision events lists or use it as a collider for rigidbody.

## Example
```c++
#pragma once
#include <physics.h>
#include <scripts_system.h>

namespace game {
	class player : public scripts_system::script {
	public:
		// ...

	private:
		void jump();
		void land(physics::collision_info ci);

		physics::rigidbody rb;
		physics::colliders::sphere col = physics::colliders::sphere(&rb, 1.5f); // if you want to use collider just for triggering events - skip the rigidbody

		float jump_force = 5.5f; // actually velocity [m/s]
		bool ready_to_jump = false;

		// ...
	};
}


void game::player::jump()
{
	if (ready_to_jump) {
		ready_to_jump = false;
		responsiveness = air_responsiveness;
		rb.velocity.y += jump_force;
	}
}

void game::player::land(physics::collision_info ci) {
	if (!ready_to_jump) {
		ready_to_jump = true;
		responsiveness = ground_responsiveness;
	}
	if (input_system::key_held[GLFW_KEY_SPACE]) jump();
 }
```