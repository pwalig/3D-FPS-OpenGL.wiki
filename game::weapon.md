# Descripion
Base class for weapons. It is NOT a [[scripts_system::script]]. Does not update, does not have to be instantiated.

```c++
#include "weapon.h"
```

# Contents

- `game::weapon::shoot` - method defining shooting logic of a weapon

- `game::weapon::on_hit` - method defining what happens when shoot hits (usually deals damage) - should be called within `game::weapon::shoot` function.

- `game::weapon::on_miss` - method defining what happens when shoot misses - should be called within `game::weapon::shoot` function.

- `static` `game::weapon::hit_scan` - static method that can be called within `game::weapon::shoot` function of hit scan based weapons.