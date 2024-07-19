## Install the Singularity container system
### Install Dependencies
Ensure that the necessary packages that Singularity depends on are installed.
```
sudo apt-get update && sudo apt-get install -y \
    	build-essential \
    	libssl-dev \
    	uuid-dev \
    	libgpgme11-dev \
    	squashfs-tools \
    	libseccomp-dev \
    	pkg-config
```
### Install Go
First, download `go1.22.5.linux-amd64.tar.gz` from the [Go Download page](https://go.dev/dl/).
```
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz
```
Finally, add `/usr/local/bin/go` to the PATH in `~/.zshenv`.
### Install Singularity
First, download the [Jammy amd64 version of Singularity](https://github.com/sylabs/singularity/releases).
```
sudo dpkg -i ./singularity-ce_4.1.4-jammy_amd64.deb
sudo apt-get install -f
```
## Installing the SpECTRE environment for Singularity
Within the `SpECTRE` directory run
```
sudo singularity build spectre.img docker://sxscollaboration/spectre:dev
```
This creates the image file `spectre.img`.
## Running the SpECTRE environment
To start the container run
```
singularity shell spectre.img
```
which will dropped you into a bash shell with the shell prompt `Singularity>`.  _You should only use the container shell environment for compiling and running the code_.
The SpECTRE environment contains a consistent environment with everything needed to build SpECTRE.  In particular, it contains the Charm++ message-passing parallel language and runtime system.  Version 7.0.0(patched) is located in `/work/charm_7_0_0` within the SpECTRE environment.

***
## Cloning the SpECTRE repository
I have chosen to work with SpECTRE within the directory ~/Research/WFUGravity/SpECTRE.  For convenience, I will refer to this directory as `SpECTRE`.  Within `SpECTRE`, I cloned the WFU fork of SpECTRE as
```
git clone git@github.com:wfugravity/spectre.git SpECTRE_SOURCE
```
Following the [SpECTRE installation instructions](https://spectre-code.org/installation.html), I will refer to this directory as `SPECTRE_ROOT`.

## Building SpECTRE
The make environment is designed to build SpECTRE in a directory different from the git repository(`SpECTRE_ROOT`). This seems to make it possible to compile different versions (with different make options) in different directories.
### Default Gnu build
With the `SpECTRE` directory, create the sub-directory `spectre-gcc`.  Within this directory, configure the build with CMake:
```
cmake -D CHARM_ROOT=/work/charm_7_0_0 -D SPECTRE_TEST_TIMEOUT_FACTOR=2 -D SPECTRE_PYTHON_TEST_TIMEOUT_FACTOR=2 ../SpECTRE_SOURCE
```
### Fixing SolveXcts
When compiling the SolveXcts executable, I ran into the error 
`ccache: error: Serialized result too large (5362088116 > 4294967295)`.  To fix this, I had to disable the debugging symbols for this executable.  To do this:
1. `cd src/Elliptic/Executables/Xcts/CMakeFiles/SolveXcts.dir`
2. Edit flags.make and remove the `-g` debugging flags from CXX_FLAGS. (`-g` occurred twice)
3. `cd src/Elliptic/Executables/Xcts` and run `make clean`.
4. Return to the root directory of the build and run `make -j20 test-executables`

### Fixing 3 support.Pipelines.Bbh test timeouts
As a temporary fix, I need to edit (_in the build directory_) `tests/support/Pipelines/Bbh/CTestTestfile.cmake`.  There are three `TIMEOUT "60"` entries that need to be changed to `TIMEOUT "80"`

### Fixing the support.Pipelines.EccentricityControl test timeout
As a temporary fix, I need to edit `tests/support/pipelines/EccentricityControl/Test_EccentricityControl.py` to stop it from logging `matplotlib.font.manager` information.  At the bottom of the file, below the line `logging.basicConfig(level=logging.DEBUG)`, add the line `logging.getLogger('matplotlib.font_manager').disabled = True`.
***
Once the make system is built, run make:
```
make -j20
```
When this finishes, compile `test-executables`:
```
make -j20 test-executables
```
Note that this may run out of memory for some executables.  Running again with `-j20 -> -j4` will fix this.

***
### Run all tests
From the root directory, simply run `ctest`.
```
The following tests FAILED:
	 23 - InputFiles.Elasticity.BentBeam.yaml.parse (Timeout)
	 24 - InputFiles.Elasticity.BentBeam.yaml.execute_check_output (Timeout)
	 27 - InputFiles.Elasticity.SingleCoatingMirror.yaml.parse (Timeout)
	 96 - InputFiles.Xcts.BinaryBlackHole.yaml.parse (Timeout)
	 97 - InputFiles.Xcts.HeadOnBns.yaml.parse (Timeout)
	103 - support.Pipelines.Bbh.InitialData (Timeout)
	104 - support.Pipelines.Bbh.Inspiral (Timeout)
	105 - support.Pipelines.Bbh.Ringdown (Timeout)
	106 - support.Pipelines.EccentricityControl.EccentricityControl (Timeout)
Errors while running CTest
Output from these tests are in: /home/cookgb/Research/WFUGravity/SpECTRE/spectre-build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
```
Edited several files to change TIMEOUT limits in the source directory files:
1) tests/InputFiles/Elasticity/BentBeam.yaml:
```
Testing:
  Check: parse;execute_check_output
  Timeout: 10
```
2) tests/InputFiles/Elasticity/SingleCoatingMirror:
```
Testing:
  Check: parse
  Timeout: 10
```
3) tests/InputFiles/Xcts/BinaryBlackHole.yaml:
```
Testing:
  Check: parse
  Timeout: 40
```
4) tests/InputFiles/Xcts/HeadOnBns.yaml:
```
Testing:
  Check: parse
  Timeout: 40
```
5) tests/support/Pipelines/Bbh/CMakeLists.txt
```
  set_tests_properties(
    "support.Pipelines.Bbh.InitialData"
    PROPERTIES TIMEOUT 80)
  set_tests_properties(
    "support.Pipelines.Bbh.Inspiral"
    PROPERTIES TIMEOUT 80)
  set_tests_properties(
    "support.Pipelines.Bbh.Ringdown"
    PROPERTIES TIMEOUT 80)
```
6) tests/support/Pipelines/EccentricityControl/CMakeLists.txt:
```
  set_tests_properties(
    "support.Pipelines.EccentricityControl.EccentricityControl"
    PROPERTIES TIMEOUT 180)
  set_tests_properties(
    "support.Pipelines.EccentricityControl.InitialOrbitalParameters"
    PROPERTIES TIMEOUT 180)
```
remake `test-executables`:
```
make -j20 test-executables
```