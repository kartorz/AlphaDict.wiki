\ Installing the required packages.
------------------------------------------------------------

AlphaDict depends:
  1) QT5(gui): "http://qt-project.org/downloads" 
  2) boost: "http://www.boost.org/"

ubuntu14.04: 
    sudo apt-get install libboost1.55-dev libboost-filesystem1.55-dev
         qtbase5-dev libqt5x11extras5-dev


\\ How to compile
------------------------------------------------------------

linux,unix
------------------------------
# ./configure  
# ./configure --help
  can give you some useful information, if you get trouble and want to
  set some custom configurations to fix it.

# make 

# make install

# AlphaDict
  Now, You can enjoy 'AlphaDict'. 

# make uninstall
