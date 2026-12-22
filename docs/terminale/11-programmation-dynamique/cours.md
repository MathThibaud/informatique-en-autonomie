# Cours

<p class="sous-titre">Programmation dynamique</p>

<span id="chap-11" class="ancre"></span>

<div class="tete-chapitre" markdown>

Programme (BO)
:   *« Programmation dynamique. Utiliser la programmation dynamique pour écrire un algorithme. »* Commentaire du BO : *« Les exemples de l’alignement de séquences ou du rendu de monnaie peuvent être présentés. La discussion sur le coût en mémoire peut être développée. »*

Prérequis
:   la **récursivité** (absolument indispensable), la notion de **coût** d’un algorithme (linéaire, quadratique, exponentiel), les **listes** et les **dictionnaires**, et le souvenir des **algorithmes gloutons** de Première. (→ fiches de révision : ch. 1) $\to$ rappels de 1re : listes, dictionnaires, parcours et coût

Objectifs
:   *reconnaître* un problème qui se prête à la programmation dynamique (sous-problèmes qui *se recouvrent*) ; *mémoïser* une fonction récursive (*top-down*) ; *tabuler* un problème de bas en haut (*bottom-up*) ; *comprendre* que ce sont deux faces d’une même idée ; l’*appliquer* au rendu de monnaie, au sac à dos, à la comparaison de deux mots.

</div>

!!! situation "Situation de départ"

    1.  Le calcul récursif de Fibonacci du chapitre 1 met environ une heure pour `fibo(50)`. Peut-on le rendre instantané, sans changer la formule ?

    2.  Pour rendre $6$ euros avec des pièces de $1$, $3$ et $4$ euros, prendre toujours la plus grosse pièce possible donne-t-il le moins de pièces ? Comment être sûr d’avoir le minimum ?

    3.  Un randonneur ne peut pas porter plus de $10$ kg et hésite entre plusieurs objets, chacun avec son poids et son utilité. Faut-il essayer toutes les combinaisons pour trouver le meilleur chargement ?

## Le problème : quand la récursivité recalcule mille fois la même chose

**Un peu d’histoire.** Cette suite doit son nom à **Leonardo Fibonacci** (Léonard de Pise), qui la fait connaître en Europe en **1202** dans son *Liber abbaci* (« Livre du calcul »), l’ouvrage qui popularise aussi les chiffres indo-arabes. Elle y répond à un problème de **lapins** (combien de couples au bout d’un an ?), dont la page ci-contre, copie médiévale conservée à Florence, porte les réponses en marge : $1, 2, 3, 5, 8, \dots, 377$.

La suite de Fibonacci est définie par $F_0 = 0$, $F_1 = 1$ et $F_n = F_{n-1} + F_{n-2}$. Sa version récursive naïve, déjà rencontrée au chapitre 1, recopie la définition :

```python
def fibo(n):
    if n <= 1:                              # CAS DE BASE
        return n
    return fibo(n - 1) + fibo(n - 2)        # APPEL RECURSIF (deux fois)
```

![](../img/11_hist_liber_abbaci.jpg){ .photo loading=lazy style="width:122px" }  
Le problème des lapins dans le *Liber abbaci*

Ce code est *juste*, mais son temps de calcul explose : il est multiplié par environ $1{,}6$ chaque fois que $n$ augmente de $1$ (environ $2$ secondes pour `fibo(35)`, une dizaine pour `fibo(38)`, et de l’ordre d’une heure pour `fibo(50)`). L’**arbre des appels** de `fibo(5)` montre pourquoi :

![](../figures/b56fda5ca3344bcc.svg){ .tikz loading=lazy }

`fibo(2)` y est calculé **trois** fois, `fibo(3)` deux fois, chacun relançant tout son sous-arbre : $15$ appels pour `fibo(5)`, plus de $300$ millions pour `fibo(40)`. Le nombre d’appels, et donc le temps, croît comme $1{,}6^n$ : le coût est **exponentiel**.

!!! regle "Règle 1 — Le constat qui lance tout le chapitre"

    La récursivité naïve est parfois catastrophique parce qu’elle **recalcule sans cesse les mêmes sous-problèmes**. <span id="lex-progdyn11" class="ancre"></span>L’idée de toute la programmation dynamique tient en une phrase : **ne jamais calculer deux fois la même chose**. On *retient* le résultat d’un sous-problème la première fois, et on le *réutilise* ensuite.

<span class="retouract">↺ Retour sur l'activité.</span> Dans l’activité, le temps de `fibo` était multiplié par environ $4$ chaque fois que $n$ augmentait de $3$ (car $1{,}6^3 \approx 4$), et l’arbre de `fibo(5)` comptait $15$ appels, dont trois calculs de `fibo(2)` : ce recalcul rend le programme inutilisable pour $n = 50$.

