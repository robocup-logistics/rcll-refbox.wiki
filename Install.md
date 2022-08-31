# Installing the RCLL Referee Box

The [RCLL Referee Box (refbox)](http://www.robocup-logistics.org/refbox) is
developed on [Fedora Linux](http://www.fedoraproject.org).  We also aim to
support the latest [Ubuntu](http://www.ubuntu.com)
[LTS Release](https://wiki.ubuntu.com/Releases).  It will work on both systems,
but only Fedora comes with all prerequisites out-of-the-box and we recommend it
for development and running the refbox. In principal, it should work on any
Linux or Unix system that can provide for the required libraries. We would
welcome any success reports and instructions to add to this page, but we cannot
provide support in these cases.

If you only want to run the refbox, we recommend to use Docker.

## Fedora COPR
If you are on Fedora and just want to use the refbox, the easiest way is to use the Fedora RefBox COPR.
Please see the [COPR installation instructions](https://copr.fedorainfracloud.org/coprs/thofmann/rcll-refbox/) to install the refbox from the COPR.

## Docker
We provide Docker images on [Docker Hub](https://cloud.docker.com/u/robocuplogistics/repository/docker/robocuplogistics/rcll-refbox/).

To fetch the latest version (from branch `master`), pull the default image:
```
$ docker pull robocuplogistics/rcll-refbox
```

*Note:* You do *not* need to follow the following sections if you use the Docker image.
Please see [[Usage|Usage#docker]] for details how to run the container.

## Building the refbox from source
### Prerequisites

The following libraries are required to build and run the refbox. The
version numbers are the minimum version required and that we tested.
Before posting any issues please make sure you meet these
requirements.

* [freeopcua](https://github.com/FreeOpcUa/freeopcua):
  OPC-UA library to communicate with the PLCs on the MPS machines.
* [CLIPS](http://clipsrules.sourceforge.net/):
  CLIPS ([CLIPS at Wikipedia](http://en.wikipedia.org/wiki/CLIPS)) is a rule-based production system. It is used to implement the core of the referee box - the knowledge base, game rules and flow control.
* [clipsmm](http://sourceforge.net/projects/clipsmm/):
  C++ bindings for CLIPS.
* [protobuf](http://code.google.com/p/protobuf/):
  Used for network communication message structure definition. All communication
  from and to the refbox uses a simple network protocol with protobuf messages.
* [Boost](http://www.boost.org/):
  Boost is a library used in particular for internal signaling using
  [Boost Signals2](http://www.boost.org/libs/signals2/) and asynchronous I/O
  using [Boost Asio](http://www.boost.org/libs/asio).
* [yaml-cpp](http://code.google.com/p/yaml-cpp/):
  Library used to read the configuration file.
* [Gtkmm](http://www.gtkmm.org):
  Used to build the graphical interface to monitor and instruct the refbox.
* [ncurses](http://www.gnu.org/software/ncurses/):
  Used to build the textual interface to monitor and instruct the refbox.
* [rapidJSON](https://rapidjson.org/) For the new frontend
* [microhttpd](https://www.gnu.org/software/libmicrohttpd/) For the new frontend
* [MongoDB](http://www.mongodb.org):
  For automated and complete logging of log messages and network traffic to a
  database (optional).


Further you need GCC 4.6 or higher to support the necessary C++ features
of the [C++11](http://en.wikipedia.org/wiki/C++11) standard.

#### Installing the Prerequisites on Fedora

Fedora has all necessary prerequisites available in their package
repository. Some of them are maintained by the refbox authors, so
compatibility for Fedora is optimal. You can easily install all
prerequisites using the following commands:

```
$ sudo dnf install 'dnf-command(copr)'
$ sudo dnf copr enable thofmann/freeopcua
$ sudo dnf copr enable thofmann/clips-6.31
$ sudo dnf install \
    avahi-devel  boost-devel  clips-devel  clipsmm-devel freeopcua-devel gcc-c++ \
    gecode-devel  git  glibmm24-devel  gtkmm30-devel libmodbus-devel \
    mongodb-devel ncurses-devel  openssh-clients openssl-devel \
    protobuf-compiler protobuf-devel which yaml-cpp-devel \
    libmicrohttpd-devel rapidjson-devel

```

All the packages are
required. It is correct that glibmm is of version 2.4. Afterwards
proceed with the compilation instructions.

#### Installing the Prerequisites on Ubuntu

Ubuntu does not provide all the necessary packages. But we maintain a
personal package archive (PPA) with the missing requirements [CLIPS
PPA](https://launchpad.net/~timn/+archive/clips). You can enable it
using the following commands:
```
$ sudo add-apt-repository ppa:timn/clips
$ sudo apt-get update
```
Afterwards you can install the
prerequisites with the following command:
```
sudo apt-get install
    libboost-all-dev clips git libavahi-client-dev libclips-dev \
    libclipsmm-dev libgecode-dev libglibmm-2.4-dev libgtkmm-3.0-dev \
    libmodbus-dev libmodbus-dev libmongoclient-dev libncurses5-dev \
    libncursesw5-dev libprotobuf-dev libprotoc-dev libssl-dev libyaml-cpp-dev \
    protobuf-compiler libmicrohttpd-dev rapidjson-dev
```
Again note that version 2.4 of glibmm is correct.

##### freeopcua
There is currently no package for freeopcua for Ubuntu, so you will need to build it yourself.

First, install the dependencies of freeopcua:
```
$ sudo apt-get install libmbedtls-dev cmake
```

Then, clone the repository and build and install freeopcua:
```
$ git clone https://github.com/FreeOpcUa/freeopcua.git
$ cd freeopcua
$ mkdir -p build
$ cd build
$ cmake -DSSL_SUPPORT_MBEDTLS=OFF ..
$ make
$ sudo make install
```

Using `-DSSL_SUPPORT_MBEDTLS=OFF` fixes a bug on some systems (e.g., Ubuntu 16.04) with
undefined references to function names related to encryption.

### Downloading and Compiling the refbox

To use the refbox it must be copied to your machine and then compiled.
This assumes that you have all the prerequisites installed as described
above.

There are two principal ways to get the refbox: either as a release
archive (tarball) or via git.

#### Installing from tarball

Download the latest version's tarball from
<https://github.com/robocup-logistics/rcll-refbox/releases>. Then unpack it like
the following and continue with the compilation instructions. Replace "0.6.0"
with the version number of the latest release.
```
tar xf rcll-refbox-0.6.0.tar.bz2
cd rcll-refbox-0.6.0
```

#### Installing from Git repository

The recommended way is get the source code via Git to make later updates
easier. Especially now that the refbox is still very new it might need
more frequent updates.
```
$ git clone https://github.com/robocup-logistics/rcll-refbox.git
$ cd rcll-refbox
```

This will compile all included libraries, the
refbox itself, the shell, and tools. Not that the GUI is currently
developed in a separate branch and awaits merging. For now we suggest
using the text shell.

To later update your local copy and re-compile it do:
```
$ cd rcll-refbox
$ git pull --ff-only
```

#### Compiling the refbox

To compile change to the base directory of the refbox, e.g. `rcll-refbox-0.5.0`  for tarball
installations or just `rcll-refbox` for git clones. Then just type:
```
$ make
```

### Configuring the refbox

The default configuration should be usable mostly out-of-the-box. But
most certainly you will need to setup the broadcast address of your
network. Please see the [[refbox configuration|Configuration]] page for details.
