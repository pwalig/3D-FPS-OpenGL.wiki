# Description
namespace `input_system`

Handles input. Calls functions/ methods that subscribed to chosen input action (key presses / releases). Also keeps track of held buttons.

# Contents
* variables
  * [[input_system::key_held]]
  * [[input_system::key_events]]
* functions
  * [[input_system::subscribe()]] (deprecated)
  * [[input_system::axis_state()]]
* classes
  * [[input_system::key_bind]]
  * [[input_system::axis]]
  * [[input_system::double_axis]]
  * [[input_system::triple_axis]]
  * [[input_system::axis2]]
  * [[input_system::double_axis2]]
  * [[input_system::triple_axis2]]
(Axis2 classes are analogous to axis classes. They only differ in internal implementation. For tips on which one to choose refer to [[input_system::axis-choice]].)

# Usage
Subscribe to key press / release using: [[input_system::subscribe()]], or use one of the axis classes or [[input_system::key_bind]] class.