Ce fil rouge — « garder pour ne pas refaire » — va traverser tout le chapitre. Il existe **deux façons** de l’appliquer, et le programme demande de les connaître toutes les deux.

## Première façon : la mémoïsation (*top-down*)

*Mémoïser*, c’est garder la fonction récursive telle qu’elle est — on part « du haut », du problème complet — mais lui adjoindre un **carnet de notes** où l’on inscrit chaque résultat déjà calculé. Avant de se lancer dans un calcul, la fonction consulte le carnet : si la réponse y est, elle la lit ; sinon, elle la calcule *et l’écrit*.

!!! definition "Définition 1 — Mémoïsation"

    La <span id="lex-memoisation11" class="ancre"></span>**mémoïsation** consiste à munir une fonction récursive d’un **dictionnaire** (le « carnet ») qui associe à chaque argument déjà rencontré le résultat correspondant. On dit que l’on résout le problème **de haut en bas** (*top-down*) : on garde la structure récursive descendante, mais chaque sous-problème n’est **résolu qu’une seule fois**.

<span class="retouract">↺ Retour sur l'activité.</span> Le « carnet » imaginé dans l’activité était exactement ce dictionnaire : avec lui, `fibo(6)` ne demande plus que $5$ additions au lieu de $12$, et `fibo(40)` seulement $39$.

```python
def fibo(n, memo=None):
    if memo is None:                                     # INITIALISER (premier appel) : carnet neuf
        memo = {}
    if n <= 1:                                           # CAS DE BASE
        return n
    if n in memo:                                        # VERIFIER : deja calcule, on lit le carnet
        return memo[n]
    resultat = fibo(n - 1, memo) + fibo(n - 2, memo)     # APPEL RECURSIF
    memo[n] = resultat                                   # METTRE A JOUR : on ecrit dans le carnet
    return resultat                                      # RENVOYER
```

Les commentaires en majuscules nomment les temps de toute fonction mémoïsée, toujours les mêmes : `INITIALISER` le carnet au premier appel ; `CAS DE BASE` ; `VERIFIER` si le résultat est déjà dans le carnet ; sinon `APPEL RECURSIF` ; puis `METTRE A JOUR` le carnet avant de `RENVOYER`.

<span class="routine">▷ Je prédis.</span> On appelle `fibo(5)`. Que contient le carnet `memo` à la fin du calcul ?

??? verifie "Je vérifie"

    `{2: 1, 3: 2, 4: 3, 5: 5}`. Les cas de base `0` et `1` n’y sont jamais écrits : ils sont renvoyés avant. Le premier résultat noté est celui de `fibo(2)`, le plus profond.

Avec cette seule modification, `fibo(50)` est **instantané**, et même `fibo(500)` passe sans effort. Chaque valeur $F_k$ n’est calculée qu’une fois : il y a $n$ sous-problèmes distincts, donc le coût devient **linéaire**, $O(n)$ — on passe d’un coût exponentiel (environ $1{,}6^n$, que l’on majore souvent par $2^n$) à $n$, l’un des plus beaux gains de tout le cours.

Sur l’arbre des appels, la mémoïsation **coupe** toutes les branches redondantes : la deuxième fois qu’une valeur est demandée, on la *lit dans le carnet* au lieu de relancer tout son sous-arbre.

![](../figures/698d7bb210433965.svg){ .tikz loading=lazy }  
Arbre de `fibo(5)` *mémoïsé* : les nœuds en pointillés gris `3` et `2`, déjà calculés, sont **lus dans le carnet** — leurs sous-arbres ne sont jamais recalculés ; le `1` en pointillés est un cas de base, renvoyé directement (`n <= 1`). Comparez avec l’arbre complet du début !

!!! remarque "Remarque"

    Pourquoi <span id="lex-pymemo11" class="ancre"></span>`memo=None`, et pas `memo={}` ? C’est le **piège classique** du chapitre 1 : en Python, une valeur par défaut modifiable est créée une seule fois, puis **partagée** entre tous les appels. Pour `fibo`, le résultat resterait juste, car $F_k$ ne change jamais. Mais pour le rendu de monnaie, étudié plus bas, un carnet rempli avec un jeu de pièces serait relu avec un autre jeu : le résultat pourrait être **faux**, sans aucun message d’erreur.

