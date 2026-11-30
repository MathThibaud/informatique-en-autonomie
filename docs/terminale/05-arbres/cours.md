# Cours

<p class="sous-titre">Arbres</p>

<span id="chap-05" class="ancre"></span>

<div class="tete-chapitre" markdown>

Programme (BO)
:   *« Arbres : structures hiérarchiques. Arbres binaires : nœuds, racines, feuilles, sous-arbres gauches, sous-arbres droits. Identifier des situations nécessitant une structure de données arborescente. Évaluer quelques mesures des arbres binaires (taille, encadrement de la hauteur, etc.). »* *« Algorithmes sur les arbres binaires et sur les arbres binaires de recherche. Calculer la taille et la hauteur d’un arbre. Parcourir un arbre de différentes façons (ordres infixe, préfixe ou suffixe ; ordre en largeur d’abord). Rechercher une clé dans un arbre de recherche, insérer une clé. »*

Prérequis
:   la **récursivité** (indispensable ici !), les classes et objets (chapitre *Programmation objet*), les piles et les files, la recherche par dichotomie. (→ fiches de révision : ch. 1, ch. 2, ch. 3) $\to$ rappels de 1re : dichotomie

Objectifs
:   *reconnaître* une situation qui appelle un arbre ; *maîtriser* le vocabulaire ; *calculer* taille et hauteur ; *implémenter* un arbre binaire (de plusieurs façons) et le *parcourir* ; *comprendre* l’arbre binaire de recherche, y *rechercher* et y *insérer* une valeur.

</div>

!!! situation "Situation de départ"

    1.  Comment représenter dans un programme les dossiers d’un ordinateur, qui contiennent des fichiers et d’autres dossiers ? Pourquoi une simple liste de noms ne suffit-elle pas ?

    2.  Comment retrouver une valeur parmi un million en une vingtaine d’étapes, tout en pouvant en ajouter de nouvelles à tout moment ?

    3.  Pour afficher un arbre généalogique génération par génération, ou branche par branche, dans quel ordre faut-il visiter les personnes ?

## Pourquoi un arbre ? Des situations où rien d’autre ne convient

Depuis le début de l’année, vos structures étaient **linéaires** : listes, piles, files rangent les données « en ligne », les unes derrière les autres. Or beaucoup d’informations sont naturellement **hiérarchiques** : elles se ramifient. Une liste ne sait pas exprimer cela.

!!! exemple "Exemple — Quatre situations où l’arbre s’impose"

    - **L’arborescence des fichiers.** Un dossier contient des fichiers *et* d’autres dossiers, qui contiennent à leur tour… Impossible de représenter fidèlement cette imbrication avec une simple liste de noms : on perdrait « qui est dans qui ».

    - **Un arbre de décision** (diagnostic médical, identification d’une plante, un « akinator ») : chaque question mène, selon la réponse, à une nouvelle question ou à une conclusion. La ramification *est* le raisonnement.

    - **La recherche rapide** dans une grande collection triée : un *arbre binaire de recherche* (fin de ce cours) retrouve une valeur en un nombre d’étapes proportionnel à sa **hauteur**, pas à sa taille — c’est l’idée de la dichotomie, structurée. Les **bases de données** indexent ainsi des millions de lignes.

    - **La compression** (codage de Huffman), l’**évaluation d’expressions** par un compilateur, la structure d’une **page web** (le DOM), un **arbre de jeu** aux échecs… : partout où il y a une hiérarchie ou un choix qui se ramifie, il y a un arbre.

!!! remarque "Remarque"

    Le point commun ? Une **relation de descendance** : un élément en « commande » plusieurs autres, qui en commandent d’autres. C’est ce qu’une structure linéaire ne peut pas capturer, et ce qu’un arbre exprime naturellement.

## Vocabulaire : de la racine aux feuilles

<span id="lex-arbre05" class="ancre"></span> Voici un arbre. On le dessine, par tradition informatique, **la racine en haut** et les feuilles en bas.

![](../figures/8585d5cd76aee4a7.svg){ .tikz loading=lazy }

!!! definition "Définition 1 — Le vocabulaire de l’arbre"

    - chaque élément est un <span id="lex-noeud05" class="ancre"></span>**nœud** (ici `A`, `B`, …, `H`) ;

    - le nœud du sommet, sans père, est la <span id="lex-racine05" class="ancre"></span>**racine** (`A`) ;

    - `B` et `C` sont les <span id="lex-filspere05" class="ancre"></span>**fils** de `A` ; `A` est leur **père** ;

    - un nœud sans fils est une <span id="lex-feuille05" class="ancre"></span>**feuille** (`D`, `E`, `F`, `H`) ;

    - le lien entre deux nœuds est une <span id="lex-arete05" class="ancre"></span>**arête** (ou *branche*) ;

    - tout nœud est la racine d’un <span id="lex-sousarbre05" class="ancre"></span>**sous-arbre** (celui de `C` contient `C`, `F`, `G`, `H`).

