PE-sieve is dedicated to work on Windows (>= XP). It was tested with multiple versions of Visual Studio. <br/>
You need to have [git](https://git-scm.com/downloads) and [CMake](https://cmake.org/) installed on your system.

### Clone the repository
In order to fetch PE-sieve along with it's submodules, you need to use recursive cloning:
```
git clone --recursive https://github.com/hasherezade/pe-sieve.git
```

### Generate a project
Use CMake to generate a Visual Studio project:<br/>
1. Supply the path to the cloned repository as `Where is the source code` .
2. Specify the directory where you want to keep your project as `Where to build the binaries`. 
3. Press `Configure` to load the build options.<br/>
You can configure the PE-sieve to be built in one of the 2 flavors: 
+ as an EXE (default) 
+ as a DLL (enabled by the option: `PESIEVE_AS_DLL`):

![Build as a DLL](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/cmake_build.png)

4. After configuring the project, press `Generate`
5. Open the created project in Visual Studio and build it.
