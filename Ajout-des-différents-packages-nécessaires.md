Installation et modification à réaliser en cas d'erreur
=======================================================
Eigen
-----
Dans le fichier <code>~/catkin_ws/robotino-pkg/robotino_safety/CmakeLists.txt</code>, remplacez la ligne :<br />
<code>find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node)</code>
par la ligne : 
<code>find_package(catkin REQUIRED COMPONENTS roscpp roslib laser_geometry tf robotino_node cmake_modules)</code>
<br /><br />
Remplacez le paragraphe :
<code>catkin_package( 
  INCLUDE_DIRS include
)</code>
par:
<code>catkin_package( 
  INCLUDE_DIRS include /usr/include/eigen3 
)</code>