<span class="retouract">↺ Retour sur l'activité.</span> Les mots inventés dans l’activité ont maintenant leur nom officiel : l’élément du haut (`Documents`, le vainqueur du tournoi) est la **racine**, ceux du bas (les fichiers, les joueurs du premier tour) sont des **feuilles**, et « un élément avec tout ce qui est en dessous de lui » est un **sous-arbre**.

!!! definition "Définition 2 — Arbre binaire"

    Un arbre est <span id="lex-arbrebinaire05" class="ancre"></span>**binaire** si chaque nœud possède **au plus deux** fils, appelés **fils gauche** et **fils droit** (l’un des deux, ou les deux, peuvent manquer). L’arbre ci-dessus est binaire. Dans la suite, sauf mention contraire, « arbre » signifiera « arbre binaire ».

<span class="retouract">↺ Retour sur l'activité.</span> Le tournoi et la famille de l’activité étaient des arbres binaires (au plus deux traits vers le bas à chaque élément) ; l’arborescence des dossiers ne l’était pas, puisque `Documents` a trois fils.

!!! encadre "À retenir — un arbre, c’est récursif"

    Regardez bien : **un arbre est soit vide, soit un nœud (la racine) muni de deux sous-arbres** (gauche et droit), qui sont eux-mêmes des arbres… On retrouve la structure du chapitre *Récursivité* : un cas de base (l’arbre vide) et un cas qui se ramène à des cas plus petits. C’est pourquoi **presque tous les algorithmes sur les arbres seront récursifs**.

