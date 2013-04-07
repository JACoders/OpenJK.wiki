Jedi Academy is based on idTech 3, the Quake 3 Engine, albeit heavily modified. As such, the basics are the same. The most notable difference is that there are two executables - jasp.exe for the Singleplayer and jamp.exe for the Multiplayer - and that the Quake Virtual Machine is not used anymore. (It is still used in Jedi Outcast though.)

For the Multiplayer, there are four components:

* The engine, jamp.exe. This contains all the rendering, sound, networking code etc. It then loads the game code from the other components.
* The server game code, jampgamex86.dll, mostly located in codemp/game.
* The client game code, jampcgamex86.dll, mostly located in codemp/cgame.
* The UI code, uix86.dll, mostly located in codemp/ui.

The assets and DLLs are usually loaded from the base/ directory, but you can load a mod in a different directory that will shadow existing files in the virtual filesystem, meaning you can change the DLLs to modify how the game plays. The code for the DLLs has been available for a long time in the form of the MP SDK and multiple mods have been created using it, for example Lugormod. The engine however has been closed source for almost ten years.

The Singleplayer is mostly the same (at this high level), but:

* The UI code is merged with the engine in jasp.exe
* The server and client game code are merged in jagamex86.dll
* JASP.exe and jagamex86.dll code is located in /code/
* OpenJK is capable of running modified versions of JK2's jk2gamex86.dll, which is similar to jagamex86.dll. This code is located in /codeJK2/

None of this code was available before.