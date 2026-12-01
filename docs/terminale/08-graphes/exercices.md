# Exercices

<p class="sous-titre">Graphes</p>

!!! consignes "Mode d’emploi"

    -  Étoiles, <span class="essentiel">• essentiel</span>, coup de pouce, $\blacktriangleright$ et pastilles IA : voir le [mode d’emploi du chapitre 1](../01-recursivite/exercices.md#modeemploi).

    - On dispose de la classe `Graphe` du cours (graphes non orientés) : constructeur `Graphe(sommets)`, méthodes `ajoute_arete(a, b)`, `voisins(s)`, `sont_voisins(a, b)`.

```python
class Graphe:
    def __init__(self, sommets):
        self.sommets = sommets
        self.adj = {}
        for s in sommets:
            self.adj[s] = []
    def ajoute_arete(self, a, b):
        self.adj[a].append(b)
        self.adj[b].append(a)
    def voisins(self, s):
        return self.adj[s]
    def sont_voisins(self, a, b):
        return b in self.adj[a]
```

### Vocabulaire et modélisation

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 1</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-1 }

<span class="essentiel">• essentiel</span> On considère le graphe non orienté ci-dessous.

![](../figures/416f9729325227a5.svg){ .tikz loading=lazy }

1.  Donner la liste des voisins de `B`, puis le degré de chaque sommet.

2.  Donner une chaîne de longueur $4$ reliant `A` à `F`.

3.  Ce graphe est-il connexe ? Justifier.

4.  Donner un cycle de ce graphe.

??? pouce "Coup de pouce"

    Le degré d’un sommet est son nombre de voisins. Une chaîne de longueur $4$ emprunte $4$ arêtes. Pour la connexité : peut-on aller de n’importe quel sommet à n’importe quel autre ? Un cycle est une chaîne qui revient à son point de départ sans réutiliser d’arête.

??? corrige "Corrigé"

    !!! remarque "Remarque"

        On donne **une** version simple de chaque programme ; d’autres sont possibles. Les ordres de parcours dépendent de l’ordre dans lequel on liste les voisins.

    **1.** Voisins de `B` : `A`, `C`, `D`. Degrés : `A` :2, `B` :3, `C` :3, `D` :3, `E` :3, `F` :2.

    **2.** Par exemple `A -- B -- D -- E -- F` (longueur $4$).

    **3.** Oui, il est connexe : tout sommet est atteignable depuis n’importe quel autre (un seul morceau).

    **4.** Par exemple le cycle `A -- B -- C -- A`, ou `B -- D -- E -- C -- B`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Se tromper d’un degré sans s’en apercevoir : la somme des degrés vaut toujours le double du nombre d’arêtes ($2+3+3+3+3+2 = 16 = 2 \times 8$), ce qui permet de se vérifier.

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 2</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-2 }

Dans une classe, on relève les binômes de travail : Alice travaille avec Bilal et Chloé ; Bilal avec Alice, Chloé et Dora ; Chloé avec Alice, Bilal et Émile ; Dora avec Bilal ; Émile avec Chloé.

1.  Dire si le graphe qui modélise ces binômes est orienté ou non orienté, et pourquoi.

2.  Dessiner le graphe (un sommet par initiale).

3.  Qui a le plus de partenaires ? Traduire cette question en vocabulaire de graphe.

??? pouce "Coup de pouce"

    Si Alice travaille avec Bilal, Bilal travaille-t-il forcément avec Alice ? Pour la question 3, quel mot du vocabulaire désigne le nombre de voisins d’un sommet ?

??? corrige "Corrigé"

    **1.** Non orienté : « travaille avec » est une relation **symétrique**.

    **2.** ![](../figures/655abf73ee606375.svg){ .tikz loading=lazy }

    **3.** « Qui a le plus de partenaires ? » $=$ « quel sommet a le plus grand **degré** ? ». Ici Bilal et Chloé (degré $3$).

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 3</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-3 }

<span class="essentiel">• essentiel</span> Sur un réseau social, on note « $X\to Y$ » lorsque « $X$ suit $Y$ ». On relève : `A`$\to$`B`, `A`$\to$`C`, `B`$\to$`C`, `C`$\to$`A`, `D`$\to$`C`.

1.  Dessiner le graphe **orienté** correspondant.

2.  Donner les **successeurs** de `A`, puis les **prédécesseurs** de `C`.

3.  Existe-t-il un chemin de `D` vers `B` ? de `B` vers `D` ? Que remarque-t-on ?

4.  Ce graphe possède-t-il un cycle (au sens orienté) ?

??? pouce "Coup de pouce"

    Chaque relevé « $X\to Y$ » donne une flèche de $X$ vers $Y$. Les successeurs de `A` sont les sommets vers lesquels partent ses flèches ; les prédécesseurs de `C`, ceux d’où partent les flèches qui arrivent sur `C`. Un chemin doit suivre le sens des flèches.

??? corrige "Corrigé"

    **1.** ![](../figures/e1914d9436c4a98f.svg){ .tikz loading=lazy }

    **2.** Successeurs de `A` : `B`, `C`. Prédécesseurs de `C` : `A`, `B`, `D`.

    **3.** `D`$\to$`B` : oui (`D`$\to$`C`$\to$`A`$\to$`B`). `B`$\to$`D` : non (aucun arc n’arrive sur `D`). Un chemin peut exister dans un sens sans exister dans l’autre : c’est propre aux graphes **orientés**.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Répondre « oui » de `B` vers `D` parce que les sommets sont reliés par une suite d’arcs : dans un graphe orienté, un chemin doit suivre le **sens** des flèches.

    **4.** Oui : `A`$\to$`B`$\to$`C`$\to$`A` est un cycle orienté.

### Représenter un graphe

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 4</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-4 }

<span class="essentiel">• essentiel</span> On reprend le graphe non orienté de l’exercice 1 (sommets `A` à `F`, ordre alphabétique).

1.  Écrire sa **matrice d’adjacence**. Vérifier qu’elle est symétrique.

2.  Écrire sa **liste d’adjacence** (dictionnaire Python).

??? pouce "Coup de pouce"

    Matrice : une ligne et une colonne par sommet, dans l’ordre alphabétique ; la case (ligne $X$, colonne $Y$) vaut $1$ si $X$ et $Y$ sont reliés. Liste d’adjacence : un dictionnaire qui associe à chaque sommet la liste de ses voisins.

??? corrige "Corrigé"

    **1.** Sommets `A`,`B`,`C`,`D`,`E`,`F` ; arêtes `A-B, A-C, B-C, B-D, C-E, D-E, D-F, E-F` :

    $$M=\begin{pmatrix}
    0&1&1&0&0&0\\ 1&0&1&1&0&0\\ 1&1&0&0&1&0\\ 0&1&0&0&1&1\\ 0&0&1&1&0&1\\ 0&0&0&1&1&0
    \end{pmatrix}$$

    Elle est bien symétrique.

    **2.** **Démarche :** à chaque sommet (une clé), on associe la liste de ses voisins, par ordre alphabétique.

    ```python
    G = {'A': ['B', 'C'], 'B': ['A', 'C', 'D'], 'C': ['A', 'B', 'E'],
         'D': ['B', 'E', 'F'], 'E': ['C', 'D', 'F'], 'F': ['D', 'E']}
    ```

    <span class="erreurfreq">▷ Erreur fréquente.</span> N’écrire chaque arête qu’une fois : dans un graphe non orienté, l’arête `A-B` donne `B` dans les voisins de `A` *et* `A` dans les voisins de `B`.

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 5</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-5 }

Construire (dessiner) le graphe correspondant à chacune des représentations suivantes.

1.  $M=\begin{pmatrix} 0 & 1 & 1 & 1 & 0\\ 1 & 0 & 1 & 0 & 0\\ 1 & 1 & 0 & 1 & 1\\ 1 & 0 & 1 & 0 & 1\\ 0 & 0 & 1 & 1 & 0 \end{pmatrix}$ (sommets `A`, `B`, `C`, `D`, `E`)

2.  la liste de listes `adj = [[1, 2], [0, 2, 3], [0, 1], [1, 4], [3]]` (sommets $0$ à $4$).

??? pouce "Coup de pouce"

    Matrice : un $1$ en ligne $i$, colonne $j$ indique une arête entre le $i$-ième et le $j$-ième sommet ; la matrice étant symétrique, il suffit de lire les cases situées au-dessus de la diagonale. Liste de listes : `adj[i]` contient les voisins du sommet $i$.

??? corrige "Corrigé"

    **1.** `A-B, A-C, A-D, B-C, C-D, C-E, D-E`. **2.** Sommets $0..4$ : `0-1, 0-2, 1-2, 1-3, 3-4`.

    ![](../figures/5021feb9011cabc2.svg){ .tikz loading=lazy }

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 6</span> — <span class="run" title="À programmer et tester sur machine">▶</span>  <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-6 }

On numérote les sommets de $0$ à $n-1$. Un graphe est donné soit par sa matrice `M` (liste de listes de $0/1$), soit par ses listes d’adjacence `adj` (liste de listes d’entiers).

1.  Écrire `matrice_vers_listes(M)` qui renvoie les listes d’adjacence correspondantes.

2.  Écrire `listes_vers_matrice(adj)` qui renvoie la matrice d’adjacence correspondante.

3.  Tester que les deux fonctions sont bien « inverses » l’une de l’autre sur un exemple.

4.  Un graphe **orienté** est donné par le dictionnaire `succ` de ses **listes de successeurs**, par exemple `succ = {’A’: [’B’, ’C’], ’B’: [’C’], ’C’: [’A’], ’D’: [’C’]}`. Écrire `predecesseurs(succ)` qui renvoie le dictionnaire des **listes de prédécesseurs** (pour l’exemple : `{’A’: [’C’], ’B’: [’A’], ’C’: [’A’, ’B’, ’D’], ’D’: []}`).

??? pouce "Coup de pouce"

    Question 1 : pour chaque ligne `i` de `M`, garder les indices `j` tels que `M[i][j]` vaut $1$. Question 2 : partir d’une matrice $n\times n$ remplie de $0$, puis placer les $1$.

