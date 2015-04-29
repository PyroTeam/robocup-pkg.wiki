### Langue utilisée
---------------
Anglais majoritairement.  
Noms de fonctions et de variables en anglais.  
Commentaires explicatifs en Français (pour qu'ils soient compris de tous). Anglais acceptable pour des petits commentaires, si facilement compréhensible par tous.

### Indentations
------------
Norme d'indentation Allman

````c++
void a_function(void)
{
    if (x == y)
    {
        something1();
        something2();
    }
    else
    {
        somethingelse1();
        somethingelse2();
    }
    finalthing();
}
````
Tabulation avec des espaces, 4 espace la tabulation.

Essayer de ne pas dépasser les 80 caractères en largeur (cas des tests de IF à rallonge, appel de fonctions à rallonge). Certains éditeurs affiche une ligne pour marquer les 80 caractères, c'est le cas de Sublime Text en configuration initiale. Sinon, View/Ruler/80  
C'est une bonne pratique pour éviter de se fatiguer les yeux, ne jamais avoir à scroller sur la droite et pouvoir spliter l'écran en deux fichiers raisonnablement lisibles (sans side-bar).

Quand vous revenez à la ligne sur un IF ou appel de fonctions, essayez d'aligner les expressions où arguments sur le premier (à la tabulation près).

### Nommage des variables et fonctions
---------------------
Variables et fonctions en lowerCamelCase. Ajout d'un préfixe sur les variables spéciales : 

````c++ 
global int 	    g_globalVariable 
private: int    m_classMemberVariable   
static int      s_staticVariable  
const int       c_constantVariable  
#define         DEFINE_CONSTANT_VARIABLE
````

### Commentaires et en-têtes
----------------------------
En-têtes de fichiers obligatoires, format Doxygen.  
En-tête de fonctions recommandées, format Doxygen.

Exemple d'en-tête :+1: :

````c++
/**
 * \file main.c
 * \brief Programme de tests.
 * \author Franck.H
 * \version 0.1
 * \date 11 septembre 2007
 *
 * Programme de test pour l'objet de gestion des chaînes de caractères Str_t.
 *
 */
````

Commentaires d'explication en Français. Anglais acceptable pour des petits commentaires facilement compréhensibles par tous.

Tuto Doxygen sur [developpez.com](http://franckh.developpez.com/tutoriels/outils/doxygen/)

### Protection auto-inclusion
-----------------------------

````c++
#ifndef _NOM_DU_PACKAGE__NOM_DU_FICHIER__H_
#define _NOM_DU_PACKAGE__NOM_DU_FICHIER__H_

    {some code here}
    
#endif//_NOM_DU_PACKAGE__NOM_DU_FICHIER__H_
````

### CMakeLists
--------------
Une seule règle, regrouper les instructions par targets :

````cmake
add_executable(action_node 
    src/action.cpp
    src/action_node.cpp
)
target_link_libraries(action_node ${catkin_LIBRARIES} )
add_dependencies(action_node manager_msg_gencpp)
set_target_properties(action_node PROPERTIES COMPILE_FLAGS "-g3 -std=c++0x")
````

### README
--------------
Un README par package, vous pouvez utiliser la syntaxe Mardown plus jolie quand on regarde sur GitHub (ou directement éditer le README sur GitHub). Cette page wiki est rédigée en Markdown ...  
[Markdown Basics](https://help.github.com/articles/markdown-basics/) & [Markdown Enhanced for GitHub](https://help.github.com/articles/github-flavored-markdown/)

````

````