# Exercices

<p class="sous-titre">Arbres</p>

!!! consignes "Mode d’emploi"

    -  Étoiles, <span class="essentiel">• essentiel</span>, coup de pouce, $\blacktriangleright$ et pastilles IA : voir le [mode d’emploi du chapitre 1](../01-recursivite/exercices.md#modeemploi).

    - On **admet** l’implémentation par la classe `Noeud` ci-dessous ; l’arbre vide est `None`.

    - **Convention** de hauteur : on compte les **arêtes**, comme pour la profondeur (racine seule $\to$ hauteur $0$, arbre vide $\to$ $-1$), sauf mention contraire.

    ```python
    class Noeud:
        def __init__(self, valeur, gauche=None, droite=None):
            self.valeur = valeur
            self.gauche = gauche       # un Noeud, ou None
            self.droite = droite       # un Noeud, ou None
    ```

### Lire un arbre

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 1</span> — Vocabulaire <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-1 }

<span class="essentiel">• essentiel</span>

On considère l’arbre binaire suivant.

??? pouce "Coup de pouce"

    Une feuille est un nœud sans fils. Pour la hauteur, chercher le plus long chemin de la racine à une feuille et appliquer la convention du mode d’emploi (on compte les arêtes). Pour la profondeur, relire la définition du cours : que compte-t-on depuis la racine ?

![](../figures/303d55188bc2fc94.svg){ .tikz loading=lazy }

1.  Donner la **racine**, puis la liste des **feuilles**.

2.  Donner la **taille** et la **hauteur** de l’arbre.

3.  Quel est le **père** de `G` ? Quels sont les **fils** de `C` ?

4.  Donner la **profondeur** du nœud `E`.

5.  Décrire le **sous-arbre** de racine `C` (ses nœuds).

??? corrige "Corrigé"

    **1.** Racine : `A`. Feuilles : `D`, `G`, `F`. **2.** Taille $= 7$ ; hauteur $= 3$ (chemin `A--C--E--G`, trois arêtes).  
    **3.** Père de `G` : `E`. Fils de `C` : `E` et `F`. **4.** Profondeur de `E` : $2$ (deux arêtes : `A--C--E` ; la racine est à la profondeur $0$). **5.** Sous-arbre de racine `C` : les nœuds `C`, `E`, `F`, `G`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Donner $4$ pour la hauteur en comptant les nœuds du chemin `A--C--E--G` : la convention de la feuille compte les **arêtes**, comme pour la profondeur, d’où $3$. Toujours appliquer la convention de l’énoncé.

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 2</span> — Construire à partir d’une description <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-2 }

<span class="run" title="À programmer et tester sur machine">▶</span> Dessiner l’arbre `a = Noeud(5, Noeud(3, Noeud(2)), Noeud(8, None, Noeud(9)))`, puis donner sa taille et sa hauteur.

??? pouce "Coup de pouce"

    Le premier paramètre de `Noeud` est la valeur, le deuxième le sous-arbre gauche, le troisième le sous-arbre droit (absent ou `None` : pas de fils de ce côté). Dessiner d’abord la racine, puis traiter chaque sous-arbre de la même façon.

??? corrige "Corrigé"

    ![](../figures/939d84ef86b7f842.svg){ .tikz loading=lazy }

    Taille $= 5$, hauteur $= 2$.

### Parcourir un arbre

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 3</span> — Les quatre parcours <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-3 }

<span class="essentiel">• essentiel</span>

On considère l’arbre suivant.

![](../figures/7b1fc3d91da30a4e.svg){ .tikz loading=lazy }

Donner l’ordre de visite des nœuds pour les parcours : **préfixe**, **infixe**, **suffixe**, et **en largeur**. Que remarque-t-on pour le parcours infixe ?

??? pouce "Coup de pouce"

    En préfixe, en infixe et en suffixe, la racine est visitée avant, entre ou après ses deux sous-arbres, et cette règle s’applique à **chaque** sous-arbre. En largeur, on lit l’arbre niveau par niveau, de gauche à droite.

??? corrige "Corrigé"

    - préfixe : `4, 2, 1, 3, 6, 5, 7`

    - infixe : `1, 2, 3, 4, 5, 6, 7`

    - suffixe : `1, 3, 2, 5, 7, 6, 4`

    - largeur : `4, 2, 6, 1, 3, 5, 7`

    Le parcours **infixe** donne les valeurs **triées par ordre croissant** : cet arbre est en fait un **ABR**.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Écrire en préfixe `4, 2, 6, …`, niveau par niveau : c’est le parcours en largeur. En profondeur, on termine tout le sous-arbre gauche (`2, 1, 3`) avant de passer au droit.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 4</span> — Parcours d’un arbre irrégulier <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-4 }

<span class="essentiel">• essentiel</span>

L’arbre de l’exercice précédent était **complet** : tous ses niveaux étaient remplis. Celui-ci ne l’est pas : certains nœuds n’ont qu’un fils (à gauche ou à droite), et les branches n’ont pas toutes la même longueur.

![](../figures/b257cf4fff5d697a.svg){ .tikz loading=lazy }

1.  Donner l’ordre de visite des nœuds pour les parcours **préfixe**, **infixe**, **suffixe** et **en largeur**.

2.  Le premier nœud visité par le parcours infixe est-il une feuille ? Et le dernier ?

3.  Sur un arbre non vide **quelconque**, pour chacun des trois parcours en profondeur, le premier nœud visité est-il toujours une feuille ? Et le dernier ? Justifier.

??? pouce "Coup de pouce"

    Q1 : un nœud sans fils gauche (comme `K`) a un sous-arbre gauche **vide** : en infixe, on le visite donc tout de suite, puis on parcourt son sous-arbre droit. Avancer lentement, nœud par nœud, sans se fier à la position sur le dessin. Q3 : en préfixe, un nœud est-il visité avant ou après ses fils ? Et en suffixe ?

??? corrige "Corrigé"

    **1.**

    - préfixe : `M, K, R, E, P, T, S, A, N`

    - infixe : `K, E, R, P, M, S, N, A, T`

    - suffixe : `E, P, R, K, N, A, S, T, M`

    - largeur : `M, K, T, R, S, E, P, A, N`

    <span class="erreurfreq">▷ Erreur fréquente.</span> Commencer le parcours infixe par `E`, la première feuille rencontrée : `K` n’a pas de fils gauche, son sous-arbre gauche est vide, on le visite donc **tout de suite**, avant son sous-arbre droit. De même, `T` n’a pas de fils droit : il est visité juste après son sous-arbre gauche, en dernier.

    **2.** Ni l’un ni l’autre. Le premier nœud visité en infixe est `K`, qui a un fils droit ; le dernier est `T`, qui a un fils gauche. En infixe, le premier nœud visité est celui que l’on atteint en descendant à gauche tant que c’est possible : il n’a pas de fils gauche, mais il peut avoir un fils droit.

    **3.**

    - **Préfixe.** Le premier nœud visité est la racine : ce n’est une feuille que si l’arbre est réduit à sa racine. Le dernier est **toujours** une feuille : un nœud qui a un fils est visité *avant* ce fils, il ne peut donc pas être le dernier.

    - **Infixe.** Ni le premier ni le dernier ne sont forcément des feuilles (question 2).

    - **Suffixe.** Le premier nœud visité est **toujours** une feuille : un nœud est visité *après* ses fils, donc le premier visité n’en a pas. Le dernier est la racine.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 5</span> — Retrouver le parcours, retrouver l’arbre <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-5 }

1.  On considère l’arbre ci-dessous.

    ![](../figures/49f0c1bffb49cd27.svg){ .tikz loading=lazy }

    Parmi les cinq suites suivantes, quatre sont ses parcours préfixe, infixe, suffixe et en largeur ; la cinquième n’est **aucun** d’eux. Associer chaque suite à son parcours, puis expliquer pourquoi la suite restante n’est pas un parcours, sans recalculer les quatre parcours en entier.

    **a)** `4 7 1 9 3 6 2 5` **b)** `5 9 2 4 1 6 7 3` **c)** `5 9 1 4 7 2 6 3`  
    **d)** `4 9 7 1 5 2 3 6` **e)** `5 9 4 1 7 2 6 3`

2.  On ne dispose plus du dessin. Un arbre binaire, dont les nœuds portent des lettres toutes différentes, a pour parcours **préfixe** `S T U V W X Y Z` et pour parcours **infixe** `U T V S X Z Y W`. Dessiner cet arbre, puis donner son parcours **suffixe**.

3.  Montrer, à l’aide d’un exemple, que le parcours préfixe **seul** ne suffit pas à retrouver un arbre.

??? pouce "Coup de pouce"

    Q1 : où la racine `5` apparaît-elle dans chacun des quatre parcours ? Cela sépare déjà les suites en groupes. Q2 : la première lettre du préfixe est la racine ; dans l’infixe, elle sépare les nœuds du sous-arbre gauche (à sa gauche) de ceux du sous-arbre droit (à sa droite). On recommence ensuite sur chaque sous-arbre.