??? pouce "Coup de pouce 2 (début de solution)"

    `def matrice_vers_listes(M):`  
    `adj = []`  
    `for i in range(len(M)):`  
    `voisins_i = []` …

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **1.** Les voisins du sommet `i` sont les indices `j` de la ligne `i` où la matrice vaut $1$ : on construit cette liste **par compréhension**, ligne après ligne.

    *Appels attendus, écrits avant de coder :*

    ```python
    assert matrice_vers_listes([[0, 1, 1], [1, 0, 0], [1, 0, 0]]) == [[1, 2], [0], [0]]   # cas normal
    assert matrice_vers_listes([]) == []                                                # cas limite : aucun sommet
    assert matrice_vers_listes([[0, 0], [0, 0]]) == [[], []]                            # cas piege : une liste vide par sommet isole
    ```

    ```python
    def matrice_vers_listes(M):
        n = len(M)
        adj = []                                                # INITIALISER
        for i in range(n):                                      # PARCOURIR : les lignes
            adj.append([j for j in range(n) if M[i][j] == 1])   # METTRE A JOUR : voisins de i
        return adj                                              # RENVOYER
    ```

    *Autre méthode :* sans compréhension, avec deux boucles imbriquées.

    ```python
    def matrice_vers_listes(M):
        adj = []                          # INITIALISER
        for i in range(len(M)):           # PARCOURIR : les lignes
            voisins_i = []                # INITIALISER
            for j in range(len(M)):       # PARCOURIR : les colonnes
                if M[i][j] == 1:          # TESTER
                    voisins_i.append(j)   # METTRE A JOUR
            adj.append(voisins_i)         # METTRE A JOUR
        return adj                        # RENVOYER
    ```

    **2.** On part d’une matrice $n \times n$ remplie de $0$, puis on place un $1$ pour chaque voisin `j` de chaque sommet `i`.

    ```python
    def listes_vers_matrice(adj):
        n = len(adj)
        M = [[0] * n for i in range(n)]     # INITIALISER : que des 0
        for i in range(n):                  # PARCOURIR : les sommets
            for j in adj[i]:                # PARCOURIR : les voisins de i
                M[i][j] = 1                 # METTRE A JOUR
        return M                            # RENVOYER
    ```

    **3.** On vérifie que `listes_vers_matrice(matrice_vers_listes(M)) == M` redonne bien la matrice de départ.

    **4.** On crée une liste vide pour chaque sommet, puis, pour chaque arc `s`$\to$`v`, on ajoute `s` aux prédécesseurs de `v`.

    ```python
    def predecesseurs(succ):
        pred = {s: [] for s in succ}       # INITIALISER : une liste vide par sommet
        for s in succ:                     # PARCOURIR : les sommets
            for v in succ[s]:              # PARCOURIR : les arcs s -> v
                pred[v].append(s)          # METTRE A JOUR : s precede v
        return pred                        # RENVOYER
    ```

    Sur l’exemple, on obtient `{’A’: [’C’], ’B’: [’A’], ’C’: [’A’, ’B’, ’D’], ’D’: []}` : `D` n’a aucun prédécesseur (aucun arc n’arrive sur lui). Dans un graphe non orienté, successeurs et prédécesseurs sont les mêmes : la fonction renverrait le même dictionnaire.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 7</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-7 }

On considère le graphe **pondéré** suivant (les poids sont des distances en km).

![](../figures/84c526e0f7c4de89.svg){ .tikz loading=lazy }

1.  Proposer une **matrice de poids** pour ce graphe (mettre $0$ sur la diagonale et là où il n’y a pas d’arête).

2.  Donner, en énumérant les chemins, **le ou les** trajets les plus courts (en km) de `A` à `D`, et leur longueur.

    ??? pouce "Coup de pouce"

        Lister tous les chemins de `A` à `D` qui ne repassent jamais par un même sommet, puis additionner les poids de chacun.

??? corrige "Corrigé"

    **1.** (poids sur la diagonale $=0$, et $0$ en l’absence d’arête)

    $$P=\begin{pmatrix}
    0&4&7&0\\ 4&0&2&5\\ 7&2&0&3\\ 0&5&3&0
    \end{pmatrix}\quad(\text{ordre }\texttt{A},\texttt{B},\texttt{C},\texttt{D})$$

    **2.** `A-B-C-D` $=4+2+3=9$ ; `A-B-D`$=4+5=9$ ; `A-C-D`$=7+3=10$ ; `A-C-B-D`$=7+2+5=14$. Le plus court fait **9 km**, longueur atteinte par deux trajets : `A-B-D` et `A-B-C-D`.

### La classe `Graphe`

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 8</span> — <span class="run" title="À programmer et tester sur machine">▶</span>  <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-8 }

<span class="essentiel">• essentiel</span> En utilisant **uniquement** l’interface de la classe `Graphe` (l’attribut `sommets` et les méthodes `voisins` et `sont_voisins`), écrire les fonctions suivantes.

1.  `degre(g, s)` : renvoie le degré du sommet `s`.

2.  `est_isole(g, s)` : renvoie `True` si `s` n’a aucun voisin.

3.  `nb_aretes(g)` : renvoie le nombre d’arêtes du graphe.

    ??? pouce "Coup de pouce"

        Que renvoie `g.voisins(s)`, et comment en déduire le degré ? Pour `nb_aretes`, additionner les degrés de tous les sommets (`g.sommets`) : attention, chaque arête est alors comptée deux fois.

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Démarche :** on n’utilise que l’interface : `g.voisins(s)` renvoie la liste des voisins, sa longueur est le degré ; pour le nombre d’arêtes, on additionne les degrés de tous les sommets.

    *Appels attendus, écrits avant de coder* (pour `nb_aretes` ; `g` est le graphe $G$ du cours, à $6$ arêtes) :

    ```python
    h = Graphe(['A', 'B'])
    h.ajoute_arete('A', 'B')
    assert nb_aretes(g) == 6                  # cas normal
    assert nb_aretes(Graphe(['A'])) == 0      # cas limite : aucune arete
    assert nb_aretes(h) == 1                  # cas piege : une arete, comptee deux fois dans les degres
    ```

    ```python
    def degre(g, s):
        return len(g.voisins(s))

    def est_isole(g, s):
        return g.voisins(s) == []

    def nb_aretes(g):
        total = 0                               # INITIALISER
        for s in g.sommets:                     # PARCOURIR
            total = total + len(g.voisins(s))   # METTRE A JOUR : somme des degres
        return total // 2                       # RENVOYER : chaque arete est comptee deux fois
    ```

    <span class="erreurfreq">▷ Erreur fréquente.</span> Renvoyer `total` sans le diviser par $2$ : chaque arête `a-b` est comptée deux fois, dans les voisins de `a` et dans ceux de `b`.

### Parcourir un graphe

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 9</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-9 }

<span class="essentiel">• essentiel</span> On considère ce graphe (les voisins seront toujours pris par **ordre alphabétique**).

![](../figures/4898571b4a8fd3a6.svg){ .tikz loading=lazy }

1.  Donner « à la main » le parcours en **largeur** (BFS) depuis `A`, en écrivant à chaque étape le contenu de la file.

2.  Donner « à la main » le parcours en **profondeur** (DFS) depuis `A`.

3.  Les deux parcours visitent-ils les mêmes sommets ? Dans le même ordre ?

??? pouce "Coup de pouce"

    BFS : écrire la file à chaque étape ; on défile en tête, on enfile en queue les voisins **non encore découverts**, par ordre alphabétique. DFS : aller le plus loin possible avant de revenir en arrière.

??? corrige "Corrigé"

    **1.** BFS depuis `A` (file entre crochets) : on visite `A` (file `[B,C]`), `B` (`[C,D]`), `C` (`[D]`), `D` (`[E,F]`), `E` (`[F]`), `F`. Résultat : `[A, B, C, D, E, F]`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Enfiler `C` une seconde fois en traitant `B` : `C` est déjà découvert (il attend dans la file). On teste tous les sommets **découverts**, pas seulement les sommets déjà visités.

    **2.** DFS depuis `A` : `A`$\to$`B`$\to$`C`$\to$`D`$\to$`E`$\to$`F`. Résultat : `[A, B, C, D, E, F]`.

    **3.** Ils visitent les **mêmes** sommets (toute la composante connexe), mais pas forcément dans le même ordre (ici ils coïncident par hasard ; changez une arête et l’ordre diffère).

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 10</span> — <span class="run" title="À programmer et tester sur machine">▶</span>  <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-10 }

1.  Programmer la classe `Graphe`, puis les fonctions `BFS(g, depart)` et `DFS(g, sommet)` (récursive) du cours. Pour la file du BFS, reprendre la classe `File` du chapitre *Structures linéaires*.

    ??? pouce "Coup de pouce"

        Q1 : relire les deux codes du cours. Le BFS tient trois choses à jour : la file `en_attente`, la liste `decouverts` (testée **avant** d’enfiler un voisin) et la liste `traites`. Le DFS récursif transmet sa liste `traites` à chaque appel ; que vaut ce paramètre au premier appel ?

2.  Construire le graphe de l’exercice précédent et vérifier vos réponses aux traces à la main.

3.  Programmer aussi `DFS_iteratif(g, depart)` (avec une pile). Donne-t-il le même ordre que le DFS récursif ? Expliquer.

    ??? pouce "Coup de pouce"

        Q3 : reprendre le code du BFS en remplaçant la file par une pile, avec la règle du cours : on ne marque un sommet comme traité qu’au moment où on le **dépile**, et l’on ignore ceux qui sont déjà traités. Dans quel ordre les voisins d’un sommet sortent-ils de la pile ?

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder* (pour `BFS` ; `g` est le graphe de l’exercice 9) :

    ```python
    h = Graphe(['A', 'B', 'C'])
    h.ajoute_arete('A', 'B')
    assert BFS(g, 'A') == ['A', 'B', 'C', 'D', 'E', 'F']   # cas normal
    assert BFS(Graphe(['A']), 'A') == ['A']                # cas limite : un seul sommet
    assert BFS(h, 'A') == ['A', 'B']                       # cas piege : C n'est pas atteignable
    ```

    Voir le cours pour `BFS`, `DFS` (récursif) et `DFS_iteratif`. Pour la file, la classe `File` du chapitre *Structures linéaires* (avec `pop(0)`) convient ici : c’est un choix de **simplicité**, acceptable sur de petits graphes, mais chaque `defiler` coûte alors $O(n)$ ; sur un grand graphe, on changerait d’implémentation (liste chaînée, deux piles…) sans toucher au BFS. Sur ce graphe, le DFS itératif renvoie par exemple `[A, C, D, F, E, B]` : la **pile** traite en dernier le premier voisin empilé, d’où un ordre différent du DFS récursif — mais c’est bien un parcours en profondeur valide.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 11</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-11 }

<span class="essentiel">• essentiel</span> On a construit un graphe non orienté `g` avec la classe `Graphe`, en ajoutant les arêtes dans un ordre quelconque. Voici son attribut `g.adj` : c’est **dans cet ordre** que `g.voisins(s)` renvoie les voisins (ils ne sont donc plus rangés par ordre alphabétique).

```python
g.adj = {'A': ['D', 'B'], 'B': ['E', 'A', 'C'], 'C': ['B', 'F'],
         'D': ['A', 'E'], 'E': ['D', 'G', 'B'], 'F': ['C', 'G'],
         'G': ['F', 'E']}
```

