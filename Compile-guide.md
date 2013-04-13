# Common Startup
Download the code off of this repository (or fork it, if you would like to contribute back. Either way, you MUST adhere to the GPL (so your project must be open-sourced)).

# Using CMake

## Singleplayer

There is no singleplayer support for CMake yet

## Multiplayer

Get [CMake](http://www.cmake.org/) for your platform. If you're not Windows, you'll also need zlib and OpenAL dev packages.

Then, open a command line in the folder you downloaded OpenJK to (that folder should contain the Readme.md) and enter

    mkdir build

That will create a folder called build where you'll create the Makefile/Projects in. This is so they don't get put in the source directories and can be easily removed later. You only need to do this once, for obvious reasons.

    cd build

Open said directory.

    cmake ..
    cmake -G "Visual Studio 10" ..
    cmake -D CMAKE_INSTALL_PREFIX:PATH=/usr ..

Then you'll want something along the lines of this. The first one is the simplest version - tell CMake to use the CMakeLists.txt from the parent directory (".."). You can specify a generator to use (i.e. what kind of Oroject/Makefile you'd like) using *-G <generator-name>* - for a list of available generators use

    cmake -h

Lastly, you can create cmake cache entries using *-D<var>:<type>=<value>* - those will be remembered for future runs. The *CMAKE_INSTALL_PREFIX* defines where to put the stuff when you do the equivalent of

    make install

for your build environment.

So for a full build on Linux it could look something like this:

    mkdir build
    cd build
    cmake -D CMAKE_INSTALL_PREFIX:PATH=/home/jedi/games/OpenJK/GameData ..
    make
    make install

# Windows

## Microsoft Visual Studio
### Singleplayer
Open the code/JediAcademy.sln using Visual Studio. Set your desired settings (Debug/Release), and hit Build Solution. It should now compile and be usable. It'll be located in code/Debug, or code/Release, accordingly.

**Caution:** Singleplayer will give you assertion failures for missing shaders, which is quite common. Just hit ignore on them.

### Multiplayer
Open the codemp/OpenJK.sln using Visual Studio. Set your desired settings (Debug/Release), and hit Build Solution. It should now compile and be usable. It'll be located in ../build/

# Macintosh
Currently no Macintosh info. It is in the works, we are waiting for Aspyr/more info. Stay tuned.

# Linux
Currently no information yet, Linux hasn't been compiled for yet. We'll need SDL for Linux first, and the CMake project part fixed.
exidl has a branch with linuxjampded and soon linux client.

# Other Platforms