??? corrige "Corrigé"

    **1.** On repère d’abord la place de la racine `5`. Elle est en **dernier** dans la suite a) : c’est le **suffixe**. Elle est **au milieu** dans la suite d), après les quatre nœuds du sous-arbre gauche (`4 9 7 1`) : c’est l’**infixe**. Elle est en **premier** dans b), c) et e) : il reste à départager le préfixe et la largeur.

    - En largeur, les deux fils de la racine, `9` et `2`, viennent juste après elle : c’est b).

    - En préfixe, on entre dans le sous-arbre gauche : `9`, puis **son** fils gauche `4` : c’est e).

    - La suite c) donne `1` juste après `9` : ce n’est pas le préfixe (le fils gauche `4` de `9` doit passer avant `1`), ni la largeur (`2` doit suivre `9`). Elle n’est **aucun** des quatre parcours.

    **2.** La racine est `S` (première lettre du préfixe). Dans l’infixe, `U T V` est à sa gauche et `X Z Y W` à sa droite.

    - À gauche : préfixe `T U V`, infixe `U T V` : racine `T`, fils gauche `U`, fils droit `V`.

    - À droite : préfixe `W X Y Z`, infixe `X Z Y W` : racine `W`, tout le reste à sa gauche (rien à droite). Puis préfixe `X Y Z`, infixe `X Z Y` : racine `X`, rien à gauche ; enfin préfixe `Y Z`, infixe `Z Y` : racine `Y`, fils gauche `Z`.

    ![](../figures/16daa8d92e9798fb.svg){ .tikz loading=lazy }

    Parcours suffixe : `U, V, T, Z, Y, X, W, S`.

    **3.** Les deux arbres ci-dessous ont le même parcours préfixe `1, 2, 3` (à gauche, `3` est le fils gauche de `2` ; à droite, `2` et `3` sont les deux fils de `1`). Leurs parcours infixes, `3, 2, 1` et `2, 1, 3`, sont différents : c’est le **couple** préfixe et infixe (avec des valeurs toutes différentes) qui permet de reconstruire l’arbre.

    ![](../figures/c72d7223669126c7.svg){ .tikz loading=lazy }

    ![](../figures/93e7939ed619d730.svg){ .tikz loading=lazy }

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 6</span> — Programmer les parcours en profondeur <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-6 }

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `prefixe(a)` qui **affiche** les valeurs de `a` dans l’ordre préfixe. Indiquer ensuite la (seule) ligne à déplacer pour obtenir le parcours **infixe**, puis le parcours **suffixe**.

??? pouce "Coup de pouce"

    Condition d’arrêt : l’arbre vide, on n’affiche rien. Sinon, trois instructions : afficher la racine, parcourir le sous-arbre gauche, parcourir le sous-arbre droit. Dans quel ordre pour le préfixe ?

??? corrige "Corrigé"

    **Démarche :** condition d’arrêt : l’arbre vide, on n’affiche rien. Sinon, trois instructions : afficher la racine, parcourir le sous-arbre gauche, parcourir le sous-arbre droit. Seule la place de l’affichage distingue les trois parcours.

    ```python
    def prefixe(a):
        if a is not None:         # CAS DE BASE : arbre vide, rien a afficher
            print(a.valeur)       # visiter : la ligne a deplacer
            prefixe(a.gauche)     # APPEL RECURSIF
            prefixe(a.droite)     # APPEL RECURSIF
    ```

    **Infixe** : placer `print(a.valeur)` *entre* `prefixe(a.gauche)` et `prefixe(a.droite)`. **Suffixe** : placer `print(a.valeur)` *après* les deux appels.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Écrire `print(a.valeur)` sans avoir testé `a is not None` : sur un sous-arbre vide, Python lève `AttributeError` (`None` n’a pas d’attribut `valeur`).

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 7</span> — Défi — parcours en largeur <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-7 }

<span class="duree">≈ 20 min</span>

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `largeur(a)` qui affiche les valeurs de `a` **niveau par niveau**, de gauche à droite. On s’appuiera sur une `File` (interface `enfiler`, `defiler`, `est_vide`). *(On admet la classe `File`.)*

??? pouce "Coup de pouce"

    Pas de récursivité ici. On enfile la racine ; puis, tant que la file n’est pas vide, on défile un nœud, on l’affiche et on enfile ses fils non vides, le gauche d’abord.

??? pouce "Coup de pouce 2 (début de solution)"

    `def largeur(a):`  
    `if a is None:`  
    `return`  
    `f = File()`  
    `f.enfiler(a)`  
    `while not f.est_vide():`

??? corrige "Corrigé"

    ```python
    def largeur(a):
        if a is None:                # TESTER : arbre vide, rien a afficher
            return
        f = File()                   # INITIALISER
        f.enfiler(a)                 # INITIALISER : la racine attend son tour
        while not f.est_vide():      # PARCOURIR
            n = f.defiler()
            print(n.valeur)
            if n.gauche is not None: # TESTER
                f.enfiler(n.gauche)  # METTRE A JOUR : le fils passe en fin de file
            if n.droite is not None: # TESTER
                f.enfiler(n.droite)  # METTRE A JOUR
    ```

### Mesurer un arbre

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 8</span> — Taille <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-8 }

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction récursive `taille(a)` qui renvoie le nombre de nœuds de l’arbre `a`. *(Rappel : l’arbre vide `None` a pour taille `0`.)*

??? pouce "Coup de pouce"

    Condition d’arrêt : l’arbre vide. Sinon, comment obtenir la taille d’un arbre à partir de sa racine et des tailles de ses deux sous-arbres ?

??? corrige "Corrigé"

    **Démarche :** condition d’arrêt : l’arbre vide, de taille $0$. Sinon, on compte la racine ($1$) et l’on ajoute les tailles des deux sous-arbres, obtenues par deux appels récursifs.

    ```python
    def taille(a):
        if a is None:                                      # CAS DE BASE : arbre vide
            return 0
        return 1 + taille(a.gauche) + taille(a.droite)     # APPEL RECURSIF x 2, COMBINER
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 9</span> — Hauteur <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-9 }

<span class="essentiel">• essentiel</span>

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction récursive `hauteur(a)` qui renvoie la hauteur de `a` (convention du cours : compter les arêtes ; l’arbre vide a pour hauteur `-1`).

<span class="run" title="À programmer et tester sur machine">▶</span> Un sujet de bac définit la hauteur en comptant les **nœuds** (une feuille seule a pour hauteur $1$). Écrire `hauteur_noeuds(a)` selon cette convention. Quelle valeur faut-il donner à l’arbre vide ?

??? pouce "Coup de pouce"

    Condition d’arrêt : l’arbre vide. Sinon, la hauteur se déduit de la plus **grande** des hauteurs des deux sous-arbres (fonction `max`). Pour les nœuds : quelle valeur donner à l’arbre vide pour qu’une feuille obtienne la hauteur $1$ avec la même formule ?

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder :*

    ```python
    a = Noeud(1, Noeud(2), Noeud(3, None, Noeud(4)))
    assert hauteur(a) == 2            # cas normal : chemin 1, 3, 4 (deux aretes)
    assert hauteur(None) == -1        # cas limite : arbre vide
    assert hauteur(Noeud(5)) == 0     # cas piege : une feuille seule, aucune arete
    ```

    **Démarche :** condition d’arrêt : l’arbre vide, de hauteur $-1$. Sinon, la racine ajoute une arête au-dessus du plus haut des deux sous-arbres.

    ```python
    def hauteur(a):
        if a is None:                                          # CAS DE BASE : arbre vide
            return -1
        return 1 + max(hauteur(a.gauche), hauteur(a.droite))   # APPEL RECURSIF x 2, COMBINER
    ```

    <span class="erreurfreq">▷ Erreur fréquente.</span> Écrire `1 + hauteur(a.gauche) + hauteur(a.droite)` : on additionne les deux sous-arbres (on obtient presque la taille) au lieu de garder le plus haut des deux.

    Avec la convention des nœuds, seul le cas de base change : l’arbre vide vaut $0$, pour qu’une feuille vaille $1 + \max(0, 0) = 1$.

    ```python
    def hauteur_noeuds(a):
        if a is None:                                                      # CAS DE BASE
            return 0
        return 1 + max(hauteur_noeuds(a.gauche), hauteur_noeuds(a.droite))   # COMBINER
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 10</span> — Nombre de feuilles <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-10 }

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `nb_feuilles(a)` qui renvoie le nombre de feuilles de `a`. *(Un nœud est une feuille si ses deux fils sont `None`.)*

??? pouce "Coup de pouce"

    Deux cas immédiats : l’arbre vide, et le nœud qui est lui-même une feuille. Dans les autres cas, que faire des nombres de feuilles des deux sous-arbres ?

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder :*

    ```python
    a = Noeud(1, Noeud(2), Noeud(3, None, Noeud(4)))
    assert nb_feuilles(a) == 2                          # cas normal : 2 et 4
    assert nb_feuilles(None) == 0                       # cas limite : arbre vide
    assert nb_feuilles(Noeud(3, None, Noeud(4))) == 1   # cas piege : 3 a un fils, pas une feuille
    ```

    **Démarche :** deux conditions d’arrêt : l’arbre vide ($0$ feuille) et le nœud sans fils ($1$ feuille). Sinon, on additionne les nombres de feuilles des deux sous-arbres.

    ```python
    def nb_feuilles(a):
        if a is None:                                     # CAS DE BASE : arbre vide
            return 0
        if a.gauche is None and a.droite is None:         # CAS DE BASE : une feuille
            return 1
        return nb_feuilles(a.gauche) + nb_feuilles(a.droite)   # APPEL RECURSIF x 2, COMBINER
    ```

