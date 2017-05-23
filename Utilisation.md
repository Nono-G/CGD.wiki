Des scripts sont fournis pour exécuter rapidement les différents outils

### compiler
Compile les sources Ocaml présentes dans le répertoire simulateur et produit un exécutable nommé cgdsim dans le répertoire principal

### cgdsim
Simule la CGD et produit des fichiers JSON décrivant les graphes aux différentes étapes dans le répertoire graphs

### visualiser
Lance un serveur local NodeJS et le navigateur web par défaut pour afficher le graphe.

## Lancement rapide :
On éxecute successivement les commandes :
    ./compiler
    ./cgdsim
    ./visualiser

## Ajouter une nouvelle dynamique :
Il faut écrire un nouveau fichier OCaml utilisant les fonctions du module Graph pour décrire la dynamique, ce fichier doit contenir les deux fonctions init_graph et cgd_rule
Il faut compléter le fichier Makefile du répertoire simulateur pour compiler le nouveau fichier
Il faut faire appel à cette nouvelle dynamique à la place des dynamiques d'exemples dans le fichier main.ml du répertoire simulateur