1.  Dessiner le graphe. Combien a-t-il d’arêtes ?

2.  Donner à la main le résultat de `BFS(g, ’A’)` (fonction du cours), en écrivant le contenu de la file après chaque sommet défilé.

3.  Donner à la main le résultat de `DFS(g, ’A’)` (version récursive du cours).

4.  Donner à la main le résultat de `DFS_iteratif(g, ’A’)`, en écrivant le contenu de la pile après chaque sommet dépilé (sommet de la pile à droite, comme dans le cours). Pourquoi certains sommets sont-ils dépilés sans être traités ?

5.  On range maintenant chaque liste de voisins par ordre alphabétique. Les ordres de visite changent-ils ? Qu’est-ce qui, en revanche, ne change pas dans le parcours en largeur ?

6.  <span class="run" title="À programmer et tester sur machine">▶</span> Vérifier les réponses avec les fonctions de l’exercice précédent (on peut affecter directement `g.adj`).

??? pouce "Coup de pouce"

    Les fonctions du cours ne trient rien : elles parcourent `g.voisins(s)` dans l’ordre de la liste. Pour le DFS itératif, les voisins sont empilés dans l’ordre de la liste : le dernier de la liste ressort donc le premier. Q5 : à quelle distance de `A` se trouve chaque sommet ?

??? corrige "Corrigé"

    **1.** Arêtes : `A--B`, `A--D`, `B--C`, `B--E`, `C--F`, `D--E`, `E--G`, `F--G`, soit $8$ arêtes (les listes contiennent $16$ voisins en tout, et chaque arête est écrite deux fois).

    ![](../figures/ee4f2845f1e46ad0.svg){ .tikz loading=lazy }

    **2.** La file est écrite dans l’ordre de sortie. `A` (file `D, B`) ; `D` (`B, E`) ; `B` (`E, C`) ; `E` (`C, G`) ; `C` (`G, F`) ; `G` (`F`) ; `F` (vide). Résultat : `[’A’, ’D’, ’B’, ’E’, ’C’, ’G’, ’F’]`.

    **3.** `A` $\to$ `D` (premier voisin de `A`) $\to$ `E` (`A` est déjà visité) $\to$ `G` (`D` est déjà visité) $\to$ `F` $\to$ `C` $\to$ `B`, puis on remonte sans plus rien trouver. Résultat : `[’A’, ’D’, ’E’, ’G’, ’F’, ’C’, ’B’]`.

    **4.** Pile écrite en ligne, sommet à droite : `A` (pile `D B`) ; `B` (`D E C`) ; `C` (`D E F`) ; `F` (`D E G`) ; `G` (`D E E`) ; `E` (`D E D`) ; `D` (`D E`) ; puis `E` et `D` sont dépilés mais déjà traités, donc ignorés. Résultat : `[’A’, ’B’, ’C’, ’F’, ’G’, ’E’, ’D’]`. Un sommet peut être empilé **plusieurs fois** (`E` par `B` puis par `G` ; `D` par `A` puis par `E`) : on ne le marque qu’au dépilement, et les exemplaires suivants sont ignorés (règle du cours).

    <span class="erreurfreq">▷ Erreur fréquente.</span> Dépiler `D` juste après `A` parce que `D` est le premier voisin de `A` : les voisins sont empilés dans l’ordre `D`, `B`, et c’est le **dernier** empilé, `B`, qui ressort le premier.

    **5.** Oui : avec les listes triées, `BFS` donne `A, B, D, C, E, F, G` et `DFS` donne `A, B, C, F, G, E, D`. En revanche, les **couches** du parcours en largeur ne changent pas : `B` et `D` (distance $1$), puis `C` et `E` (distance $2$), puis `F` et `G` (distance $3$). Seul l’ordre *à l’intérieur* d’une couche dépend de l’ordre des voisins.

    **6.**

    ```python
    g = Graphe(['A', 'B', 'C', 'D', 'E', 'F', 'G'])
    g.adj = {'A': ['D', 'B'], 'B': ['E', 'A', 'C'], 'C': ['B', 'F'],
             'D': ['A', 'E'], 'E': ['D', 'G', 'B'], 'F': ['C', 'G'],
             'G': ['F', 'E']}
    print(BFS(g, 'A'))           # ['A', 'D', 'B', 'E', 'C', 'G', 'F']
    print(DFS(g, 'A'))           # ['A', 'D', 'E', 'G', 'F', 'C', 'B']
    print(DFS_iteratif(g, 'A'))  # ['A', 'B', 'C', 'F', 'G', 'E', 'D']
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 12</span> <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-12 }

On considère le graphe non orienté ci-dessous. On ne précise pas dans quel ordre la méthode `voisins` renvoie les voisins d’un sommet : selon cet ordre, un même parcours lancé depuis `A` peut donner des résultats différents.

![](../figures/3fb8af6462f13762.svg){ .tikz loading=lazy }

1.  Pour chacune des suites suivantes, dire si elle peut être le résultat de `BFS(g, ’A’)`, de `DFS(g, ’A’)` (récursif), ou d’aucun des deux, pour un ordre des voisins bien choisi. Justifier.

    **a)** `A C B D E F G` **b)** `A B E C D F G` **c)** `A D F G E C B`  
    **d)** `A B C D F E G` **e)** `A B E G F C D`

2.  Les voisins sont maintenant pris par ordre alphabétique. Dérouler `BFS(g, ’A’)` en notant, pour chaque sommet découvert, le sommet depuis lequel il a été découvert (son **parent**). Dessiner les seules arêtes « sommet – parent » : on obtient un arbre, l’**arbre du parcours en largeur**. Que représente la profondeur d’un sommet dans cet arbre ? En déduire un plus court chemin de `A` à `G`. Est-ce le seul ?

??? pouce "Coup de pouce"

    En largeur, les sommets sortent de la file par distance croissante au départ, couche par couche ; et, dans une couche, l’ordre suit celui des parents dans la couche précédente. En profondeur, après un sommet, on visite forcément l’un de **ses** voisins non encore visités, s’il en reste : on ne revient en arrière qu’à l’impasse.

??? corrige "Corrigé"

    **1.** Distances depuis `A` : `B`, `C`, `D` à $1$ ; `E`, `F` à $2$ ; `G` à $3$.

    - **a)** **BFS** possible (voisins de `A` pris dans l’ordre `C, B, D`) : les couches sont respectées, et `E`, découvert par `C`, passe bien avant `F`, découvert par `D`. Pas un DFS : après `C`, un DFS irait vers un voisin non visité de `C` (`D` ou `E`), pas vers `B`.

    - **b)** **DFS** possible : `A`$\to$`B`$\to$`E`$\to$`C`$\to$`D`$\to$`F`$\to$`G`, chaque sommet étant un voisin du précédent. Pas un BFS : `E` (distance $2$) sort avant `C` (distance $1$).

    - **c)** **DFS** possible : `A`$\to$`D`$\to$`F`$\to$`G`$\to$`E`$\to$`C` ; `C` n’a plus de voisin non visité, on remonte en `E`, d’où l’on atteint `B`. Pas un BFS (`F` avant `B`).

    - **d)** **Aucun.** Les couches sont respectées, mais cela ne suffit pas : `E` est découvert par `B` et `F` par `D` ; comme `B` sort de la file avant `D`, `E` est enfilé avant `F` et doit sortir avant lui. Pas un DFS : après `B`, il faut aller en `E`, seul voisin non visité de `B`.

    - **e)** **Aucun.** Pas un BFS (`E` avant `C`). Le début `A, B, E, G, F` est un DFS, mais `F` a encore un voisin non visité, `D` : le DFS doit y aller avant de revenir en arrière, alors que la suite passe à `C`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Croire qu’il suffit de respecter les distances pour obtenir un parcours en largeur (suite d) : dans une couche, l’ordre est imposé par l’ordre de sortie des parents dans la couche précédente.

    **2.** `A` (file `B, C, D`) ; `B` (`C, D, E`) ; `C` (`D, E`) ; `D` (`E, F`) ; `E` (`F, G`) ; `F` (`G`) ; `G` (vide). Parents : `B`, `C`, `D` $\leftarrow$ `A` ; `E` $\leftarrow$ `B` ; `F` $\leftarrow$ `D` ; `G` $\leftarrow$ `E`.

    ![](../figures/62628cd02e1b47a9.svg){ .tikz loading=lazy }

    La profondeur d’un sommet dans cet arbre (en arêtes) est sa **distance** à `A`, et le chemin de l’arbre qui descend de `A` à un sommet est un **plus court chemin** : c’est exactement ce que fait `plus_court_chemin` du cours avec son dictionnaire `parent`. Ici : `A--B--E--G`, de longueur $3$. Ce n’est pas le seul : `A--C--E--G` et `A--D--F--G` ont aussi $3$ arêtes ; le BFS en fournit un, qui dépend de l’ordre des voisins.

### Chemins, cycles, connexité

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 13</span> — <span class="run" title="À programmer et tester sur machine">▶</span>  <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-13 }

<span class="essentiel">• essentiel</span> À l’aide d’un parcours, écrire :

1.  `existe_chemin(g, u, v)` : renvoie `True` s’il existe une chaîne de `u` à `v`.

    ??? pouce "Coup de pouce"

        Q1 : quels sommets un parcours lancé depuis `u` visite-t-il ?

2.  `est_connexe(g)` : renvoie `True` si le graphe est connexe.

    ??? pouce "Coup de pouce"

        Q2 : un parcours depuis n’importe quel sommet doit visiter tous les sommets.

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Démarche :** un parcours lancé depuis `u` visite exactement les sommets reliés à `u` par une chaîne ; il suffit de regarder si `v` en fait partie. Le graphe est connexe si un parcours depuis un sommet quelconque visite tous les sommets.

    *Appels attendus, écrits avant de coder* (pour `existe_chemin` ; `g` est le graphe de l’exercice 9) :

    ```python
    h = Graphe(['A', 'B', 'C'])
    h.ajoute_arete('A', 'B')
    assert existe_chemin(g, 'A', 'F')         # cas normal
    assert existe_chemin(h, 'C', 'C')         # cas limite : un sommet est relie a lui-meme
    assert not existe_chemin(h, 'A', 'C')     # cas piege : C est isole
    ```

    ```python
    def existe_chemin(g, u, v):
        return v in DFS(g, u)          # ou BFS

    def est_connexe(g):
        depart = g.sommets[0]
        return len(BFS(g, depart)) == len(g.sommets)
    ```

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 14</span> — <span class="run" title="À programmer et tester sur machine">▶</span>  <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-14 }

<span class="duree">≈ 30 min</span> On veut le **plus court chemin** en nombre d’arêtes.

1.  En vous inspirant du BFS, écrire `plus_court_chemin(g, depart, arrivee)` qui renvoie la liste des sommets d’un plus court chemin (ou `None` s’il n’en existe aucun).

    ??? pouce "Coup de pouce"

        Q1 : pendant le BFS, mémoriser le `parent` de chaque sommet découvert (le sommet depuis lequel on l’a découvert), puis remonter de l’arrivée jusqu’au départ.

    ??? pouce "Coup de pouce 2 (début de solution)"

        Q1 :  
        `parent = {depart: None}`  
        `en_attente = File()`  
        `en_attente.enfiler(depart)`  
        `while not en_attente.est_vide():`  
        `s = en_attente.defiler()` … À la fin, remonter avec `s = parent[s]` et renvoyer la liste obtenue, remise dans l’ordre du départ vers l’arrivée.

2.  Écrire `distances(g, depart)` qui renvoie un dictionnaire donnant, pour chaque sommet, sa distance (nombre d’arêtes) au départ.

    ??? pouce "Coup de pouce"

        Q2 : un sommet découvert depuis `s` est à la distance de `s` plus $1$.

3.  Sur un graphe de votre choix, vérifier que `len(plus_court_chemin(...)) - 1` vaut bien la distance renvoyée.

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder* (pour `plus_court_chemin` ; `g` est le graphe de l’exercice 9) :

    ```python
    h = Graphe(['A', 'B', 'C'])
    h.ajoute_arete('A', 'B')
    assert plus_court_chemin(g, 'A', 'F') == ['A', 'B', 'D', 'F']   # cas normal
    assert plus_court_chemin(g, 'A', 'A') == ['A']                  # cas limite : depart = arrivee
    assert plus_court_chemin(h, 'A', 'C') is None                   # cas piege : C inaccessible
    ```

    ```python
    def plus_court_chemin(g, depart, arrivee):
        decouverts = [depart]                   # INITIALISER
        en_attente = File()                     # INITIALISER
        en_attente.enfiler(depart)
        parent = {depart: None}                 # INITIALISER
        while not en_attente.est_vide():        # PARCOURIR
            s = en_attente.defiler()
            if s == arrivee:                    # TESTER : arrive, on reconstruit
                chemin = [arrivee]
                while parent[chemin[0]] is not None:
                    chemin = [parent[chemin[0]]] + chemin
                return chemin                   # RENVOYER
            for v in g.voisins(s):              # PARCOURIR
                if v not in decouverts:         # TESTER
                    decouverts.append(v)        # METTRE A JOUR
                    en_attente.enfiler(v)       # METTRE A JOUR
                    parent[v] = s               # METTRE A JOUR
        return None                             # RENVOYER : inaccessible

    def distances(g, depart):
        d = {depart: 0}                         # INITIALISER : sert aussi de liste des decouverts
        en_attente = File()                     # INITIALISER
        en_attente.enfiler(depart)
        while not en_attente.est_vide():        # PARCOURIR
            s = en_attente.defiler()
            for v in g.voisins(s):              # PARCOURIR
                if v not in d:                  # TESTER
                    d[v] = d[s] + 1             # METTRE A JOUR
                    en_attente.enfiler(v)       # METTRE A JOUR
        return d                                # RENVOYER
    ```

    **3.** Sur le graphe de l’exercice 9, `plus_court_chemin(g, ’A’, ’F’)` vaut `[’A’,’B’,’D’,’F’]` : longueur $3$, qui est bien la valeur `distances(g,’A’)[’F’]`.

### Vers le bac

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 15</span> — Un cercle d’amis *(d’après Amérique du Nord 2024, jour 1, ex. 2)* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-15 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2024-AmeriqueNord-J1) <span class="duree">≈ 45 min</span>

On modélise un groupe de huit personnes (Anas, Emma, Gabriel, Jade, Lou, Milo, Nina, Yanis) par un graphe : les sommets sont les personnes, les arêtes les liens d’amitié.

- Gabriel est ami avec Jade, Yanis, Nina et Milo ;

- Jade est amie avec Gabriel, Yanis, Emma et Lou ;

- Yanis est ami avec Gabriel, Jade, Emma, Nina, Milo et Anas ;

- Emma est amie avec Jade, Yanis et Nina ;

- Nina est amie avec Gabriel, Yanis et Emma ;

- Milo est ami avec Gabriel, Yanis et Anas ;

- Anas est ami avec Yanis et Milo ;

- Lou est amie avec Jade.

**Partie A — Matrice d’adjacence**

1.  Dessiner ce graphe (chaque personne par l’initiale de son prénom, entourée d’un cercle).

2.  Recopier et compléter la matrice d’adjacence (un $1$ pour un lien d’amitié, un $0$ sinon).

```python
# sommets :     G, J, Y, E, N, M, A, L
matrice_adj = [[0, 1, 1, 0, 1, 1, 0, 0],   # G
               [......................],   # J
               ...                     ]
