Wiki: Installation | [Architecture](Architecture) | [Configuring](ConfiguringSimulations)

---

# Table of Contents

  * [Installation](#installation)
    * [Windows](#windows)
      * [Install Unreal Engine 4.24 from Launcher](#install-unreal-engine-424-from-launcher)
      * [Build Unreal Engine 4.24](#build-unreal-engine-424)
      * [For Users](#for-users)
      * [For Repository Developers](#for-repository-developers)
    * [Linux Users](#linux-users)
      * [Install Unreal Engine 4.24](#install-unreal-engine-424)
      * [Generate and Build Makefiles](#generate-and-build-makefiles)
      * [Run the project in Editor or Game mode](#run-the-project-in-editor-or-game-mode)
    * [Linux Developers](#linux-developers)
      * [Updating MADARA and GAMS](#updating-madara-and-gams)
    * [Mac](#mac)
      * [Generate XCode Projects for UE4](#generate-xcode-projects-for-ue4)
      * [Build XCode Projects for UE4](#generate-xcode-projects-for-ue4)
      * [Generate and Build GamsPlugins](#generate-and-build-gamsplugins)

---

# Installation

## Windows

### Install Unreal Engine 4.24 from Launcher
  * From your Epic Games launcher, download the Unreal Engine 4.24

### Build Unreal Engine 4.24

UE requires VS 2017 to build at the moment. It does not support VS 2019+.

```
git clone -b 4.24 git@github.com:EpicGames/UnrealEngine.git
cd UnrealEngine
.\Setup.bat
.\GenerateProjectFiles.bat
UE.sln (this should open in VS 2017)

```

### For Users
  * Install Unreal Engine 4.24 from the Launcher
  * Download git for Windows (https://git-scm.com/download/win or https://gitforwindows.org/)
  * Download Visual Studio 2017 or Visual Studio 2019 and Add .NET and C++ support. The UE build system requires this.
  * Compile and install the GamsPlugin via the following on your command line ("cmd" in Start Menu)
```
git clone https://github.com/jredmondson/GamsPlugins.git
cd GamsPlugins
scripts\generate.bat
scripts\build.bat
GamsPlugins.uproject
```
  * Once the editor loads, allow the compile shaders to finish and then press play

### For Repository Developers
  * Download git for Windows (https://git-scm.com/download/win or https://gitforwindows.org/)
  * Download cmake for Windows (https://cmake.org/download/)
  * Download perl for Windows (http://strawberryperl.com/). Enable options that allow using `perl` from command line (i.e., add to PATH).
  * (Optional but HIGHLY RECOMMENDED) Download [Pathed Tools](http://www.p-nand-q.com/download/gtools/gtools-current.exe) (allows us to automate adding MADARA and GAMS libraries to your PATH). If you don't do this, you will need to go to Start->Edit Environment Variables and add `%MADARA_ROOT%\install\lib`, `%MADARA_ROOT%\install\bin`, `%GAMS_ROOT%\install\lib`, `%GAMS_ROOT%\install\bin` if you would like to use GAMS and MADARA libraries in your own applications. Install the Pathed tools to `C:\tools\gtools` and set %PATHED_ROOT% to the install location of `C:\tools\gtools` to automate the process of updating your PATH.
  * Download and install GAMS and MADARA via the following
```
mkdir \code
cd \code
git clone -b windows_fixes https://github.com/jredmondson/gams
git clone -b windows_fixes https://github.com/jredmondson/madara
gams\scripts\windows\base_build.bat vs2017 prereqs madara gams setenv
rem  ******************************************************************
rem  Note: If you don't use pathed above, you will have to set your
rem  environment variables manually with Start->Edit Environment Variables.
rem  See the GAMS installation wiki for more information.
```
  * Clone this repository to your computer
```
git clone https://github.com/jredmondson/GamsPlugins
```
  * Generate solution files and build the project
  * Option 1: Use one or more of the windows scripts
```
cd GamsPlugins
scripts\windows\package.bat   (this is an optimized cook/build for shipping)
scripts\windows\generate.bat  (generate the VS project files)
scripts\windows\build.bat     (build the solution)
```
  * Option 2:
    * Right click on GamsPlugins.uproject and select "Generate VS Studio project files"
    * Open GamsPlugins.sln and build project (Ctrl+Shift+B)

---

## Linux Users


### Install Unreal Engine 4.24
```
git clone -b 4.24 git@github.com:EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.sh
./GenerateProjectFiles.sh
make
export UE4_ROOT=`pwd`
```

Don't forget to set your UE4_ROOT to the UE 4.24 directory as above!

### Generate and Build Makefiles
```
git clone https://github.com/jredmondson/GamsPlugins.git
cd GamsPlugins
scripts/linux/generate.sh
scripts/linux/build.sh
```

### Run the project in Editor or Game mode
```
# to run in Editor mode do this:
scripts/linux/run_editor.sh

# or if you want to run in Game mode do this:
scripts/linux/run_game.sh
```

---

## Linux Developers

Following the instructions above in Linux Users will get you everything you need to use the GamsPlugins. However, if you're wanting to help with updating the Linux libraries for the GamsPlugins, please use the following process.

### Updating MADARA and GAMS

As of 4.24, we have to compile the MADARA and GAMS libraries with clang-8. Consequently, the following should build the libraries you need and copy them to your GamsPlugins directories.

```
mkdir projects
cd projects
git clone -b windows_fixes https://github.com/jredmondson/gams.git
git clone -b windows_fixes https://github.com/jredmondson/madara.git
git clone https://github.com/jredmondson/GamsPlugins.git
gams/scripts/linux/base_build.sh prereqs gams madara nocapnp clang-8 cmake
source ~/.gams/env.sh
GamsPlugins/scripts/linux/copy_libs.sh
```

---

## Mac

This is currently compiling but is failing during loading the project due to Thread Sanitizer conflicts. If you can help us debug this, it would be appreciated.

### Generate XCode Projects for UE4

```
git clone -b 4.24 git@github.com:EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.command
./GenerateProjectFiles.command
export UE4_ROOT=`pwd`
```

Save the UE4_ROOT variable to your environment variables (e.g., in .bashrc) for bash shell.

### Build XCode Projects for UE4

  * Open Xcode and Open Project "$UE4_ROOT/UE4.xcworkspace"
     * Select ShaderCompileWorker->My Mac as Target
        * Select Product->Build in the Menu
     * Select UE4->My Mac as Target
        * Select Product->Build in the Menu


### Generate and Build GamsPlugins
  * Run the following script

```
$GAMSPLUGINS_ROOT/scripts/mac/generate.sh
```

  * Open Xcode and open the project GamsPlugins.xcworkspace
    * Select Product->Build
  * Note that when you try to run this, it currently fails due to dlopen failure. However, otool is reporting all dependencies of the generated dylibs to be complete, so we're not sure what is causing this failure. If you have suggestions, please let us know, but everything appears to be building and linking correctly up to the final GamsPlugins.dylib linking.

---

# Keep Exploring

Wiki: Installation | [Architecture](Architecture) | [Configuring](ConfiguringSimulations)