## Install the Singularity container system
### Install Dependencies
Ensure that the necessary packages that Singularity depends on are installed.
```
% sudo apt-get update && sudo apt-get install -y \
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
% sudo rm -rf /usr/local/go
% sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz
```
Finally, add `/usr/local/bin/go` to the PATH in `~/.zshenv`.
### Install Singularity
First, download the [Jammy amd64 version of Singularity](https://github.com/sylabs/singularity/releases).
```
% sudo dpkg -i ./singularity-ce_4.1.4-jammy_amd64.deb
% sudo apt-get install -f
```
## Installing the SpECTRE environment for Singularity
Within the `SpECTRE` directory run
```
% sudo singularity build spectre.img docker://sxscollaboration/spectre:dev
```
This creates the image file `spectre.img`.
## Running the SpECTRE environment
To start the container run
```
% singularity shell spectre.img
```
which will dropped you into a bash shell with the shell prompt `Singularity>`.  _You should only use the container shell environment for compiling and running the code_.

## Cloning the SpECTRE repository
I have chosen to work with SpECTRE within the directory ~/Research/WFUGravity/SpECTRE.  For convenience, I will refer to this directory as `SpECTRE`.  Within `SpECTRE`, I cloned the WFU fork of SpECTRE as
```
git clone git@github.com:wfugravity/spectre.git SpECTRE_SOURCE
```
Following the [SpECTRE installation instructions](https://spectre-code.org/installation.html), I will refer to this directory as `SPECTRE_ROOT`.

Once it is finished cloning, everything should be configured for the cluster already, so just enter the directory, and run
```
./configure
```
By default, the SpEC code will build with the intel compilers.  If you wish to build using gcc, you can specify that in the configure statement:
```
./configure -c gcc
```
Next, you will need to edit {SpEC_Home}/MakefileRules/Machines/Ubuntu_Generic_gcc.def so that the OPTIMIZE line reads
```
OPTIMIZE += -mno-fma -ffp-contract=off
```

Then build!
```
make parallel
```
Feel free to run the tests afterwards, but this shouldn't be mandatory if Spack is all set up correctly (and it does take some time).
```
make paralleltests
```


If you want to look into this process a little bit more, feel free to visit the [SXS SpEC Wiki's build instructions](https://github.com/sxs-collaboration/spec/wiki/Building-SpEC).