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

### Utilisation de l'architecture
Chaque fois que vous avez une modification à faire sur le code, vous ouvrez une branche spécialement pour la modif, exemple : `/feature/navigation/deplacement/correction_pathfinder` à partir de votre branche de référence (ou branche "parente"), ici `/navigation/deplacement-devel'.  
Pendant votre travail, vous restez en synchronisation avec la branche de référence, par exemple ici :  
````
git merge origin/navigation/deplacement-devel
````
Une fois seulement que vous avez terminé votre feature ou que vous avez une modification (stable) significative à partager, vous merger vos changements dans votre branche "parente".  
Le raisonnement est le même pour la branche de référence, vous devez rester synchro avec sa référence, ici /feture/navigation-devel et merger les changements significatifs (stables) que vous voulez partagez à cexu qui bossent sur cette branche.  
Le raisonnement s'applique jusqu'à la branche `/devel` à la différence près qu'on ne push pas dessus, on fait l'intégration des changements via une pull requests.  

Idem, le moment venu, les intégration de `/devel` vers `/master` se feront par des pull requests.

### Pull requests
Il est important que la review des pull request soit fait par quelqu'un ne travaillant pas sur les codes faisant l'objet de la pull request. On s'assure ainsi d'avoir une relecture par un oeil neuf et ça permet aussi de partager les conaissances entre les membres de l'équipe.

https://help.github.com/articles/using-pull-requests/
