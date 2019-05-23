## Comment ça fonctionne ?

On définit le terme d'option comme un ensemble d'UE dans lesquelles une seule doit être choisi et affecté à un étudiant.
Pour chaque option, chaque étudiant émet ses vœux sous la forme de crédit pour chaque UE. Au plus il y a de crédits pour une UE au plus il a de chance de se voir attribuer ladite UE.
Le premier choix correspond à l'UE.


## Qu'est ce que le système de crédits ?

Pour commencer définissons le terme de crédits, si nous avons un nombre « n » d’UE, l’étudiant se verra attribuer la somme de « 2*n » crédits.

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
Pour i de 1 jusqu'à n le nombre d'UE
	
	Pour tout les étudiants pas affecté on va regarder leur choix numéro i, Ci
	Soit L, la liste de l'UE correspondant à l'UE Ci
	Regarder dans L la position P de Etu

	Si P < effectif restant de L
		Alors Etu est affecté à Ci
		Supprimer Etu de toutes les listes d'UE*
		Réduire de 1 l'effectif de L

	Sinon rien faire, on passe à l'étudiant suivant.

	Si on a affecté au moins 1 étudiant, on modifie pas i. **
	Sinon on incrémente normalement i.

Fin de la boucle pour.

```