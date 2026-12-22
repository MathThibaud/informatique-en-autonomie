# Cours

<p class="sous-titre">Récursivité</p>

<span id="chap-01" class="ancre"></span>

<div class="tete-chapitre" markdown>

Programme (BO)
:   *« Écrire un programme récursif. Analyser le fonctionnement d’un programme récursif. Des exemples relevant de domaines variés sont à privilégier. »* La récursivité irrigue toute la fin de l’année : arbres, « diviser pour régner », retour sur trace.

Prérequis
:   fonctions et paramètres, listes, chaînes de caractères, notion de coût. $\to$ rappels de 1re : bases de Python, listes, chaînes, parcours et coût

Objectifs
:   *savoir écrire* une fonction récursive (méthode) et *savoir l’analyser* (trace, pile, terminaison, coût).

</div>

!!! situation "Situation de départ"

    1.  Quand une fonction en appelle une autre, qui en appelle encore une autre, comment l’ordinateur sait-il ensuite où reprendre ?

    2.  Une poupée russe contient une poupée plus petite, qui en contient une plus petite… Peut-on résoudre un problème en le ramenant au *même* problème en plus petit ? Comment être sûr que cela s’arrête ?

    3.  Pourquoi un programme de quelques lignes peut-il mettre plusieurs dizaines de secondes à calculer le 40<sup>e</sup> terme d’une suite ?

## Une fonction peut en appeler une autre

Une fonction peut en appeler une *autre*. Dans le programme ci-dessous, l’appel `fctB()` affiche `Debut fctB`, puis `fctA` (tout l’affichage de `fctA`), puis `Fin fctB` :

```python
def fctA():
    print("fctA")

def fctB():
    print("Debut fctB")
    fctA()
    print("Fin fctB")
```

La chose essentielle à observer : l’exécution de `fctB` est **interrompue** pendant celle de `fctA`, puis **reprend exactement où elle s’était arrêtée**. Pour gérer cela, le système utilise une **pile d’exécution** (la pile, comme structure de données, sera étudiée pour elle-même au chapitre 3).

!!! definition "Définition 1 — Pile d’exécution"

    <span id="lex-pileexecution01" class="ancre"></span>La *pile d’exécution* enregistre les fonctions en cours d’exécution. Les appels « s’empilent » les uns sur les autres. La fonction située **au sommet** est celle qui s’exécute ; toutes celles « en dessous » sont **en pause**. Quand une fonction se termine, elle est **dépilée**, et l’exécution reprend dans celle qui est désormais au sommet.

![](../figures/b4e9b16f2a771e95.svg){ .tikz loading=lazy }

La pile ne retient pas seulement « quelle fonction » : elle conserve aussi **où reprendre** (la prochaine instruction) et la **valeur des variables locales**. Ainsi, si `fctA` et `fctB` utilisent chacune une variable `i`, ces deux variables portent le même nom mais sont **indépendantes** : chaque appel possède ses propres variables.

<span class="retouract">↺ Retour sur l'activité.</span> Le tas de post-it de l’activité était exactement la pile d’exécution : le post-it du dessus est l’appel en cours, ceux du dessous sont en pause, et chacun indiquait la ligne où reprendre. Le `i` de `fctB` et celui de `fctA` étaient bien deux variables distinctes, une par post-it.

!!! remarque "Remarque"

    Rien n’interdit qu’une fonction s’appelle... **elle-même**. C’est tout l’objet de ce chapitre.

## Une fonction qui s’appelle elle-même

!!! definition "Définition 2 — Fonction récursive"

    Une fonction est dite <span id="lex-recursive01" class="ancre"></span>**récursive** lorsqu’elle s’appelle elle-même dans son propre corps.

Une fonction qui s’appelle elle-même *sans condition* ne s’arrête jamais : chaque appel empile un nouvel appel, **sans jamais rien dépiler**, et la pile grandit jusqu’à ce que Python s’arrête sur une erreur :

```text
RecursionError: maximum recursion depth exceeded
```

Pour éviter cela, il faut une **condition d’arrêt**.

!!! regle "Règle 1 — La règle d’or"

    Toute fonction récursive **doit** contenir une **condition d’arrêt** (aussi appelée **cas de base**) : un cas simple, traité *sans* appel récursif, qui met fin à l’enchaînement des appels. Sans elle, la récursion ne s’arrête jamais.

