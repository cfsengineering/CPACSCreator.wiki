# Building For Linux
## Perequisites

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