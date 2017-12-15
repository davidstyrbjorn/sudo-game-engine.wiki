# The power of Sudo Game Engine
Getting started with a game in Sudo is easy, if you've used Unity before the behaviour setup is very much alike.
The following code example is the simplest way to get Sudo up and running

![Creating a game window example](https://i.imgur.com/ylLtuQp.png)

`#include<sudo.h>`<br>
This line simply includes all the .h files, this includes everything you will be using from the engine so this is the only header you need to include.
<br>

`using namespace sudo`<br>
Every class inside the Sudo Engine is wrapped inside the sudo namespace <br>
Following is a list of namespaces inside Sudo
* sudo::graphics
* sudo::math
* sudo::sudo_system
* sudo::ecs
* sudo::utility
<br>

`class YourGame : SudoClass`<br>
The main application class has to inherit from the SudoClass, this class lets you override behaviours like Start, Update etc. These behaviours gets called from the main engine loop.
<br>

`SudoCore engine`<br>
This object is the main engine class, this class will need a reference to __this__ main application class to call the behaviours as stated before. More on this when we call its .init() method.
<br>

`YourGame()`<br>
`{`<br>
`engine.init(math::Vector2(800, 600), "Your Window Caption!", this);`<br>
`}`<br>
This piece of code basically inits the engine, before this call nothing has actually happend. The first parameter represents the window size in pixels the second parameter represents the windows caption and the last parameter passes in __this__ class letting the engine know which behaviours to call on in the main engine loop.
<br>

`void Start() SUDO_BEHAVIOUR;`<br>
`void Update(float deltaTime) SUDO_BEHAVIOUR;`<br>
`void Render() SUDO_BEHAVIOUR;`<br>
These are the actual behaviour methods mentioned earlier, more on these later but all these get called upon by the engine object. deltaTime is in milliseconds and Start gets called before Update.

`YourGame *game = new YourGame();`<br>
This last line in the entry point function should be pretty self explanatory, when the constructor->engine->init() gets called the engine starts to run.