<span id="cours-11-1" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[1](exercices.md#ex-11-1) à [3](exercices.md#ex-11-3)** (mémoïsation)

## Seconde façon : la tabulation (*bottom-up*)

L’autre stratégie renverse le point de vue. Plutôt que de partir du problème complet et de descendre, on **part des plus petits cas** et on **remonte** en remplissant un tableau, jusqu’à atteindre la valeur cherchée. Il n’y a alors *plus aucune récursivité* : juste une boucle et un tableau.

!!! definition "Définition 2 — Tabulation"

    La <span id="lex-tabulation11" class="ancre"></span>**tabulation** consiste à résoudre les sous-problèmes **du plus petit au plus grand** en rangeant leurs résultats dans un **tableau** (une « table »). On dit que l’on résout le problème **de bas en haut** (*bottom-up*) : chaque case du tableau se calcule à partir de cases déjà remplies.

<span class="retouract">↺ Retour sur l'activité.</span> Le tableau rempli de gauche à droite à la fin de l’activité ($0, 1, 1, 2, 3, 5, 8, \dots, 55$) était une tabulation : on part des petits cas et l’on remonte, sans aucun appel récursif.

```python
def fibo(n):
    if n <= 1:                                   # CAS DE BASE
        return n
    table = [0] * (n + 1)                        # INITIALISER : table[k] contiendra F_k
    table[0] = 0                                 # INITIALISER : les cas de base
    table[1] = 1                                 # INITIALISER
    for k in range(2, n + 1):                    # PARCOURIR : du plus petit au plus grand
        table[k] = table[k - 1] + table[k - 2]   # METTRE A JOUR : cases deja calculees
    return table[n]                              # RENVOYER
```

Ici encore le coût est **linéaire**. On construit `table[2]`, puis `table[3]`, etc. : quand on calcule `table[k]`, les deux cases dont on a besoin sont *déjà là*. On avance en terrain conquis.

![](../figures/91815fdf37806459.svg){ .tikz loading=lazy }  
**Tabulation :** on remplit de gauche à droite. Chaque nouvelle case ne lit que des cases *déjà calculées* à sa gauche.

!!! exemple "Exemple"

    Déroulons pour $n = 6$. On remplit la table de gauche à droite :

    |  $k$  |  0  |  1  |  2  |  3  |  4  |  5  |
    |:-----:|:---:|:---:|:---:|:---:|:---:|:---:|
    | $F_k$ |  0  |  1  |  1  |  2  |  3  |  5  |

    $F_6 = F_5 + F_4 = 5 + 3 = 8$. Chaque case n’a lu que ses deux voisines de gauche.

<span id="cours-11-4" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[4](exercices.md#ex-11-4) à [8](exercices.md#ex-11-8)** (tabulation)

## Deux faces d’une même pièce

Mémoïsation et tabulation résolvent **le même problème** avec **la même idée** (ne rien recalculer), mais dans deux sens opposés. Il faut savoir les distinguer et passer de l’une à l’autre.

|  | **Mémoïsation (*top-down*)** | **Tabulation (*bottom-up*)** |
|:---|:---|:---|
| Sens | du problème complet vers les petits cas | des petits cas vers le problème complet |
| Forme du code | une fonction **récursive** + un dictionnaire | une **boucle** + un tableau |
| Ce qu’on calcule | **seulement** les sous-problèmes utiles | **tous** les sous-problèmes jusqu’à la cible |
| Atout | naturel si on part de la formule récursive | pas de récursivité, pas de pile d’appels qui déborde |

!!! encadre "Méthode — mémoïser ou tabuler ?"

    Aucune des deux n’est « meilleure » dans l’absolu. La mémoïsation est souvent la plus facile à écrire quand on tient déjà la formule récursive ; la tabulation évite le risque de « dépassement de la profondeur de récursion » et se prête bien quand on a besoin de *toutes* les valeurs intermédiaires. Un bon réflexe de contrôle : **écrire la relation de récurrence**, puis choisir l’un des deux emballages.

## Un cas d’école : le rendu de monnaie

<span id="lex-rendumonnaie11" class="ancre"></span> Vous devez rendre une somme avec le **moins de pièces possible**, en piochant dans un système de valeurs, par exemple $\{1, 2, 5\}$. En Première, vous avez vu l’algorithme <span id="lex-glouton11" class="ancre"></span>**glouton** : prendre à chaque fois la plus grosse pièce possible. C’est rapide, mais…

!!! propriete "Propriété 1 — Le glouton peut se tromper"

    Avec le système $\{1, 3, 4\}$, pour rendre $6$, le glouton prend $4$, puis $1$, puis $1$ : **trois** pièces. Or $3 + 3$ suffit : **deux** pièces. Le glouton n’est **pas toujours optimal**. Pour être *sûr* d’avoir le minimum, il faut explorer toutes les possibilités… intelligemment.

Posons la <span id="lex-relationrecurrence11" class="ancre"></span>**relation de récurrence**. Notons $R(s)$ le nombre minimal de pièces pour rendre la somme $s$. Pour rendre $s$, on choisit une première pièce $p$ (avec $p \leq s$), et il reste alors à rendre $s - p$ de façon optimale. On essaie *toutes* les premières pièces et on garde la meilleure :

$$R(0) = 0, \qquad R(s) = 1 + \min_{p \leq s}\ R(s - p).$$

Les sous-problèmes $R(s - p)$ **se recouvrent** massivement (rendre $4$ intervient pour rendre $5$, $6$, $8$…) : c’est le signal de la programmation dynamique.

**Version mémoïsée (top-down).**

```python
def rendu(somme, pieces, memo=None):
    if memo is None:                   # INITIALISER (premier appel)
        memo = {}
    if somme == 0:                     # CAS DE BASE
        return 0
    if somme in memo:                  # VERIFIER : deja calcule
        return memo[somme]
    meilleur = float("inf")            # INITIALISER : +infini, aucune solution
    for p in pieces:                   # PARCOURIR : chaque premiere piece
        if p <= somme:                 # TESTER
            meilleur = min(meilleur, 1 + rendu(somme - p, pieces, memo))   # APPEL RECURSIF
    memo[somme] = meilleur             # METTRE A JOUR : le carnet
    return meilleur                    # RENVOYER
```

<span id="lex-pyfloatinf11" class="ancre"></span>`float("inf")` est l’infini de Python, plus grand que tout nombre : la première solution trouvée le remplace toujours (voir l’encadré « Outil Python : l’infini » du projet Dijkstra, chapitre 8).

<span class="routine">▷ Je prédis.</span> Que renvoient `rendu(7, [2, 5])` et `rendu(3, [2, 5])` ?

??? verifie "Je vérifie"

    `2` ($5 + 2$), puis `inf` : $3$ ne peut pas se rendre avec des pièces de $2$ et de $5$, `meilleur` reste l’infini (et `1 + inf` vaut encore `inf`).

**Version tabulée (bottom-up).** On remplit un tableau `table[s]` $= R(s)$ pour $s$ allant de $0$ à la somme voulue :

```python
def rendu(somme, pieces):
    table = [0] + [float("inf")] * somme                 # INITIALISER : table[0] = 0
    for s in range(1, somme + 1):                        # PARCOURIR : sommes croissantes
        for p in pieces:                                 # PARCOURIR : premieres pieces
            if p <= s and table[s - p] + 1 < table[s]:   # TESTER : mieux avec p ?
                table[s] = table[s - p] + 1              # METTRE A JOUR
    return table[somme]                                  # RENVOYER
```

!!! exemple "Exemple"

    Système $\{1, 3, 4\}$, rendre $6$. La table se construit de $s=0$ à $s=6$ :

    |  $s$   |  0  |  1  |  2  |  3  |  4  |  5  |   6   |
    |:------:|:---:|:---:|:---:|:---:|:---:|:---:|:-----:|
    | $R(s)$ |  0  |  1  |  2  |  1  |  1  |  2  | **2** |

    On lit $R(6) = 2$ (c’est $3 + 3$), là où le glouton donnait $3$. La programmation dynamique a trouvé le *vrai* minimum.

<span id="cours-11-9" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[9](exercices.md#ex-11-9) à [11](exercices.md#ex-11-11)** (le rendu de monnaie)

## Un tableau à deux dimensions : le sac à dos

Certains problèmes ont besoin d’une table à **deux entrées**. Le plus célèbre est le <span id="lex-sacados11" class="ancre"></span>**sac à dos** : un sac supporte un poids maximal $C$ (sa *capacité*) ; chaque objet $i$ a un poids $w_i$ et une valeur $v_i$ ; on veut **maximiser la valeur totale** emportée sans dépasser $C$.

L’idée : on considère les objets un par un. Notons $T[i][c]$ la meilleure valeur atteignable avec les $i$ premiers objets et une capacité $c$. Pour l’objet $i$, deux choix :

- **le laisser** : on garde $T[i-1][c]$ ;

- **le prendre** (si $w_i \leq c$) : on gagne $v_i$ et il reste $c - w_i$, soit $v_i + T[i-1][c - w_i]$.

On garde le meilleur des deux :

$$T[i][c] = \max\big(\ T[i-1][c],\ \ v_i + T[i-1][c - w_i]\ \big).$$

![](../figures/bd40791665eb4620.svg){ .tikz loading=lazy }  
**Table 2D :** chaque case de la ligne $i$ se calcule à partir de **deux cases de la ligne $i-1$** (celle juste au-dessus, et celle décalée de $w_i$ vers la gauche).

```python
def sac_a_dos(poids, valeurs, capacite):
    n = len(poids)
    # T[i][c] : meilleure valeur avec les i premiers objets, capacite c
    T = [[0] * (capacite + 1) for _ in range(n + 1)]   # INITIALISER : ligne 0 a 0
    for i in range(1, n + 1):                          # PARCOURIR : les objets
        for c in range(capacite + 1):                  # PARCOURIR : les capacites
            T[i][c] = T[i - 1][c]                      # METTRE A JOUR : on laisse l'objet i
            if poids[i - 1] <= c:                      # TESTER : peut-on le prendre ?
                avec = valeurs[i - 1] + T[i - 1][c - poids[i - 1]]
                if avec > T[i][c]:                     # TESTER : mieux en le prenant ?
                    T[i][c] = avec                     # METTRE A JOUR
    return T[n][capacite]                              # RENVOYER
```

<span class="routine">▷ Je prédis.</span> Que renvoie `sac_a_dos([2, 3, 4], [3, 4, 6], 5)` ?

??? verifie "Je vérifie"

    `7` : les objets de poids $2$ et $3$ ($3 + 4$). Prendre d’abord l’objet le plus précieux (valeur $6$, poids $4$) ne laisserait de place pour rien d’autre.

!!! remarque "Remarque"

    Le sac à dos « entier » (on prend un objet ou pas, jamais un morceau) n’a **pas** de bon algorithme glouton : c’est justement ce qui le rend intéressant. Sa version dynamique remplit une table de taille $n \times C$, donc en coût $O(n \times C)$ — bien mieux que d’essayer les $2^n$ sous-ensembles d’objets.

!!! curieux "Pour les curieux (facultatif) — Une nuance importante"

    Ce coût est polynomial en la **valeur** de $C$, mais pas en sa **taille**. Écrite en binaire avec $b$ bits, la capacité peut valoir jusqu’à $2^b$ : la table a alors de l’ordre de $n \times 2^b$ cases. Chaque bit ajouté à $C$ double la table : le coût est **exponentiel** en la taille de $C$. On parle de coût **pseudo-polynomial** : l’algorithme est excellent pour une capacité de quelques milliers, mais inutilisable pour une capacité de $30$ chiffres. On verra au chapitre *Calculabilité* pourquoi cette nuance compte.

!!! remarque "Remarque — Le coût en mémoire"

    La programmation dynamique gagne du temps en **dépensant de la mémoire** : la table de `fibo` a $n+1$ cases, celle du sac à dos $(n+1)\times(C+1)$. On peut souvent réduire cette mémoire en ne gardant que ce qui sert encore. Pour `fibo`, chaque case ne lit que les deux précédentes : **deux variables** suffisent (mémoire constante, voir le corrigé de l’exercice 5). Pour le sac à dos, chaque ligne ne lit que la ligne du dessus : **deux lignes** de $C+1$ cases suffisent si l’on ne veut que la meilleure valeur — mais on ne peut plus alors « remonter » la table pour retrouver les objets choisis.

<span id="cours-11-12" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[12](exercices.md#ex-11-12) et [13](exercices.md#ex-11-13)** (les chemins d’un robot, le sac à dos)

## Comparer deux mots : la plus longue sous-séquence commune

Dernier grand classique, très présent au bac et utilisé en vrai (correcteurs orthographiques, `diff` de deux fichiers, comparaison d’ADN). Une <span id="lex-plsc11" class="ancre"></span>**sous-séquence** d’un mot, c’est ce qu’il reste en *effaçant* des lettres sans changer l’ordre des autres. On cherche la plus longue sous-séquence commune (PLSC) à deux mots.

Notons $L[i][j]$ la longueur de la PLSC entre les $i$ premières lettres de $A$ et les $j$ premières de $B$. La récurrence compare les dernières lettres :

$$L[i][j] =
\begin{cases}
L[i-1][j-1] + 1 & \text{si } A[i-1] = B[j-1] \quad (\text{on garde la lettre})\\ 
\max\big(L[i-1][j],\ L[i][j-1]\big) & \text{sinon}.
\end{cases}$$

```python
def plsc(a, b):
    n, m = len(a), len(b)
    L = [[0] * (m + 1) for _ in range(n + 1)]             # INITIALISER : ligne et colonne 0 a 0
    for i in range(1, n + 1):                             # PARCOURIR
        for j in range(1, m + 1):                         # PARCOURIR
            if a[i - 1] == b[j - 1]:                      # TESTER : dernieres lettres egales ?
                L[i][j] = L[i - 1][j - 1] + 1             # METTRE A JOUR : on garde la lettre
            else:
                L[i][j] = max(L[i - 1][j], L[i][j - 1])   # METTRE A JOUR
    return L[n][m]                                        # RENVOYER
```

<span class="routine">▷ Je prédis.</span> Que renvoie `plsc("ABC", "CBA")` ?

??? verifie "Je vérifie"

    `1` : les trois lettres sont communes, mais dans l’ordre inverse ; on ne peut en garder qu’une en respectant l’ordre des deux mots.

![](../figures/74dbc77856ac5e76.svg){ .tikz loading=lazy }

table `L` pour `plsc("CHIEN", "NICHE")`

!!! exemple "Exemple"

    Pour `"CHIEN"` et `"NICHE"`, la plus longue sous-séquence commune est `"CHE"` (longueur $3$) : on retrouve C, H, E dans le même ordre dans les deux mots. La table $L$ a $6 \times 6$ cases ; on lit la réponse dans le coin en bas à droite, $L[5][5] = 3$. Dans la table ci-dessus, les cases **foncées** sont les lettres égales ($L[i-1][j-1]+1$) ; avec les cases **claires**, elles forment le chemin de remontée depuis $L[5][5]$, qui fait relire `C`, `H`, `E`.

<span id="cours-11-14" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[14](exercices.md#ex-11-14)** (comparer deux mots)

## Aller plus loin : la distance d’édition

La plus longue sous-séquence commune mesure une *ressemblance*. Sa cousine mesure une *différence*, et c’est peut-être l’algorithme dynamique le plus utilisé au monde : chaque fois que votre téléphone corrige « langaje » en « langage », chaque fois qu’un logiciel de bio-informatique aligne deux brins d’ADN, chaque fois qu’un `diff` compare deux versions d’un fichier, c’est elle qui travaille.

!!! definition "Définition 3 — Distance d’édition (ou de Levenshtein)"

    La <span id="lex-distanceedition11" class="ancre"></span>**distance d’édition** entre deux mots est le **nombre minimal d’opérations élémentaires** pour transformer le premier en le second, les trois opérations autorisées étant : **insérer** une lettre, **supprimer** une lettre, ou **substituer** une lettre par une autre.

Le raisonnement est le même que pour la plus longue sous-séquence commune : on compare les *dernières* lettres. Notons $D[i][j]$ la distance d’édition entre les $i$ premières lettres de $A$ et les $j$ premières de $B$.

- Transformer un mot en le mot vide coûte autant de **suppressions** que de lettres : $D[i][0] = i$. De même $D[0][j] = j$ (que des insertions).

- Si les dernières lettres sont **égales** ($A[i-1] = B[j-1]$), rien à payer sur ce caractère : $D[i][j] = D[i-1][j-1]$.

- Sinon, on choisit la **moins chère** des trois opérations, chacune ramenant à un sous-problème plus petit :

    $$D[i][j] = 1 + \min\big(\underbrace{D[i-1][j]}_{\text{supprimer}},\ \underbrace{D[i][j-1]}_{\text{insérer}},\ \underbrace{D[i-1][j-1]}_{\text{substituer}}\big).$$

```python
def distance(a, b):
    n, m = len(a), len(b)
    D = [[0] * (m + 1) for _ in range(n + 1)]   # INITIALISER
    for i in range(n + 1):
        D[i][0] = i                             # INITIALISER : a -> mot vide, i suppressions
    for j in range(m + 1):
        D[0][j] = j                             # INITIALISER : mot vide -> b, j insertions
    for i in range(1, n + 1):                   # PARCOURIR
        for j in range(1, m + 1):               # PARCOURIR
            if a[i - 1] == b[j - 1]:            # TESTER
                D[i][j] = D[i - 1][j - 1]       # METTRE A JOUR : lettres egales, rien a payer
            else:                               # METTRE A JOUR : la moins chere des trois operations
                D[i][j] = 1 + min(min(D[i - 1][j],      # suppression
                                      D[i][j - 1]),     # insertion
                                  D[i - 1][j - 1])      # substitution
    return D[n][m]                              # RENVOYER
```

<span class="routine">▷ Je prédis.</span> Que renvoient `distance("ECRAN", "ECRIN")` et `distance("ABC", "CBA")` ?

??? verifie "Je vérifie"

    `1` (une substitution, `A`$\to$`I`), puis `2` : on substitue la première et la dernière lettre, le `B` du milieu reste en place.

!!! exemple "Exemple"

    Passons de `"CHIEN"` à `"CHATS"`. On remplit la table $D$ ligne par ligne (la première ligne et la première colonne comptent les lettres) :

    |     |  ø  | `C` | `H` | `A` | `T` |  `S`  |
    |:---:|:---:|:---:|:---:|:---:|:---:|:-----:|
    |  ø  |  0  |  1  |  2  |  3  |  4  |   5   |
    | `C` |  1  |  0  |  1  |  2  |  3  |   4   |
    | `H` |  2  |  1  |  0  |  1  |  2  |   3   |
    | `I` |  3  |  2  |  1  |  1  |  2  |   3   |
    | `E` |  4  |  3  |  2  |  2  |  2  |   3   |
    | `N` |  5  |  4  |  3  |  3  |  3  | **3** |

    On lit la distance dans le coin en bas à droite : $D[5][5] = \textbf{3}$. C’est logique : on garde `CH`, puis on **substitue** `I`$\to$`A`, `E`$\to$`T`, `N`$\to$`S`, soit trois opérations.

En remontant la table (comme pour la plus longue sous-séquence commune), on peut même retrouver la *suite précise* des corrections : c’est exactement ce que fait un correcteur orthographique pour proposer les mots les plus « proches » de celui que vous avez tapé.

<span id="cours-11-15" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[15](exercices.md#ex-11-15)** (la distance d’édition)

## La méthode générale : reconnaître un problème dynamique

Tous ces exemples partagent la même ossature. C’est elle qu’il faut savoir repérer.

!!! regle "Règle 2 — La recette de la programmation dynamique"

    Un problème se résout par programmation dynamique quand il réunit **deux ingrédients** :

    1.  <span id="lex-recouvrement11" class="ancre"></span>**des sous-problèmes qui se recouvrent** : la solution fait appel plusieurs fois aux mêmes sous-calculs (sinon, mémoïser ne servirait à rien) ;

    2.  <span id="lex-sousstructure11" class="ancre"></span>**une sous-structure optimale** : la solution optimale du problème se construit à partir des solutions optimales de ses sous-problèmes.

    La démarche est alors toujours la même : **(a)** définir clairement ce que représente un sous-problème ; **(b)** écrire la **relation de récurrence** qui le relie à de plus petits ; **(c)** l’emballer soit en *mémoïsation*, soit en *tabulation*.

!!! remarque "Remarque"

    **Gloutons, diviser-pour-régner, programmation dynamique : ne pas confondre.** Le *glouton* fait un choix définitif à chaque étape (rapide, mais parfois faux). *Diviser pour régner* découpe en sous-problèmes **indépendants** (comme le tri fusion : les deux moitiés n’ont rien en commun). La *programmation dynamique* s’attaque au cas où les sous-problèmes **se chevauchent** : c’est précisément ce chevauchement qui rend la mémoire payante.

## Ouverture

La programmation dynamique découpe toujours en sous-problèmes, mais quand ils se répètent, elle **mémorise** leurs résultats : elle dépense de la **mémoire** pour gagner du **temps**.

- Au **bac**, on vous demandera surtout d’écrire une **relation de récurrence**, de compléter une version **mémoïsée** ou une version **tabulée** (remplissage d’un tableau), et de comparer avec un algorithme **glouton**.

## Un peu d’histoire : Bellman et un nom choisi pour tromper un ministre

La programmation dynamique est née dans les années 1950 sous la plume du mathématicien américain **Richard Bellman** (1920–1984), à la RAND Corporation. Le mot « programmation » n’a ici rien à voir avec le code : à l’époque, il signifie « planification », l’optimisation d’une suite de décisions (comme la *programmation linéaire*).

Et le mot « dynamique » ? Bellman a raconté, dans son autobiographie (1984), l’avoir choisi… par ruse. Selon son propre récit, le secrétaire à la Défense Charles Wilson, dont dépendaient les crédits de la recherche militaire, « avait une peur et une haine viscérales du mot *recherche* ». Pour faire accepter ses travaux de mathématiques, Bellman cherchait un nom qui sonne concret, impossible à critiquer : « dynamique » avait une allure décidée, positive, et « il était impossible d’employer ce mot dans un sens péjoratif ». La discipline la plus élégante de l’algorithmique devrait donc son nom à une opération de camouflage administratif ! (Les historiens relèvent que Wilson n’est en poste qu’à partir de 1953, alors que Bellman situe l’épisode vers 1950 : racontée trente ans plus tard, l’anecdote est sans doute un peu arrangée.)

Derrière l’anecdote, une idée profonde : le **principe d’optimalité** de Bellman — *une politique optimale est faite de sous-décisions elles-mêmes optimales* — est exactement la « sous-structure optimale » de notre recette. On la retrouve aujourd’hui partout : dans les GPS, la reconnaissance vocale, l’alignement de séquences d’ADN, et jusque dans l’apprentissage par renforcement des IA qui jouent aux échecs ou au go.

!!! curieux "Pour les curieux (facultatif) — Liens avec d’autres chapitres"

    - **Ce qu’il réutilise :** la *Récursivité* (Fibonacci naïf, exponentiel) et *Diviser pour régner*, prolongé quand les sous-problèmes se recouvrent : la **mémoïsation** dépense de la mémoire pour gagner du temps.

    - **Un écho :** le rendu de monnaie, résolu en glouton dans *Les algorithmes gloutons* (Première), trouve ici sa version toujours optimale.

    - **Pour aller plus loin :** la *Recherche textuelle* reprendra l’idée « mémoire contre temps » pour chercher un motif exact.

## Bilan — la carte mémoire

| **Notion** | **À retenir** |
|:---|:---|
| Idée centrale | ne **jamais recalculer** deux fois le même sous-problème |
| Quand l’utiliser | sous-problèmes qui **se recouvrent** + sous-structure optimale |
| Mémoïsation | récursivité + **dictionnaire**, de haut en bas (*top-down*) |
| Tabulation | boucle + **tableau**, de bas en haut (*bottom-up*) |
| Étape clé | écrire la **relation de récurrence** avant de coder |
| Gain typique | de l’**exponentiel** au **linéaire** (Fibonacci : $2^n \to n$) |
| Rendu de monnaie | $R(s) = 1 + \min_{p \leq s} R(s-p)$ ; le glouton peut se tromper |
| Sac à dos | table 2D $T[i][c]$ : prendre ou laisser l’objet $i$ |
| Mots | PLSC (ressemblance) et distance d’édition (différence), tables 2D |
| Ne pas confondre | glouton (choix définitif) / diviser-pour-régner (sous-pb **indépendants**) |

!!! situation "Retour à la situation de départ"

    1.  Oui : en **mémoïsant** la fonction (un dictionnaire note chaque résultat) ou en **tabulant** (une boucle remplit un tableau des petits cas vers le grand), chaque $F_k$ n’est calculé qu’une fois : le coût passe d’exponentiel à **linéaire** (§ I à IV).

    2.  Non : le glouton prend $4+1+1$, soit trois pièces, alors que $3+3$ suffit. La relation de récurrence $R(s) = 1 + \min_{p \leq s} R(s-p)$, mémoïsée ou tabulée, donne à coup sûr le minimum (§ V).

    3.  Non : c’est le problème du **sac à dos**. Une table à deux dimensions $T[i][c]$, remplie en choisissant pour chaque objet de le laisser ou de le prendre, donne la meilleure valeur en $n \times C$ étapes au lieu des $2^n$ combinaisons (§ VI).

## Erreurs fréquentes

- **Croire qu’une fonction récursive suffit.** Sans mémo ni table, Fibonacci naïf est exponentiel : c’est *juste* mais inutilisable. *Le réflexe :* dès qu’on voit les mêmes appels revenir, on mémoïse.

- **Oublier le cas de base.** `R(0)=0`, `table[0]`, `L[0][j]=0`… sans lui, la récurrence tourne dans le vide.

- **Se tromper de sens en tabulant.** On ne peut remplir `table[s]` que si les cases dont il dépend (`table[s-p]`) sont **déjà** calculées : la boucle doit aller du petit vers le grand.

- **Confondre décalage d’indices.** Avec les $i$ premiers objets, l’objet numéro $i$ est `poids[i-1]` en Python (les listes commencent à $0$). Source d’erreurs dans le sac à dos et la PLSC.

- **Prendre le glouton pour la programmation dynamique.** Le glouton fait *un* choix ; la programmation dynamique les **compare tous** via la récurrence.

## Savoir-faire à maîtriser

*À la fin du chapitre, je sais…*

- **expliquer** pourquoi une récursivité naïve peut être exponentielle (arbre des appels) $\to$ ex. [1](exercices.md#ex-11-1) ;

- **mémoïser** une fonction récursive à l’aide d’un dictionnaire (*top-down*) $\to$ ex. [2](exercices.md#ex-11-2), [3](exercices.md#ex-11-3) ;

- **tabuler** un problème en remplissant un tableau du plus petit cas au plus grand (*bottom-up*) $\to$ ex. [5](exercices.md#ex-11-5), [6](exercices.md#ex-11-6), [7](exercices.md#ex-11-7) ;

- **écrire une relation de récurrence** et l’implémenter des deux façons $\to$ ex. [3](exercices.md#ex-11-3), [10](exercices.md#ex-11-10), [12](exercices.md#ex-11-12) ;

- **dérouler à la main** le remplissage d’une table (rendu de monnaie, pyramide, sac à dos) $\to$ ex. [4](exercices.md#ex-11-4), [7](exercices.md#ex-11-7), [9](exercices.md#ex-11-9), [13](exercices.md#ex-11-13) ;

- **reconnaître** les deux ingrédients (recouvrement + sous-structure optimale) et distinguer du glouton et de diviser-pour-régner $\to$ ex. [9](exercices.md#ex-11-9), [19](exercices.md#ex-11-19).

## Vers le Grand Oral

- **Comment retenir ses calculs peut faire passer un algorithme de plusieurs siècles à une fraction de seconde ?** *(Fibonacci naïf vs mémoïsé ; l’arbre des appels ; l’exponentiel contre le linéaire.)*

- **Pourquoi rendre la monnaie n’est-il pas si simple qu’il y paraît ?** *(glouton non optimal sur $\{1,3,4\}$ ; la récurrence du rendu ; l’optimalité garantie.)*

- **Comment un logiciel compare-t-il deux textes, ou deux brins d’ADN ?** *(plus longue sous-séquence commune ; la table $L$ ; applications au `diff` et à la bio-informatique.)*

- **Comment un téléphone devine-t-il le mot que vous vouliez écrire ?** *(distance d’édition de Levenshtein ; les trois opérations ; la table des corrections minimales.)*

- **Une même idée, deux mises en œuvre : top-down ou bottom-up, comment choisir ?** *(mémoïsation vs tabulation ; récursivité et pile d’appels ; le rôle de la relation de récurrence.)*
