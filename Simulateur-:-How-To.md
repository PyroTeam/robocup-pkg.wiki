Installation
============
### Gazebo
Si vous avez installé ros via le paquet `ros-indigo-desktop-full`, gazebo est déjà installé, sinon installez le package `ros-indigo-simulators` et vous aurez tout le nécessaire.  

### Modèles gazebo
Clonez notre dépôt : https://github.com/PyroTeam/gazebo-rcll  
C'est une fork du dépôt de la RoboCup Logistic League, contenant tous les modèles de MPS, robotinos and co, auxquels nous avons ajouté nos modèles personnalisés.  
Placez vous sur la branche `feature/pyroRobotino` pour avoir nos modèles :  
````
git checkout -t origin/feature/pyroRobotino     # Première fois, récupération de la branche distance
git checkout feature/pyroTobotino && git pull   # Branche déjà présente en local
````

Il faut maintenant renseigner le chemin de ce dépôt de modèles à gazebo en modifiant `/usr/share/gazebo/setup.sh`.

Ajoutez les entrées suivantes en bas du fichier. <b>Changez la première ligne pour donner le chemin correct du dépôt de modèles</b> :  
````shell
export GAZEBO_RCLL=/home/user/gazebo-rcll
export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:$GAZEBO_RCLL/worlds
export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:$GAZEBO_RCLL/plugins/lib/gazebo
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:$GAZEBO_RCLL/models
# To include team specific models, also add for example this line:
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:$GAZEBO_RCLL/models/pyro
````
Assurez vous que ce `setup.sh` est bien sourcée dans votre `.bashrc` : `source /usr/share/gazebo/setup.sh`

*__NOTE__: Si vous ajoutez ces entrées directement au fichier `.bashrc`, les plugins ne seront pas trouvés quand gazebo sera lancé en tant que node ROS (ce qui sera notre cas).*

### Nœuds de conversions
Actuellement nos nœuds de conversions ROS/gazebo et notre "monde" (définition de la piste de jeu, des positions machines et robots) sont sur le dépôt robocup-pkg, dans la branche `simulator-devel`.  

Rappel, si vous ne suivez pas déjà la branche en local :  
````
git checkout -t origin/simulator-devel
````

Compilez les nœuds de robocup-pkg avec l'habituel `catkin_make` en vous assurant que `gazebo_to_ros` n'est pas blacklisté : 
````
catkin_make -DCATKIN_BLACKLIST_PACKAGES=""     # Reset la blacklist
````
Dans le répertoire `gazebo-rcll/plugins`, compilez à l'aide du  Makefile : 
````
make
````
Utilisation
===========
Une fois le dépôt de modèle cloné, correctement renseigné dans les setup.h, gazebo installé et nos nœuds propre à la simulation compilés, le lancement de gazebo se fait en une seule ligne.  
Un launchfile est en charge de lancer gazebo avec la piste RCLL 2015, des MPS complètes, un robotino, les plugins gazebo associés, notre noeud de broadcast /tf  et le noeud de conversion vers les topics ROS (/odom, /scan et /cmd_vel).  

Vous pouvez lancer la simulation grâce au launchfile en faisant :  
````
roslaunch gazebo_sim_launch field2015_oneRobot.launch
````

Si vous voulez un contrôle manuel du robot, vous pouvez utiliser le package robotino_teleop, au choix (dans un autre terminal) :  
````
roslaunch robotino_teleop joystick_teleop.launch
roslaunch robotino_teleop keyboard_teleop.launch
````
Sinon, utilisez nos nœuds de navigation habituels, ils fonctionneront aussi.  

_**NB** : Sur la branche `/devel` de notre robotino-pkg, les limites de vitesses sur joystick_teleop ont été revues à la hausse pour s'amuser un peu plus et le keyboard_teleop est passé en config clavier AZERTY. Alors assurez vous d'être sur la dernière version pour en profiter au maximum._  

*************************************************************************
-------------------------------------------------------------------------
_________________________________________________________________________
![GL&HF](http://sd.keepcalm-o-matic.co.uk/i/good-luck-and-have-fun-5.png)