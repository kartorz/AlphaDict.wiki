Installing the required packages
--------------------------------
AlphaDict depends:    
  * QT5(gui): "http://qt-project.org/downloads" 
  * boost: "http://www.boost.org/"

ubuntu14.04:   
    sudo apt-get install libboost1.55-dev libboost-filesystem1.55-dev qtbase5-dev libqt5x11extras5-dev


Compile
-------
### linux,unix ###   
* $ ./configure  
* $ ./configure --help
  can give you some useful information, if you get trouble and want to set some custom configurations to fix it.
* $ make 
* $ make install
* $ AlphaDict    
  Now, You can enjoy 'AlphaDict'. 
* $ make uninstall

### win32 ###   
####  VS2010 ####   
* Install qt-opensource-windows-x86-msvc2010_opengl-5.3.0.exe
* Install boost_1_55, compile it follow the instructions.
* Open the solution file: VS2010/AlphaDict/AlphaDict.sln.
* Build