### Arbres binaires de recherche

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 11</span> — Rechercher dans un ABR <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-11 }

<span class="essentiel">• essentiel</span>

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction récursive `recherche(a, x)` qui renvoie `True` si la valeur `x` est présente dans l’**ABR** `a`, `False` sinon, en profitant de l’ordre de l’ABR (on ne parcourt **pas** tout l’arbre). Combien de nœuds, au maximum, la recherche visite-t-elle dans un ABR de hauteur `h` ?

??? pouce "Coup de pouce"

    Comparer `x` à la racine : trois cas. Un seul appel récursif, du côté où `x` peut encore se trouver. Pour le coût : combien de nœuds au plus sur un chemin de la racine à une feuille ?

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder :*

    ```python
    a = Noeud(8, Noeud(3, Noeud(1), Noeud(6)), Noeud(10, None, Noeud(14)))   # l'ABR du cours
    assert recherche(a, 6)            # cas normal
    assert not recherche(None, 5)     # cas limite : arbre vide
    assert not recherche(a, 7)        # cas piege : absent, mais encadre par 6 et 8
    ```

    **Démarche :** on compare `x` à la racine : égal, il est trouvé ; plus petit, on cherche à gauche ; plus grand, à droite. Un seul appel récursif ; condition d’arrêt : l’arbre vide (`x` est absent).

    ```python
    def recherche(a, x):
        if a is None:                       # CAS DE BASE : x est absent
            return False
        if x == a.valeur:                   # TESTER : trouve
            return True
        if x < a.valeur:                    # TESTER : de quel cote descendre ?
            return recherche(a.gauche, x)   # APPEL RECURSIF : les plus petits sont a gauche
        else:
            return recherche(a.droite, x)   # APPEL RECURSIF : les plus grands sont a droite
    ```

    *Autre méthode :* comme il n’y a qu’**un seul** appel récursif, on peut aussi descendre avec une boucle : tant qu’on n’est pas sorti de l’arbre, on compare et on part à gauche ou à droite.

    ```python
    def recherche(a, x):
        while a is not None:          # PARCOURIR : on descend dans l'arbre
            if x == a.valeur:         # TESTER
                return True
            if x < a.valeur:          # TESTER
                a = a.gauche          # METTRE A JOUR
            else:
                a = a.droite          # METTRE A JOUR
        return False                  # RENVOYER : sorti de l'arbre, x est absent
    ```

    Au plus **`h + 1` nœuds visités** (un par profondeur, de $0$ à `h`), où `h` est la hauteur de l’arbre.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 12</span> — Insérer dans un ABR <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-12 }

<span class="essentiel">• essentiel</span>

On part de l’arbre binaire de recherche suivant.

![](../figures/7295c1b2e01db406.svg){ .tikz loading=lazy }

1.  Redessiner l’arbre après insertion, **dans cet ordre**, des valeurs `10`, `18` puis `2`.

    ??? pouce "Coup de pouce"

        Pour chaque valeur, partir de la racine et descendre : à gauche si la valeur est plus petite que le nœud, à droite sinon (y compris en cas d’égalité : convention du cours), jusqu’à trouver une place vide. Une nouvelle valeur devient toujours une feuille.

2.  Quel parcours de l’ABR obtenu affiche les valeurs dans l’ordre **croissant** ?

??? corrige "Corrigé"

    **1.** `10` : $<15$ (gauche), $>8$ (droite), $<12$ (gauche) $\to$ fils gauche de `12`. `18` : $>15$, $<20$ $\to$ fils gauche de `20`. `2` : $<15$, $<8$, $<5$ $\to$ fils gauche de `5`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Arrêter la descente trop tôt (placer `10` comme fils de `8`) : une nouvelle valeur descend jusqu’à une place **vide** et devient toujours une feuille.

    ![](../figures/298c16c8638549ff.svg){ .tikz loading=lazy }

    **2.** Le parcours **infixe** (gauche, racine, droite) affiche les valeurs par ordre croissant.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 13</span> — Programmer l’insertion dans un ABR <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-13 }

On reprend la classe `Noeud` du cours. Convention du cours : une valeur **égale** à celle du nœud va **à droite**.

1.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction récursive `inserer(a, x)` qui insère `x` à sa place dans l’ABR `a` et **renvoie** l’arbre obtenu.

    ??? pouce "Coup de pouce"

        Q1 : trois cas : arbre vide (on renvoie un nouveau `Noeud(x)`) ; `x` plus petit que la racine (on insère à gauche) ; sinon (on insère à droite). Ne pas oublier de **réaffecter** le sous-arbre modifié, puis de renvoyer `a`.

    ??? pouce "Coup de pouce 2 (début de solution)"

        Q1 : `if x < a.valeur:`  
        `a.gauche = inserer(a.gauche, x)`

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

2.  <span class="run" title="À programmer et tester sur machine">▶</span> Partant de l’arbre vide, insérer dans cet ordre `5`, `3`, `8`, `3`, `9`, `5`. Dessiner l’ABR obtenu : où sont placés les deux doublons ? Vérifier que le parcours infixe donne les valeurs triées.

3.  <span class="run" title="À programmer et tester sur machine">▶</span> En déduire une fonction `tri_abr(t)` qui renvoie une nouvelle liste contenant les valeurs de la liste `t` triées (doublons compris), à l’aide d’un ABR.

    ??? pouce "Coup de pouce"

        Q3 : insérer toutes les valeurs, puis écrire une variante du parcours infixe qui **renvoie une liste** : `infixe(a.gauche) + [a.valeur] + infixe(a.droite)`.

4.  Dessiner l’ABR obtenu en insérant `1, 2, 3, 4, 5, 6, 7` dans cet ordre, puis celui obtenu avec `4, 2, 6, 1, 3, 5, 7`. Donner la hauteur de chacun. Combien de nœuds, au pire, une recherche visite-t-elle dans chacun ?

??? corrige "Corrigé"

    **1.** *Appels attendus, écrits avant de coder :*

    ```python
    assert inserer(Noeud(5), 3).gauche.valeur == 3   # cas normal : plus petit, a gauche
    assert inserer(None, 4).valeur == 4              # cas limite : arbre vide, une feuille est creee
    assert inserer(Noeud(5), 5).droite.valeur == 5   # cas piege : doublon, a droite (convention)
    ```

    **Démarche :** trois cas : l’arbre vide (la valeur devient une nouvelle feuille), `x` plus petit que la racine (on insère à gauche), sinon à droite. On réaffecte le sous-arbre modifié, puis on renvoie `a`.

    ```python
    def inserer(a, x):
        if a is None:                           # CAS DE BASE : place vide
            return Noeud(x)                     # nouvelle feuille
        if x < a.valeur:                        # TESTER
            a.gauche = inserer(a.gauche, x)     # APPEL RECURSIF : plus petit, a gauche
        else:
            a.droite = inserer(a.droite, x)     # APPEL RECURSIF : plus grand ou egal, a droite
        return a                                # RENVOYER
    ```

    <span class="erreurfreq">▷ Erreur fréquente.</span> Écrire `inserer(a.gauche, x)` sans la réaffectation `a.gauche = …` : quand `a.gauche` vaut `None`, le nœud créé est perdu.

    **2.** Le second `3` va à droite du premier `3` ; le second `5` va à droite de la racine `5`, puis à gauche de `8`.

    ![](../figures/4344cbe26fb69ab4.svg){ .tikz loading=lazy }

    Parcours infixe : `3, 3, 5, 5, 8, 9` — trié.

    **3.** **Démarche :** on insère les valeurs une à une dans un ABR vide ; un parcours infixe qui **renvoie une liste** donne alors les valeurs triées.

    ```python
    def infixe(a):
        if a is None:                                             # CAS DE BASE
            return []
        return infixe(a.gauche) + [a.valeur] + infixe(a.droite)   # COMBINER : gauche, racine, droite

    def tri_abr(t):
        a = None                                                  # INITIALISER : ABR vide
        for v in t:                                               # PARCOURIR
            a = inserer(a, v)                                     # METTRE A JOUR
        return infixe(a)                                          # RENVOYER
    ```

    Par exemple `tri_abr([5, 3, 8, 3, 9, 5, 1])` vaut `[1, 3, 3, 5, 5, 8, 9]`.

    **4.** Avec `1, 2, …, 7`, chaque valeur devient le fils droit de la précédente : un arbre « en peigne » de hauteur $6$ (une chaîne `1`–`2`–…–`7`). Avec `4, 2, 6, 1, 3, 5, 7`, on obtient l’arbre équilibré ci-dessous, de hauteur $2$.

    ![](../figures/798bb7173a3d91af.svg){ .tikz loading=lazy }

    Au pire, une recherche visite hauteur $+\,1$ nœuds : $7$ dans le peigne (comme dans une liste), $3$ dans l’arbre équilibré. Mêmes valeurs, même nombre de nœuds : seul l’**ordre d’insertion** a changé.