```

On dispose de `sommets = [’G’,’J’,’Y’,’E’,’N’,’M’,’A’,’L’]` et d’une fonction `position(l, s)` qui renvoie la position de `s` dans la liste `l` (ou `None` s’il est absent).

1.  Indiquer les retours de `position(sommets, ’G’)` et `position(sommets, ’Z’)`.

2.  Recopier et compléter la fonction `nb_amis` qui renvoie le nombre d’amis du sommet `s` (ou `None` s’il est absent).

    ??? pouce "Coup de pouce"

        Q4 : la ligne `pos_s` de la matrice ne contient que des $0$ et des $1$ : que représente la somme de ses éléments ?

    ```python
    def nb_amis(L, m, s):
        pos_s = ...
        if pos_s == None:
            return ...
        amis = 0
        for i in range(len(m)):
            amis += ...
        return ...
    ```

3.  Indiquer le retour de `nb_amis(sommets, matrice_adj, ’G’)`.

**Partie B — Dictionnaire de listes d’adjacence**

1.  Dans un dictionnaire `{c : v}`, que représentent `c` et `v` ici ?

2.  Recopier et compléter le dictionnaire `graphe` de listes d’adjacence des amis.

3.  Écrire `nb_amis(d, s)` qui renvoie le nombre d’amis de `s` (on suppose `s` présent dans `d`).

Milo se fâche avec Gabriel et Yanis, et Anas avec Yanis ; le nouveau graphe est :

```python
graphe = {'G': ['J', 'Y', 'N'],       'J': ['G', 'Y', 'E', 'L'],
          'Y': ['G', 'J', 'E', 'N'],  'E': ['J', 'Y', 'N'],
          'N': ['G', 'Y', 'E'],       'M': ['A'],
          'A': ['M'],                 'L': ['J']}
```

Le « cercle d’amis » d’une personne est l’ensemble des personnes atteignables depuis elle ; on l’obtient par un **parcours en profondeur**.

1.  Donner le cercle d’amis de Lou.

2.  Recopier et compléter la fonction de parcours en profondeur.

    ??? pouce "Coup de pouce"

        Q10 : marquer d’abord `s` comme visité, puis ne relancer le parcours que sur les voisins **pas encore** visités.

    ```python
    def parcours_en_profondeur(d, s, visites=None):
        if visites is None:
            visites = []
        ...
        for v in d[s]:
            ...
                parcours_en_profondeur(d, v, visites)
        return visites
    ```

??? corrige "Corrigé"

    **Barème indicatif** (sur 6) : Q1 : 0,5 ; Q2 : 0,5 ; Q3 : 0,5 ; Q4 : 0,75 ; Q5 : 0,25 ; Q6 : 0,5 ; Q7 : 0,5 ; Q8 : 0,5 ; Q9 : 0,5 ; Q10 : 1,5

    **Partie A.** **1.** ![](../figures/f50682fed73d3704.svg){ .tikz loading=lazy }

    **2.** (ordre `G,J,Y,E,N,M,A,L`)

    ```python
    matrice_adj = [[0,1,1,0,1,1,0,0],  # G
                   [1,0,1,1,0,0,0,1],  # J
                   [1,1,0,1,1,1,1,0],  # Y
                   [0,1,1,0,1,0,0,0],  # E
                   [1,0,1,1,0,0,0,0],  # N
                   [1,0,1,0,0,0,1,0],  # M
                   [0,0,1,0,0,1,0,0],  # A
                   [0,1,0,0,0,0,0,0]]  # L
    ```

    **3.** `position(sommets,’G’)` vaut `0` ; `position(sommets,’Z’)` vaut `None`.

    **4.** **Démarche :** on cherche la ligne du sommet dans la matrice ; elle ne contient que des $0$ et des $1$, donc la somme de ses éléments est le nombre d’amis.

    ```python
    def nb_amis(L, m, s):
        pos_s = position(L, s)
        if pos_s == None:               # TESTER : sommet absent
            return None                 # RENVOYER
        amis = 0                        # INITIALISER
        for i in range(len(m)):         # PARCOURIR : la ligne de s
            amis += m[pos_s][i]         # METTRE A JOUR
        return amis                     # RENVOYER
    ```

    **5.** `nb_amis(sommets, matrice_adj, ’G’)` vaut `4`.

    **Partie B.** **6.** `c` est une **clé** (un sommet), `v` est la **valeur** associée (la liste de ses voisins).

    **7.** **Démarche :** pour chaque personne (une clé), la liste de ses amis, lue dans l’énoncé.

    ```python
    graphe = {'G': ['J','Y','N','M'], 'J': ['G','Y','E','L'],
              'Y': ['G','J','E','N','M','A'], 'E': ['J','Y','N'],
              'N': ['G','Y','E'], 'M': ['G','Y','A'],
              'A': ['Y','M'], 'L': ['J']}
    ```

    **8.** `def nb_amis(d, s): return len(d[s])`

    **9.** Cercle d’amis de Lou (graphe des fâcheries) : `[’L’,’J’,’G’,’Y’,’E’,’N’]` — Milo et Anas ne sont plus atteignables.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Ajouter Milo et Anas au cercle d’amis de Lou : après les fâcheries, aucune chaîne ne relie `L` à `M` ou à `A`.

    **10.** **Démarche :** on marque d’abord `s` comme visité, puis on relance le parcours sur chacun de ses voisins **pas encore** visités.

    ```python
    def parcours_en_profondeur(d, s, visites=None):
        if visites is None:                             # INITIALISER (premier appel)
            visites = []
        visites.append(s)                               # METTRE A JOUR : s est visite
        for v in d[s]:                                  # PARCOURIR
            if v not in visites:                        # TESTER
                parcours_en_profondeur(d, v, visites)   # APPEL RECURSIF
        return visites                                  # RENVOYER
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 16</span> — La recette du pain : un graphe de tâches *(d’après Asie 2024, jour 1, ex. 2)* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-16 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2024-Asie-J1) <span class="duree">≈ 30 min</span>

La fabrication d’un pain se décompose en tâches ; un **arc** `(i)`$\to$`(j)` signifie « la tâche `(i)` doit être faite avant la tâche `(j)` ». On donne une partie du graphe des dépendances :

