## Comment ça fonctionne ?

On définit le terme d'option comme un ensemble d'UE dans lesquelles une seule doit être choisi et affecté à un étudiant.
Pour chaque option, chaque étudiant émet ses vœux sous la forme de crédit pour chaque UE. Au plus il y a de crédits pour une UE au plus il a de chance de se voir attribuer ladite UE.
Le premier choix correspond à l'UE.


## Qu'est ce que le système de crédits ?

Pour commencer définissons le terme de crédits, si nous avons un nombre « n » d’UE, l’étudiant se verra attribuer la somme de « n(n-1)/2 » crédits si n>5 sinon 10 crédits.

Les crédits ne peuvent pas être répartie n’importe comment. 
-    Au plus 70% des crédits peuvent être placés sur une UE.
-    50% des UE doivent avoir au minimum un crédit. 
-    La totalité des crédits doit être répartie sur l’ensemble des UE.

## Fonctionnement de l'algorithme

Soit n notre nombre d'UE, on va avoir notre liste d'étudiant n fois, chaque liste correspondra à une UE. On va trier chacune de ces listes par ordre de crédits décroissant que les étudiants ont choisi pour l'option correspondante.
C'est à ce moment qu'on fait intervenir la touche d'aléatoire pour rendre les choses équitables.
Dans toutes ces listes on va mélanger entre eux tous les étudiants qui ont le même nombre de crédits.

On utilise ensuite l'algorithme suivant :
```
TANT QUE il reste des étudiants affecter faire : 
    Pour chaque liste d'UE L : 
        Soit E(L) l'étudiant au sommet de la liste L
        On regarde n le nombre de crédit de E(L)

    Choisir E avec le plus grand n et l'affecter si c'est possible
    Mettre à jour les listes*   
 
FIN TANT QUE
```
\* L'étudiant n'ayant plus à être affecté on le supprime des autres listes pour faire "remonter" d'une position les élèves pas encore affecté