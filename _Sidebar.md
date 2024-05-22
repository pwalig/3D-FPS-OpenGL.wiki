[[Home]]

[[Git Workflow]]

[[Issues]]

[[Coding Rules]]

[[Skrypty-Tutorial]]

[[Useful resources]]

# Game Structure
* [[ideas]]
* [[lore]]
* [[tutorial]] (how to play)
* guns
  * pistol
  * ...
* enemies
  * ...

# Code Structure
* [[engine]]
  * [[engine::event_subscription_list]]
  * [[engine::object_subscription_list]]
* [[scripts_system]]
  * [[scripts_system::script]]
  * [[scripts_system::instantiate()]]
  * [[scripts_system::destroy()]]
  * [[scripts_system::find_script()]]
  * [[scripts_system::find_scripts()]]
  * [[scripts_system::find_script_of_type()]]
  * [[scripts_system::find_scripts_of_type()]]
* [[scene_loader]]
  * [[scene_loader::load_scene()]]
  * [[scene_loader::un_load_scene()]]
  * [[scene_loader::keep_on_un_load]]
  * [[scene_file]]
* [[time_system]]
  * [[time_system::delta_time]]
  * [[time_system::time_scale]]
  * [[time_system::timer]]
* [[input_system]]
  * [[input_system::key_held]]
  * [[input_system::key_events]]
  * [[input_system::subscribe()]] (deprecated)
  * [[input_system::axis_state()]]
  * [[input_system::key_bind]]
  * [[input_system::axis]]
  * [[input_system::double_axis]]
  * [[input_system::triple_axis]]
  * [[input_system::axis2]]
  * [[input_system::double_axis2]]
  * [[input_system::triple_axis2]]
  * [[input_system::axis-choice]]
* [[renderer]]
  * [[renderer::camera]] (to do)
  * [[renderer::model]]
  * [[renderer::mesh]]
  * [[renderer::material]]
* [[physics]]
  * [[physics::collider]]
  * [[physics::colliders]]
    * [[physics::colliders::aabb]]
    * [[physics::colliders::sphere]]
    * [[physics::colliders::plane]]
    * [[physics::colliders::box]] (to do)
  * [[physics::rigidbody]]
  * [[physics::ray]]
  * [[physics::ray_intersection_info]]
  * [[physics::ray_cast()]]
  * [[physics::ray_cast_all()]]
* [[ui_system]]
  * [[ui_system::ui_visual]]
    * [[ui_system::ui_image]]
    * [[ui_system::ui_text]]
  * [[ui_system::ui_button]] (to do)
  * [[ui_system::ui_slider]] (to do)
* [[game]]
  * [[game::entity]]
  * [[game::enemy]]
  * [[game::player_script]]
  * [[game::player_ui]]
  * [[game::fly_cam]]
  * [[game::projectile]]
  * [[game::physics_object]]
  * [[game::weapon]]
