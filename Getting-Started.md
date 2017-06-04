### Topics:

* [Prerequisites](#prerequisites)
* [Preparing Your Repo](#preparing-your-repo)
* [Synchronizing thingOS Changes](#synchronizing-thingos-changes)
* [Customization](#customization)
* [Building](#building)
* [Installing](#installing)
* [First Boot](#first-boot)

***

### Prerequisites

Before hitting the road, make sure that:

* you have significant experience with Linux
* you're familiar with building software from source
* you have a computer running a recent Linux distro
* you have a supported [single board computer](Supported-Single-board-Computers) with an SD card at your disposal
* you know what BuildRoot is about and you have read (at least briefly) their [user manual](https://buildroot.uclibc.org/downloads/manual/manual.html)
* your Linux system meets BuildRoot's [requirements](https://buildroot.uclibc.org/downloads/manual/manual.html#requirement)

### Preparing Your Repo

With thingOS the workflow is a bit different than what you're probably expecting. In order to develop your OS, you're supposed to *fork* the thingOS repo and do your work on your own repo, unless, of course, you want to contribute directly to the thingOS project.

Start by creating your own empty git repo, called *mythingos*:

    mkdir mythingos && cd mythingos && git init

Then add *thingOS* as a git remote and fetch it:

    git remote add thingos https://github.com/ccrisan/thingos.git
    git fetch thingos

Now create a branch called *thingos* to track the thingOS master branch:

    git branch --track thingos thingos/master

Finally, switch to your master branch, which is up to date with thingos/master, for now:

    git checkout master

### Synchronizing thingOS Changes

Everytime you want to pull in changes from thingOS, you'll need to update the thingOS branch:

    git checkout thingos
    git pull
    
Then you need to merge the changes into your master (or whatever branch you use):

    git checkout master
    git merge thingos

### Customization

The default configurations that come with thingOS aren't too useful as they are; you need to include some packages into your build to make it useful. BuildRoot allows selecting from a variety of packages using a user-friendly tool that you can start with (replace `<board_name>` with your actual board name, e.g. `raspberrypi3`):

    ./build.sh <board_name> xconfig

If your system can't display graphical interfaces, you can use the console (ncurses) interface:

    ./build.sh <board_name> menuconfig

If you want to find out more on configuring your build, see BuildRoot's [configuration documentation](https://buildroot.uclibc.org/downloads/manual/manual.html#configure).

In theory you can tweak whatever the too allows you, but it is recommended that you only add/remove *target packages*, as thingOS relies on various settings. See [[Internals]] to get an idea on what you should and what you should not tweak.

If you include packages that need to be started at boot, they most likely come with a default init script. However, it may not work with the thingOS setup and you may not be satisfied with the order given to the script. You can get rid of it by adding it to [`cleanups.sh`](https://github.com/ccrisan/thingos/blob/master/board/common/cleanups.sh) and you can design your own, following the guidelines from [[Init Scripts]].

### Building

### Installing

### First Boot