![](../figures/8d4f188b0c3cdbad.svg){ .tikz loading=lazy }

1.  S’agit-il d’un graphe orienté ou non orienté ?

2.  D’après le graphe, dire si l’on peut faire : `(f)` puis `(g)` ? `(g)` puis `(f)` ? `(b)` puis `(e)` ?

3.  Donner toutes les tâches à réaliser **nécessairement avant** de pouvoir faire `(l)`.

    ??? pouce "Coup de pouce"

        Q3 : remonter les arcs depuis `(l)`, puis depuis chacun de ses prédécesseurs, et ainsi de suite.

4.  Ce graphe contient-il un cycle ? Qu’est-ce que cela garantit sur la faisabilité de la recette ?

5.  Un élève lance un parcours en profondeur depuis `(b)`, puis depuis `(d)`. Il applique la règle : « si l’on retombe sur un sommet déjà découvert qui n’est pas celui d’où l’on vient, il y a un cycle ». En arrivant de `(d)` sur `(f)`, déjà découvert, il conclut à un cycle. Expliquer son erreur et donner le bon critère pour un graphe orienté.

    ??? pouce "Coup de pouce"

        Q5 : au moment où l’on arrive de `(d)`, l’exploration de `(f)` est-elle encore en cours, ou déjà terminée ? Peut-on revenir de `(f)` vers `(d)` en suivant les flèches ?

On considère maintenant un autre graphe de tâches, numérotées de $0$ à $4$, donné par sa matrice d’adjacence (`M[i][j] = 1` si la tâche `i` doit être faite avant la tâche `j`).

```python
M = [ [0, 1, 0, 0, 0],
      [0, 0, 1, 0, 0],
      [0, 0, 0, 1, 0],
      [0, 1, 0, 0, 1],
      [0, 0, 0, 0, 0] ]
```

1.  Dessiner le graphe associé (les sommets sont leurs indices $0$ à $4$).

2.  Déterminer s’il est possible de trouver un ordre de réalisation des tâches respectant toutes les dépendances. Si oui, le donner ; si non, expliquer pourquoi. *(On parle d’un *tri topologique* du graphe.)*

    ??? pouce "Coup de pouce"

        Q7 : chercher un cycle dans le graphe dessiné à la question 6 : que se passe-t-il si des tâches dépendent les unes des autres en boucle ?

??? corrige "Corrigé"

    **Barème indicatif** (sur 4) : Q1 : 0,25 ; Q2 : 0,5 ; Q3 : 0,5 ; Q4 : 0,5 ; Q5 : 1 ; Q6 : 0,5 ; Q7 : 0,75

    **1.** Graphe **orienté** (les flèches donnent l’ordre « avant / après »).

    **2.** `(f)` puis `(g)` : oui (arc `f`$\to$`g`). `(g)` puis `(f)` : non. `(b)` puis `(e)` : oui.

    **3.** Tâches nécessaires avant `(l)` : `b, d, e, f, g, h, i, k`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Ne citer que `g` et `k`, les prédécesseurs directs de `(l)` : il faut remonter tous les arcs, de prédécesseur en prédécesseur.

    **4.** Non, pas de cycle. C’est indispensable : un cycle de dépendances rendrait la recette **impossible** à réaliser (chaque tâche attendrait l’autre).

    **5.** La règle utilisée ne vaut que pour un graphe **non orienté**. Ici, `(f)` a été atteinte depuis `(e)` lors du premier parcours, qui l’a **terminée** (`(f)`, `(g)`, `(l)` entièrement explorés). Arriver de `(d)` sur `(f)` signifie seulement que deux chemins, `(b)`$\to$`(e)`$\to$`(f)` et `(d)`$\to$`(f)`, **se rejoignent** : aucune flèche ne permet de revenir de `(f)` à `(d)`. **Bon critère** pour un graphe orienté : au cours d’un parcours en profondeur, il y a un cycle lorsqu’un arc mène à un sommet **en cours** (encore dans la pile d’appels, pas encore terminé) ; un arc vers un sommet **terminé** ne signale pas de cycle.

    **6.** Arcs : `0`$\to$`1`, `1`$\to$`2`, `2`$\to$`3`, `3`$\to$`1`, `3`$\to$`4`.

    ![](../figures/8e8801e7ac7daf66.svg){ .tikz loading=lazy }

    **7.** **Impossible** : le graphe contient le cycle `1`$\to$`2`$\to$`3`$\to$`1`. On ne peut donc pas ordonner ces tâches (aucun tri topologique n’existe quand il y a un cycle).

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 17</span> — Un parc d’attractions *(d’après Pays étrangers 2025, sujet PE2, ex. 3 (partie A))* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-17 }

<span class="duree">≈ 30 min</span>

Un parc d’attractions est modélisé par un graphe : chaque sommet est une attraction (de durée donnée), chaque arête porte la durée (en minutes) du trajet entre deux attractions.

![](../figures/a81cdd4f06a824a7.svg){ .tikz loading=lazy }

Les attractions sont des objets de la classe suivante ; les voisines sont stockées sous forme de couples `(attraction, durée_du_trajet)`.

```python
class Attraction:
    def __init__(self, nom, duree):
        self.nom = nom
        self.duree = duree
        self.voisines = []

a1 = Attraction("Grand huit", 11)
a2 = Attraction("Petits chevaux", 6)
a3 = Attraction("Train fantome", 9)
a4 = Attraction("Grande roue", 10)
a1.voisines = [(a2, 7), (a3, 5)]
a2.voisines = [(a1, 7), (a3, 3), (a4, 4)]
a3.voisines = [(a1, 5), (a2, 3), (a4, 6)]
a4.voisines = ...
```

1.  La grande roue est ralentie : sa durée passe à $12$ minutes. Écrire la ligne de code qui réalise cette modification.

2.  Donner et expliquer la valeur de `a2.voisines[2][1]`.

    ??? pouce "Coup de pouce"

        Q2 : `a2.voisines[2]` est un couple : que contient sa composante d’indice $1$ ?

3.  Recopier et compléter la dernière ligne (`a4.voisines = ...`).

4.  Expliquer pourquoi cette modélisation utilise un graphe **non orienté**.

Une **balade** est un chemin du graphe ; sa durée est la somme des durées de ses sommets *et* de ses arêtes. On modélise une balade par la liste des attractions parcourues.

1.  Calculer la durée de la balade `[a1, a2, a3]` et expliquer le calcul.

2.  Expliquer pourquoi `[a2, a1, a4, a3]` n’est pas une balade.

3.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire `sont_voisines(x, y)` qui renvoie `True` si les attractions `x` et `y` sont voisines.

    ??? pouce "Coup de pouce"

        Q7 : parcourir les couples de `x.voisines` : seule leur première composante sert ici.