!!! definition "Définition 3 — Condition d’arrêt et cas récursif"

    - la <span id="lex-conditionarret01" class="ancre"></span>**condition d’arrêt** (ou **cas de base**) : le ou les cas où l’on sait répondre *directement* (`if n == 0 : return ...`) ;

    - le <span id="lex-casrecursif01" class="ancre"></span>**cas récursif** : les autres cas, où la fonction s’appelle elle-même sur un problème **plus petit**, qui se rapproche de la condition d’arrêt.

<span class="retouract">↺ Retour sur l'activité.</span> La plus petite poupée russe, qui ne s’ouvre pas, était la condition d’arrêt de `ouvrir` (le test `if n > 1`). Sans elle, le « miroir sans fin » posait des post-it sans jamais en retirer : c’est le <span id="lex-pyrecursionerror01" class="ancre"></span>`RecursionError`.

!!! encadre "Méthode — Les étiquettes d’étapes"

    Comme en 1re, un commentaire en **majuscules** nomme le **rôle** d’une ligne, avec toujours les mêmes mots : `INITIALISER`, `PARCOURIR`, `TESTER`, `METTRE A JOUR`, `RENVOYER`, `VERIFIER`. La récursivité en ajoute deux : `CAS DE BASE` (la condition d’arrêt, traitée sans appel) et `APPEL RECURSIF` (le même problème, en plus petit) ; et, quand on se sert du résultat de l’appel pour construire la réponse, `COMBINER` (dans `return n * fact(n - 1)`, l’appel et la multiplication par `n` tiennent sur la même ligne).

    Avant de coder, on écrit encore, comme en 1re, **trois appels attendus**, en `assert` ou en doctest : un cas **normal**, un cas **limite** (pour une fonction récursive, c’est souvent le cas de base) et un cas **piège**. Pour la factorielle de la section suivante :

    ```python
    assert fact(4) == 24    # cas normal
    assert fact(0) == 1     # cas limite : le cas de base
    assert fact(1) == 1     # cas piege : 1 et non 0, par un appel recursif
    ```

!!! exemple "Exemple — Prévoyez l’affichage, puis vérifiez à la machine"

    <span class="routine">▷ Je prédis.</span> Qu’affiche `compte(3)` ? Cacher la correction, prévoir, puis vérifier.

    ```python
    def compte(n):
        if n > 0:
            compte(n - 1)      # APPEL RECURSIF
            print(n)           # execute au retour de l'appel
        # CAS DE BASE : n == 0, on ne fait rien

    compte(3)
    ```

    ??? corrige "Correction"

        Suivons les appels, puis les « dépilements » :

        - `compte(3)` : $3>0$ $\rightarrow$ appelle `compte(2)` (le `print` attendra !)

        - `compte(2)` : $2>0$ $\rightarrow$ appelle `compte(1)`

        - `compte(1)` : $1>0$ $\rightarrow$ appelle `compte(0)`

        - `compte(0)` : condition d’arrêt, **on dépile** $\rightarrow$ retour dans `compte(1)` : affiche `1`

        - on dépile $\rightarrow$ `compte(2)` : affiche `2`

        - on dépile $\rightarrow$ `compte(3)` : affiche `3`

        L’affichage est donc `1 2 3`. C’est contre-intuitif : le `print(n)` est *écrit après* l’appel récursif, il ne s’exécute donc qu’**au retour**, dans l’ordre inverse des appels.

![](../figures/c0247d7ef263dd69.svg){ .tikz loading=lazy }

!!! regle "Règle 2 — Avant ou après l’appel ?"

    Le code placé **avant** l’appel récursif s’exécute « à la descente » (dans l’ordre des appels) ; le code placé **après** s’exécute « à la remontée » (dans l’ordre inverse). Déplacer une ligne d’un côté à l’autre change complètement le résultat.

<span class="retouract">↺ Retour sur l'activité.</span> Dans les poupées russes, « J’ouvre la poupee » était écrit avant l’appel et s’affichait à la descente (3, 2, 1), « Je referme la poupee » était écrit après et s’affichait à la remontée (1, 2, 3).

