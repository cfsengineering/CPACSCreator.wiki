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

Install dependencies for TIXI  
`sudo apt-get update`  
`sudo apt-get install cmake`   
`sudo apt-get install libcurl4-nss-dev`  
`sudo apt-get install libxslt-dev`  

Create the makefiles by running cmake:  
`cmake -DCMAKE_INSTALL_PREFIX=install ..`

Build TIXI with make:   
`make`

Install TIXI library:  
`make install`
  
Copy all the files of "install" into "/usr/local/":    
`cp -r install/* /usr/local/`



**Installing qt5 dependencies**  
`apt-get install qtscript5-dev`


**Install oce-0.17.1 from the source code !**

Go to https://github.com/tpaviot/oce/ and in the "OCE history" section download the version 0.17.1 .  
(You can also download this code from our git at https://github.com/cfsengineering/CPACSCreator/blob/cpacs_3/thirdparty/OCE-0.17.1/oce-OCE-0.17.1.zip) 

Extract the content of the zip, go in the new OCE-0.17.1 folder.

Install the dependencies for the OCE library:  
`sudo apt-get install libfreetype6-dev`  
`sudo apt-get install tcl-dev tk-dev mesa-common-dev libjpeg-dev libtogl-dev`  

Create a "build" folder and go inside.  
`mkdir build`  
`cd build`  

Create the makefiles:  
`cmake -DOCE_INSTALL_PREFIX:PATH=$HOME/OCE  -DOCE_WITH_FREEIMAGE:BOOL=ON -DOCE_WITH_GL2PS:BOOL=ON -DOCE_DRAW:BOOL=ON ..`

Build OCE with make:   
`make`  

Change  lib/ include/ share/ bin/ in my laptop 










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