4.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire `est_balade(tab)` qui renvoie `True` si la liste `tab` d’attractions est une balade (chaque attraction voisine de la suivante).

    ??? pouce "Coup de pouce"

        Q8 : réutiliser `sont_voisines` ; jusqu’à quel indice la boucle doit-elle aller pour que « la suivante » existe toujours ?

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Barème indicatif** (sur 4) : Q1 : 0,25 ; Q2 : 0,5 ; Q3 : 0,5 ; Q4 : 0,25 ; Q5 : 0,5 ; Q6 : 0,5 ; Q7 : 0,5 ; Q8 : 1

    **1.** `a4.duree = 12`

    **2.** `a2.voisines[2][1]` vaut `4` : dans le 3<sup>e</sup> couple `(a4, 4)` de la liste des voisines de `a2`, on lit l’élément d’indice $1$, c’est-à-dire la **durée du trajet** (4 min) entre « Petits chevaux » et « Grande roue ».

    **3.** `a4.voisines = [(a2, 4), (a3, 6)]`

    **4.** Le trajet est le même dans les deux sens (aller de $x$ à $y$ prend le même temps que de $y$ à $x$) : la relation est symétrique, d’où un graphe **non orienté**.

    **5.** Durée de `[a1, a2, a3]` $=$ (durées des attractions) $+$ (durées des trajets) $= (11+6+9) + (7+3) = \mathbf{36}$ min.

    **6.** `[a2, a1, a4, a3]` n’est pas une balade car `a4` n’est pas voisine de `a1` : il n’y a pas d’arête entre « Grand huit » et « Grande roue ».

    **7–8.** On parcourt les couples `(voisine, durée)` de `x` en cherchant `y` ; pour une balade, on vérifie que chaque attraction est voisine de la **suivante**, d’où la boucle jusqu’à l’avant-dernier indice.

    *Appels attendus, écrits avant de coder* (pour `est_balade`) :

    ```python
    assert est_balade([a1, a2, a3])              # cas normal
    assert est_balade([a4])                      # cas limite : une seule attraction
    assert not est_balade([a2, a1, a4, a3])      # cas piege : a1 et a4 ne sont pas voisines
    ```

    ```python
    def sont_voisines(x, y):
        for (v, duree) in x.voisines:                 # PARCOURIR
            if v == y:                                # TESTER
                return True                           # RENVOYER : trouvee
        return False                                  # RENVOYER

    def est_balade(tab):
        for i in range(len(tab) - 1):                 # PARCOURIR : jusqu'a l'avant-dernier
            if not sont_voisines(tab[i], tab[i+1]):   # TESTER
                return False                          # RENVOYER : un maillon manque
        return True                                   # RENVOYER
    ```

    *Autre méthode* pour `sont_voisines` : construire par compréhension la liste des seules attractions voisines (première composante des couples), puis tester l’appartenance.

    ```python
    def sont_voisines(x, y):
        voisines = [v for (v, duree) in x.voisines]
        return y in voisines
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 18</span> — Un réseau d’ordinateurs *(d’après Centres étrangers 2024, groupe 1, jour 1, ex. 1)* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-18 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2024-CentresEtrangers-J1) <span class="duree">≈ 30 min</span>

Un réseau de $5$ ordinateurs numérotés $0$ à $4$ est représenté par des **listes de voisins**.

![](../figures/a92047b0b9aaab2b.svg){ .tikz loading=lazy }

1.  Recopier et compléter la variable `voisins` (la case d’indice `i` contient la liste des voisins de `i`).

    ```python
    voisins = [[1, 2, 3, 4],
               [0, 2, 3],
               [0, 1],
               [...],
               [...]]
    ```

2.  On ajoute un ordinateur $5$, accessible **seulement** depuis $0$ et $2$. Dessiner le nouveau graphe et donner la nouvelle variable `voisins`.

3.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire `voisin_alea(voisins, s)` qui renvoie un voisin de `s` choisi au hasard. *(On dispose de la fonction `random.randrange(n)`, qui renvoie un entier de $0$ inclus à `n` exclu.)*

    ??? pouce "Coup de pouce"

        Q3 : tirer au hasard un **indice** valide de la liste `voisins[s]`.

Au début, un virus n’est présent que sur un ordinateur. À chaque étape, chaque ordinateur contaminé contamine **tous** ses voisins non encore contaminés.

1.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `temps_propagation(voisins, s)` qui renvoie le nombre d’étapes nécessaires pour que le virus, parti de l’ordinateur `s`, contamine **tout** le réseau.

    ??? pouce "Coup de pouce"

        Q4 : c’est un parcours en largeur « par vagues » : chaque vague de nouveaux contaminés correspond à une étape.

    ??? pouce "Coup de pouce 2 (début de solution)"

        Q4 :  
        `contamines = [s]`  
        `frontiere = [s]`  
        `etapes = 0`  
        `while len(contamines) < len(voisins):` … Construire la nouvelle frontière (la vague suivante) à partir des voisins de la frontière courante.

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Barème indicatif** (sur 4) : Q1 : 0,5 ; Q2 : 0,75 ; Q3 : 0,75 ; Q4 : 2

    **1.** `voisins = [[1,2,3,4], [0,2,3], [0,1], [0,1], [0]]`

    **2.** On ajoute le sommet $5$, relié à $0$ et $2$ : `voisins = [[1,2,3,4,5], [0,2,3], [0,1,5], [0,1], [0], [0,2]]`.

    **3.** **Démarche :** on tire au hasard un indice valide de la liste `voisins[s]`, puis on renvoie le voisin situé à cet indice.

    ```python
    import random
    def voisin_alea(voisins, s):
        liste = voisins[s]
        i = random.randrange(len(liste))
        return liste[i]
    ```

    **4.** C’est un parcours en largeur « par vagues » : à chaque étape, on contamine tous les voisins non encore contaminés, et on compte les étapes.

    *Appels attendus, écrits avant de coder :*

    ```python
    assert temps_propagation(voisins, 0) == 1       # cas normal : 0 touche tout le monde
    assert temps_propagation([[]], 0) == 0          # cas limite : un seul ordinateur
    assert temps_propagation(voisins, 4) == 2       # cas piege : depuis 4, il faut passer par 0
    ```

    ```python
    def temps_propagation(voisins, s):
        contamines = [s]                            # INITIALISER
        frontiere = [s]                             # INITIALISER : contamines a l'etape precedente
        etapes = 0                                  # INITIALISER
        while len(contamines) < len(voisins):       # PARCOURIR : une vague par tour
            nouveaux = []
            for x in frontiere:                     # PARCOURIR
                for v in voisins[x]:                # PARCOURIR
                    if v not in contamines:         # TESTER
                        contamines.append(v)        # METTRE A JOUR
                        nouveaux.append(v)          # METTRE A JOUR
            etapes = etapes + 1                     # METTRE A JOUR
            frontiere = nouveaux                    # METTRE A JOUR : vague suivante
        return etapes                               # RENVOYER
    ```

    Depuis le sommet $4$ (réseau initial), la contamination prend **2 étapes**.

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 19</span> — Une agence de voyages *(d’après Polynésie 2024, jour 2, ex. 1)* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-19 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2024-Polynesie-J2) <span class="duree">≈ 45 min</span>

Une agence de voyages relie des villes ; le graphe pondéré ci-dessous donne les distances (en km).

![](../figures/808ac02499f3fa83.svg){ .tikz loading=lazy }

1.  Déterminer le plus court chemin (en km) de `Mp` à `Nc` et sa longueur.

    ??? pouce "Coup de pouce"

        Q1 : `Nc` n’est relié qu’à `Mr`, `To`, `Ax` et `Di` : chercher d’abord la meilleure distance de `Mp` à chacune de ces villes.

2.  On veut aller de `Mp` à `Nc` en **visitant le moins de villes possible**. Déterminer les deux chemins possibles.

On oublie désormais les distances (graphe non pondéré). On implémente le graphe par un dictionnaire de listes d’adjacence (sommets de type `str`).

1.  Donner l’implémentation Python `G` de ce graphe (une paire clé/valeur par ligne).

2.  Rappeler la signification de `LIFO` et `FIFO`. Lequel désigne une file ?

On donne la fonction `parcours` (la file utilise `creerFile`, `estVide`, `enfiler`, `defiler`) :

```python
def parcours(graphe, sommet):
    f = creerFile()
    enfiler(f, sommet)
    visite = [sommet]
    while not estVide(f):
        s = defiler(f)
        for v in graphe[s]:
            if not (v in visite):
                visite.append(v)
                enfiler(f, v)
    return visite
```

1.  S’agit-il d’un parcours en largeur ou en profondeur ? Justifier.

2.  <span class="run" title="À programmer et tester sur machine">▶</span> En modifiant `parcours`, écrire `distance(graphe, sommet)` qui renvoie un dictionnaire donnant, pour chaque sommet, sa distance (nombre d’arêtes) au sommet de départ.

    ??? pouce "Coup de pouce"

        Q6 : remplacer la liste `visite` par un dictionnaire : un sommet découvert depuis `s` est à la distance de `s` plus $1$.

    ??? pouce "Coup de pouce 2 (début de solution)"

        Q6 : `dist = {sommet: 0}` remplace `visite = [sommet]` ; dans la boucle :  
        `if not (v in dist):`  
        `dist[v] = dist[s] + 1` …

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

3.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `parcours2(G, s)` réalisant un parcours en **profondeur** à l’aide d’une **pile**. Donner un résultat possible de `parcours2(G, ’Av’)`.

    ??? pouce "Coup de pouce"

        Q7 : même structure que `parcours`, en remplaçant la file par une pile ; un sommet n’est marqué visité qu’au moment où on le dépile.

??? corrige "Corrigé"

    **Barème indicatif** (sur 6) : Q1 : 0,75 ; Q2 : 0,5 ; Q3 : 0,75 ; Q4 : 0,5 ; Q5 : 0,5 ; Q6 : 1,5 ; Q7 : 1,5

    **1.** Plus court chemin `Mp`$\to$`Nc` : `Mp -- Ar -- Ax -- Nc`, de longueur $80+76+176 = \mathbf{332}$ km.

    **2.** En visitant le moins de villes possible (3 arêtes) : `Mp -- Ar -- Ax -- Nc` et `Mp -- Ar -- Mr -- Nc`.

    **3.**

    ```python
    G = {'Av': ['Ni', 'Mr', 'Ax'],
         'Ni': ['Av', 'Ar', 'Mp'],
         'Mp': ['Ni', 'Ar'],
         'Ar': ['Ni', 'Mp', 'Ax', 'Mr'],
         'Mr': ['Av', 'Ar', 'To', 'Ax', 'Nc'],
         'To': ['Mr', 'Ax', 'Nc'],
         'Ax': ['Av', 'Ar', 'Mr', 'To', 'Nc', 'Di'],
         'Nc': ['Mr', 'To', 'Ax', 'Di'],
         'Di': ['Nc', 'Ax']}
    ```

    **4.** `LIFO` $=$ *Last In, First Out* (pile) ; `FIFO` $=$ *First In, First Out* (**file**).

    **5.** Parcours en **largeur** : la structure `f` est une **file** (on défile le premier entré), on découvre donc les sommets par distances croissantes.

    **6.** **Démarche :** on remplace la liste `visite` par un dictionnaire de distances : le départ est à la distance $0$, et un sommet découvert depuis `s` est à la distance de `s` plus $1$.

    *Appels attendus, écrits avant de coder :*

    ```python
    assert distance(G, 'Mp')['Nc'] == 3     # cas normal
    assert distance(G, 'Mp')['Mp'] == 0     # cas limite : le depart lui-meme
    assert distance(G, 'Mp')['Av'] == 2     # cas piege : Mp-Ni-Av, pas Mp-Ar-Ax-Av
    ```

    ```python
    def distance(graphe, sommet):
        dist = {sommet: 0}                  # INITIALISER
        f = creerFile()                     # INITIALISER
        enfiler(f, sommet)
        while not estVide(f):               # PARCOURIR
            s = defiler(f)
            for v in graphe[s]:             # PARCOURIR
                if v not in dist:           # TESTER
                    dist[v] = dist[s] + 1   # METTRE A JOUR
                    enfiler(f, v)           # METTRE A JOUR
        return dist                         # RENVOYER
    ```

    Ainsi `distance(G, ’Av’)` vaut :

    ```text
    {'Av':0, 'Ni':1, 'Mr':1, 'Ax':1, 'Ar':2, 'Mp':2, 'To':2, 'Nc':2, 'Di':2}
    ```

    **7.** On remplace la file par une **pile** :

    ```python
    def parcours2(G, s):
        pile = [s]                          # INITIALISER
        visite = []                         # INITIALISER
        while pile != []:                   # PARCOURIR
            x = pile.pop()
            if x not in visite:             # TESTER
                visite.append(x)            # METTRE A JOUR
                for v in G[x]:              # PARCOURIR
                    if v not in visite:     # TESTER
                        pile.append(v)      # METTRE A JOUR
        return visite                       # RENVOYER
    ```

    Un résultat possible : `parcours2(G, ’Av’)` $=$ `[’Av’,’Ax’,’Di’,’Nc’,’To’,’Mr’,’Ar’,’Mp’,’Ni’]` (l’ordre dépend de l’ordre des voisins).

### Critiquer une réponse d’IA

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 20</span> — Un parcours en largeur écrit par un assistant d’IA <span class="ia ia-vert" title="IA intégrée : l'exercice s'appuie sur une réponse d'IA"></span> { #ex-08-20 }

Un élève demande à un assistant d’IA : « Écris en Python un parcours en largeur d’un graphe `g` (dictionnaire des listes d’adjacence) depuis un sommet `depart`, qui renvoie la liste des sommets dans l’ordre où ils sont traités. » Voici la réponse obtenue :

```python
def parcours_largeur(g, depart):
    en_attente = [depart]          # file des sommets decouverts
    decouverts = [depart]
    traites = []
    while en_attente != []:
        sommet = en_attente.pop()  # on retire le prochain sommet
        for voisin in g[sommet]:
            if voisin not in decouverts:
                decouverts.append(voisin)
                en_attente.append(voisin)
        traites.append(sommet)
    return traites
