# Installing the RCLL Referee Box

The [RCLL Referee Box (refbox)](http://www.robocup-logistics.org/refbox) is
developed on [Fedora Linux](http://www.fedoraproject.org).

If you only want to run the refbox, we recommend to use Docker.

## Docker
We provide Docker images on [quay.io](https://quay.io/repository/robocup-logistics/rcll-refbox?tab=info).

To fetch the latest version (from branch `master`), pull the default image:
```
$ docker pull quay.io/robocup-logistics/rcll-refbox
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
* [protobuf_comm](https://github.com/fawkesrobotics/protobuf_comm):
  Protobuf Wrapper for peer-to-peer communication.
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
$ sudo dnf copr enable tavie/clips_protobuf
$ sudo dnf install \
    avahi-devel  boost-devel  clips-devel  clipsmm-devel freeopcua-devel gcc-c++ \
    gecode-devel  git  glibmm24-devel  gtkmm30-devel libmodbus-devel \
    mongodb-devel ncurses-devel  openssh-clients openssl-devel \
    protobuf-compiler protobuf-devel which yaml-cpp-devel protobuf_comm-devel \
    libmicrohttpd-devel rapidjson-devel

```

All the packages are
required. It is correct that glibmm is of version 2.4. Afterwards
proceed with the compilation instructions.

#### Installing from Git repository

The recommended way is get the source code via Git to make later updates
easier. Especially now that the refbox is still very new it might need
more frequent updates.
```
$ git clone https://github.com/robocup-logistics/rcll-refbox.git
$ cd rcll-refbox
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
