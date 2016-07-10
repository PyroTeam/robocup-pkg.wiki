# Configuration hardware
 * [Plugable devices et permissions associées](#plugable-devices-et-permissions-associées)
 * [API2 / RPC daemon et permissions associées](#rpcd-et-permissions-associées)

## Plugable devices et permissions associées
Configuration des deux webcams logitech et du laser range finder hokuyo.

Le but ici est de créer au démarrage ou au branchement des devices, des liens symboliques différenciant les trois périphériques. C'est surtout utile pour différencier les deux caméras qui, selon l'ordre de leur branchement, pourront apparaître soit sur `/dev/video0`, soit sur `/dev/video1`.  
L'autre intérêt est de fixer des groupes spécifiques aux devices, ainsi que des permissions choisies. On pourra alors contrôler l'accès aux devices soit en ajoutant les users aux groupes adéquats, soit en configurant des permissions autorisant l'accès à tous.

Cette configuration sera faite grâce à des règles [udev](https://doc.ubuntu-fr.org/udev).

### Identifiants
La caméra destinée à la lecture des feux tricolores est une Logitech C920, `VendorID: 0x046D`, `ProductID: 0x082D`.  
La caméra destinée à la lecture des ARTag est une Logitech C270, `VendorID: 0x046D`, `ProductID: 0x0825`.  
Le laser range finder est un Hokuyo URG-04LX-UG01, `VendorID: 0x15D1`, `ProductID: 0x0000`.
L'arduino MEGA, `VendorID: 0x2341`, `ProductID: 0x0010`.

NB: Pour déterminer les VID et PID d'un device, utiliser `lsusb [-v]`.  

### Udev rules
```ShellSession
$ sudo vim /etc/udev/rules.d/42-hokuyo_URG-04LX-UG01.rules
## Laser range finder hokuyo in /dev/laserscan, group=dialout, "-rw" permission for all
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="15d1", MODE="0660", GROUP="dialout", SYMLINK+="laserscan"

$ sudo vim /etc/udev/rules.d/41-logitech_C920.rules
## Platform camera (C920) in /dev/cam_platform, group=video, "-rw" permission for all
KERNEL=="video[0-9]*", SUBSYSTEM=="video4linux", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="082d", MODE="0660", GROUP="video", SYMLINK+="cam_platform"

$ sudo vim /etc/udev/rules.d/40-logitech_C270.rules
## Tower camera (C270) in /dev/cam_platform, group=video, "-rw" permission for all
KERNEL=="video[0-9]*", SUBSYSTEM=="video4linux", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="0825", MODE="0660", GROUP="video", SYMLINK+="cam_tower"

$ sudo vim /etc/udev/rules.d/43-arduino_MEGA.rules
## Arduino mega in /dev/arduino, group=dialout, "-rw" permission for all
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0010", MODE="0660", GROUP="dialout", SYMLINK+="arduino"

# Detach daemon from laser node by disabling rule
$ sudo mv /etc/udev/rules.d/99-laserd2.rules /etc/udev/rules.d/99-laserd2.rules.bak
```

### Gestion des groupes
Ajout puis suppression d'un utilisateur au groupe video.

```ShellSession
$ cat /etc/group | grep GROUP
video:x:00:
$ sudo adduser robotino GROUP
Ajout de l'utilisateur `robotino' au groupe `GROUP'...
Ajout de l'utilisateur robotino au groupe GROUP
Fait.
$ cat /etc/group | grep GROUP
video:x:00:robotino
$ sudo deluser robotino GROUP
Suppression de l'utilisateur « robotino » du groupe « GROUP »...
Fait.
$ cat /etc/group | grep GROUP
video:x:00:
```
Comme les devices sont accociés aux groupes `dialout` et `video`, avec droits restreints aux groupe, il faut ajouter `robotino` à ces groupes
```ShellSession
$ sudo adduser robotino video
Ajout de l'utilisateur `robotino' au groupe `video'...
Ajout de l'utilisateur robotino au groupe video
Fait.
$ sudo adduser robotino dialout
Ajout de l'utilisateur `robotino' au groupe `dialout'...
Ajout de l'utilisateur robotino au groupe dialout
Fait.
```

## RPCD et permissions associées
Le robotino sous API2 utilise le démon RPCD pour contrôler à peu près tout. La communication entre `robotino_node` et RPCD se fait, en local, sur une Unix Domain Socket. En démarrant, RCPD créer un lien symbolique vers la socket au chemin suivant : `/tmp/__REC__RPC__12080__`.  
Problème, nous n'avons pas les droits suffisants pour écrire dessus ; 

```ShellSession
$ ll /tmp/__REC__RPC__12080__
srwxr-xr-x 1 root root 0 juin  20 09:24 /tmp/__REC__RPC__12080__=
```

Pour les obtenir dès le lancement de rcpd, il faut modifier `/etc/init/rpcd.conf` et ajouter :

```ShellSession
post-start script
  sleep 5
  chmod g+w /tmp/__REC__RPC__12080__
end script
```

Et enfin ajouter `robotino` au group `root`.
```ShellSession
$ sudo adduser robotino root
Ajout de l'utilisateur `robotino' au groupe `root'...
Ajout de l'utilisateur robotino au groupe root
Fait.
```