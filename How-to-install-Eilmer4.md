### Install Prerequisites

To build Eilmer and other programs in the toolkit, the following packages will be required:

1. D compiler

    Binary releases for the latest stable release of the LLVM D compiler (ldc2 and ldmd2) may be found [here.](https://github.com/ldc-developers/ldc/releases) An install guide for the LLVM D compiler is available [here.](https://gdtk.uqcloud.net/docs/getting-started/install-d-compiler/)

    * Download the latest stable release unless you are on a system with an old GLIBC (GNU C Library). Some systems with older versions of the core GLIBC system binaries may be incompatible with newer versions of the ldc2 compiler. You will know it this applies for you when you get a GLIBC error at while building *Eilmer*. In this case, you have to install and older version of ldc2. **Version 1.30.0** of the ldc2 is the oldest known compiler version that works with *Eilmer*. 

    * Unpack the compiler folder by usingthe commands below

   ```
   cd
   mkdir -p opt/ldc2  
   tar -Jxvf ldc2-1.41.0-linux-x86_64.tar.xz -C opt/ldc2 --strip-components=1
   ```

    * Set your PATH variable so that it can find the binaries in the bin/ subdirectory of what you just unpacked.

    ```
    cd
    vim ~/.bashrc
    export PATH=$HOME/opt/ldc2/bin:$PATH
    source ~/.bashrc
    ```

2. C compiler

    GNU compiler is a good option and comes standard on most systems.

3. The gfortran compiler (and 32-bit libraries)

    * gfortran and gfortran-multilib on Debian/Ubuntu/Mint

    * gcc-gfortran on RedHat/CentOS/Fedora

4. git (to clone the repository)

5. readline development package:

    * libreadline-dev on Debian/Ubuntu/Mint

    * readline-devel on RedHat/CentOS/Fedora

6. ncurses development package:

    * libncurses5-dev on Debian/Ubuntu/Mint

    * ncurses-devel on RedHat/CentOS/Fedora

7. openmpi development package:

    * libopenmpi-dev on Debian/Ubuntu/Mint
    
    * openmpi-devel on RedHat/CentOS/Fedora (after install on RedHat-family systems, load 

    with module load mpi/openmpi-x86_64, and you might like to place that in your .bashrc file so that it’s loaded every time you start a session)

8. plotutils development package:

   * libplot-dev on Debian/Ubuntu/Mint

   * plotutils-devel on RedHat/CentOS/Fedora (for CentOS 8.x, enable PowerTools repo)

9. foreign-function interface packages for Python and Ruby:

   * python3-cffi on Debian/Ubuntu/Mint and RedHat/CentOS/Fedora

   * ruby-ffi on Debian/Ubuntu/Mint

Additionally, if you want to run the test suite, you will require:

* Ruby package

* TCL package

* the Python sympy package

### Getting the source code 

If you would like to be an "end-user" and not planning to make modifications/developments on the code, you may directly clone the repository(i.e. folder) of the code to your local computer.

```
git clone https://github.com/gdtk-uq/gdtk.git
```

If you want to be on developer-side :rocket: go to bottom of this page and read the section ***Installation Notes for Developers***.

### Installing Eilmer

To compile and install Eilmer, move into the eilmer source area and use *make* to coordinate the compiling and installing. 

```
cd gdtk/src/eilmer
make install
```
You can install any solver that is located under the gdtk/src path by following the method given above. Another way to install the solvers is as follows (RECOMMENDED !!!!!!):

```
cd gdtk/install-scripts
./install-solvers.sh
```  

If installation is successfull, you should see the following message at the end:
```
Build and install successful for FLAVOUR=fast.
```

If installation failed somehow, you will see the following messages in terminal:

```
make: *** [makefile:612: gdtk-module] Error 1
Build and install failed for FLAVOUR=fast.
```

In this case, it is recommended to addthe following  enviromental variables in bashrc file and retry building:

```
export DGD_REPO=$HOME/gdtk
export DGD=${HOME}/gdtkinst
export PATH=$PATH:$DGD/bin
export PATH=${PATH}:${DGD}/bin:${HOME}/opt/ldc2/bin
```

When installation is completed successfully, the complete list of environmenatl variables below should be in bashrc file:

```
export PATH=$HOME/opt/ldc2/bin:$PATH
export DGD_REPO=$HOME/gdtk
export DGD=${HOME}/gdtkinst
export PATH=$PATH:$DGD/bin
export PATH=${PATH}:${DGD}/bin:${HOME}/opt/ldc2/bin
export DGD_LUA_PATH=$DGD/lib/?.lua
export DGD_LUA_CPATH=$DGD/lib/?.so
export PYTHONPATH=${PYTHONPATH}:${DGD}/lib
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${DGD}/lib
```

### Check If Everything is OK

You can try to run a tutorial to ensure the solver is installed.

```
cd gdtk/examples/eilmer/2D/sharp-cone-20-degrees/sg-minimal/
ls
cone20.lua  ideal-air.inp  run.sh
vim run.sh 
```
Comment out some of the targest in run.sh file (Running whole analysis would take long time)

```
#!/bin/bash
# run.sh
prep-gas ideal-air.inp ideal-air-gas-model.lua
e4shared --prep --job=cone20
#e4shared --run --job=cone20 --verbosity=1 --max-cpus=2
#e4shared --post --job=cone20 --vtk-xml \
#        --add-vars="mach,pitot,total-p,total-h"
```
Then close the file and run the tutorial

```
./run.sh
```

You should see an output similar to the following:

```
Species database loaded from:   /home/cookiemonster/gdtkinst/data/species-database.lua
Eilmer 4.0 compressible-flow simulation code.
Revision-id: e0ab4d26
Revision-date: Thu Feb 12 10:27:09 2026 +1000
Compiler-name: ldc2
Build-date: Fri Feb 13 15:04:54 +03 2026
Build-flavour: fast
Profiling: omitted
Capabilities: multi-species-gas multi-temperature-gas MHD turbulence.
Parallelism: Shared-memory
Begin preparation stage for a simulation.
Loading prep.lua...
Done loading prep.lua
Mach 1.5 flow over a 20 degree cone.
Build config files for job:     cone20
Done building config files.
NOTE: shock detector is on.
NOTE: shock detector is on.
Done building grid and flow files.
Done.
```

Now you are ready to dive in :fire:.

-----------
### Installation Notes for Developers
It is highly recommended to create a fork of the repository in your personal GitHub profile. In this case, you can create an account on GitHub, go to the original repository of the code and create a "copy" of it by forking (different from branching, which is more suited for **official** contributors of the code). 

Forking creates a personal copy of a repository under your own GitHub account.

Example:

Original repository:
gdtk-uq/gdtk

My fork:
your-username/gdtk

#### Typical Development Workflow

1. Fork the original repository on GitHub.
2. Clone your fork locally:

```
git clone https://github.com/your-username/gdtk.git
```
3. Create a development branch

When you download the source code to your computer, you will be working on the code on your own master branch. If you want, you can keep the code on this branch as an original copy and you can make modifications to the code on a new branch(not master). 

```
git checkout -b my-branch
```

You can check the current working branch after you switch to the new branch.

```
git status
```
4. Modify source files and commit changes.
5. "Push" to your fork:

```
git push origin my-branch
```

#### Repository Structure

- **Upstream (original source):** `gdtk-uq/gdtk`
- **My fork (GitHub):** `your-username/gdtk`
- **Local repository (computer):**
  - `master` → tracks upstream
  - `my-branch` → development branch

#### How to Stay Updated?

After forking, your repository does not automatically receive updates from the original repository (upstream).

Upstream may include:

* Bug fixes

* Performance improvements

* New features

* Stability updates

You must manually synchronize your fork. Then "pull" the updated version of the code to your local computer. After that, you will need to rebuild your installation (Go and check the section ***Installing Eilmer***).


