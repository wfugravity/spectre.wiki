# WFU Gravity SpECTRE
This Wiki covers important information on installing and running [SpECTRE](https://spectre-code.org/index.html) for users in the WFU Gravity Group.
***

# Getting started with SpECTRE
The code for SpEC is hosted on [GitHub](https://github.com/sxs-collaboration/spectre).  If you just want to use it and make no changes, then you just need to clone the repository to some location on your computer.  If you want to contribute changes, then you need go to the [SXS collaboration SpECTRE repository](https://github.com/sxs-collaboration/spectre) and click on the `Fork` button in the upper right-hand corner.  This will create a copy of SpECTRE on GitHub.  The WFU Gravity Group has a [forked copy of SpEC](https://github.com/wfugravity/spectre).  Group members should clone copies of this repository.

## Create your own copy of SpEC
In the language of `git`, the original SXS repository for SpEC is referred to as `upstream`, and the primary version of this is `upstream/master`.  The WFU Gravity Group's forked copy is referred to as `origin/master`.  The `origin` part refers to the WFU group's full repository, the `master` suffix refers to the _master branch_ of the repository.

To create your own local repository, you first need to choose a location where you want to work with SpEC on your own computer, within your account on the DEAC cluster, or on some other cluster.  From the location you have chosen, issue the command:
```
git clone git@github.com:wfugravity/spec.git
```
This will create a directory called `spec`, containing all of SpEC, within the directory from which you issued the command.  If you want to give it some other name, simply use:
```
git clone git@github.com:wfugravity/spec.git <name>
```
This is useful if you need to have multiple versions of SpEC, for example, if you want to have one compiled using the GNU compilers and one using Intel compilers. For convenience, we will refer to the top level of the SpEC directory that you have cloned as `$SPEC_HOME`.
### SpEC on your own computer
If you choose to install SpEC on your own computer, you might consider using SPACK to set up the necessary supporting libraries.  For example, there are [detailed instructions for installing SpEC using SPACK on Professor Cook's Workstation (Binary)](https://github.com/wfugravity/spec/wiki/Configuring-Binary-Workstation).  Of course, there are many other ways to get SpEC up and running on any given computer.  Currently, the easiest way to get SpEC running is to install Ubuntu 22.04 and use a version of the Ubuntu_Generic_gcc.def Machine definition file.
### SpEC on the WFU DEAC cluster
On the DEAC cluster, we have set up SpEC to be easily used with either the GNU or Intel compilers.  To use the GNU compilers, issue the following commands to clone, configure, compile, and test SpEC:
```
git clone git@github.com:wfugravity/spec.git spec.gcc
cd spec.gcc
./configure -c gcc
make parallel
make paralleltests
```
To do the same thing using the Intel compilers:
```
git clone git@github.com:wfugravity/spec.git spec.intel
cd spec.intel
./configure -c intel
make parallel
make paralleltests
```
_Note: in the case of the Gnu compiler_ `$SPEC_Home` _is the_ `spec.gcc` _directory, while in the Intel case_ `$SPEC_HOME` _is the_ `spec.intel` _dirctory._

When errors occur while `make`ing SpEC, it can be useful to clear out the libraries, executables, and test directories from failed makes.  The following commands can be useful:
```
make allclean
```
```
make cleantests
```

### Connecting to `upstream`
In order to keep up to date with changes to the SXS-Collaboration's home repository(repo), you need to let your local cloned repo know where this is.  To see if your repo already knows about this, issue the commands
```
cd $SPEC_HOME
git remote -v
``` 
If it looks like:
```
origin	git@github.com:wfugravity/spec.git (fetch)
origin	git@github.com:wfugravity/spec.git (push)
upstream	git@github.com:sxs-collaboration/spec.git (fetch)
upstream	git@github.com:sxs-collaboration/spec.git (push)
```
then everything is set correctly.  Otherwise, run
```
git remote add upstream git@github.com:sxs-collaboration/spec.git
```
then rerun `git remote -v` to ensure it looks like above.

### The WFU Gravity Group's SpEC Environment on DEAC
We use `module` commands to load appropriate versions of various packages on the DEAC cluster.  There are modules for the GNU and Intel compilers, modules for Perl and Python, modules to choose the desired version of MPI, and modules for the scientific programing libraries on which SpEC relies.

If you plan on using the GNU compilers, then the following `module add` commands will be used in building SpEC and you may wish to add some of them to your initialization script (eg .bashrc, .zshrc, .cshrc, etc).
```
module add compilers/gcc/12.3.0
module add apps/python/3.11.8
module add apps/perl/5.38.2
module add mpi/openmpi/4.1.6
module add libs/intel/mkl/2023.2.0
module add libs/gsl/2.7.1
module add libs/hdf5/1.14.3
module add libs/petsc/3.21.1
module add libs/jemalloc/5.3.0
```
The appropriate modules are loaded automatically by the `make` command when SpEC is being compiled, but you may want to have these loaded for your own use.

If you plan on using the Intel compilers, then the following `module add` commands will be used in building SpEC and you may wish to add some of them to your initialization script instead:
```
module add compilers/gcc/12.3.0
module add compilers/intel/2023.2.0
module add apps/python/3.11.8
module add apps/perl/5.38.2
module add mpi/openmpi/4.1.6_intel
module add libs/intel/mkl/2023.2.0
module add libs/gsl/2.7.1
module add libs/hdf5/1.14.3_intel
module add libs/petsc/3.21.1_intel
```
***

## Workflow using git (or sublime merger)
If you are developing new code using SpEC, then you will need to work with `git`.  You can use `git` on the command line, or you can use some GUI as a front end.  One good option for a GUI is [sublime merge](https://www.sublimemerge.com/).

Before you start a new project, you will want to make sure you repo has the latest version of SpEC.  Issue the following commands:
```
cd $SPEC_HOME
git fetch upstream
git checkout master
git rebase upstream/master
git push
```
This will get the latest changes from `upstream/master` and update your local copy of `master`.  The final `git push` will update `origin/master`, our fork of `upstream/master`.

When you start a new project, you will want to create a new branch.  Let's call it `<branch>`.  You create this via
```
cd $SPEC_HOME
git checkout -b <branch>
```

You can now go ahead and start adding directories and files within SpEC, or editing existing SpEC files as needed for your project.  You can use your usual `git` commands to `add` and `commit` changes locally.  When you want to save your changes to GitHub, you first need to tell git that you want this to be the default repo where you will push your commits.  Do this with
```
git push -u origin <branch>
```
You only need to do this once.  Afterward, you can simply use
```
git push
```

You can continue to use use `git` as normal.  You, or others, can clone `origin` to new local repos.  You can collaboratively update the project, pushing and pulling changes, resolving conflicts, etc. as normal.  Note that when you clone a repo, you get the `master` branch and all the other branches.  You must be careful to tell `git` which branch you want to work on using `git checkout <branch>`.

During the (often long) process of working on a project, you will probably need to pull in changes from `upstream/master`.  To do this:
```
cd $SPEC_HOME
git fetch upstream
git checkout master
git rebase upstream/master
git push
git checkout <branch>
git rebase master
```
Unless you haven't pushed any changes to `origin/<branch>`, you will likely get a warning message that your `<branch>` and `origin/<branch>` have diverged.  This is normal.  All you need to do is issue the command:
```
git push origin <branch> --force-with-lease
```
## Sending Changes Upstream
When a particular project has reached the point where you want to share your work with everyone else using SpEC, then you will need to create a "pull request".  You cannot `push` your changes `upstream`.  Rather, you must ask the upstream administrators to pull your changes.  Detailed instructions on doing this can be found in the [SXS SpEC WIKI](https://github.com/sxs-collaboration/spec/wiki/Contributing-to-SpEC#pull-requests-to-share-your-changes-to-spec).