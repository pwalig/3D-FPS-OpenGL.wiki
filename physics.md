# Description
namespace `physics`

Handles physics simulation.

# Contents
* variables
  * `physics::gravity` - constant value equal to: `glm::vec3(0,-9.81,0)`
* functions
  * [[physics::run()]] - updates rigidbodies, checks for collisions, responds to collision events
  * [[physics::collide()]] - collision response
  * [[physics::get_collision_info()]] - checks for collision and provides details about the collision
  * [[physics::check_collision()]] - checks for collision between to given colliders with [[physics::get_collision_info()]] and applies collision response to corresponding rigidbodies using [[physics::collide()]]
* structs
  * [[physics::collision_info]]
* classes
  * [[physics::rigidbody]]
  * [[physics::collider]]
  * [[physics::colliders::sphere]]
  * [[physics::colliders::aabb]]
  * [[physics::colliders::plane]]