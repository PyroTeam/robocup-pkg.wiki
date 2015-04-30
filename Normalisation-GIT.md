## Normalisation du dépôt GitHub (Work In Progress)
--------------------------------

### Architecture souhaitée
- `/master`  
- `/devel`  
    - `/communication-devel`  
    - `/manager-devel`  
    - `/navigation-devel`  
        - `/navigation/localisation-devel`  
        - `/navigation/deplacement-devel`  
    - `/trait_im-devel`  
    - `/simulator-devel`  
    - `/misc-devel`  : DIVERS (Gripper, autres)

### Utilisation de l'architecture
#### Principes de bases
 * Ce qui est dans master est TOUJOURS déployable sur robots pour jouer un match.
 * Ce qui se trouve dans les branches `/devel` et `/*-devel` doit toujours compiler.  

**NB :** Chaque commit devrait compiler. Mais si vous faites un commit de sauvegarde qui ne compile pas, pour passer d'un ordi à l'autre par exemple, on ne vous en voudra pas de le faire dans un `/feature/*`à vous.

Soit dit en passant, vous n'êtes pas obligé de pousser vos `/feature/*` si vous êtes seul à travailler dessus et sur un seul PC. C'est plus safe si un problème survient avec votre PC, mais pas obligatoire (surtout pour les branches qui vivent moins de 24H).

#### Exemple sur une branche
Chaque fois que vous avez une modification à faire sur le code, vous ouvrez une branche spécialement pour la modif, exemple : `/feature/navigation/deplacement/correction_pathfinder` à partir de votre branche de référence (ou branche "parente"), ici `/navigation/deplacement-devel`.  
Pendant votre travail, vous restez en synchronisation avec la branche de référence, par exemple ici :  
````
git merge origin/navigation/deplacement-devel
````
Cette manip' est à faire à chaque fois qu'il y a du nouveau sur la branche parente.

Une fois seulement que vous avez terminé votre feature ou que vous avez une modification (stable) significative à partager, vous merger vos changements dans votre branche "parente".  
Le raisonnement est le même pour la branche de référence, vous devez rester synchro avec sa référence, ici /navigation-devel et merger les changements significatifs (stables) que vous voulez partagez aux autres qui bossent sur cette branche parente.   

Le raisonnement s'applique jusqu'à la branche `/devel` à la différence près qu'on ne push pas dessus, on fait l'intégration des changements via une pull requests.  

Idem, le moment venu, les intégration de `/devel` vers `/master` se feront par des pull requests.

### Pull requests
Il est important que la review des pull request soit fait par quelqu'un ne travaillant pas sur les codes faisant l'objet de la pull request. On s'assure ainsi d'avoir une relecture par un oeil neuf et ça permet aussi de partager les conaissances entre les membres de l'équipe.

https://help.github.com/articles/using-pull-requests/  

### Aide (WIP)
Si vous avez des questions sur ce qui précède ou ce qui suit, n'hésitez pas à poser les questions (à Valentin par exemple).  

#### Liens utiles
https://training.github.com/kit/downloads/fr/github-git-cheat-sheet.pdf  
https://www.atlassian.com/git/

#### Commandes utiles
##### Récupérer une branche distance

##### Pousser une branche locale sur une distante

##### Merger

### Nettoyage du git (WIP)
#### Branches à garder
- master
- devel

#### Branches à trier (cocher les branches à supprimer)
- [x] feature/approche_finale  
- [ ] feature/communication/interRobots  
    *sera mergé dans /communication-devel, il faudra ensuite faire des features plus courts*
- [ ] feature/communication/refBox  
    *sera mergé dans /communication-devel, il faudra ensuite faire des features plus courts*
- [ ] feature/gripper  
    *sera mergé dans /misc-devel, il faudra ensuite faire des features plus courts*
- [x] feature/manager/executeur_taches  
- [x] feature/manager/generateur_taches  
- [ ] feature/manager/testMerge  
    *vérifier son intégration*
- [ ] feature/navigation/SLAM  
    *sera mergé dans /navigation/localisation-devel, il faudra ensuite faire des features plus courts*
- [x] feature/navigation/deplacement-std  
- [x] feature/navigation/deplacement_et_localisation  
- [x] feature/navigation/pathfinder  
- [x] feature/navigation/supervision_deplacement  
- [x] feature/trait-im/ar-tag  
- [x] feature/trait-im/gestion-feu  
- [ ] feature/trait-im/gestion-feu-interpretation  
    *des commits doivent encore traîner en local*
- [x] misc/mergingTentative  
- [ ] tmp/elise/evitementObstacle  
- [ ] tmp/moyennageLandmarks  
- [ ] tmp/valentin/exploDeliveryStation  
    *des commits doivent encore traîner en local*
- [x] tmp/vincent/exploDSPathfinder  