### Pour aller plus loin

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 14</span> — Défi — l’arbre miroir <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-14 }

<span class="duree">≈ 15 min</span>

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `miroir(a)` qui renvoie un **nouvel** arbre, image de `a` dans un miroir : à chaque nœud, les sous-arbres gauche et droit sont échangés (récursivement).

??? pouce "Coup de pouce"

    Que vaut le miroir de l’arbre vide (condition d’arrêt) ? Sinon, on construit un **nouveau** `Noeud` de même valeur : que doit-on placer à sa gauche, et à sa droite ?

??? pouce "Coup de pouce 2 (début de solution)"

    `def miroir(a):`  
    `if a is None:`  
    `return None`  
    `return Noeud(a.valeur, ..., ...)`

![](../figures/f4e2b52582f5cc08.svg){ .tikz loading=lazy } $\longrightarrow$ ![](../figures/7b44dfde28bdcf6c.svg){ .tikz loading=lazy }

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder :*

    ```python
    a = Noeud(1, Noeud(2, Noeud(4)), Noeud(3))                    # l'arbre de l'enonce
    m = miroir(a)
    assert m.gauche.valeur == 3 and m.droite.droite.valeur == 4   # cas normal
    assert miroir(None) is None                                   # cas limite : arbre vide
    assert a.gauche.valeur == 2                                   # cas piege : a n'est pas modifie
    ```

    ```python
    def miroir(a):
        if a is None:                                               # CAS DE BASE
            return None
        return Noeud(a.valeur, miroir(a.droite), miroir(a.gauche))  # COMBINER : g et d echanges
    ```

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 15</span> — Défi — maximum d’un arbre <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-15 }

<span class="duree">≈ 15 min</span>

<span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `maximum(a)` qui renvoie la plus grande valeur d’un arbre `a` **non vide** (attention : arbre *quelconque*, pas forcément un ABR — il faut donc bien tout explorer).

??? pouce "Coup de pouce"

    Prendre le `max` de la racine et des maxima des deux sous-arbres **non vides** : tester `a.gauche is not None` avant d’appeler `maximum(a.gauche)`, et de même à droite.

??? pouce "Coup de pouce 2 (début de solution)"

    `def maximum(a):`  
    `m = a.valeur`  
    `if a.gauche is not None:`  
    `m = max(m, maximum(a.gauche))`

<span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    *Appels attendus, écrits avant de coder :*

    ```python
    assert maximum(Noeud(3, Noeud(9), Noeud(1, Noeud(12)))) == 12   # cas normal : pas un ABR
    assert maximum(Noeud(5)) == 5                                   # cas limite : un seul noeud
    assert maximum(Noeud(-4, Noeud(-2), Noeud(-7))) == -2           # cas piege : que des negatifs
    ```

    ```python
    def maximum(a):
        m = a.valeur                         # INITIALISER : la racine
        if a.gauche is not None:             # TESTER : sous-arbre non vide
            m = max(m, maximum(a.gauche))    # APPEL RECURSIF, METTRE A JOUR
        if a.droite is not None:             # TESTER
            m = max(m, maximum(a.droite))    # APPEL RECURSIF, METTRE A JOUR
        return m                             # RENVOYER
    ```

### Vers le bac

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 16</span> — ABR : mesures, insertion, recherche (d’après Métropole 2023, jour 2) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-16 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2023-Metropole-J2) <span class="essentiel">• essentiel</span> <span class="duree">≈ 20 min</span>

On considère l’arbre binaire de recherche suivant.

![](../figures/39e679f44e1b3a24.svg){ .tikz loading=lazy }

1.  Donner la **taille** et la **hauteur** de cet ABR.

2.  Le redessiner après l’ajout des valeurs `15` puis `30`, dans cet ordre.

3.  Pour obtenir les valeurs dans l’ordre croissant, quel parcours faut-il utiliser ? *(A) largeur ; (B) préfixe ; (C) infixe ; (D) suffixe.*

4.  On dispose d’une classe `ABR` avec les méthodes `est_vide()`, `racine()`, `sg()` (sous-arbre gauche), `sd()` (sous-arbre droit). <span class="run" title="À programmer et tester sur machine">▶</span> Recopier et compléter les lignes 5, 7 et 9 de la méthode récursive `present`, qui renvoie `True` si `x` est dans l’arbre.

    ??? pouce "Coup de pouce"

        Ligne 7 : si la racine est plus petite que `x`, dans quel sous-arbre `x` peut-il encore se trouver ? On y relance la même méthode. Ligne 9 : même raisonnement de l’autre côté.

    ```python
        def present(self, x):
            if self.est_vide():
                return False
            elif self.racine() == x:
                return ...              # ligne 5
            elif self.racine() < x:
                return self.sd(). ...   # ligne 7
            else:
                return ...              # ligne 9
    ```

??? corrige "Corrigé"

    **Barème indicatif** (sur 3) : Q1 : 0,5 ; Q2 : 0,75 ; Q3 : 0,25 ; Q4 : 1,5

    **1.** Taille $= 6$, hauteur $= 2$.

    **2.** `15` : $<25$, $>12$, $<18$ $\to$ fils gauche de `18`. `30` : $>25$, $<40$ $\to$ fils gauche de `40`.

    <span class="erreurfreq">▷ Erreur fréquente.</span> Placer `15` comme fils droit de `12` : `15` est bien plus grand que `12`, mais il faut continuer à descendre et le comparer à `18`.

    ![](../figures/63ca3e7abe13b0e4.svg){ .tikz loading=lazy }

    **3.** **(C)** parcours infixe.  
    **4.** ligne 5 : `True` ; ligne 7 : `self.sd().present(x)` ; ligne 9 : `self.sg().present(x)`.

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 17</span> — Un arbre binaire par une classe (d’après Sujet zéro 2023, sujet B) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-17 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2023-SujetZero-B) <span class="duree">≈ 20 min</span>

On donne la classe `ArbreBinaire` suivante : chaque objet a une `valeur` et deux sous-arbres `enfant_gauche` et `enfant_droit` (`None` au départ).

```python
class ArbreBinaire:
    def __init__(self, valeur):
        self.valeur = valeur
        self.enfant_gauche = None
        self.enfant_droit = None

    def insert_gauche(self, valeur):
        if self.enfant_gauche is None:
            self.enfant_gauche = ArbreBinaire(valeur)
        else:
            new_node = ArbreBinaire(valeur)
            new_node.enfant_gauche = self.enfant_gauche
            self.enfant_gauche = new_node

    def insert_droit(self, valeur):
        if self.enfant_droit is None:
            self.enfant_droit = ArbreBinaire(valeur)
        else:
            new_node = ArbreBinaire(valeur)
            new_node.enfant_droit = self.enfant_droit
            self.enfant_droit = new_node

    def get_valeur(self):
        return self.valeur

    def get_gauche(self):
        return self.enfant_gauche

    def get_droit(self):
        return self.enfant_droit
```

1.  Donner un exemple d’**attribut** et un exemple de **méthode** de cette classe.

2.  On exécute les instructions suivantes. Dessiner l’arbre obtenu.

    ```python
    r = ArbreBinaire(15)
    r.insert_gauche(6)
    r.insert_droit(18)
    r.get_gauche().insert_droit(10)
    ```

3.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction `taille(arbre)` qui renvoie le nombre de nœuds de l’arbre, en utilisant **uniquement** les accesseurs `get_gauche` et `get_droit` (l’arbre vide est `None`).

    ??? pouce "Coup de pouce"

        Même structure que la fonction `taille` du cours : seule change la façon d’obtenir les sous-arbres (des appels de méthodes au lieu d’attributs).

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Barème indicatif** (sur 3) : Q1 : 0,5 ; Q2 : 1 ; Q3 : 1,5

    **1.** Un attribut : `valeur` (ou `enfant_gauche`, `enfant_droit`). Une méthode : `insert_gauche` (ou `get_valeur`, `get_gauche`…).

    **2.** `r` a la valeur `15`, un fils gauche `6` et un fils droit `18` ; puis `6` reçoit un fils droit `10`.

    ![](../figures/1d33c9bbf656713d.svg){ .tikz loading=lazy }

    **3.** *Appels attendus, écrits avant de coder :*

    ```python
    t = ArbreBinaire(1)
    t.insert_gauche(2)
    t.insert_gauche(3)
    assert taille(r) == 4         # cas normal : l'arbre de la question 2
    assert taille(None) == 0      # cas limite : arbre vide
    assert taille(t) == 3         # cas piege : le second insert_gauche n'ecrase pas le premier
    ```

    **Démarche :** même structure que la fonction `taille` du cours ; seuls changent les accès aux sous-arbres, par les accesseurs.

    ```python
    def taille(arbre):
        if arbre is None:                                                    # CAS DE BASE
            return 0
        return 1 + taille(arbre.get_gauche()) + taille(arbre.get_droit())   # COMBINER
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 18</span> — Un arbre de décision (d’après Amérique du Nord 2025, jour 1) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-18 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2025-AmeriqueNord-J1) <span class="duree">≈ 30 min</span>

*Attention : dans cet exercice, la classe `Noeud` n’est pas celle du mode d’emploi.* Un arbre de décision est représenté par deux classes : les **nœuds** portent une question, les **feuilles** portent un résultat.

```python
class Noeud:
    def __init__(self, question, sioui, sinon):
        self.question = question
        self.sioui = sioui        # un Noeud ou une Feuille
        self.sinon = sinon        # un Noeud ou une Feuille

