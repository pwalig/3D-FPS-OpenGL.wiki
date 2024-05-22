# Description
Function finds script by its' name and it's type. Returns pointer to a [[scripts_system::script]] or it's subclass specified by type parameter. Takes `std::string` as argument and a type parameter. Returns `nullptr` if no script matched the requirements.

```c++
#include "scripts_system.h"
```

# Usage
```c++
#include "scripts_system.h"
game::player* pl = scripts_system::find_script_of_type<game::player>("player");
if (pl != nullptr) {
    // do something with pl
}
```

# See also
  * [[scripts_system::find_script()]]
  * [[scripts_system::find_scripts()]]
  * [[scripts_system::find_scripts_of_type()]]

for alternative methods of finding game scripts.