<span id="cours-05-1" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[1](exercices.md#ex-05-1)** (vocabulaire).

## Mesurer un arbre : taille, profondeur, hauteur

!!! definition "Définition 3 — Taille"

    La <span id="lex-taillearbre05" class="ancre"></span>**taille** d’un arbre est son **nombre de nœuds**. L’arbre ci-dessus a pour taille $8$. L’arbre vide a pour taille $0$.

!!! definition "Définition 4 — Profondeur d’un nœud"

    La <span id="lex-profondeur05" class="ancre"></span>**profondeur** d’un nœud est le nombre d’**arêtes** du chemin qui va de la racine jusqu’à lui. La racine est à la profondeur $0$, ses fils à $1$, etc. (Dans notre exemple, `H` est à la profondeur $3$.)

!!! definition "Définition 5 — Hauteur"

    La <span id="lex-hauteur05" class="ancre"></span>**hauteur** d’un arbre est le nombre d’**arêtes** du plus long chemin de la racine à une feuille, autrement dit la **profondeur maximale** de ses nœuds. Un arbre réduit à sa racine a donc une hauteur de $0$ ; l’arbre vide, qui n’a aucun nœud, a par convention une hauteur de $-1$. Dans notre exemple, le chemin `A--C--G--H` donne une hauteur de $3$, la profondeur de `H`.

Avec ces deux définitions, profondeur et hauteur **se lisent sur la même règle graduée** : la racine est à $0$, et la hauteur est la profondeur du nœud le plus bas.

!!! regle "Règle 1 — Attention : deux conventions existent !"

    Faut-il compter les **arêtes** ou les **nœuds** du chemin ? Les deux conventions existent, et les ouvrages de référence ne sont pas d’accord :

    <table>
    <thead>
    <tr>
    <th style="text-align: left;"><strong>Ouvrage</strong></th>
    <th style="text-align: center;"><strong>Profondeur de la racine</strong></th>
    <th style="text-align: center;"><strong>Hauteur, racine seule</strong></th>
    <th style="text-align: center;"><strong>Hauteur, arbre vide</strong></th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td style="text-align: left;"><strong>Ce cours</strong> (on compte les arêtes)</td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;"><span class="math inline">−1</span></td>
    </tr>
    <tr>
    <td style="text-align: left;">Erickson, <em>Algorithms</em></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;">non définie</td>
    </tr>
    <tr>
    <td style="text-align: left;">Cormen <em>et al.</em>, <em>Algorithmique</em></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;">non définie</td>
    </tr>
    <tr>
    <td style="text-align: left;">Knuth, <em>TAOCP</em> (arbres binaires)</td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    <td style="text-align: center;"><span class="math inline">1</span></td>
    <td style="text-align: center;"><span class="math inline">0</span></td>
    </tr>
    <tr>
    <td style="text-align: left;">Sujets de bac</td>
    <td colspan="3" style="text-align: left;">selon l’énoncé (souvent : racine seule <span class="math inline">1</span>, arbre vide <span class="math inline">0</span>)</td>
    </tr>
    </tbody>
    </table>

    Knuth compte lui aussi les arêtes, mais il descend jusqu’aux sous-arbres **vides** sous les feuilles : cela ajoute $1$ à toutes les hauteurs, et revient à compter les **nœuds**. Aucune convention n’est « la bonne ». **Au bac, l’énoncé précise toujours la sienne : lisez-la avant de répondre.** Si un énoncé compte les nœuds, **adaptez-vous** : toutes les hauteurs augmentent de $1$ (l’exemple ci-dessus aurait une hauteur de $4$).

<span class="retouract">↺ Retour sur l'activité.</span> L’arbre du tournoi à huit joueurs a pour taille $15$ (les $8$ joueurs et les $7$ cases de vainqueurs) et pour hauteur $3$ (trois tours de match séparent un joueur de la finale) ; les « marches » comptées de `Documents` à `jeu.py`, au nombre de $3$, donnent la profondeur de `jeu.py`.

!!! curieux "Pour les curieux (facultatif) — Comme les étages d’un immeuble"

    Cette querelle vous rappellera quelque chose. En France, on entre au **rez-de-chaussée** (l’étage « $0$ »), et le premier étage est *au-dessus* : on compte les **volées d’escalier** (les arêtes), comme dans ce cours. Aux États-Unis, le rez-de-chaussée *est* le « *first floor* » : on compte les **niveaux** (les nœuds). Bref, le même bâtiment a « deux hauteurs » selon le pays — exactement comme nos arbres. Un Américain et un Français se donnent rendez-vous « au premier étage » : l’un attend l’autre un étage plus bas. Précisez toujours votre convention !

!!! encadre "À retenir — encadrement de la hauteur d’un arbre binaire de $n$ nœuds"

    Avec la convention du cours (hauteur comptée en arêtes), un arbre binaire de taille $n \geqslant 1$ et de hauteur $h$ vérifie

    $$\log_2(n+1) - 1 \;\leqslant\; h \;\leqslant\; n - 1, \qquad\text{autrement dit}\qquad h + 1 \leqslant n \leqslant 2^{h+1} - 1.$$

    - **Au plus $n - 1$** : chaque profondeur de $0$ à $h$ contient au moins un nœud, soit $h + 1$ profondeurs pour $n$ nœuds. La hauteur vaut $n - 1$ pour un arbre **filiforme** (chaque nœud a au plus un fils), dégénéré en une sorte de liste.

    - **Au moins $\log_2(n+1) - 1$** : la profondeur $k$ contient au plus $2^k$ nœuds, donc un arbre de hauteur $h$ en a au plus $1 + 2 + 4 + \dots + 2^{h} = 2^{h+1} - 1$. Cette borne est atteinte par l’arbre **parfait**, dont tous les niveaux sont pleins.

    *Exemple :* avec $n = 15$ nœuds, la hauteur est comprise entre $3$ ($2^4 - 1 = 15$) et $14$ ; avec $n = 1\,000$, entre $9$ ($2^{10} - 1 = 1\,023 \geqslant 1\,000$, alors que $2^9 - 1 = 511$ ne suffit pas) et $999$. Avec la convention des nœuds, on ajoute $1$ aux deux bornes.

    Cette hauteur gouverne la rapidité des recherches : plus l’arbre est équilibré, plus elle est proche de $\log_2(n)$, et plus il est efficace.

<span id="cours-05-26" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[26](exercices.md#ex-05-26)** (encadrer la hauteur).

## Implémenter un arbre binaire (de plusieurs façons)

Python ne fournit pas d’arbre « tout prêt » : on l’implémente. Comme pour les piles et les files, une **même structure** admet **plusieurs implémentations** — et les sujets de bac en utilisent plusieurs. En voici deux, sur le même petit arbre :

![](../figures/fd622362a42a312e.svg){ .tikz loading=lazy }

### Par une classe (programmation objet)

C’est l’implémentation de référence : un **nœud** est un objet qui connaît sa **valeur** et ses deux sous-arbres. L’arbre vide est représenté par `None`.

```python
class Noeud:
    def __init__(self, valeur, gauche=None, droite=None):
        self.valeur = valeur
        self.gauche = gauche      # un Noeud, ou None (sous-arbre vide)
        self.droite = droite      # un Noeud, ou None

# l'arbre ci-dessus :
a = Noeud(1, Noeud(2), Noeud(3, None, Noeud(4)))
```

!!! remarque "Remarque"

    C’est exactement l’idée annoncée dans le chapitre *Programmation objet* : « une classe `Noeud` avec un sous-arbre gauche et un sous-arbre droit ». Une **feuille** est simplement un `Noeud` dont les deux fils valent `None`. Grâce aux **paramètres par défaut** `gauche=None` et `droite=None` (voir le chapitre *Récursivité*), on l’écrit simplement `Noeud(2)` ; la valeur par défaut `None` ne se modifie pas, elle est donc sans danger.

### Par un tuple (ou une liste) imbriqué

Plus léger, sans POO : un arbre est un **triplet** `(valeur, sous-arbre gauche, sous-arbre droit)`, et l’arbre vide est `None`.

```python
# (valeur, gauche, droite) ; None pour un sous-arbre vide
a = (1, (2, None, None), (3, None, (4, None, None)))
```

!!! remarque "Remarque"

    On accède alors à la valeur par `a[0]`, au fils gauche par `a[1]`, au fils droit par `a[2]`. Certains sujets préfèrent une *liste* `[valeur, gauche, droite]`, ou encore un **dictionnaire**. Peu importe : ce qui compte, c’est de savoir **où sont la valeur et les deux sous-arbres**. Nous prendrons l’implémentation par **classe** pour la suite.

<span id="cours-05-2" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[2](exercices.md#ex-05-2)** (construire un arbre à partir d’une description).

## Parcourir un arbre

**Parcourir** un arbre, c’est visiter tous ses nœuds une fois chacun. Comme un arbre est récursif, un parcours l’est aussi : on traite la racine, et on parcourt (récursivement) les deux sous-arbres. Toute la question est : **dans quel ordre** ?

### Les parcours en profondeur

<span id="lex-parcoursprofondeur05" class="ancre"></span> On plonge dans un sous-arbre avant d’explorer l’autre. Selon le moment où l’on « visite » la racine, on distingue trois parcours.

| **Parcours** | **Ordre** | **Utile pour…** |
|:---|:---|:---|
| <span id="lex-prefixe05" class="ancre"></span>**préfixe** | racine, puis gauche, puis droite | copier/recréer l’arbre |
| <span id="lex-infixe05" class="ancre"></span>**infixe** | gauche, puis racine, puis droite | **trier** (dans un ABR, voir plus bas) |
| <span id="lex-suffixe05" class="ancre"></span>**suffixe** | gauche, puis droite, puis racine | évaluer, supprimer l’arbre |

```python
def prefixe(a):
    if a is not None:            # CAS DE BASE : arbre vide, on ne fait rien
        print(a.valeur)          # visiter la racine
        prefixe(a.gauche)        # APPEL RECURSIF : tout le sous-arbre gauche
        prefixe(a.droite)        # APPEL RECURSIF : puis tout le sous-arbre droit
```

Pour l’**infixe** et le **suffixe**, il suffit de **déplacer** la ligne `print` : au milieu (entre les deux appels) pour l’infixe, à la fin pour le suffixe.

!!! exemple "Exemple — Les trois parcours de notre arbre"

    Sur l’arbre `a = Noeud(1, Noeud(2), Noeud(3, None, Noeud(4)))` dessiné plus haut :

    <span class="routine">▷ Je prédis.</span> Cacher la liste ci-dessous. Dans quel ordre les parcours préfixe, infixe et suffixe visitent-ils les nœuds de `a` ?

    - préfixe : `1, 2, 3, 4` (racine d’abord) ;

    - infixe : `2, 1, 3, 4` (la racine `1` apparaît après son sous-arbre gauche) ;

    - suffixe : `2, 4, 3, 1` (la racine `1` en dernier).

Une astuce pour retrouver ces trois ordres sans se tromper : on fait le **tour de l’arbre** en longeant son contour, en partant de la gauche de la racine. On note un nœud quand on passe à sa **gauche** (préfixe), **sous** lui (infixe) ou à sa **droite** (suffixe). Les numéros donnent l’ordre de visite :

![](../figures/2dbdfd582b754179.svg){ .tikz loading=lazy }

### Le parcours en largeur

<span id="lex-parcourslargeur05" class="ancre"></span> Ici, on visite l’arbre **niveau par niveau**, de gauche à droite (la racine, puis ses fils, puis les petits-fils…). Ce parcours n’est *pas* récursif : il s’appuie sur une **file** (voir le chapitre *Structures linéaires*). On enfile la racine, puis, tant que la file n’est pas vide, on défile un nœud, on le visite et on enfile ses fils.

```python
def largeur(a):
    if a is None:                # TESTER : arbre vide, rien a visiter
        return
    f = File()                   # INITIALISER : une file (enfiler/defiler/est_vide)
    f.enfiler(a)                 # INITIALISER : la racine attend son tour
    while not f.est_vide():      # PARCOURIR : tant qu'il reste des noeuds
        n = f.defiler()
        print(n.valeur)          # visiter
        if n.gauche is not None: # TESTER
            f.enfiler(n.gauche)  # METTRE A JOUR : le fils passe en fin de file
        if n.droite is not None: # TESTER
            f.enfiler(n.droite)  # METTRE A JOUR
```

<span class="routine">▷ Je prédis.</span> Dans quel ordre `largeur(a)` affiche-t-elle les nœuds de l’arbre `a` précédent ? Et ceux de l’arbre `A`…`H` du début du chapitre, comparés au parcours préfixe ?

??? verifie "Je vérifie"

    `1, 2, 3, 4` : ici, le même ordre que le préfixe, par hasard. Sur l’arbre `A`…`H`, la largeur donne `A, B, C, D, E, F, G, H` (niveau par niveau) et le préfixe `A, B, D, E, C, F, G, H` : le préfixe termine le sous-arbre de `B` avant de passer à `C`.

!!! encadre "À retenir — largeur et file, profondeur et pile"

    Retenez le duo : parcours en **largeur** $\leftrightarrow$ **file** ; parcours en **profondeur** $\leftrightarrow$ récursivité (donc, en coulisses, une **pile**). Les deux structures du chapitre « structures linéaires » resservent ici.

<span id="cours-05-3" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[3](exercices.md#ex-05-3) à [7](exercices.md#ex-05-7) et [24](exercices.md#ex-05-24)** (les quatre parcours ; un arbre irrégulier ; retrouver le parcours, retrouver l’arbre ; programmer les parcours en profondeur et en largeur ; parcours en série).

## Calculer sur un arbre : taille et hauteur

Les formules récursives découlent directement de la définition « racine $+$ deux sous-arbres ».

!!! propriete "Propriété 1 — Taille et hauteur, récursivement"

    Pour un arbre `a` de sous-arbres gauche `g` et droit `d`, on définit la **taille** par :

    $$\texttt{taille}(a) = \begin{cases} 0 & \text{si } a \text{ est vide,} \\ 1 + \texttt{taille}(g) + \texttt{taille}(d) & \text{sinon,} \end{cases}$$

    et la **hauteur** par :

    $$\texttt{hauteur}(a) = \begin{cases} -1 & \text{si } a \text{ est vide,} \\ 1 + \max\big(\texttt{hauteur}(g),\, \texttt{hauteur}(d)\big) & \text{sinon.} \end{cases}$$

```python
def taille(a):
    if a is None:                                          # CAS DE BASE : arbre vide
        return 0
    return 1 + taille(a.gauche) + taille(a.droite)         # APPEL RECURSIF x 2, COMBINER

def hauteur(a):
    if a is None:                                          # CAS DE BASE : arbre vide
        return -1
    return 1 + max(hauteur(a.gauche), hauteur(a.droite))   # APPEL RECURSIF x 2, COMBINER
```

<span class="routine">▷ Je prédis.</span> Que renvoient `taille(a)` et `hauteur(a)` pour `a = Noeud(1, Noeud(2), Noeud(3, None, Noeud(4)))` ? Et `hauteur(Noeud(5))` ?

??? verifie "Je vérifie"

    `4` et `2` (le plus long chemin, `1`–`3`–`4`, compte deux arêtes). Une feuille seule a une hauteur de `0` : $1 + \max(-1, -1) = 0$. C’est pour obtenir ce $0$ que l’arbre vide vaut $-1$.

!!! encadre "Au bac — hauteur : et avec l’autre convention ?"

    Beaucoup de sujets comptent les **nœuds** (racine seule $\to$ hauteur $1$). Seul le **cas de base** change alors : l’arbre vide a pour hauteur $0$, donc `return 0` au lieu de `return -1`. Ainsi une feuille a bien une hauteur de $1 + \max(0, 0) = 1$. Lisez toujours la définition donnée par le sujet avant d’écrire `hauteur`.

!!! remarque "Remarque"

    Chaque appel se ramène à des sous-arbres *strictement plus petits* : le cas de base (l’arbre vide) finit toujours par être atteint. La terminaison est garantie — comme pour toute belle récursion sur un arbre.

<span id="cours-05-8" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[8](exercices.md#ex-05-8) à [10](exercices.md#ex-05-10)** (taille, hauteur et nombre de feuilles, en récursif).

## L’arbre binaire de recherche (ABR) : chercher et insérer vite

Un arbre quelconque ne facilite pas la recherche. Mais si l’on **range** les valeurs avec méthode, la recherche devient **très rapide**.

!!! definition "Définition 6 — Arbre binaire de recherche"

    Un <span id="lex-abr05" class="ancre"></span>**arbre binaire de recherche** (ABR) est un arbre binaire où, pour **chaque** nœud :

    - toutes les valeurs de son sous-arbre **gauche** sont **strictement plus petites** que sa valeur ;

    - toutes les valeurs de son sous-arbre **droit** sont **plus grandes ou égales** à sa valeur.

    Autrement dit : `gauche `$<$` nœud `$\leq$` droite`. Une valeur **égale** à celle du nœud (un doublon) se range donc **à droite** : c’est la convention de tout ce chapitre.

![](../figures/08e1ba1adc77bf53.svg){ .tikz loading=lazy }

### Rechercher une valeur dans un ABR

!!! regle "Règle 2 — Chercher dans un ABR"

    Pour chercher une valeur `x`, on part de la racine et, à chaque nœud, on compare : si `x` est plus petit, on descend à **gauche** ; s’il est plus grand, à **droite** ; sinon, on l’a trouvé. À chaque étape, on **élimine tout un sous-arbre** : si l’arbre est **équilibré**, c’est environ la **moitié** de ce qui reste, comme dans la **recherche dichotomique** vue en Première (le chapitre 7 en fera un exemple de « diviser pour régner »), mais incarnée dans une structure de données (si l’arbre est très déséquilibré, on n’élimine presque rien à chaque étape).

```python
def recherche(a, x):
    if a is None:                       # CAS DE BASE : sous-arbre vide
        return False                    # RENVOYER : x est absent
    if x == a.valeur:                   # TESTER : trouve
        return True
    if x < a.valeur:                    # TESTER : de quel cote descendre ?
        return recherche(a.gauche, x)   # APPEL RECURSIF : a gauche, les plus petits
    else:
        return recherche(a.droite, x)   # APPEL RECURSIF : a droite, les plus grands (ou egaux)
```

<span class="routine">▷ Je prédis.</span> Sur l’ABR dessiné ci-dessus, que renvoient `recherche(a, 6)` et `recherche(a, 7)` ? Quels nœuds chaque appel visite-t-il ?

??? verifie "Je vérifie"

    `True` en visitant `8`, `3`, `6`. `False` en visitant les **mêmes** nœuds : après `6`, on descend à droite sur un sous-arbre vide. On ne parcourt jamais tout l’arbre.

!!! encadre "À retenir — le coût d’une recherche dans un ABR"

    La recherche coûte au plus **hauteur $+\,1$** comparaisons (une par profondeur visitée, de $0$ à la hauteur). Pour un ABR équilibré de $n$ valeurs, cela fait environ $\log_2(n)$ comparaisons : chercher parmi un **million** de valeurs ne demande qu’une **vingtaine** d’étapes ! C’est cette efficacité qui fait des arbres le cœur des **index de bases de données**. Petit bonus : un **parcours infixe** d’un ABR affiche ses valeurs **déjà triées**.

<span id="cours-05-11" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercice **[11](exercices.md#ex-05-11)** (rechercher dans un ABR).

### Insérer une valeur dans un ABR

Chercher, c’est bien ; mais comment **construire** un ABR ? En y insérant les valeurs une à une, sans jamais casser la règle « à gauche les plus petits, à droite les autres ». Bonne nouvelle : l’insertion n’est qu’une **recherche qui va jusqu’au bout**.

!!! regle "Règle 3 — Insérer dans un ABR"

    Pour insérer une valeur `x`, on descend depuis la racine **exactement comme pour la chercher** : à gauche si `x` est plus petit que la valeur du nœud, à droite sinon (donc aussi en cas d’**égalité**, selon notre convention). On s’arrête quand on tombe sur un **sous-arbre vide** : c’est la place de `x`, qui y devient une nouvelle **feuille**. On ne déplace jamais les nœuds déjà en place.

!!! exemple "Exemple — Insérer 7 puis 8 dans l’ABR précédent"

    `7` : $7 < 8$ (gauche), $7 > 3$ (droite), $7 > 6$ (droite) : `7` devient le fils droit de `6`.  
    `8` : $8 = 8$, donc à droite (convention), puis $8 < 10$ (gauche) : ce second `8` devient le fils gauche de `10`.

    ![](../figures/1d4a7b5e486405d2.svg){ .tikz loading=lazy }

    Le parcours infixe donne `1, 3, 6, 7, 8, 8, 10, 14` : toujours trié, doublon compris.

Le code est récursif, comme la recherche. La fonction **renvoie l’arbre** obtenu : c’est indispensable, car lorsque l’arbre est vide (`None`), on ne peut rien modifier — on doit *créer* un nœud et le rendre à l’appelant, qui l’accroche à sa place.

```python
def inserer(a, x):
    """Insere x dans l'ABR a et renvoie l'arbre obtenu."""
    if a is None:                           # CAS DE BASE : place vide
        return Noeud(x)                     # x devient une feuille
    if x < a.valeur:                        # TESTER
        a.gauche = inserer(a.gauche, x)     # APPEL RECURSIF : plus petit, a gauche
    else:
        a.droite = inserer(a.droite, x)     # APPEL RECURSIF : plus grand ou egal, a droite
    return a                                # RENVOYER : l'arbre, a raccrocher par l'appelant
```

On construit alors un ABR en partant de l’arbre vide :

```python
a = None
for v in [8, 3, 10, 1, 6, 14]:
    a = inserer(a, v)          # on recupere TOUJOURS l'arbre renvoye
```

On obtient exactement l’ABR dessiné plus haut.

!!! remarque "Remarque — Coût, et importance de l’ordre d’insertion"

    Comme la recherche, l’insertion coûte au plus **hauteur $+\,1$** comparaisons. Mais la forme de l’arbre dépend de l’**ordre** dans lequel on insère : avec `4, 2, 6, 1, 3, 5, 7`, on obtient un arbre équilibré de hauteur $2$ ; avec `1, 2, 3, 4, 5, 6, 7` (déjà trié !), chaque valeur part à droite de la précédente et l’on obtient un arbre « en peigne » de hauteur $6$, aussi lent qu’une simple liste. (Il existe des ABR qui se rééquilibrent tout seuls, comme les arbres AVL ou rouge-noir <span class="horsprog">au-delà du programme</span>.)

!!! encadre "Au bac — les doublons : lire la convention de l’énoncé"

    Ce cours range une valeur **égale** au nœud dans le sous-arbre **droit**. Ce n’est qu’une convention : certains sujets de bac interdisent les doublons (on n’insère pas une valeur déjà présente, comme dans le TP proposé en fin de chapitre), d’autres les placent à gauche. Dans tous les cas, la recherche et l’insertion suivent le même principe ; il suffit de **lire la définition donnée** et de l’appliquer de façon cohérente.

<span id="cours-05-12" class="ancre"></span>

<span class="afaire">▶ Exercices d'application :</span> exercices **[12](exercices.md#ex-05-12), [13](exercices.md#ex-05-13) et [25](exercices.md#ex-05-25)** (insérer à la main ; programmer l’insertion ; insertions en série).

!!! curieux "Pour les curieux (facultatif) — Un peu d’histoire… et de botanique"

    En informatique, l’arbre est le seul à **pousser la tête en bas** : racine en haut, feuilles en bas — un botaniste s’en évanouirait. La structure est ancienne : le mot « arbre » entre en mathématiques en **1857** avec le Britannique **Arthur Cayley**, qui s’en sert ensuite, en **1874–1875**, pour *compter* les molécules chimiques possibles (vues comme des arbres d’atomes). Mais l’**arbre binaire de recherche** est formalisé autour de **1960** par plusieurs chercheurs indépendamment (dont **P. F. Windley**, **A. D. Booth**, **T. N. Hibbard**). En **1952**, un étudiant du MIT, **David Huffman**, invente pour un devoir noté un codage par arbre qui reste, soixante-dix ans plus tard, au cœur des formats de compression (ZIP, JPEG…) : le plus rentable des devoirs maison. Enfin, les **B-arbres** (Bayer et McCreight, **1970**) organisent aujourd’hui les données de la quasi-totalité des bases de données et systèmes de fichiers de la planète.

![](../img/05_hist_cayley.jpg){ .photo loading=lazy style="width:114px" }  
Arthur Cayley (1821–1895), qui a donné son nom mathématique à l’arbre

![](../img/05_baia_figuier_renverse.jpg){ .photo loading=lazy style="width:210px" }

Et la nature s’y met aussi : à **Baïes** (Italie), un figuier sauvage pousse **la tête en bas** depuis la voûte d’une salle romaine, sa racine au plafond et ses branches feuillues vers le sol — un véritable arbre informatique !

!!! curieux "Pour les curieux (facultatif) — Liens avec d’autres chapitres"

    - **Ce qu’il réutilise :** la *Récursivité* (taille, hauteur, parcours), la classe `Noeud` (*Programmation orientée objet et paradigmes*), la file et la pile (*Structures linéaires : piles, files, listes chaînées*) ; l’ABR incarne *La recherche dichotomique* (Première).

    - **Déjà croisé :** l’arbre des processus créé par `fork` (*Processus et ordonnancement*).

    - **Pour aller plus loin :** les arbres organiseront les index des *Bases de données et SQL* ; en *Graphes*, vous verrez qu’un arbre est un graphe connexe sans cycle.

## Bilan — la carte mémoire

| **Notion** | **À retenir** |
|:---|:---|
| Arbre | structure **hiérarchique** : une racine, des sous-arbres (récursif) |
| Nœud / racine / feuille | élément / nœud du sommet / nœud sans fils |
| Arbre binaire | chaque nœud a **au plus deux** fils (gauche, droit) |
| Taille | nombre de nœuds : $1 + \texttt{taille}(g) + \texttt{taille}(d)$ |
| Profondeur, hauteur | en **arêtes** : racine à $0$, hauteur $=$ profondeur max (vide $=-1$) ; lire la **convention** de l’énoncé |
| Implémentations | classe `Noeud`, ou triplet `(valeur, g, d)`… (vide $=$ `None`) |
| Parcours profondeur | préfixe / infixe / suffixe (récursifs) |
| Parcours largeur | niveau par niveau, avec une **file** |
| ABR | gauche $<$ nœud $\leq$ droite (doublon à droite) |
| Recherche, insertion | on descend d’un seul côté ; coût $=$ hauteur ($\approx \log_2(n)$ si équilibré) |
| Insérer dans un ABR | descendre comme pour chercher ; `x` devient une **feuille** |

!!! situation "Retour à la situation de départ"

    1.  Par un **arbre** : chaque dossier est un **nœud** dont les fils sont ses fichiers et ses sous-dossiers. Une liste, structure linéaire, perdrait la relation « qui est dans qui » (§ I et II).

    2.  Avec un **arbre binaire de recherche** (à gauche les valeurs plus petites, à droite les autres) : chercher ou insérer coûte au plus la **hauteur**, soit environ $\log_2(n)$ comparaisons, une vingtaine pour un million de valeurs si l’arbre est équilibré (§ VII).

    3.  Génération par génération, c’est le parcours en **largeur**, avec une **file** ; branche par branche, ce sont les parcours en **profondeur** (préfixe, infixe, suffixe), récursifs (§ V).

## Erreurs fréquentes

- **Oublier le cas de l’arbre vide.** Toute fonction récursive sur un arbre commence par `if a is None:` … *Le réflexe :* l’arbre vide est le cas de base.

- **Confondre taille, hauteur et profondeur.** La **taille** compte les nœuds ; la **hauteur** est la plus longue descente. *Le réflexe :* fixer la **convention** de hauteur (ici en arêtes : racine seule $=0$, arbre vide $=-1$) et s’y tenir.

- **Mélanger les parcours.** **préfixe** (racine avant), **infixe** (racine au milieu), **suffixe** (racine après) ; **largeur** $=$ niveau par niveau avec une **file**.

- **Chercher partout dans un ABR.** On exploite `gauche `$<$` nœud `$\leq$` droite` pour n’explorer **qu’un** côté ; sinon on perd tout l’intérêt.

- **Perdre le nœud inséré.** Écrire `inserer(a.gauche, x)` sans réaffecter : quand `a.gauche` vaut `None`, le nouveau nœud n’est accroché nulle part. *Le réflexe :* `a.gauche = inserer(a.gauche, x)`, et `a = inserer(a, x)` à l’appel.

- **Hésiter sur un doublon.** Appliquer la convention de l’énoncé ; ici, une valeur égale va **à droite**.

- **Oublier de combiner / renvoyer** dans la récursion (comme en récursivité) : `return 1 + taille(g) + taille(d)`.

- **Croire qu’un ABR est toujours équilibré.** Le coût d’une recherche est la **hauteur** : $\log_2 n$ *si* l’arbre est équilibré, mais jusqu’à $n$ s’il est « en peigne ».

## Savoir-faire à maîtriser

*À la fin du chapitre, je sais…*

- employer le **vocabulaire** (racine, nœud, feuille, sous-arbre, taille, hauteur) $\to$ ex. [1](exercices.md#ex-05-1), [2](exercices.md#ex-05-2) ;

- calculer **taille**, **hauteur**, nombre de feuilles par une fonction **récursive** $\to$ ex. [8](exercices.md#ex-05-8), [9](exercices.md#ex-05-9), [10](exercices.md#ex-05-10) ;

- **encadrer** la hauteur d’un arbre binaire de $n$ nœuds, de l’arbre filiforme à l’arbre parfait $\to$ ex. [26](exercices.md#ex-05-26) ;

- écrire et reconnaître les **quatre parcours** (préfixe, infixe, suffixe, largeur / file) $\to$ ex. [3](exercices.md#ex-05-3) à [7](exercices.md#ex-05-7), [24](exercices.md#ex-05-24) ;

- manipuler un arbre via la classe `Noeud` ou une **interface** donnée $\to$ ex. [2](exercices.md#ex-05-2), [17](exercices.md#ex-05-17), [19](exercices.md#ex-05-19) ;

- **rechercher** et **insérer** dans un **ABR** (à la main et en Python, doublon à droite), et relier infixe $\leftrightarrow$ tri $\to$ ex. [11](exercices.md#ex-05-11), [12](exercices.md#ex-05-12), [13](exercices.md#ex-05-13), [16](exercices.md#ex-05-16), [25](exercices.md#ex-05-25) ;

- justifier le **coût** d’une recherche ou d’une insertion dans un ABR (la hauteur) $\to$ ex. [11](exercices.md#ex-05-11), [13](exercices.md#ex-05-13), [16](exercices.md#ex-05-16), [26](exercices.md#ex-05-26).

## Vers le Grand Oral

Quelques pistes de questions que ce chapitre permet de préparer (à étayer d’un exemple concret) :

- **Pourquoi un arbre binaire de recherche accélère-t-il une recherche ?** *(hauteur $\approx \log_2 n$, même idée que la dichotomie ; la limite de l’arbre déséquilibré.)*

- **Récursivité et arbres : un mariage naturel ?** *(un arbre est défini récursivement ; presque tout algorithme sur les arbres l’est aussi.)*

- **À quoi servent les arbres dans la vraie vie ?** *(arborescence de fichiers, code de Huffman, index d’une base de données, DOM d’une page Web, arbre de décision.)*