```

« On découvre d’abord tous les voisins du départ, puis les voisins des voisins, etc. : la liste `en_attente` joue le rôle de la file du parcours en largeur, et `decouverts` évite de traiter deux fois un même sommet. »

1.  La réponse est-elle correcte ? <span class="run" title="À programmer et tester sur machine">▶</span> Dérouler la fonction à la main sur le graphe `G = {’A’: [’B’, ’C’], ’B’: [’A’, ’D’], ’C’: [’A’, ’E’], ’D’: [’B’], ’E’: [’C’]}` depuis `’A’` (noter l’état de `en_attente` à chaque tour) et comparer avec l’ordre attendu d’un parcours en largeur.

2.  Localiser et corriger l’erreur.

    ??? pouce "Coup de pouce"

        Sans argument, `pop()` retire-t-il le premier ou le dernier élément de la liste ? Quelle structure obtient-on alors ?

3.  Quelle vérification simple, faite avant de faire confiance à la réponse, aurait suffi à détecter l’erreur ?

??? corrige "Corrigé"

    **1.** **Non.** Trace : `en_attente = [A]` ; on retire `A`, on ajoute `B` puis `C` $\to$ `[B, C]` ; `pop()` retire le **dernier**, `C`, qui ajoute `E` $\to$ `[B, E]` ; on retire `E` ; puis `B`, qui ajoute `D` ; puis `D`. La fonction renvoie donc `[’A’, ’C’, ’E’, ’B’, ’D’]`. Or `E` est à distance $2$ de `A` et est traité *avant* `B`, à distance $1$ : ce n’est **pas** un parcours en largeur. La liste se comporte en **pile** : le parcours s’enfonce comme un parcours en profondeur (sur ce petit graphe sans cycle, on obtient même l’ordre de `DFS_iteratif`), mais ce n’en est pas tout à fait un en général, puisque les sommets sont marqués dès l’empilement (voir la règle du cours et son contre-exemple). L’ordre attendu est `[’A’, ’B’, ’C’, ’D’, ’E’]`.

    **2.** L’erreur : `en_attente.pop()` retire le **dernier** élément ajouté (comportement de **pile**, LIFO). Pour une **file** (FIFO), il faut retirer le premier :

    ```python
            sommet = en_attente.pop(0)  # on defile (FIFO)
    ```

    Avec cette ligne, la fonction renvoie `[’A’, ’B’, ’C’, ’D’, ’E’]`. C’est la correction la plus courte, et elle suffit sur un petit graphe ; mais c’est un **choix de simplicité** : chaque `pop(0)` décale toute la liste et coûte $O(n)$ (chapitre *Structures linéaires*). La version du cours, avec l’interface `File` (`enfiler`/`defiler`/`est_vide`), évite à la fois l’erreur de l’IA et ce coût caché.

    **3.** Dérouler le code sur un **graphe de quatre ou cinq sommets** où un sommet est à distance $2$ : en largeur, tous les sommets à distance $1$ doivent sortir *avant* ceux à distance $2$. Réflexe du cours : « file (FIFO) $=$ largeur ; pile (LIFO) $=$ profondeur ». Sur une `list`, `pop()` retire le dernier élément : on obtient une pile, et le parcours n’est plus en largeur.

### S’entraîner à l’oral

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 21</span> — Expliquer en deux minutes <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-21 }

Au Grand Oral comme devant l’examinateur de l’épreuve pratique, il faut savoir **expliquer** une notion clairement, sans lire ses notes. Choisir l’un des sujets suivants (ou le tirer au sort) :

1.  Expliquer la différence entre le parcours **en largeur** et le parcours **en profondeur** d’un graphe, et la structure (pile ou file) utilisée par chacun.

2.  Expliquer à un camarade de Première comment un **graphe** modélise un réseau routier ou un réseau social, avec le vocabulaire de base.

3.  Expliquer comment choisir entre une **matrice d’adjacence** et une **liste de successeurs** pour représenter un graphe.

**Préparation (5 min, seul).** Noter au brouillon **trois idées** et **un exemple**, rien de plus : comme au Grand Oral, ces notes servent d’aide-mémoire. **Exposé (2 min, chronométré).** Debout, face à un camarade, **sans lire ses notes** et sans rien écrire : tout passe par la parole. **Retour (2 min).** Le camarade pose une question de relance (on peut alors s’aider d’un schéma), remplit la grille ci-dessous et donne un conseil ; puis on échange les rôles. Cette grille reprend les critères d’évaluation du Grand Oral.

??? pouce "Coup de pouce"

    Structurer chaque explication en trois temps : une **définition** en une phrase, un **exemple** petit et concret déroulé à voix haute, puis le **piège** (l’erreur que l’auditeur risque de faire). Finir par une phrase qui répond à la question posée. Prévoir un graphe de quatre sommets que l’on sait décrire à voix haute (« A est relié à B et à C…») et l’utiliser comme exemple. Sujet 1 : dans quel ordre les sommets sont-ils découverts ?

<table>
<thead>
<tr>
<th style="text-align: left;"><strong>Grille entre camarades</strong></th>
<th style="text-align: center;"><strong>Oui</strong></th>
<th style="text-align: center;"><strong>En partie</strong></th>
<th style="text-align: center;"><strong>Pas encore</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><strong>Clair</strong> — audible, posé ; chaque mot technique est expliqué</td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
</tr>
<tr>
<td style="text-align: left;"><strong>Juste</strong> — c’est exact, et l’exemple montre vraiment l’idée</td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
</tr>
<tr>
<td style="text-align: left;"><strong>Construit</strong> — un fil conducteur, tenu en deux minutes, sans lire</td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
<td style="text-align: center;"><span class="math inline">▫</span></td>
</tr>
<tr>
<td colspan="4" style="text-align: left;"><strong>Un conseil</strong> pour la prochaine fois :</td>
</tr>
</tbody>
</table>

??? corrige "Corrigé"

    Pas de texte à apprendre par cœur : voici les **éléments attendus** pour chaque sujet. L’ordre, les mots et l’exemple peuvent être différents ; l’explication est réussie si ces idées y sont, justes et reliées entre elles.

    **Sujet 1.**

    - **Largeur** : on visite tous les voisins du départ, puis les voisins de ces voisins, « par couches » de distance croissante ; on utilise une **file**.

    - **Profondeur** : on avance le plus loin possible le long d’un chemin, puis on revient en arrière ; on utilise une **pile** (ou la récursivité).

    - Exemple : arêtes A–B, A–C, B–D, en partant de A : largeur A, B, C, D ; profondeur A, B, D, C.

    - Piège : oublier de marquer les sommets déjà visités (boucle sans fin dès qu’il y a un cycle) ; le parcours en largeur donne un plus court chemin en nombre d’arêtes.

    **Sujet 2.**

    - **Sommets** : les lieux ou les personnes ; **arêtes** (ou **arcs** si le graphe est orienté) : les routes ou les liens ; un **poids** peut porter une distance.

    - Vocabulaire : voisins (adjacents), chemin, cycle, graphe connexe.

    - Exemple : un sens unique ou « suivre » quelqu’un sur un réseau social donne un graphe **orienté** ; une amitié réciproque, un graphe non orienté.

    - Intérêt : un même algorithme (parcours, plus court chemin) résout des problèmes très différents dès qu’ils sont modélisés par un graphe.

    **Sujet 3.**

    - **Matrice d’adjacence** : tableau $n \times n$ où la case $[i][j]$ vaut $1$ si $i$ et $j$ sont voisins ; tester une arête est immédiat, mais il faut $n^2$ cases même s’il y a peu d’arêtes.

    - **Liste de successeurs** (un dictionnaire qui associe à chaque sommet la liste de ses voisins) : la mémoire est proportionnelle au nombre d’arêtes, et parcourir les voisins d’un sommet est rapide.

    - Exemple : un réseau social de millions de personnes ayant chacune quelques centaines d’amis : la liste s’impose.

    - Piège : pour un graphe non orienté, la matrice est symétrique et chaque arête apparaît deux fois dans les listes.

### Entraînement

Des séries courtes pour rendre une méthode automatique : même consigne, données différentes. Les réponses sont brèves dans le corrigé.

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 22</span> — Parcours à la main en série <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-08-22 }

<span class="essentiel">• essentiel</span> Pour chacun des trois graphes ci-dessous, donner l’ordre de visite du **parcours en largeur** depuis `A`, en écrivant le contenu de la file après chaque sommet défilé, puis l’ordre de visite du **parcours en profondeur** récursif (fonction `DFS` du cours) depuis `A`. Les voisins sont toujours pris par **ordre alphabétique**. Répondre enfin à la question propre à chaque graphe.

??? pouce "Coup de pouce"

    En largeur : on défile le sommet de tête, on enfile ses voisins **non encore découverts**, par ordre alphabétique, puis on note la file. En profondeur : on visite un sommet, puis on relance le parcours sur son premier voisin non encore visité ; on ne revient en arrière qu’à l’impasse. Dans les deux cas, un sommet déjà découvert n’est jamais repris.

1.  **Un graphe orienté** : on ne suit un arc que dans le sens de la flèche (les voisins d’un sommet sont ses successeurs). Quel sommet n’est jamais visité, et pourquoi ?

    ![](../figures/90383144201b9842.svg){ .tikz loading=lazy }

2.  **Un graphe non connexe.** Quels sommets ne sont pas visités ? Comment compléter le travail pour visiter tous les sommets du graphe ?

    ![](../figures/e77045ceb066f09e.svg){ .tikz loading=lazy }

3.  **Un graphe avec des cycles.** Pourquoi aucun des deux parcours ne tourne-t-il en rond ? En déroulant le parcours en profondeur, noter le **parent** de chaque sommet (le sommet depuis lequel il a été découvert) : à quels moments le critère du cours (un voisin déjà découvert, autre que le parent) révèle-t-il un cycle ? Quels cycles sont ainsi repérés ?

    ![](../figures/e6f48f17bcf3d31e.svg){ .tikz loading=lazy }

??? corrige "Corrigé"

    La file est écrite dans l’ordre de sortie (le prochain sommet à défiler en premier).

    **a)** Largeur : `A` (file `B, D`) ; `B` (`D, C, E`) ; `D` (`C, E`) ; `C` (`E`) ; `E` (vide). Ordre `A, B, D, C, E`. Profondeur : `A, B, C, E, D`. Le sommet `F` n’est jamais visité : l’arc `F`$\to$`D` part de `F`, mais aucun arc n’arrive sur `F` ; en suivant les flèches depuis `A`, on ne peut pas l’atteindre.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Visiter `F` depuis `D` parce que les deux sommets sont reliés : dans un graphe orienté, on ne suit que les successeurs, et `F` n’est pas un successeur de `D`.

    **b)** Largeur : `A` (`B, C`) ; `B` (`C, D`) ; `C` (`D`) ; `D` (vide). Ordre `A, B, C, D`. Profondeur : `A, B, D, C`. Les sommets `E`, `F`, `G` ne sont pas visités : aucune chaîne ne les relie à `A` (le graphe n’est pas connexe). Pour tout visiter, on relance un parcours depuis un sommet non visité, par exemple `E` (qui donne `E, F, G`), et ainsi de suite tant qu’il reste des sommets non visités.

    **c)** Largeur : `A` (`B, D`) ; `B` (`D, C`) ; `D` (`C`) ; `C` (`E`) ; `E` (`F, G`) ; `F` (`G`) ; `G` (vide). Ordre `A, B, D, C, E, F, G`. Profondeur : `A, B, C, D, E, F, G`. Les parcours ne tournent pas en rond parce qu’un sommet déjà découvert (en largeur) ou déjà visité (en profondeur) n’est jamais repris : en traitant `D`, on ne revient ni vers `A` ni vers `C`. Parents dans le parcours en profondeur : `B` (parent `A`), `C` (parent `B`), `D` (parent `C`), `E` (parent `C`), `F` (parent `E`), `G` (parent `F`). En visitant `D`, son voisin `A` est déjà découvert et n’est pas son parent (`C`) : c’est le cycle `A--B--C--D--A`. En visitant `G`, son voisin `E` est déjà découvert et n’est pas son parent (`F`) : c’est le cycle `E--F--G--E`. (Le voisin `C` de `D`, lui, est son parent : il ne signale rien.)

### Modéliser une grille

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 23</span> — Sortir d’un labyrinthe *(type bac)* <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-08-23 }

<span class="duree">≈ 40 min</span> Un labyrinthe est dessiné sur une grille de $5$ lignes et $6$ colonnes. Les cases grisées sont des murs ; on se déplace d’une case libre à une case libre voisine **en haut, en bas, à gauche ou à droite** (jamais en diagonale). L’entrée `E` est la case de la ligne $0$ et de la colonne $0$, la sortie `S` celle de la ligne $4$ et de la colonne $5$. En Python, le labyrinthe est une liste de chaînes (`’#’` pour un mur, `’.’` pour une case libre) : la case de la ligne `i` et de la colonne `j` est `lab[i][j]`, et on la repère par le couple `(i, j)`.

