# Common Startup
Download the code off of this repository (or fork it, if you would like to contribute back. Either way, you MUST adhere to the GPL (so your project must be open-sourced)).

# Using CMake

**Note**: There is no proper CMake support for the JK2SP Mod (from codeJK2) yet.

CMake is a cross-platform makefile generator. Using CMake you can create Visual Studio projects for Windows, or mingw32 Makefiles should you prefer those, and Makefiles for Linux and so on. So how do you use it?

1. Get [CMake](http://www.cmake.org/) for your platform.
2. Get the OpenJK code.
3. Get the dependencies. In Windows, they're included. (Although external version of the libraries can be used.) Otherwise, consult the Readme for a list of required libraries, like zlib and OpenAL.
4. Create a build folder. This is so you can easily clean up the generated files, since there's no `cmake clean`: `mkdir build`
5. Run cmake in said directory. First, enter it via `cd build`. Then, run cmake. You'll need to supply a couple of parameters - firstly, you can set the Generator, i.e. what kind of makefile/project you'd like to be generated, via `-G <generator-name>`. For a list of available generators see `cmake -h`. You'll also need to provide the location you downloaded OpenJK to. If you've created the build directory inside that folder, that'll be `..`. Lastly, you can set various options, most importantly which projects should be generated. This is done via `-D <option name>=<value>`, though it's much easier to just enter interactive mode via `-i`. Your selections will be cached.

   So in the end you'll have something like this: `cmake -G "Visual Studio 10" -i ..`
6. This will generate the the requested makefile/project, which you can then use as usual. In the example above, the next step would be opening the generated *OpenJK.sln* with Visual Studio and building as usual.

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