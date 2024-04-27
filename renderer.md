Module for handling the rendering.

contains:
* variables:
  * [[renderer::P]]
  * [[renderer::V]]
  * [[renderer::all_models]]
  * [[renderer::list_to_render]]
* sub namespaces:
  * [[renderer::camera]]
* functions
  * [[renderer::draw_scene]]
* structs:
  * [[renderer::model]]
  * [[renderer::mesh]] (to do)
  * [[renderer::material]] (to do)

# Usage
To use renderer (for now) just `push_back` and `pop_back` `models` onto / from [[renderer::all_models]].