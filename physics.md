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
  * [[physics::ray_cast()]]
  * [[physics::ray_cast_all()]]
* structs
  * [[physics::collision_info]]
  * [[physics::ray_intersection_info]]
* classes
  * [[physics::ray]]
  * [[physics::rigidbody]]
  * [[physics::collider]]
  * [[physics::colliders::sphere]]
  * [[physics::colliders::aabb]]
  * [[physics::colliders::plane]]

# Layers system
Every [[physics::collider]] can be assigned to a layer (0 - 15, 16 layers in total). `bool physics::collision_matrix[16][16]` defines which layers can collide with each other.