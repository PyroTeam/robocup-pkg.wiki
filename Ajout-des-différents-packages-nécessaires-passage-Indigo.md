Installation et modification à réaliser en cas d'erreur
=======================================================

Robotino_msgs
-------------
Si vous n'avez pas récupéré le package robotino-pkg,

    git clone https://github.com/PyroTeam/robotino-pkg
Si vous l'aviez déjà récupéré, c'est qu'il n'est probablement pas à jour,

    git pull https://github.com/PyroTeam/robotino-pkg  

Eigen
-----
Dans le fichier <code>~/catkin_ws/src/robotino-pkg/robotino_safety/CmakeLists.txt</code>, remplacez la ligne : 

    find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node)
par la ligne : 

    find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node cmake_modules)
<br />
Remplacez le paragraphe : 

    catkin_package( INCLUDE_DIRS include )
par:

    catkin_package( INCLUDE_DIRS include /usr/include/eigen3 )
<br />


ar_track_alvar
--------------

    sudo apt-get install ros-indigo-ar-track-alvar ros-indigo_usb-cam


refBox
------
La procédure d'installation est décrite sur le wiki de la refereeBox dans la section reservée à Ubuntu 14.04, [ici](https://trac.fawkesrobotics.org/wiki/LLSFRefBox/Install#InstallRefboxonUbuntu14.04trusty).
J'indique ici la procédure complète car plusieurs modifications sont necessaires pour que le package refbox_comm compile correctement :

Installer les dépendances :

    sudo apt-get install libmodbus-dev protobuf-compiler libprotobuf-dev libprotoc-dev libboost-all-dev \
                         libglibmm-2.4-dev libgtkmm-3.0-dev libncursesw5-dev libyaml-cpp-dev libavahi-client-dev git \
                         libxt-dev libxaw7-dev libncurses5-dev autoconf autogen libtool libyaml-dev

Installation de Clips 6.30 : ​http://sourceforge.net/projects/clipsmm/files/clips/6.30.0.20090722svn/clips-6.30.0.20090722svn.tar.bz2/download

Compiler :

    ./configure && make

Installer :

    sudo make install

Installation de Clipsmm (c++ clips interface) : ​http://sourceforge.net/projects/clipsmm/files/clipsmm/clipsmm-0.3.4.tar.bz2/download

Compiler:

    ./autogen.sh && ./configure && make

Installer

    sudo make install


Créer un dossier refbox dans votre dossier personnel

    cd ~ && mkdir refbox && cd refbox

Installer la refBox (branche timn/rcll-2015) :

    git clone http://git.fawkesrobotics.org/llsf-refbox.git
    cd llsf-refbox
    git checkout timn/rcll-2015
    make
<br />
Opencv
======
Attention pour la première ligne, le proxy de Polytech risque de poser problème
 
    sudo add-apt-repository --yes ppa:xqms/opencv-nonfree 
    sudo apt-get update 
    sudo apt-get install libopencv-nonfree-dev
<br />
Protobuf
========

Installation des différents packets : 

    sudo apt-get install libprotoc-dev libprotobuf-dev libprotobuf-c0-dev protobuf-c-compiler protobuf-compiler

Un petit nettoyage : 

    catkin_make clean
    catkin_make rebuild_cache