# Configuration hardware

## Devices
Configuration des deux webcams logitech et du laser range finder hokuyo.

Le but ici est de créer au démarrage ou au branchement des devices, des liens symboliques différenciant les trois périphériques. C'est surtout utile pour différencier les deux caméras qui, selon l'ordre de leur branchement, pourront apparaître soit sur `/dev/video0`, soit sur `/dev/video1`.  
L'autre intérêt est de fixer des groupes spécifiques aux devices, ainsi que des permissions choisies. On pourra alors contrôler l'accès aux devices soit en ajoutant les users aux groupes adéquats, soit en configurant des permissions autorisant l'accès à tous.

Cette configuration sera faite grâce à des règles [udev](https://doc.ubuntu-fr.org/udev).

### Identifiants
La caméra destinée à la lecture des feux tricolores est une Logitech C920, `VendorID: 0x046D`, `ProductID: 0x082D`.  
La caméra destinée à la lecture des ARTag est une Logitech C270, `VendorID: 0x046D`, `ProductID: 0x0825`.  
Le laser range finder est un Hokuyo URG-04LX-UG01, `VendorID: 0x15D1`, `ProductID: ??????`.

NB: Pour déterminer les VID et PID d'un device, utiliser `lsusb [-v]`.  

### Udev rules
    $ sudo vim /etc/udev/rules.d/42-hokuyo_URG-04LX-UG01.rules`
    `## Laser range finder hokuyo in /dev/laserscan, group=dialout, "-rw" permission for all`
    `KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="15d1", MODE="0666", GROUP="dialout", SYMLINK+="laserscan"

    $ sudo vim /etc/udev/rules.d/41-logitech_C920.rules
    ## Platform camera (C920) in /dev/cam_platform, group=video, "-rw" permission for all
    KERNEL=="video[0-9]*", SUBSYSTEM=="video4linux", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="082d", MODE="0666", GROUP="video", SYMLINK+="cam_platform"

    $ sudo vim /etc/udev/rules.d/40-logitech_C270.rules
    ## Tower camera (C270) in /dev/cam_platform, group=video, "-rw" permission for all
    KERNEL=="video[0-9]*", SUBSYSTEM=="video4linux", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="0825", MODE="0666", GROUP="video", SYMLINK+="cam_tower"

### Gestion des groupes
Ajout puis suppression d'un utilisateur au groupe video.

```ShellSession
$ cat /etc/group | grep video
video:x:44:
Ajout de l'utilisateur `robotino' au groupe `video'...
Ajout de l'utilisateur robotino au groupe video
Fait.
$ cat /etc/group | grep video
video:x:44:robotino
$ sudo deluser robotino video
Suppression de l'utilisateur « robotino » du groupe « video »...
Fait.
$ cat /etc/group | grep video
video:x:44:
```