# Revit Cleaner
Application qui permet d'identifier les fichiers de sauvegarde des familles Revit dans le répertoire visé.

## # Comment utiliser Revit Cleaner
Une fois dans l'application vous avez plusieurs encadrés et boutons. L'encadré le plus haut est le chemin de recherche des fichiers Revit. Vous pouvez soit coller un chemin d'accès soit cliquer sur ... pour ouvrir un explorateur de dossier.

L'encadré du dessous est la zone de recherche. Vous pouvez choisir de filtrer la liste des fichiers pour trouver le/les fichiers que vous souhaitez.

L'ensemble de vos fichiers de sauvegardes s'affichent maintenant dans une arborescence de fichiers, par défaut tous les fichiers sont tous sélectionnés. Parcourrez cette arborescence pour sélectionner ou désélectionner d'autres fichiers.

Enfin il y a le bouton tout en bas de l'application. C'est celui qui permet de supprimer de manière définitive les fichiers sélectionnés. Juste au dessus de celui-ci, un texte vous indique combien de fichiers sont sélectionnés et le poids total.

`Une fois supprimé, aucun retour en arrière n'est possible.`

Appuyez une première fois puis une seconde fois sur le bouton pour confirmer que vous souhaitez bien supprimer vos fichiers.

## # Filtrer dans Revit Cleaner
Dans Revit Cleaner vous avez la possibilité de filtrer le résultat de la recherche avec de multiples mots ou expressions. Pour que le programme les reconnaissent il suffit séparer ceux-ci par une virgule. Vous pouvez aussi utilisez les fonctionnalités suivantes afin d'améliorer d'avantage votre recherche de fichiers :

* L'utilisation de # permet de filtrer le nom d'un dossier.

Exemple : "#Familles" affichera tous les fichiers dont le chemin vers le fichier contient le mot "Familles"

* L'utilisation de @ permet de filtrer sur le nom du dossier parent du fichier.

Exemple : "@Familles" affichera tous les fichiers dont le dossier (seulement le dossier ou est enregistré le fichier) contient le mot "Familles"

* L'utilisation de ! permet de chercher tous ce qui ne contient pas le/les mots ou expressions qui le suive.

Exemple : "!MGMF_Chaise" affichera tous les fichiers dont le nom des fichiers ne contiennent pas "MGMF_Chaise"


`! s'utilise avec toutes les autres fonctionnalités de filtre.`

`Voici les combinaisons correctes : #! ou @!`