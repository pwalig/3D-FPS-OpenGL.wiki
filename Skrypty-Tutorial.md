# Po co to?
Każdy szanujący się silnik do gier ma system sktyptów. Ma go po to żeby dało się wygodnie tworzyć grę nie musząc odwoływać się do żadnych niskopoziomowych systemowych wartości oraz by łatwiej iterować nad pomysłami.

Każdy skrypt ma funkcje takie jak:
* `update()` - tutaj wpisujemy kod, który ma się wydarzyć w każdej klatce gry
* `start()` - kod, który wykona się raz - na początku
* `init()` - kod, który wykona się raz - na początku, ale przed funkcją start
* `free()` - kod, który wykona się raz - na końcu programu, jeżeli obiekt jeszcze istnieje
* `on_destroy()` - kod który wykona się raz - gdy obiekt klasy skryptu zostanie zniszczony de facto destruktor klasy
* `on_instantiate()` - kod który wykona się raz - gdy zostanie stworzony obiekt skryptu de facto konstruktor klasy
* `on_collision_enter(collision_info)` - wykona się raz gdy skojarzony ze skryptem collider wejdzie w kolizję po raz pierwszy
* `on_collision_stay(collision_info)` - wykonywany w każdej klatce, w której skojarzony ze skryptem collider koliduje z innym colliderem
* `on_collision_exit()` - wiadomo

Skrypt nie musi implementować ich wszystkich.

Pierwsze 4 dziedziczysz ze scripts_system::script, zamiast on_instantiate() i on_destroy() korzystasz z konstruktora i destruktora, z ostatnich 3 skorzystasz tworząc pole typu physics::collider i subskrybując na jego listy.

# Jak się z tego korzysta?
Piszesz dowolną klasę w namespace game:

my_script.h
```c++
#pragma once
#include "scripts_system.h"

namespace game {
	class my_script : public scripts_system::script {
	public:
		my_script(); // konstruktor - on_instantiate()
		void init() override;
		void start() override;
		void update() override;
		void free() override;
		~my_script();  // destruktor - on_destroy()

		// other public members

	private:
		// private members
	};
}
```
my_script.cpp
```c++
#include "my_script.h"

void game::my_script::my_script() {
	// this code will execute once on creation of a my_script object
}

void game::my_script::init() {
	// this code will execute once on program init
}

void game::my_script::start() {
	// this code will execute once just before game loop
}

void game::my_script::update() {
	// this code will execute once every program step
}

void game::my_script::free() {
	// this code will execute once on program free
}

void game::my_script::my_script() {
	// this code will execute once upon deletion of this object
}

// other members definitions
```

Gdzieś jeszcze nie mamy ustalone gdzie (na razie jako globalna zmienna w main_file.cpp) tworzysz instancję klasy (obiekt typu) `game::my_script`:
```c++
game::my_script my_object;
```
I (na razie w initOpenGLProgram) podajesz go do scripts_systemu:
```c++
scripts_system::subscribe(&my_object) // funkcja wymaga wskaźnika na objekt
```
(potem planuję by obiekty dodawały się same w konsturktorze).

# Nie wiem co mam w tym napisać
Skrypty są po to by tworzyć:
* przeciwników
* interaktywne elementy otoczenia

Tworzysz jedną klasę - wzór i wiele instancji - jest wielu przeciwników na planszy, którzy są tego samego typu.

* skrypty zarządzające grą - pauzowanie, przechodzenie do main menu, wybór poziomu, zapisywanie gry

Skrypty zarządzające wymagają jednej i dokładnie jednej instancji