<span id="cours-01-1" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[1](exercices.md#ex-01-1) à [4](exercices.md#ex-01-4)** (comprendre et analyser une récursion)

## Écrire une fonction récursive : une méthode

La récursivité prolonge une idée mathématique bien connue : le **raisonnement par récurrence**, où l’on définit un terme à partir du ou des précédents.

!!! regle "Règle 3 — Les trois questions"

    Pour écrire une fonction récursive, on se pose toujours :

    1.  **Quelle est la condition d’arrêt ?** (le cas de base : le cas le plus simple, réponse immédiate)

    2.  **Comment se rapprocher de la condition d’arrêt ?** (l’appel récursif porte sur un problème *strictement plus petit*)

    3.  **Comment combiner** le résultat de l’appel récursif pour obtenir la réponse ?

### Exemple fil rouge : la factorielle

En mathématiques, $n! = n \times (n-1) \times \dots \times 2 \times 1$, avec par convention $0! = 1$. On remarque que $n! = n \times (n-1)!$. Cette définition *est déjà récursive* :

- condition d’arrêt : $0! = 1$ ;

- cas récursif : $n! = n \times (n-1)!$.

```python
def fact(n):
    if n == 0:                   # CAS DE BASE (question 1)
        return 1
    else:
        return n * fact(n - 1)   # APPEL RECURSIF (2), COMBINER : x n (3)
```

<span class="routine">▷ Je prédis.</span> Que renvoie `fact(4)` ? Combien d’appels de `fact` s’empilent ?

??? verifie "Je vérifie"

    `24` ; **cinq** appels, de `fact(4)` jusqu’au cas de base `fact(0)` (schéma ci-dessous).

La fonction **recopie mot pour mot** la définition mathématique : c’est la grande force de la récursivité.

![](../figures/5e37e0307efedeb7.svg){ .tikz loading=lazy }

### Des exemples de domaines variés

Le programme demande explicitement des exemples *variés*. En voici quatre, tous bâtis sur les trois mêmes questions.

!!! exemple "Exemple — Somme des entiers de $1$ à $n$"

    ```python
    def somme(n):
        if n == 0:                   # CAS DE BASE
            return 0
        else:
            return n + somme(n - 1)  # APPEL RECURSIF, COMBINER : + n
    ```

    Condition d’arrêt : `somme(0) = 0`. Cas récursif : `somme(n) = n + somme(n-1)`.

    <span class="routine">▷ Je prédis.</span> Que renvoient `somme(4)` et `somme(-1)` ?

    ??? verifie "Je vérifie"

        `10` ; `somme(-1)` ne s’arrête pas : `n` vaut `-2`, `-3`… sans jamais atteindre `0`, d’où un `RecursionError`. Le cas de base doit être *atteint* (voir la terminaison, plus bas).

!!! exemple "Exemple — Somme des éléments d’une liste — récursion « sur les données »"

    Ici, « plus petit » signifie **une liste plus courte**.

    ```python
    def somme_liste(tab):
        if tab == []:                              # CAS DE BASE : liste vide
            return 0
        else:
            return tab[0] + somme_liste(tab[1:])   # APPEL RECURSIF, COMBINER
    ```

    <span class="routine">▷ Je prédis.</span> Que renvoie `somme_liste([4, -1, 2])` ? Combien d’appels ?

    ??? verifie "Je vérifie"

        `5`, en **quatre** appels : sur `[4, -1, 2]`, `[-1, 2]`, `[2]`, puis `[]` (le cas de base).

    Cette version est correcte, mais la tranche `tab[1:]` a un coût caché : on l’améliorera plus bas, dans la partie sur le coût.

!!! exemple "Exemple — Puissance $x^n$"

    ```python
    def puissance(x, n):
        if n == 0:                          # CAS DE BASE
            return 1
        else:
            return x * puissance(x, n - 1)  # APPEL RECURSIF, COMBINER : fois x
    ```

    <span class="routine">▷ Je prédis.</span> Que renvoient `puissance(-2, 3)` et `puissance(0, 0)` ?

    ??? verifie "Je vérifie"

        `-8` ; puis `1` : on tombe directement sur le cas de base, quel que soit `x`.

!!! exemple "Exemple — La légende de l’échiquier"

    Sur la $1^{\text{re}}$ case, on pose $1$ grain de riz ; sur chaque case suivante, on *double*. Combien de grains sur la case $n$ ?

    ```python
    def grains(case):
        if case == 1:                      # CAS DE BASE : premiere case
            return 1
        else:
            return 2 * grains(case - 1)    # APPEL RECURSIF, COMBINER : on double
    ```

    Un problème « de la vie courante » qui donne pourtant une croissance vertigineuse : `grains(64)` dépasse $9 \times 10^{18}$.

!!! exemple "Exemple — La suite de Fibonacci"

    La suite de **Fibonacci** est définie par $u_0 = 0$, $u_1 = 1$ et $u_n = u_{n-1} + u_{n-2}$. Écrire une fonction récursive `fib(n)` qui renvoie $u_n$.

    ??? corrige "Correction"

        Il y a ici **deux** conditions d’arrêt ($n=0$ et $n=1$) et **deux** appels récursifs :

        ```python
        def fib(n):
            if n == 0:                          # CAS DE BASE (1er)
                return 0
            elif n == 1:                        # CAS DE BASE (2e)
                return 1
            else:
                return fib(n - 1) + fib(n - 2)  # APPEL RECURSIF x 2, COMBINER
        ```

        <span class="routine">▷ Je prédis.</span> Que renvoie `fib(6)` ?

        On obtient `0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55` pour `n` allant de 0 à 10.

### Un outil Python : le paramètre par défaut

Une fonction récursive a souvent besoin d’un paramètre **de plus** que ce que l’utilisateur veut fournir : un <span id="lex-accumulateur01" class="ancre"></span>**accumulateur**, qui transporte d’un appel à l’autre le résultat en cours de construction. Python permet de donner à ce paramètre une <span id="lex-pydefaut01" class="ancre"></span>**valeur par défaut**, écrite dans l’en-tête avec `=` : elle est utilisée quand l’appel ne fournit pas ce paramètre.

```python
def somme_acc(n, total=0):
    """Renvoie total + 1 + 2 + ... + n."""
    if n == 0:                               # CAS DE BASE
        return total
    else:
        return somme_acc(n - 1, total + n)   # APPEL RECURSIF
```

L’utilisateur appelle `somme_acc(4)`, qui renvoie `10` : `total` vaut alors `0`, sans qu’il ait à le savoir. Les appels récursifs, eux, fournissent `total` : `somme_acc(3, 4)`, puis `somme_acc(2, 7)`, etc. Les paramètres qui ont une valeur par défaut s’écrivent **après** les autres.

<span class="routine">▷ Je prédis.</span> Que renvoie `somme_acc(2, 10)` ?

??? verifie "Je vérifie"

    `13`, soit `10 + 2 + 1` : quand l’appel fournit `total`, la valeur par défaut n’est pas utilisée.

!!! regle "Règle 4 — Piège : une valeur par défaut modifiable"

    La valeur par défaut est créée **une seule fois**, quand Python lit le `def`, et non à chaque appel. Pour un nombre ou une chaîne, qu’on ne modifie jamais, c’est sans danger. Pour une **liste**, c’est un piège : la même liste sert à tous les appels qui ne la fournissent pas.

    ```python
    def a_rebours(n, vus=[]):             # A EVITER
        """Renvoie la liste [n, n - 1, ..., 1]."""
        if n == 0:                        # CAS DE BASE
            return vus
        else:
            vus.append(n)                 # METTRE A JOUR
            return a_rebours(n - 1, vus)  # APPEL RECURSIF
    ```

    <span class="routine">▷ Je prédis.</span> Que renvoient `a_rebours(3)`, puis l’appel suivant `a_rebours(2)` ?

    `a_rebours(3)` renvoie bien `[3, 2, 1]`, mais l’appel suivant `a_rebours(2)` renvoie `[3, 2, 1, 2, 1]` : la liste a gardé le résultat du premier appel. La bonne pratique : mettre `None` par défaut, et créer une liste neuve dans la fonction.

    ```python
    def a_rebours(n, vus=None):
        """Renvoie la liste [n, n - 1, ..., 1]."""
        if vus is None:
            vus = []                      # INITIALISER : liste neuve a chaque appel de l'utilisateur
        if n == 0:                        # CAS DE BASE
            return vus
        else:
            vus.append(n)                 # METTRE A JOUR
            return a_rebours(n - 1, vus)  # APPEL RECURSIF
    ```

    Cette fois, `a_rebours(2)` renvoie `[2, 1]`. On retrouvera ce schéma au chapitre *Graphes*, dans le parcours en profondeur récursif.

<span id="cours-01-5" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[5](exercices.md#ex-01-5) à [23](exercices.md#ex-01-23)** (écrire des fonctions récursives : nombres, chaînes, listes, dénombrement)

## Analyser une fonction récursive

Savoir écrire ne suffit pas : le programme demande de **savoir analyser**. Trois questions reviennent : *est-ce que ça s’arrête ?*, *est-ce que c’est juste ?*, *combien ça coûte ?*

### La terminaison

<span id="lex-terminaison01" class="ancre"></span>

!!! definition "Définition 4 — Variant"

    Un <span id="lex-variant01" class="ancre"></span>**variant** est une quantité entière **positive** qui **décroît strictement** à chaque appel récursif. S’il en existe un, la suite d’appels ne peut pas être infinie : elle atteint forcément la condition d’arrêt.

!!! propriete "Propriété 1 — Terminaison de somme"

    Pour tout entier $n \geqslant 0$, l’appel `somme(n)` (défini plus haut) se termine.

!!! demonstration "Démonstration"

    Prenons pour **variant** l’entier $n$ passé en paramètre, et montrons qu’il remplit les trois conditions.

    - **Il est positif.** On appelle `somme` au départ avec $n \geqslant 0$ ; comme on ne fait un appel récursif que dans le cas $n \neq 0$ (donc $n \geqslant 1$), l’appel suivant se fait avec $n-1 \geqslant 0$. Le paramètre reste donc toujours $\geqslant 0$.

    - **Il décroît strictement.** Le seul appel récursif est `somme(n-1)` : à chaque étape, le paramètre diminue exactement de $1$, donc $n-1 \lt  n$.

    - **Il atteint la condition d’arrêt.** Une suite d’entiers positifs qui décroît strictement ne peut pas être infinie. Partant de $n$, après exactement $n$ appels on obtient le paramètre $0$ : c’est la **condition d’arrêt**, qui renvoie $0$ *sans* appel récursif et arrête la descente.

    La suite des appels est donc finie : l’appel `somme(n)` se termine.

!!! encadre "Au bac — justifier la terminaison"

    On retrouve exactement le raisonnement attendu au bac : *« décrire ce qui garantit la terminaison de la fonction récursive »* (sujet Métropole 2025, jour 2 : la longueur du tableau traité diminue à chaque appel). Attention aussi à la condition d’arrêt mal choisie : `fact` écrite avec `if n == 1` au lieu de `if n == 0` *boucle* sur `fact(-1)`, `fact(-2)`… si on l’appelle sur `fact(0)`. La condition d’arrêt doit être **réellement atteinte** par le variant.

### Le coût : l’exemple frappant de Fibonacci

La fonction `fib` écrite plus haut est correcte, mais **terriblement lente**. La raison : chaque appel déclenche **deux** appels, et les mêmes calculs sont refaits un très grand nombre de fois. Dessinons l’<span id="lex-arbreappels01" class="ancre"></span>**arbre des appels** de `fib(5)` :

![](../figures/6898a450a569bdf0.svg){ .tikz loading=lazy }

On voit que `fib(2)` est recalculé **trois** fois, `fib(3)` deux fois… Le nombre d’appels est multiplié par environ $1{,}6$ quand $n$ augmente de $1$ (il fait plus que **doubler** quand $n$ augmente de $2$) : le coût est **exponentiel**.

!!! remarque "Remarque"

    Concrètement : `fib(40)` demande plus de $330$ millions d’appels ($331\,160\,281$ exactement) et met plusieurs *dizaines de secondes*, là où une version itérative (avec une boucle) répond en quelques *microsecondes*. Retenez cet ordre de grandeur : une fonction récursive peut être élégante **et** inutilisable.

Une manière efficace de calculer $u_n$ malgré tout sera étudiée dans le chapitre de **programmation dynamique** (chapitre 11).

### Un coût caché : recopier la liste à chaque appel

La fonction `somme_liste` écrite plus haut est **correcte** et facile à lire. Mais la tranche `tab[1:]` fabrique une **nouvelle liste** : à chaque appel, Python recopie tous les éléments sauf le premier. Pour une liste de $n$ éléments, cela fait en tout

$$(n-1) + (n-2) + \dots + 1 + 0 = \frac{n(n-1)}{2} \text{ copies.}$$

Le coût est **quadratique**, alors que $n$ additions suffisent.

**La bonne technique :** garder la **même** liste, et faire avancer un **indice**, qui vaut `0` par défaut.

```python
def somme_liste(tab, i=0):
    """Renvoie la somme des elements de tab a partir de l'indice i."""
    if i == len(tab):                             # CAS DE BASE : plus rien a additionner
        return 0
    else:
        return tab[i] + somme_liste(tab, i + 1)   # APPEL RECURSIF, COMBINER
```

L’utilisateur appelle toujours `somme_liste([4, -1, 2])`. Rien n’est recopié : le coût devient **linéaire**. Le variant est maintenant `len(tab) - i`, le nombre d’éléments qui restent à additionner.

<span class="routine">▷ Je prédis.</span> Pour une liste de `900` éléments, combien d’éléments la version avec `tab[1:]` recopie-t-elle ? Et la version avec l’indice ?

??? verifie "Je vérifie"

    $\frac{900 \times 899}{2} = 404\,550$, contre **aucun**. Si la liste est deux fois plus longue, la première version met environ quatre fois plus de temps, la seconde deux fois plus.

!!! remarque "Remarque"

    Il en va de même pour une chaîne : `s[1:]` et `s[1:-1]` la recopient. Une tranche n’est pourtant pas toujours un défaut : dans le tri fusion (chapitre 7), la liste sera coupée **en deux** à chaque appel, il y aura donc peu de niveaux d’appels, et les tranches n’augmenteront pas l’ordre de grandeur du coût.

## Récursif ou itératif ?

Toute fonction récursive peut se réécrire de façon **itérative** (avec des boucles), et réciproquement. Le choix se fait selon la **lisibilité** et le **coût**.

!!! exemple "Exemple — Un grand classique du bac : le palindrome"

    Écrire une fonction qui teste si une chaîne est un palindrome (mot lu pareil dans les deux sens, comme « radar »), d’abord en récursif, puis en itératif.

    ??? corrige "Correction"

        **Version récursive** (on « épluche » la chaîne par les deux bouts) :

        ```python
        def tester_palindrome(chaine):
            if len(chaine) < 2:              # CAS DE BASE : 0 ou 1 caractere
                return True
            elif chaine[0] != chaine[-1]:    # TESTER : bords differents
                return False                 # RENVOYER : pas un palindrome
            else:
                return tester_palindrome(chaine[1:-1])   # APPEL RECURSIF : sans les bords
        ```

        **Version itérative** (deux indices qui se rapprochent) :

        ```python
        def est_palindrome(chaine):
            i = 0                            # INITIALISER : indice de gauche
            j = len(chaine) - 1              # INITIALISER : indice de droite
            while i < j:                     # PARCOURIR
                if chaine[i] != chaine[j]:   # TESTER
                    return False             # RENVOYER
                i = i + 1                    # METTRE A JOUR
                j = j - 1                    # METTRE A JOUR
            return True                      # RENVOYER
        ```

        Les deux renvoient `True` pour `"radar"` et `False` pour `"rader"`.

        <span class="routine">▷ Je prédis.</span> Que renvoient-elles pour `"abca"` ? Et pour la chaîne vide `""` ?

        ??? verifie "Je vérifie"

            `False` : les bords `a` sont égaux, mais pas `b` et `c`. Puis `True` : la chaîne vide est le cas de base de la version récursive, et la boucle de la version itérative ne fait aucun tour.

|  | **Récursif** | **Itératif** |
|:---|:---|:---|
| Lisibilité | colle à la définition « les deux bords + le reste » | suit un balayage classique |
| Mémoire | empile un appel par caractère | un seul cadre, deux indices |
| Terminaison | la chaîne raccourcit (variant) | `j - i` décroît |

!!! encadre "Au bac — les limites d’une fonction"

    Le bac aime aussi les **limites** : `tester_palindrome(53235)` *échoue*, car `len` ne s’applique pas à un entier. Une fonction n’est correcte que pour le **type de données** qu’elle attend.

!!! regle "Règle 5 — Comment choisir ?"

    - la version **récursive** gagne quand le problème est *lui-même récursif* (arbres, fractales, diviser pour régner) : le code est alors bien plus court et clair ;

    - la version **itérative** gagne quand la récursion coûterait cher en appels répétés (Fibonacci naïf) ou en profondeur de pile.

<span id="cours-01-24" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[24](exercices.md#ex-01-24)** (récursif ou itératif ?)

## La récursivité dans les dessins (Turtle)

La récursivité produit naturellement les **fractales** : des figures qui se répètent à toutes les échelles.

!!! exemple "Exemple — Testez, puis expliquez le rôle des paramètres longueur et n"

    ```python
    import turtle as t

    def koch(longueur, n):
        if n == 0:                 # CAS DE BASE : un simple segment
            t.forward(longueur)
        else:                      # APPEL RECURSIF x 4 : courbes 3 fois plus petites
            koch(longueur / 3, n - 1)
            t.left(60)
            koch(longueur / 3, n - 1)
            t.right(120)
            koch(longueur / 3, n - 1)
            t.left(60)
            koch(longueur / 3, n - 1)
    ```

    ??? corrige "Correction"

        `longueur` est la longueur du segment à tracer ; à chaque niveau, on la divise par 3 pour tracer quatre segments trois fois plus petits. `n` est le **niveau de détail** : pour `n = 0`, on trace un simple segment ; sinon, on remplace le segment par quatre courbes de niveau `n - 1`.

        ![](../figures/c362d572b81feb54.svg){ .tikz .tikz-inline loading=lazy }![](../figures/c04201b40d1fa9fe.svg){ .tikz .tikz-inline loading=lazy }![](../figures/1a27b66b612ee7ef.svg){ .tikz .tikz-inline loading=lazy }![](../figures/952d0daecbd9d44c.svg){ .tikz .tikz-inline loading=lazy }

        La courbe de Koch pour `n = 0, 1, 2, 3` : chaque segment est remplacé par quatre segments trois fois plus petits.

        Le paramètre `n` est ici le **variant** : il décroît d’un cran à chaque niveau et garantit l’arrêt lorsqu’il atteint la condition d’arrêt `n == 0`.

<span id="cours-01-25" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[25](exercices.md#ex-01-25) à [28](exercices.md#ex-01-28)** (dessins récursifs en Turtle)

!!! curieux "Pour les curieux (facultatif) — Un peu d’histoire"

    En **1883**, le mathématicien français **Édouard Lucas** publie, sous le pseudonyme de « N. Claus de Siam » (anagramme de « Lucas d’Amiens »), le casse-tête des **tours de Hanoï** : déplacer une pile de disques d’un piquet à un autre, un disque à la fois, sans jamais poser un disque sur un plus petit. La solution est récursive par nature : pour déplacer $n$ disques, on déplace les $n-1$ du dessus sur le piquet intermédiaire, puis le grand disque, puis à nouveau les $n-1$ disques par-dessus — soit $2^n-1$ déplacements. La récursivité n’entre dans les langages de programmation qu’en **1958–1960**, avec **Lisp**, créé par **John McCarthy** (qui a aussi forgé l’expression « intelligence artificielle ») : en Lisp, presque tout s’écrit par des fonctions récursives. Algol 60 l’adopte aussitôt, puis presque tous les langages, dont Python.

    ![](../img/01_hist_hanoi_lucas.jpg){ .photo loading=lazy style="width:131px" }  
    Les tours de Hanoï (É. Lucas, 1883)

    ![](../img/01_hist_mccarthy.jpg){ .photo loading=lazy style="width:100%" }  
    John McCarthy en 2006

!!! encadre "Au bac — on vous demandera surtout de…"

    - **justifier** qu’une fonction est récursive, et pourquoi elle **se termine** (variant) ;

    - **dérouler** une trace d’exécution / compter les appels ;

    - **compléter** l’appel récursif dans une fonction donnée ;

    - comparer une version **récursive** et une version **itérative**.

!!! curieux "Pour les curieux (facultatif) — Liens avec d’autres chapitres"

    - **Ce qu’il réutilise :** les fonctions, les listes et les chaînes, vues dans *Les types construits* (Première), et le raisonnement par récurrence des mathématiques.

    - **Ce qui en découle :** la pile d’exécution deviendra la structure de **pile** (*Structures linéaires : piles, files, listes chaînées*) ; vous écrirez récursivement les algorithmes sur les *Arbres*, le tri fusion de *Diviser pour régner* et le parcours en profondeur des *Graphes*.

    - **Pour aller plus loin :** la *Programmation dynamique* évitera les appels répétés de Fibonacci ; et vous verrez en *Calculabilité et décidabilité* qu’aucun programme ne peut décider si *tout* programme s’arrête.

## Bilan — la carte mémoire

| **Notion** | **À retenir** |
|:---|:---|
| Fonction récursive | elle s’appelle elle-même |
| Condition d’arrêt (cas de base) | réponse immédiate, **obligatoire**, sinon pas d’arrêt |
| Cas récursif | appel sur un problème **strictement plus petit** |
| Pile d’exécution | empile un cadre par appel ; « au sommet » = en cours |
| Terminaison | assurée par un **variant** (entier $\geqslant 0$ qui décroît) |
| Coût | attention aux **appels répétés** (Fibonacci : exponentiel) |
| Récursif vs itératif | récursif = lisible sur les structures récursives |

!!! situation "Retour à la situation de départ"

    1.  Grâce à la **pile d’exécution** : chaque appel y est empilé avec l’endroit où reprendre et ses variables locales ; quand il se termine, on le dépile et l’on reprend dans la fonction du sommet (§ I).

    2.  Oui : c’est une **fonction récursive**, qui s’appelle sur un problème strictement plus petit (§ II et III). Elle s’arrête si sa **condition d’arrêt** est réellement atteinte, ce que l’on justifie par un **variant** (§ IV.A).

    3.  La fonction `fib` naïve fait deux appels à chaque étape et recalcule sans cesse les mêmes valeurs : plus de 330 millions d’appels pour `fib(40)`, un coût **exponentiel** (§ IV.B).

## Erreurs fréquentes

- **Oublier la condition d’arrêt.** La fonction s’appelle indéfiniment (`RecursionError : maximum recursion depth`). *Le réflexe :* écrire le **cas de base en premier**.

- **Une condition d’arrêt jamais atteinte.** L’appel récursif ne *rapproche* pas du cas de base (mauvais sens, argument qui ne décroît pas) : même effet qu’un oubli. *Le réflexe :* vérifier qu’un **variant** décroît strictement.

- **Oublier le `return` devant l’appel récursif.** Le résultat est calculé mais jamais renvoyé, la fonction renvoie `None`. *Le réflexe :* `return n * fact(n-1)`, et non `fact(n-1)` seul.

- **Ne pas combiner le résultat de l’appel.** On oublie l’opération qui relie le sous-problème au problème (le `n *`, le `+ 1`, la concaténation…).

- **Croire que « chaque appel repart de zéro ».** Les appels s’**empilent** ; chaque cadre possède ses **propres** variables locales. Dérouler la pile lève le doute.

- **La récursivité naïve qui recalcule.** `fib(n)` relance deux fois les mêmes calculs $\Rightarrow$ coût **exponentiel**. *Le réflexe :* repérer les **appels répétés** (on apprendra à les éviter au chapitre *Programmation dynamique*).

## Savoir-faire à maîtriser

*À la fin du chapitre, je sais…*

- identifier le **cas de base** et le **cas récursif** d’une fonction donnée $\to$ ex. [1](exercices.md#ex-01-1), [3](exercices.md#ex-01-3) ;

- écrire une fonction récursive sur les **entiers** (factorielle, somme, puissance, PGCD, produit par additions) $\to$ ex. [6](exercices.md#ex-01-6), [7](exercices.md#ex-01-7), [10](exercices.md#ex-01-10) ;

- écrire une fonction récursive sur une **chaîne** ou un **tableau** (compter, inverser, somme / maximum, recherche) $\to$ ex. [14](exercices.md#ex-01-14), [15](exercices.md#ex-01-15), [17](exercices.md#ex-01-17) ;

- **dérouler** la trace des appels (pile d’exécution) et donner le résultat $\to$ ex. [1](exercices.md#ex-01-1), [2](exercices.md#ex-01-2) ;

- **compter** le nombre d’appels effectués par une fonction récursive $\to$ ex. [4](exercices.md#ex-01-4), [33](exercices.md#ex-01-33) ;

- **justifier la terminaison** en exhibant un **variant** $\to$ ex. [2](exercices.md#ex-01-2), [33](exercices.md#ex-01-33) ;

- passer d’une version **récursive** à une version **itérative** (et inversement) $\to$ ex. [24](exercices.md#ex-01-24), [29](exercices.md#ex-01-29) ;

- reconnaître le **coût** d’une récursion et le piège des **appels répétés** $\to$ ex. [4](exercices.md#ex-01-4), [30](exercices.md#ex-01-30).

## Vers le Grand Oral

Quelques pistes de questions que ce chapitre permet de préparer (à étayer d’un exemple concret et, si possible, d’un schéma ou d’une petite démonstration) :

- **Une fonction qui s’appelle elle-même : comment peut-elle s’arrêter ?** *(cas de base, variant, pile d’appels ; plus largement, la terminaison d’un algorithme.)*

- **Récursif ou itératif : faut-il choisir ?** *(lisibilité contre coût mémoire de la pile ; le cas de Fibonacci, des appels répétés à la mémoïsation.)*

- **Où se cache la récursivité en dehors des mathématiques ?** *(fractales, arborescence de fichiers, tri fusion, retour sur trace du Sudoku, structure arborescente d’une page Web.)*

- **Quels sont les avantages et les limites du récursif en informatique ?** *(le catastrophique : Fibonacci naïf, exponentiel pour rien ; le nécessaire : les tours de Hanoï, coûteuses mais sans solution plus simple ; le génial : le tri fusion, $n\log_2 n$ au lieu de $n^2$.)*