![](../figures/f0527a4d102a371e.svg){ .tikz loading=lazy }

```python
lab = ["....#.",
       ".##.#.",
       ".#....",
       ".#.##.",
       "...#.."]
```

On modélise le labyrinthe par un graphe : les **sommets** sont les cases libres, et une **arête** relie deux cases libres voisines.

1.  Pourquoi peut-on choisir un graphe **non orienté** ? Combien ce graphe a-t-il de sommets ? d’arêtes ?

2.  Quelles cases n’ont qu’un seul voisin ? Que représentent-elles dans le labyrinthe ? Le graphe contient-il un cycle ? Si oui, en donner un.

3.  <span class="run" title="À programmer et tester sur machine">▶</span>  Écrire une fonction `voisines(lab, i, j)` qui renvoie la liste des cases libres voisines de la case `(i, j)`, dans l’ordre **haut, bas, gauche, droite**, sans jamais sortir de la grille. Par exemple, `voisines(lab, 2, 3)` renvoie `[(1, 3), (2, 2), (2, 4)]` et `voisines(lab, 0, 0)` renvoie `[(1, 0), (0, 1)]`.

4.  <span class="run" title="À programmer et tester sur machine">▶</span>  Écrire une fonction `construire_graphe(lab)` qui renvoie le graphe du labyrinthe, objet de la classe `Graphe` dont les sommets sont les couples `(i, j)` des cases libres. Les arêtes sont ajoutées avec `ajoute_arete`, et chacune **une seule fois**.

5.  Dérouler à la main un parcours en largeur depuis l’entrée et donner la **distance** de chaque case libre à l’entrée (nombre de déplacements), en l’écrivant dans la case sur une copie de la grille. En déduire la longueur d’un plus court chemin de `E` à `S`, puis un tel chemin. Est-il unique ?

6.  On suppose que `g.voisins(s)` renvoie les voisines dans l’ordre haut, bas, gauche, droite. On lance le parcours en profondeur récursif `DFS(g, (0, 0))` du cours, en notant le **parent** de chaque case (la case depuis laquelle elle a été découverte). En remontant les parents depuis `S`, quel chemin obtient-on ? Quelle est sa longueur ? Quel parcours faut-il utiliser pour obtenir à coup sûr un plus court chemin, et pourquoi ?

7.  <span class="run" title="À programmer et tester sur machine">▶</span>  Vérifier la réponse à la question 1 en comptant les sommets et les voisins du graphe renvoyé par `construire_graphe(lab)`, puis la réponse à la question 5 à l’aide des fonctions `plus_court_chemin` et `distances` de l’exercice 14.

??? pouce "Coup de pouce"

    Q3 : les quatre cases candidates sont `(i - 1, j)`, `(i + 1, j)`, `(i, j - 1)` et `(i, j + 1)` ; on garde celles dont les indices restent dans la grille (`0 <= a < len(lab)` et `0 <= b < len(lab[0])`) **et** qui ne sont pas un mur. Tester les indices **avant** de lire `lab[a][b]`. Q4 : pour ne pas ajouter deux fois l’arête entre deux cases voisines, tester `sont_voisins` avant `ajoute_arete`, ou ne regarder que la voisine de droite et celle du bas de chaque case.

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **1.** On peut toujours passer d’une case libre à sa voisine **et revenir** : la relation « être voisines » est symétrique, d’où un graphe non orienté. Le graphe a $21$ sommets (les cases libres : $5 + 3 + 5 + 3 + 5$ ligne par ligne) et $21$ arêtes : $9$ « horizontales » (entre deux cases voisines d’une même ligne) et $12$ « verticales » (d’une même colonne).

    **2.** Les cases `(0, 5)` et `(4, 4)` n’ont qu’un voisin (degré $1$) : ce sont des **culs-de-sac**. Le graphe contient un cycle, qui fait le tour des murs de gauche : `(0,0) -- (0,1) -- (0,2) -- (0,3) -- (1,3) -- (2,3) -- (2,2) -- (3,2) -- (4,2) -- (4,1) -- (4,0) -- (3,0) -- (2,0) -- (1,0) -- (0,0)`. C’est le seul ; il explique qu’il y ait deux façons très différentes de rejoindre la case `(2, 3)`.

    **3. et 4.** *Appels attendus, écrits avant de coder :*

    ```python
    assert voisines(lab, 2, 3) == [(1, 3), (2, 2), (2, 4)]   # cas normal
    assert voisines(lab, 0, 0) == [(1, 0), (0, 1)]           # cas limite : coin de la grille
    assert voisines(lab, 0, 5) == [(1, 5)]                   # cas piege : lab[-1][5] existe, mais hors grille
    ```

    ```python
    def voisines(lab, i, j):
        """Cases libres voisines de (i, j), dans l'ordre haut, bas, gauche, droite."""
        res = []                                                                 # INITIALISER
        for (a, b) in [(i - 1, j), (i + 1, j), (i, j - 1), (i, j + 1)]:          # PARCOURIR
            if 0 <= a < len(lab) and 0 <= b < len(lab[0]) and lab[a][b] == ".":  # TESTER
                res.append((a, b))                                               # METTRE A JOUR
        return res                                                               # RENVOYER

    def construire_graphe(lab):
        """Graphe non oriente du labyrinthe : sommets = cases libres (i, j)."""
        libres = [(i, j) for i in range(len(lab)) for j in range(len(lab[0]))
                  if lab[i][j] == "."]
        g = Graphe(libres)                              # INITIALISER
        for (i, j) in libres:                           # PARCOURIR
            for v in voisines(lab, i, j):               # PARCOURIR
                if not g.sont_voisins((i, j), v):       # TESTER : arete pas encore ajoutee
                    g.ajoute_arete((i, j), v)           # METTRE A JOUR
        return g                                        # RENVOYER
    ```

    Dans `voisines`, l’ordre des tests compte : si `a` vaut `-1`, `lab[a]` ne provoque pas d’erreur mais désigne la **dernière** ligne (indice négatif) ; si `a` vaut `len(lab)`, `lab[a]` lève `IndexError`. Comme `and` s’arrête au premier test faux, on vérifie les indices **avant** de lire la case.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Ajouter l’arête à chaque fois qu’on rencontre une voisine : chaque arête est alors ajoutée deux fois (une fois depuis chacune de ses extrémités), et chaque voisine apparaît en double dans les listes d’adjacence.

    *Autre méthode :* ne regarder, pour chaque case libre, que sa voisine de **droite** et celle du **bas** ; chaque arête n’est alors rencontrée qu’une fois.

    ```python
        for (i, j) in libres:
            if j + 1 < len(lab[0]) and lab[i][j + 1] == ".":    # voisine de droite
                g.ajoute_arete((i, j), (i, j + 1))
            if i + 1 < len(lab) and lab[i + 1][j] == ".":       # voisine du bas
                g.ajoute_arete((i, j), (i + 1, j))
    ```

    **5.** Le parcours en largeur découvre les cases par distance croissante ; chaque case reçoit la distance de la case qui l’a découverte, plus $1$ :

    ![](../figures/66c6a3dd0eb8a34a.svg){ .tikz loading=lazy }

    La sortie est à distance $9$ : un plus court chemin compte $9$ déplacements. En remontant depuis `S` vers une voisine de distance inférieure d’une unité, on obtient (cases colorées) `(0,0), (0,1), (0,2), (0,3), (1,3), (2,3), (2,4), (2,5), (3,5), (4,5)`. Il est **unique** : à chaque étape de la remontée, une seule voisine a la distance qui convient (par exemple, depuis `(2, 3)` à distance $5$, seule `(1, 3)` est à distance $4$ ; `(2, 2)` est à distance $6$).

    **6.** Le parcours en profondeur part vers le **bas** (première voisine de `(0, 0)`), longe le mur de gauche, remonte par `(3, 2)` et `(2, 2)`, atteint `(2, 3)`, explore d’abord le couloir du haut jusqu’à `(0, 1)` (impasse : `(0, 0)` est déjà visitée), revient à `(2, 3)`, puis file vers la droite. En remontant les parents depuis `S` : `(0,0), (1,0), (2,0), (3,0), (4,0), (4,1), (4,2), (3,2), (2,2), (2,3), (2,4), (2,5), (3,5), (4,5)`, soit $13$ déplacements au lieu de $9$. Le parcours en profondeur trouve **un** chemin, pas forcément le plus court : il s’enfonce dans la première direction venue. Seul le parcours en **largeur** garantit un plus court chemin (en nombre de déplacements), car il atteint toutes les cases à distance $k$ avant celles à distance $k + 1$ (cours, « Pourquoi c’est le plus court »).

    **7.**

    ```python
    lab = ["....#.", ".##.#.", ".#....", ".#.##.", "...#.."]
    g = construire_graphe(lab)
    nb = 0
    for s in g.sommets:
        nb = nb + len(g.voisins(s))
    print(len(g.sommets), nb // 2)            # 21 21 : chaque arete compte deux fois
    print(plus_court_chemin(g, (0, 0), (4, 5)))
    print(distances(g, (0, 0))[(4, 5)])       # 9
    ```