class Feuille:
    def __init__(self, resultat):
        self.resultat = resultat  # une chaine de caracteres
```

1.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire le code Python qui construit l’arbre de décision ci-dessous et l’affecte à une variable `arbre`.

    ![](../figures/751bb6a0f807bdd7.svg){ .tikz loading=lazy }

    *(Convention : la branche de **gauche** correspond à la réponse « oui », celle de **droite** à « non ».)*

2.  On veut une méthode `est_resultat()` : elle renvoie `True` pour une `Feuille`, `False` pour un `Noeud`. <span class="run" title="À programmer et tester sur machine">▶</span> Écrire cette méthode dans **chacune** des deux classes.

3.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une méthode `nb_resultats()` dans **chacune** des deux classes, renvoyant le **nombre de résultats** (diagnostics) atteignables : pour une `Feuille`, il vaut `1` ; pour un `Noeud`, c’est la somme de ceux de ses deux sous-arbres `sioui` et `sinon`.

    ??? pouce "Coup de pouce"

        Q3 : chaque classe a sa propre version de la méthode. Dans la classe `Noeud`, sur quels objets faut-il appeler la méthode `nb_resultats` ? Où se trouve alors la condition d’arrêt de cette récursion ?

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

4.  <span class="run" title="À programmer et tester sur machine">▶</span> *(Défi)* Écrire une fonction `diagnostic(arbre)` qui pose les questions à l’utilisateur (fonction `input`) en descendant l’arbre, et renvoie le résultat de la feuille atteinte. *(On répondra `"oui"` ou `"non"`.)*

    ??? pouce "Coup de pouce"

        Q4 : une boucle `while` qui descend tant que l’objet courant n’est pas un résultat (méthode `est_resultat`) ; selon la réponse donnée à la question du nœud courant, on passe à `sioui` ou à `sinon`.

??? corrige "Corrigé"

    **Barème indicatif** (sur 4) : Q1 : 1 ; Q2 : 0,75 ; Q3 : 1 ; Q4 : 1,25

    **1.** **Démarche :** chaque question devient un `Noeud` (question, branche oui, branche non), chaque résultat une `Feuille` ; on écrit l’arbre de la racine vers les feuilles.

    ```python
    arbre = Noeud("A des plumes ?",
                  Feuille("Oiseau"),
                  Noeud("Vit dans l'eau ?",
                        Feuille("Poisson"),
                        Feuille("Autre")))
    ```

    **2.** Dans la classe `Feuille` : `def est_resultat(self): return True`. Dans la classe `Noeud` : `def est_resultat(self): return False`.

    **3.** *Appels attendus, écrits avant de coder :*

    ```python
    assert arbre.nb_resultats() == 3                     # cas normal : l'arbre de la question 1
    assert Feuille("Oiseau").nb_resultats() == 1         # cas limite : une feuille seule
    assert Noeud("?", Feuille("Chat"), Feuille("Chat")).nb_resultats() == 2   # cas piege : resultats identiques
    ```

    Dans `Feuille` : `def nb_resultats(self): return 1` (le cas de base). Dans `Noeud` :

    ```python
        def nb_resultats(self):
            # APPEL RECURSIF x 2, COMBINER
            return self.sioui.nb_resultats() + self.sinon.nb_resultats()
    ```

    *Remarque : chaque classe a sa propre version de la méthode ; à l’appel `self.sioui.nb_resultats()`, Python exécute celle de la classe de l’objet (`Feuille` ou `Noeud`). C’est le **polymorphisme**, au-delà du programme.*

    **4.** **Démarche :** on part de la racine et l’on descend tant que l’objet courant n’est pas un résultat ; la réponse de l’utilisateur choisit la branche.

    ```python
    def diagnostic(arbre):
        while not arbre.est_resultat():                       # PARCOURIR : on descend
            reponse = input(arbre.question + " (oui/non) ")
            if reponse == "oui":                              # TESTER
                arbre = arbre.sioui                           # METTRE A JOUR
            else:
                arbre = arbre.sinon                           # METTRE A JOUR
        return arbre.resultat                                 # RENVOYER
    ```

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 19</span> — Un arbre représenté par des listes (d’après Amérique du Sud 2023, jour 1) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-19 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2023-AmeriqueSud-J1) <span class="duree">≈ 30 min</span>

Ici, un arbre (pas forcément binaire) est représenté par une liste `[e, lst_sa]` où `e` est l’étiquette du nœud et `lst_sa` la **liste de ses sous-arbres**. L’arbre vide est `[]`, une feuille est `[e, []]`.

```python
n2 = [2, []]
n5 = [5, []]
n8 = [8, []]
n1 = [1, [n2, n5]]
a  = [4, [n1, n8]]
```

1.  Dessiner l’arbre représenté par la variable `a`.

2.  Le **poids** d’un arbre est la somme des étiquettes de ses nœuds ; on le calcule par un parcours **en largeur** avec une file, manipulée par les fonctions `creer_file()`, `enfiler(file, x)`, `defiler(file)` (retire et renvoie l’élément de tête) et `est_vide(file)`. <span class="run" title="À programmer et tester sur machine">▶</span> Recopier et compléter les lignes 7, 8 et 11.

    ??? pouce "Coup de pouce"

        Q2 : reprendre le schéma du parcours en largeur du cours : quelle condition fait tourner la boucle ? D’où vient l’arbre traité à chaque tour ? Où se trouve l’étiquette dans la liste `[e, lst_sa]` ?

    ```python
    def poids(arbre):
        if arbre == []:
            return 0
        p = 0
        file = creer_file()
        enfiler(file, arbre)
        while ... :                    # ligne 7
            arbre = ...                # ligne 8
            for sous_arbre in arbre[1]:
                enfiler(file, sous_arbre)
            p = ...                    # ligne 11
        return p
    ```

3.  *(défi* ★★★*)* <span class="run" title="À programmer et tester sur machine">▶</span> Un arbre est un **mobile** si *tous* ses sous-arbres ont le **même poids** et sont eux-mêmes des mobiles (l’arbre vide et une feuille sont des mobiles). Écrire une fonction récursive `est_mobile(arbre)` qui renvoie un booléen ; on pourra utiliser `poids`.

    ??? pouce "Coup de pouce"

        Q3 : parcourir la liste des sous-arbres : chacun doit avoir le même poids que le premier, **et** être lui-même un mobile (appel récursif). Si aucun ne fait défaut, renvoyer `True`.

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Barème indicatif** (sur 4) : Q1 : 0,75 ; Q2 : 1,25 ; Q3 : 2

    **1.**

    ![](../figures/69db6d74cebfe4ef.svg){ .tikz loading=lazy }

    **2.** ligne 7 : `while not est_vide(file):` ; ligne 8 : `arbre = defiler(file)` ; ligne 11 : `p = p + arbre[0]`.

    **3.** *Appels attendus, écrits avant de coder :*

    ```python
    assert est_mobile([1, [[4, []], [4, []]]])   # cas normal : deux feuilles de meme poids
    assert est_mobile([7, []])                   # cas limite : une feuille
    assert not est_mobile(a)                     # cas piege : n1 et n8 pesent 8, mais n1 n'est pas un mobile
    ```

    ```python
    def est_mobile(arbre):
        if arbre == []:                              # CAS DE BASE : l'arbre vide est un mobile
            return True
        sous_arbres = arbre[1]
        for sa in sous_arbres:                       # PARCOURIR : meme poids + chacun mobile
            if poids(sa) != poids(sous_arbres[0]):   # TESTER
                return False
            if not est_mobile(sa):                   # APPEL RECURSIF
                return False
        return True                                  # RENVOYER : aucun defaut trouve
    ```

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 20</span> — La plus grande somme racine-feuille (d’après Amérique du Sud 2022, jour 2) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-20 }

<span class="duree">≈ 20 min</span>

Dans un arbre binaire étiqueté par des entiers, un **chemin racine-feuille** part de la racine et descend, de fils en fils, jusqu’à une feuille. Sa **somme** est la somme des étiquettes rencontrées. On cherche la **plus grande** de ces sommes.

![](../figures/f04fce8e61d57604.svg){ .tikz loading=lazy }

1.  Déterminer « à la main » la plus grande somme racine-feuille de cet arbre.

2.  <span class="run" title="À programmer et tester sur machine">▶</span> Écrire une fonction récursive `somme_max(a)` qui renvoie la plus grande somme racine-feuille d’un arbre `a` **non vide** (implémentation par la classe `Noeud`).

    ??? pouce "Coup de pouce"

        La plus grande somme vaut `a.valeur` plus la meilleure des sommes des sous-arbres **non vides**. Condition d’arrêt : la feuille, dont la somme est sa seule valeur. Attention au nœud qui n’a qu’un seul fils.

    ??? pouce "Coup de pouce 2 (début de solution)"

        `def somme_max(a):`  
        `if a.gauche is None and a.droite is None:`  
        `return a.valeur`  
        `if a.gauche is None:`  
        `return a.valeur + somme_max(a.droite)`

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

??? corrige "Corrigé"

    **Barème indicatif** (sur 3) : Q1 : 1 ; Q2 : 2

    **1.** Les chemins racine-feuille et leurs sommes : `2-7-4-2`$=15$ ; `2-7-4-3`$=16$ ; `2-7-1-5`$=15$ ; `2-5-9-6`$=\textbf{22}$. La plus grande somme est **22**.

    **2.** *Appels attendus, écrits avant de coder :*

    ```python
    e = Noeud(2, Noeud(7, Noeud(4, Noeud(2), Noeud(3)), Noeud(1, None, Noeud(5))),
               Noeud(5, None, Noeud(9, Noeud(6))))   # l'arbre de l'enonce
    assert somme_max(e) == 22                           # cas normal
    assert somme_max(Noeud(5)) == 5                     # cas limite : une feuille seule
    assert somme_max(Noeud(1, None, Noeud(-4))) == -3   # cas piege : un seul fils (et negatif)
    ```

    ```python
    def somme_max(a):
        if a.gauche is None and a.droite is None:      # CAS DE BASE : une feuille
            return a.valeur
        if a.gauche is None:                           # TESTER : un seul sous-arbre (droit)
            return a.valeur + somme_max(a.droite)      # APPEL RECURSIF
        if a.droite is None:                           # TESTER : un seul sous-arbre (gauche)
            return a.valeur + somme_max(a.gauche)      # APPEL RECURSIF
        return a.valeur + max(somme_max(a.gauche), somme_max(a.droite))   # COMBINER
    ```

### <span class="stars" title="Niveau 3 sur 3">★★★</span> <span class="exo-num">Exercice 21</span> — Puissance 4 : l’arbre de coups et l’algorithme min-max (d’après Amérique du Nord 2026, jour 1, parties B et C) <span class="ia ia-orange" title="IA en appui : déboguer, reformuler, vérifier ; la réponse finale est la vôtre"></span> { #ex-05-21 }

[▸ sujet complet](../sujets-de-bac-2023-2026.md#sb-2026-AmeriqueNord-J1) <span class="duree">≈ 45 min</span>

*Suite de l’exercice « Puissance 4 : la grille de jeu » du chapitre POO.* Une grille de puissance 4 (6 lignes, 7 colonnes) est un objet de la classe `Grille` ; les deux joueurs sont notés 1 et 2. On dispose des méthodes suivantes :

- `joue(self, colonne, joueur)` place un pion du joueur dans la colonne et renvoie `True`, ou renvoie `False` si la colonne est pleine ;

- `score(self)` renvoie le score de la grille : plus il est grand, plus la position est favorable au joueur 2 ; plus il est petit (négatif), plus elle est favorable au joueur 1.

On veut programmer l’algorithme **min-max**, qui permet à un joueur d’optimiser ses chances de victoire : à chaque coup possible, on associe un score calculé en fonction de tous les coups futurs possibles, les siens mais aussi ceux de l’adversaire ; on choisit le coup de meilleur score. Pour simuler l’ensemble des coups possibles, on utilise un **arbre** dont les nœuds correspondent à des coups : chaque fils d’un nœud est un coup possible juste après le coup du nœud.

**Partie 1 — L’arbre de coups**

On associe un arbre de coups à un joueur et à une grille de jeu. Il simule tous les coups possibles pour le joueur et son adversaire, et calcule le score de chaque coup selon l’algorithme min-max :

- on ne calcule qu’un nombre maximal donné de coups à l’avance, noté `niveau_max` : c’est la profondeur maximale de l’arbre (la racine est au niveau 0). `niveau_max` est une constante accessible comme variable globale ;

- si un nœud correspond à un coup **gagnant**, son score vaut $-(100 + 10 \times (\texttt{niveau\_max} - \texttt{niveau}))$ pour le joueur 1 et $100 + 10 \times (\texttt{niveau\_max} - \texttt{niveau})$ pour le joueur 2, où `niveau` est la profondeur du nœud dans l’arbre ;

- si un nœud est au niveau `niveau_max`, son score est le score de la grille (méthode `score` de la classe `Grille`) ;

- dans tous les autres cas, le score d’un nœud est le **minimum** des scores de ses fils s’il s’agit de coups du joueur 1, et le **maximum** des scores de ses fils s’il s’agit de coups du joueur 2.

À son tour, le joueur 1 choisit donc le coup de niveau 1 de plus **petit** score, et le joueur 2 celui de plus **grand** score.

*Attention : dans cet exercice, la classe `Noeud` n’est pas celle du mode d’emploi.* Pour construire l’arbre, on utilise une classe `Noeud` à trois attributs : `colonne` (soit `-1`, soit le numéro de la colonne où le coup est joué, de 0 à 6), `score` (le score associé au coup) et `suivants` (la liste des nœuds fils). La racine ne représente pas un coup : son attribut `colonne` vaut `-1` et ses fils représentent tous les premiers coups possibles du joueur 1.

![](../figures/b1f82297ef04cf9a.svg){ .tikz loading=lazy }

Figure 1. Schéma partiel de l’arbre de coups pour `niveau_max = 2` (valeur de l’attribut `colonne`).

1.  Recopier et compléter le constructeur de la classe `Noeud`, qui crée un nœud symbolisant un coup joué dans la colonne `colonne`, de score nul et sans aucun fils.

    ```python
    class Noeud:
        def __init__(self, colonne):
            ...
            ...
            ...
    ```

2.  Écrire une méthode `colonne_score_min(self)` de la classe `Noeud` qui renvoie le couple `(colonne, score)` du fils de **plus petit score** (l’un d’eux en cas d’égalité). On suppose que le nœud a au moins un fils.

    <span class="routine">▷ Avant de coder.</span> Écrire trois appels attendus sous forme d’`assert` : un cas **normal**, un cas **limite**, un cas **piège**.

On suppose écrite de même une méthode `colonne_score_max` (fils de score le plus grand), et ajoutées à la classe `Grille` les méthodes suivantes :

- `gagnant(self)` renvoie le numéro du joueur gagnant (1 ou 2) s’il existe un alignement de quatre de ses pions dans la grille, ou `0` s’il n’y a aucun gagnant (on suppose qu’il ne peut y avoir qu’un gagnant) ;

- `copie_grille(self)` renvoie une grille de jeu, copie exacte de la grille représentée par l’objet : modifier la copie ne modifie pas l’original.

1.  La méthode `calcule_score(self, niveau, joueur, grille)` de la classe `Noeud` attribue un score au nœud conformément à l’algorithme min-max : `niveau` est la profondeur du nœud, `joueur` le numéro du joueur qui joue les coups étudiés à partir de ce nœud, et `grille` un objet `Grille` représentant le jeu juste après le coup correspondant au nœud. Recopier et compléter ce code.

    ??? pouce "Coup de pouce"

        Q3 : les trois premiers cas sont des scores directs : relire les règles de la partie 1. Dans la boucle : on crée le nœud du coup joué dans `colonne`, on l’ajoute aux fils, puis l’appel récursif se fait au niveau suivant, pour l’**autre** joueur, sur `grille2`.

    ??? pouce "Coup de pouce 2 (début de solution)"

        Q3 : l’appel récursif s’écrit  
        `nouveau_noeud.calcule_score(niveau + 1, 3 - joueur, grille2)`  
        (`3 - joueur` vaut `2` si `joueur` vaut `1`, et inversement).

    ```python
        def calcule_score(self, niveau, joueur, grille):
            g = grille.gagnant()
            if g == 1:
                self.score = ...
            elif g == 2:
                self.score = ...
            elif niveau == niveau_max:
                self.score = ...
            else:
                for colonne in range(7):
                    grille2 = grille.copie_grille()
                    if grille2.joue(colonne, joueur):
                        nouveau_noeud = ...
                        self.suivants.append(...)
                        nouveau_noeud.calcule_score(...)
                if joueur == 1:
                    self.score = ...
                else:
                    self.score = ...
    ```

2.  Indiquer pourquoi il n’est pas réaliste d’utiliser cet algorithme pour explorer l’ensemble des parties, ce qui correspond à `niveau_max = 42`.

**Partie 2 — Choix du meilleur coup à jouer**

1.  <span class="run" title="À programmer et tester sur machine">▶</span> Utiliser ce qui précède et la classe `Noeud` pour écrire une fonction `choisit_coup(grille, joueur)` qui prend en paramètres une grille de jeu et le numéro d’un joueur, et renvoie le numéro de la colonne où ce joueur devrait jouer pour optimiser ses chances de victoire selon l’algorithme min-max.

    ??? pouce "Coup de pouce"

        Q5 : créer la racine (colonne `-1`), lui faire calculer son score au niveau `0`, puis choisir parmi ses fils selon le joueur : `colonne_score_min` ou `colonne_score_max`.

??? corrige "Corrigé"

    **Barème indicatif** (sur 6) : Q1 : 0,5 ; Q2 : 1,25 ; Q3 : 2 ; Q4 : 0,75 ; Q5 : 1,5

    1.

        ```python
        class Noeud:
            def __init__(self, colonne):
                self.colonne = colonne
                self.score = 0
                self.suivants = []
        ```

    2.  *Appels attendus, écrits avant de coder :*

        ```python
        def avec_scores(scores):           # outil de test : des fils de colonnes 0, 1, 2...
            n = Noeud(-1)
            for c in range(len(scores)):
                fils = Noeud(c)
                fils.score = scores[c]
                n.suivants.append(fils)
            return n

        assert avec_scores([4, -30, 7]).colonne_score_min() == (1, -30)   # cas normal
        assert avec_scores([12]).colonne_score_min() == (0, 12)           # cas limite : un seul fils
        assert avec_scores([5, 8]).colonne_score_min() == (0, 5)          # cas piege : scores positifs
        ```

        On cherche le minimum en parcourant la liste des fils (partir d’un score $0$ ferait échouer le cas piège) :

        ```python
            def colonne_score_min(self):
                meilleur = self.suivants[0]                # INITIALISER : le premier fils
                for fils in self.suivants:                 # PARCOURIR
                    if fils.score < meilleur.score:        # TESTER
                        meilleur = fils                    # METTRE A JOUR
                return (meilleur.colonne, meilleur.score)  # RENVOYER
        ```

    3.  La méthode est **récursive** : chaque fils calcule son propre score (au niveau suivant et pour l’autre joueur, `3 - joueur`), puis le nœud prend le minimum ou le maximum des scores de ses fils.

        ```python
            def calcule_score(self, niveau, joueur, grille):
                g = grille.gagnant()
                if g == 1:                                 # CAS DE BASE : coup gagnant
                    self.score = -(100 + 10 * (niveau_max - niveau))
                elif g == 2:                               # CAS DE BASE : coup gagnant
                    self.score = 100 + 10 * (niveau_max - niveau)
                elif niveau == niveau_max:                 # CAS DE BASE : profondeur maximale
                    self.score = grille.score()
                else:
                    for colonne in range(7):               # PARCOURIR : chaque coup possible
                        grille2 = grille.copie_grille()
                        if grille2.joue(colonne, joueur):  # TESTER : colonne non pleine
                            nouveau_noeud = Noeud(colonne)
                            self.suivants.append(nouveau_noeud)
                            # APPEL RECURSIF
                            nouveau_noeud.calcule_score(niveau + 1, 3 - joueur, grille2)
                    if joueur == 1:                        # COMBINER : min ou max des fils
                        self.score = self.colonne_score_min()[1]
                    else:
                        self.score = self.colonne_score_max()[1]
        ```

    4.  Chaque nœud a jusqu’à 7 fils : l’arbre complet de profondeur 42 compterait de l’ordre de $7^{42} \approx 3 \times 10^{35}$ nœuds. Ni le temps de calcul ni la mémoire ne le permettent ; on limite donc `niveau_max` à quelques coups.

    5.  On construit l’arbre à partir d’une racine de colonne `-1`, puis on choisit le fils de plus petit score (joueur 1) ou de plus grand score (joueur 2).

        ```python
        def choisit_coup(grille, joueur):
            racine = Noeud(-1)
            racine.calcule_score(0, joueur, grille)
            if joueur == 1:
                return racine.colonne_score_min()[0]
            else:
                return racine.colonne_score_max()[0]
        ```

        *Vérification : avec trois pions du joueur 2 alignés en bas des colonnes 0, 1 et 2, `choisit_coup` renvoie `3` pour le joueur 2 (il gagne) comme pour le joueur 1 (il bloque), dès que `niveau_max` vaut au moins $2$. Avec `niveau_max = 1`, le joueur 1 ne simule pas la réponse de son adversaire : il ne voit pas la menace et ne bloque pas forcément.*

### Critiquer une réponse d’IA

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 22</span> — Un test d’ABR proposé par un assistant d’IA <span class="ia ia-vert" title="IA intégrée : l'exercice s'appuie sur une réponse d'IA"></span> { #ex-05-22 }

Un élève demande à un assistant d’IA : « Écris une fonction Python `est_abr(a)` qui renvoie `True` si l’arbre binaire `a` (classe `Noeud` du cours, attributs `valeur`, `gauche`, `droite`) est un arbre binaire de recherche. » Voici la réponse obtenue :

```python
def est_abr(a):
    if a is None:
        return True                      # l'arbre vide est un ABR
    if a.gauche is not None and a.gauche.valeur >= a.valeur:
        return False
    if a.droite is not None and a.droite.valeur < a.valeur:
        return False
    return est_abr(a.gauche) and est_abr(a.droite)
