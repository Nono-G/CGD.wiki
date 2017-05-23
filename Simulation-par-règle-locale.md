Le simulateur de ce dépôt utilise la définition par règle locale des CGD. Une bibliothèque OCaml permet la manipulation de graphes pour implémenter des règles locales d'évolution. On utilisera intensivement les fonctions suivantes :  

### Graphs.create 
Ne prend pas d'argument, retourne un nouveau graphe vide.

### Graphs.setState
Prend en argument un graphe, un nom de sommet dans ce graphe et un état et place le sommet spécifié dans l'état spécifié. Ne retourne rien.

### Graph.getState
Prend en argument un graphe, un nom de sommmet dans ce graphe et retourne l'état actuel du sommet spécifié.

### Graphs.createVertex
Prend en argument un nom et retourne un sommet ainsi nommé.

### Graphs.addVertex
Prend en argument un graphe et un sommet (et non pas un nom de sommet, utiliser d'abord la fonction Graphs.createVertex) et ajoute ce sommet au graphe. Ne retourne rien

### Graphs.addEdge
Prend en argument un graphe et deux couples (nom de sommet, entier) et ajoute dans le graphe une arête entre les sommets et ports spécifiés. Ne retourne rien.

### Graphs.getNeighbour
Prend en argument un sommet (et non pas un nom de sommet, utiliser d'abord la fonction Graphs.getVertex) et un numéro de port (entier) et renvoie un Option((nom de sommet, port)) selon si le sommet spécifié à ou non un sommet voisin par le port spécifié; c'est à dire soit None (Il n'y a pas de voisin au sommet spécifié par le port spécifié, soit Some(v,p) (Le sommet spécifié a un voisin nommé v par le port spécifié, l'arête est connectée au port p du côté de v).

### Graphs.getVertex
Prend en argument un graphe et un nom de sommet dans ce graphe et retourne le sommet ainsi nommé.
