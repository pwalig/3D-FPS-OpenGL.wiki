# Description
Base class for anything that has hp and can "die".

Obvious usages are:
* [[game::player]]
* [[game::enemy]]

but you can (and should) use this also for things such as:
* exploding barrels
* breakable environment elements
* traps

, because [[game::projectile]]s, and hit_scan based [[game::weapon]]s usually look for this type of scripts.

```c++
#include "entity.h"
```

# Usage
Just derive from `game::entity`.

```c++
#include "entity.h"
namespace game {
    class my_entity : public game::entity {
        // ...
    };
}
````