```

« Cette fonction vérifie, pour chaque nœud, que son fils gauche est plus petit et son fils droit plus grand ou égal, puis fait de même récursivement dans les deux sous-arbres : c’est exactement la définition d’un ABR. »

1.  La réponse est-elle correcte ? <span class="run" title="À programmer et tester sur machine">▶</span> La tester sur l’arbre `Noeud(8, Noeud(3, Noeud(1), Noeud(12)), Noeud(10))` : le dessiner d’abord, dire s’il est un ABR, puis comparer avec ce que renvoie la fonction.

2.  Localiser et corriger l’erreur.

    ??? pouce "Coup de pouce"

        Relire la définition du cours, mot à mot, puis la comparer à ce que teste réellement chacun des deux `if`.

3.  Quelle vérification simple, faite avant de faire confiance à la réponse, aurait suffi à détecter l’erreur ?

??? corrige "Corrigé"

    **1.** **Non.** L’arbre proposé a pour racine `8`, avec `12` dans son sous-arbre **gauche** : ce n’est **pas** un ABR (toute valeur du sous-arbre gauche doit être plus petite que `8`). Or la fonction renvoie `True`, car chaque nœud est « localement » correct : `3 < 8`, `10 >= 8`, `1 < 3 <= 12`.

    **2.** L’erreur : la fonction ne compare chaque nœud qu’à ses **fils**, alors que la définition porte sur **toutes les valeurs** du sous-arbre (« *toutes les valeurs de son sous-arbre gauche sont plus petites que sa valeur* »). Il faut propager un encadrement le long de la descente : dans un sous-arbre gauche, toute valeur doit rester **strictement inférieure** à `maxi` ; dans un sous-arbre droit, **supérieure ou égale** à `mini` (convention du cours : doublon à droite) :

    ```python
    def est_abr(a, mini=None, maxi=None):
        if a is None:                                # CAS DE BASE
            return True
        if mini is not None and a.valeur < mini:     # TESTER : a droite, >= mini
            return False
        if maxi is not None and a.valeur >= maxi:    # TESTER : a gauche, < maxi
            return False
        return est_abr(a.gauche, mini, a.valeur) and est_abr(a.droite, a.valeur, maxi)   # COMBINER
    ```

    Avec cette version, l’arbre de la question 1 donne `False`, et l’ABR du cours (racine `8`, fils `3` et `10`, feuilles `1`, `6`, `14`) donne bien `True`.

    **3.** Tester la fonction sur un **contre-exemple** construit à la main (un arbre qui n’est *pas* un ABR mais dont chaque nœud respecte l’ordre avec ses seuls fils), et pas seulement sur des arbres « qui marchent » : une fonction qui répond `True` à tout n’a été mise en défaut par aucun test.

### S’entraîner à l’oral

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 23</span> — Expliquer en deux minutes <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-23 }

Au Grand Oral comme devant l’examinateur de l’épreuve pratique, il faut savoir **expliquer** une notion clairement, sans lire ses notes. Choisir l’un des sujets suivants (ou le tirer au sort) :

1.  Expliquer à un camarade de Première ce qu’est un **arbre binaire de recherche** et pourquoi y chercher une valeur est rapide.

2.  Expliquer les trois parcours en profondeur (**préfixe**, **infixe**, **suffixe**) sur un petit arbre, et ce que donne le parcours infixe d’un ABR.

3.  Expliquer pourquoi un ABR peut être très efficace, ou pas plus efficace qu’une liste, selon l’**ordre** dans lequel on insère les valeurs.

**Préparation (5 min, seul).** Noter au brouillon **trois idées** et **un exemple**, rien de plus : comme au Grand Oral, ces notes servent d’aide-mémoire. **Exposé (2 min, chronométré).** Debout, face à un camarade, **sans lire ses notes** et sans rien écrire : tout passe par la parole. **Retour (2 min).** Le camarade pose une question de relance (on peut alors s’aider d’un schéma), remplit la grille ci-dessous et donne un conseil ; puis on échange les rôles. Cette grille reprend les critères d’évaluation du Grand Oral.

??? pouce "Coup de pouce"

    Structurer chaque explication en trois temps : une **définition** en une phrase, un **exemple** petit et concret déroulé à voix haute, puis le **piège** (l’erreur que l’auditeur risque de faire). Finir par une phrase qui répond à la question posée. Dessiner mentalement un arbre de trois à cinq nœuds et le décrire à voix haute (« la racine porte 8, son fils gauche…») : c’est lui qui servira d’exemple. Sujet 3 : à quoi le nombre de comparaisons d’une recherche est-il lié ?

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

    - **ABR** : arbre binaire où, pour **chaque** nœud, les valeurs du sous-arbre gauche sont plus petites que la sienne et celles du sous-arbre droit plus grandes.

    - Recherche : on compare à la racine, puis on descend d’**un seul** côté ; le nombre de comparaisons est au plus la **hauteur** de l’arbre plus $1$.

    - Exemple : dans l’ABR obtenu en insérant $8, 3, 10, 1, 6$, chercher $6$ : $8$ (aller à gauche), $3$ (aller à droite), $6$ trouvé en $3$ comparaisons.

    - Piège : vérifier la propriété seulement entre un nœud et ses deux fils ; elle porte sur tout le sous-arbre.

    **Sujet 2.**

    - Préfixe : racine, puis sous-arbre gauche, puis sous-arbre droit ; infixe : gauche, racine, droit ; suffixe : gauche, droit, racine.

    - Exemple : racine $2$, fils gauche $1$, fils droit $3$ : préfixe $2, 1, 3$ ; infixe $1, 2, 3$ ; suffixe $1, 3, 2$.

    - Le parcours infixe d’un ABR donne les valeurs dans l’**ordre croissant** (c’est un tri).

    - Piège : appliquer l’ordre aux seuls nœuds du haut ; la règle s’applique récursivement à **chaque** sous-arbre.

    **Sujet 3.**

    - Le coût d’une recherche est lié à la **hauteur**, pas à la taille.

    - Arbre bien équilibré de $n$ nœuds : hauteur proche de $\log_2 n$ (un million de valeurs : une vingtaine de niveaux).

    - Valeurs insérées déjà triées ($1, 2, 3, \dots$) : chaque nœud n’a qu’un fils droit, l’arbre est **filiforme**, de hauteur $n - 1$ : chercher revient à parcourir une liste.

    - Piège : il existe deux conventions de hauteur (arbre réduit à sa racine : $1$ ou $0$) ; annoncer celle qu’on utilise, comme dans un énoncé.

### Entraînement

Des séries courtes pour rendre une méthode automatique : même consigne, données différentes. Les réponses sont brèves dans le corrigé.

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 24</span> — Parcours en série <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-24 }

<span class="essentiel">• essentiel</span>

Pour chacun des trois arbres ci-dessous, donner l’ordre de visite des nœuds pour les parcours **préfixe**, **infixe**, **suffixe** et **en largeur**.

??? pouce "Coup de pouce"

    Même méthode qu’aux exercices 3 et 4. En profondeur, la racine est visitée avant, entre ou après ses deux sous-arbres, et cette règle s’applique à **chaque** sous-arbre : terminer tout le sous-arbre gauche avant de passer au droit. En largeur, lire l’arbre niveau par niveau, de gauche à droite.

|           |           |           |
|:---------:|:---------:|:---------:|
| ![](../figures/3f61df9c2deca719.svg){ .tikz loading=lazy } | ![](../figures/fcc97757d5f4fcf8.svg){ .tikz loading=lazy } | ![](../figures/ef8efc1d45882303.svg){ .tikz loading=lazy } |
|  **a)**   |  **b)**   |  **c)**   |

??? corrige "Corrigé"

    |        | **Préfixe**     | **Infixe**      | **Suffixe**     | **Largeur**     |
    |:------:|:----------------|:----------------|:----------------|:----------------|
    | **a)** | `A B D E C F`   | `D B E A C F`   | `D E B F C A`   | `A B C D E F`   |
    | **b)** | `5 9 2 1 7 3 6` | `9 2 5 7 1 6 3` | `2 9 7 6 3 1 5` | `5 9 1 2 7 3 6` |
    | **c)** | `M N O P Q`     | `O P N M Q`     | `P O N Q M`     | `M N Q O P`     |

    <span class="erreurfreq">▷ Erreur fréquente.</span> En b), commencer le parcours infixe par `2, 9` : `9` n’a pas de fils gauche ; on le visite donc *avant* son fils droit `2` (sous-arbre gauche vide, racine, sous-arbre droit).

### <span class="stars" title="Niveau 1 sur 3">★</span> <span class="exo-num">Exercice 25</span> — Insertions en série dans un ABR <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-25 }

<span class="essentiel">• essentiel</span>

Pour chaque suite de valeurs, partir d’un ABR **vide**, insérer les valeurs **dans l’ordre donné** (convention du cours : une valeur égale à celle d’un nœud va à droite), puis dessiner l’ABR obtenu et donner sa **hauteur**.

??? pouce "Coup de pouce"

    Insérer les valeurs une par une. Chacune part de la racine et descend : à gauche si elle est plus petite que le nœud, à droite sinon, jusqu’à une place vide, où elle devient une feuille.

1.  `7, 3, 9, 1, 5, 8`

2.  `10, 15, 12, 20, 5, 13`

3.  `4, 2, 6, 4, 5`

4.  `1, 2, 3, 4, 5`

??? corrige "Corrigé"

    |                    |                    |                    |                    |
    |:------------------:|:------------------:|:------------------:|:------------------:|
    |     ![](../figures/c8f9899ce0724bb0.svg){ .tikz loading=lazy }      |     ![](../figures/d1a03063973f009a.svg){ .tikz loading=lazy }      |     ![](../figures/48362a4b942c9e38.svg){ .tikz loading=lazy }      |     ![](../figures/877e90d8b084dcb7.svg){ .tikz loading=lazy }      |
    | **a)** hauteur $2$ | **b)** hauteur $3$ | **c)** hauteur $3$ | **d)** hauteur $4$ |

    En c), le second `4` va à droite de la racine (égalité), puis à gauche de `6` ; `5` descend ensuite à droite des deux `4`. En d), les valeurs arrivent triées : l’arbre est un « peigne », de hauteur égale à son nombre de nœuds moins $1$.

### Encadrer la hauteur

### <span class="stars" title="Niveau 2 sur 3">★★</span> <span class="exo-num">Exercice 26</span> — Encadrer la hauteur <span class="ia ia-rouge" title="Sans IA : le but est l'automatisme lui-même"></span> { #ex-05-26 }

On compte la hauteur en arêtes (convention du cours) sauf à la question 5.

1.  Un arbre binaire a $15$ nœuds. Quelle est sa plus petite hauteur possible ? sa plus grande ? Dessiner, sur le cahier, la forme d’un arbre de $15$ nœuds dans chacun des deux cas (les valeurs n’importent pas).

2.  Combien de nœuds peut contenir, au plus, un arbre binaire de hauteur $5$ ? au moins ?

3.  Un ABR contient un million de valeurs. Entre quelles bornes sa hauteur est-elle comprise ? En déduire le nombre maximal de nœuds visités par une recherche si l’arbre a la plus petite hauteur possible, puis s’il a la plus grande.

    ??? pouce "Coup de pouce"

        Chercher la plus petite puissance de 2 qui dépasse $1\,000\,000$ : $2^{10} = 1\,024$, donc $2^{20}$ dépasse un million.

4.  On insère les valeurs $1, 2, 3, \dots, 100$, dans cet ordre, dans un ABR vide. Quelle est sa hauteur ? Proposer un ordre d’insertion des valeurs $1$ à $7$ qui donne un ABR de hauteur minimale.

5.  Reprendre la question 1 avec la convention qui compte les **nœuds**.

??? corrige "Corrigé"

    **1.** D’après l’encadrement du cours, $\log_2(16) - 1 = 3 \leqslant h \leqslant 14$. La plus petite hauteur est $3$ : l’arbre **parfait**, dont les quatre niveaux (profondeurs $0$ à $3$) sont pleins ($1 + 2 + 4 + 8 = 15$ nœuds). La plus grande est $14$ : l’arbre **filiforme**, une chaîne où chaque nœud a un seul fils.

    ![](../figures/7376207079a459f0.svg){ .tikz loading=lazy }

    ![](../figures/fce7f18745a42f1e.svg){ .tikz loading=lazy }

    **2.** Une hauteur de $5$, ce sont six profondeurs, de $0$ à $5$. Au plus $1 + 2 + 4 + 8 + 16 + 32 = 2^6 - 1 = 63$ nœuds (tous les niveaux pleins) ; au moins $6$ (un nœud par profondeur, arbre filiforme).

    **3.** $2^{19} - 1 = 524\,287 < 1\,000\,000 \leqslant 2^{20} - 1 = 1\,048\,575$ : la hauteur est comprise entre $19$ et $999\,999$. Une recherche descend d’un seul côté et visite au plus un nœud par profondeur, soit au plus $h + 1$ nœuds : une **vingtaine** si l’arbre est de hauteur minimale, jusqu’à un **million** s’il est filiforme. D’où l’intérêt des arbres équilibrés (coût logarithmique).

    **4.** Chaque valeur est plus grande que toutes les précédentes : elle va toujours à droite. On obtient une chaîne de $100$ nœuds, de hauteur $99$, le pire cas de l’encadrement. Pour $1$ à $7$, insérer d’abord la valeur du milieu, puis les milieux de chaque moitié : `4, 2, 6, 1, 3, 5, 7` donne l’arbre parfait de hauteur $2 = \log_2(8) - 1$. (D’autres ordres conviennent, comme `4, 6, 2, 7, 5, 3, 1` : il suffit que chaque nœud soit inséré avant ses fils.)

    **5.** Avec les nœuds, on ajoute $1$ : la hauteur d’un arbre de $15$ nœuds est comprise entre $4$ et $15$.
