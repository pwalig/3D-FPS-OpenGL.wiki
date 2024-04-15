Full signature: `class` `engine::script`

Class is meant to be abstract. Should be overridden. Place your custom classes that inherit from `engine::script` in namespace `game`

* methods
  * `engine::script::init()` - called during opengl init, use for memory allocation.
  * `engine::script::start()` - called once just before game loop, use for setup
  * `engine::script::update()` - called ever iteration of game loop
  * `engine::script::free()` - called on opengl free, use for freeing memory allocated on `game::script::init()`

All methods are called by `engine::call_events()`, after object has been registered with: `engine::subscribe(&object)`. Methods can be registered individually with: `engine::subscribe(std::bind(&game::your_script::method, &object)`.