Installation et modification à réaliser en cas d'erreur
=======================================================
Eigen
-----
Dans le fichier ~/catkin_ws/robotino-pkg/robotino_safety/CmakeLists.txt, remplacez la ligne :
    find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node)
par la ligne : 
    find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node cmake_modules)

Remplacez le paragraphe :
    catkin_package( 
      INCLUDE_DIRS include
    )
par:
    catkin_package( 
      INCLUDE_DIRS include /usr/include/eigen3 
    )
