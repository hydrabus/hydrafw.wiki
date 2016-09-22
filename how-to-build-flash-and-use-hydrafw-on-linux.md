##How to build, flash and use hydrafw on Linux (Debian/Ubuntu):

* Official compiler for hydrafw up to [v0.7beta release](https://github.com/bvernoux/hydrafw/tree/v0.7-beta) is GCC ARM 4.7-2013-q3
* WARNING: GCC ARM 4.8.x & [GCC ARM 5.0/5-2016-q1](https://bugs.launchpad.net/gcc-arm-embedded/+bug/1570613) shall be avoided as they crash during link of chibios ...
* With actual trunk (v0.8beta release or more) new command frequency with ARM GCC 4.7-2013-q3 return an error ... (all work fine with ARM GCC 4.9 2015q3)
* For information GNU ARM GCC 4.9 2015q3 (https://launchpad.net/gcc-arm-embedded/+milestone/4.9-2015-q3-update) is the next step and it will be used by default as official compiler for HydraFW v0.8beta or more, this new version improve lot of stuff (mainly for debug with GDB which support python ...)

###Prerequisites for Linux:

    cd ~
    sudo apt-get install git dfu-util python putty
    wget https://launchpad.net/gcc-arm-embedded/4.7/4.7-2013-q3-update/+download/gcc-arm-none-eabi-4_7-2013q3-20130916-linux.tar.bz2
    tar xjf gcc-arm-none-eabi-4_7-2013q3-20130916-linux.tar.bz2
    echo 'PATH=$PATH:~/gcc-arm-none-eabi-4_7-2013q3/bin' >> ~/.bashrc
    git clone https://github.com/bvernoux/hydrafw.git hydrafw
    cd ~/hydrafw
    git submodule init
    git submodule update
    cd ./scripts
    sudo python get-pip.py
    sudo python -m pip install GitPython --upgrade
    sudo python -m pip install intelhex --allow-external intelhex --allow-unverified intelhex
    cd ..

* For Debian / Ubuntu on 64bits/amd64 system see https://wiki.debian.org/Multiarch/HOWTO in order to enable multi architecture for i386 support.
* When multiarch is enabled you shall also install libc6-i686:i386 (Debian) or libc6:i386 (Ubuntu)

```
Note: 
For get-pip.py if you need a proxy for internet access set following variables before to launch
python get-pip.py:
export http_proxy=http://proxy.myproxy.com
export https_proxy=https://proxy.myproxy.com
sudo -E python get-pip.py
```

###Build hydrafw on Linux:

    cd ~/hydrafw
    make clean
    make

####In case of error during build like:
```
Traceback (most recent call last):
  File "../scripts/hydrafw-version.py", line 14, in <module>
    git=Repo(search_parent_directories=True).git
TypeError: __init__() got an unexpected keyword argument 'search_parent_directories'
make[1]: *** [hydrafw_version.hdr] Error 1
```
Just execute
```
sudo python -m pip install GitPython --upgrade
```
Then relaunch the [build](https://github.com/bvernoux/hydrafw/wiki/how-to-build-flash-and-use-hydrafw-on-linux#build-hydrafw-on-linux)

###Flash and use hydrafw on Linux:
See the [Wiki Getting-Started-with-HydraBus-flash-and-use-hydrafw-on-linux](https://github.com/bvernoux/hydrafw/wiki/Getting-Started-with-HydraBus-flash-and-use-hydrafw-on-linux)

###Alternative simplified way to Build & Flash hydrafw on Linux Debian (thanks to Mashu):
    sudo su
    apt-get install python-pip python git python-git dfu-util gcc-arm-none-eabi binutils-arm-none-eabi
    pip install intelhex
    git clone https://github.com/bvernoux/hydrafw
    cd hydrafw
    git submodule init
    git submodule update
    make
    dfu-util -d 0483:df11 -a 0 -D build/hydrafw.dfu
