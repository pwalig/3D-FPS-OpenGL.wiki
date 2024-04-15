Full signature: `class game::script`

* methods
  * `game::script::init()` - called during opengl init, use for memory allocation.
  * `game::script::start()` - called once just before game loop, use for setup
  * `game::script::update()` - called ever iteration of game loop
  * `game::script::free()` - called on opengl free, use for freeing memory allocated on `init()`

All methods are called by `engine::call_events()`, after object has been registered with: `engine::subscribe(&object)`