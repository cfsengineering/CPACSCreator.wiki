# Building For Linux
## Perequisites

To successfully build CPACSCreator you need to have the following 3 libraries installed. These requirements are similar to TIGL. 

* TIXI3
* OpenCASCADE
* Qt5 or Qt4 (Qt5 is preferred) 

Depending which distribution you use, there is slightly different ways to get the required libraries. We have done the installation process for Debian 9 and Centos 7.5.

### For Debian 9 

**Install TIXI3**

Clone the git repository of TIXI:  
`git clone https://github.com/DLR-SC/tixi.git`

Move into this new TIXI repository, create a folder called "build" and go inside "build":  
`cd tixi`  
`mkdir build`  
`cd build`  

# Create the makefiles by running cmake:

$ cmake -DCMAKE_INSTALL_PREFIX=install ..
$ make

# install dependencies for tixi 
$ sudo apt-get install libcurl4-nss-dev (or libcurl4-openssl-dev, i do not remain)
$ sudo apt-get install libxslt-dev  

copying the files of build/install into /usr/local/



update packages list
`sudo apt-get update`

# install lib cmake  (make sure that the cmake version is equal to 3.9 or higher) 
`sudo apt-get install cmake` 

# installing and building oce-0.17.1 from the source code !!!!
go to https://github.com/tpaviot/oce/wiki/Build and follow the instructions

change oce lib/ include/ share/ bin/ in my laptop 

# installing qt5 dependencies
$ apt-get install qtscript5-dev









Please add the tigl package repository matching your distribution via

`echo 'deb http://download.opensuse.org/repositories/home:martinsiggel/xUbuntu_13.04/ /' >> /etc/apt/sources.list.d/tigl.list `  
`sudo apt-get update`

Replace the string xUbuntu_13.04 by your distribution id. This allows installing opencascade and tixi from the tigl repository.

Install the dependencies via

`sudo apt-get install cmake libtixi-dev qt4-dev-tools liboce-dev`

Remark depending the distribution of Linux that you use the package names can slightly differ. 

## Build steps

Download and extract the tigl source. For this tutorial, TiGL is extracted to $HOME/src/tigl.   

Open a command shell, enter into the TiGL directory and create a build directory by:

`cd $HOME/src/tigl`  
`mkdir build`

Create the makefiles by running cmake:

`cmake -DCMAKE_INSTALL_PREFIX=install ..`

Make sure that you have a cmake version higher or equal to 3.9. In some case, when there exist multiple cmake version on the machine, you need to use:

`cmake3 -DCMAKE_INSTALL_PREFIX=install ..`


If no errors occured, build TiGL:

`make`

If you have dependencies issues. Check that the right libraries are installed. As said before, the package names for one distribution to another can differ. 

(Optional) install TiGL:

(sudo) make install

sudo is only required, if you want to install it into a system path like /usr/local


## Alternatives
Is it also possible to open the project with CLion or QtCreator. In fact, it should work with any IDE compatible with cmake. For CLion simply open the folder containing the primary cmake file.  