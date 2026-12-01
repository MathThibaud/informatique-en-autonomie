# Corrigés des sujets de bac

Corrigés de tous les sujets ; le code et les requêtes ont été vérifiés par exécution. Un encadré orange signale une difficulté ou une erreur du sujet. D’autres réponses peuvent être correctes. Sujets officiels : ministère de l’Éducation nationale (éduscol), sessions 2023 à 2026, réutilisés selon la Licence ouverte Etalab 2.0 (<https://github.com/etalab/licence-ouverte/blob/master/LO.md>).

## Corrigé — session 2023 — Sujet zéro A 2023

<span id="sb-2023-SujetZero-A-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-SujetZero-A)

<span id="sb-2023-SujetZero-A-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Les attributs de la table `groupes` sont `idgrp`, `nom`, `style` et `nb_pers`.

**Question 2.** Une clé primaire doit identifier chaque ligne de façon unique : deux lignes ne peuvent pas avoir la même valeur de clé. Or dans la table `musiciens`, la valeur `’Parker’` apparaît deux fois (musiciens 12 et 13) : l’attribut `nom` ne peut donc pas être une clé primaire (plus généralement, deux musiciens peuvent porter le même nom).

**Question 3.** La requête renvoie les noms des groupes de style « Latin Jazz » : `’Weather Report’` et `’Return to Forever’`.

**Question 4.**

```text
UPDATE concerts
SET heure_fin = '22h30'
WHERE idconc = 36 ;
```

**Question 5.** Le nom est dans la table `groupes` et la scène dans la table `concerts` : il faut une jointure sur `idgrp`.

```text
SELECT groupes.nom
FROM groupes
JOIN concerts ON groupes.idgrp = concerts.idgrp
WHERE concerts.scene = 1 ;
```

Sur l’extrait de la figure 1, on obtient `’Weather Report’` et `’The Jazz Messenger’`.

**Question 6.**

```text
INSERT INTO groupes
VALUES (15, 'Smooth Jazz Fourplay', 'Free Jazz', 4) ;
```

On peut aussi préciser les attributs : `INSERT INTO groupes (idgrp, nom, style, nb_pers) VALUES (15, ’Smooth Jazz Fourplay’, ’Free Jazz’, 4);`

!!! remarque "Attention"

    Difficulté du sujet : le concert 24 de l’extrait fait déjà référence au groupe d’`idgrp` 15. Si ce groupe existait, l’insertion serait refusée (clé primaire déjà utilisée) ; s’il n’existe pas, la table `concerts` viole la contrainte de clé étrangère. On répond en supposant, comme le demande la question, que le groupe 15 n’existe pas encore.

**Question 7.** On parcourt le tableau et on garde le nom des musiciens ayant au moins 4 concerts.

```text
def recherche_nom(musiciens):
    noms = []
    for m in musiciens:
        if m['nb_concerts'] >= 4:
            noms.append(m['nom'])
    return noms
```

Avec l’extrait donné, `recherche_nom(musiciens)` renvoie `[’Parker’, ’Parker’, ’Dufler’]`.

<span id="sb-2023-SujetZero-A-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Le masque est `/24` : la partie réseau est formée des trois premiers octets. L’adresse `172.16.2.3` appartient donc au réseau `172.16.2.0/24`, c’est-à-dire LAN2 (la passerelle `172.16.2.253` est aussi dans ce réseau : c’est l’interface de R6 côté LAN2). Cette configuration est celle de l’ordinateur d’**Alice**.

**Question 2.** $\text{cout} = \dfrac{10\,000}{1\,000} = 10$.

**Question 3.** On lit sur la figure 1 les liaisons et leurs couts : R1–R2 (WAN1, 10), R1–R3 (WAN2, 100), R2–R4 (WAN3, 1), R3–R4 (WAN4, 10), R2–R5 (WAN5, 1), R5–R6 (WAN6, 10), R4–R6 (WAN7, 100), R3–R5 (WAN8, 10). Comme dans les tables fournies, le cout vers un réseau est le cout minimal pour atteindre un routeur directement relié à ce réseau.

Depuis R6, les meilleurs couts sont : R5 : 10 ; R2 : 10 + 1 = 11 ; R4 : 11 + 1 = 12 (au lieu de 100 par WAN7) ; R3 : 10 + 10 = 20 ; R1 : 11 + 10 = 21. Tous ces chemins commencent par R5.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur R6</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Pass.</td>
<td style="text-align: center;">Cout</td>
</tr>
<tr>
<td style="text-align: center;">LAN1</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">21</td>
</tr>
<tr>
<td style="text-align: center;">LAN2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: center;">WAN1</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">11</td>
</tr>
<tr>
<td style="text-align: center;">WAN2</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">20</td>
</tr>
<tr>
<td style="text-align: center;">WAN3</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">11</td>
</tr>
<tr>
<td style="text-align: center;">WAN4</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">12</td>
</tr>
<tr>
<td style="text-align: center;">WAN5</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">10</td>
</tr>
<tr>
<td style="text-align: center;">WAN6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: center;">WAN7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: center;">WAN8</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">10</td>
</tr>
</tbody>
</table>

**Question 4.** Le message suit la route de cout minimal (cout 21, comme l’indique la table de R1 pour LAN2) : **R1 $\to$ R2 $\to$ R5 $\to$ R6** (cout $10 + 1 + 10 = 21$).

**Question 5.** On recalcule le meilleur cout entre R1 et R6 selon le routeur en panne :

- panne de R2 : R1 $\to$ R3 $\to$ R5 $\to$ R6, cout $100 + 10 + 10 = 120$ ;

- panne de R3 ou de R4 : la route R1 $\to$ R2 $\to$ R5 $\to$ R6 reste possible, cout 21 ;

- panne de R5 : R1 $\to$ R2 $\to$ R4 $\to$ R6, cout $10 + 1 + 100 = 111$.

Le routeur en panne est donc **R5**.

<span id="sb-2023-SujetZero-A-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** C’est le comportement d’une **file** : la première tâche mémorisée est la première extraite (FIFO, « premier entré, premier sorti »). Une pile renverrait au contraire la dernière tâche mémorisée en premier (LIFO).

**Question 2.a.** La **taille** de l’arbre.

**Question 2.b.** La **racine** de l’arbre : la première tâche insérée devient la racine et toutes les tâches insérées ensuite sont placées dans ses sous-arbres (c’est encore vrai après les suppressions décrites à la question 7, qui conservent la propriété « chaque nœud est plus ancien que ses descendants »).

**Question 2.c.** Une **feuille** : un nouveau nœud est toujours inséré à la place d’un arbre vide, donc sans fils.

**Question 3.a.** Les attributs de la classe `Noeud` sont `tache`, `indice`, `gauche` et `droite`.

**Question 3.b.** La méthode `insere` est récursive car elle s’appelle elle-même (lignes 27 et 29), sur le sous-arbre gauche ou sur le sous-arbre droit. Elle se termine car chaque appel porte sur un sous-arbre strictement plus petit (un niveau plus bas) : on finit forcément par atteindre un arbre vide, cas de base où l’on place le nœud sans nouvel appel récursif.

**Question 3.c.** Le symbole manquant est `>` :

```text
        elif self.racine.indice > nouveau_noeud.indice:
```

Si l’indice de la racine est plus grand que celui du nouveau nœud, celui-ci doit aller dans le sous-arbre gauche (valeurs strictement inférieures). Comme il manque aussi le deux-points en fin de ligne dans le sujet, on l’a ajouté.

**Question 3.d.** 11 va à droite de 10, 5 à gauche de 6, 16 à droite de 14 et 7 à gauche de 8 :

![](figures/9904f7b169226059.svg){ .tikz loading=lazy }

**Question 4.** On utilise la propriété de l’ABR pour ne descendre que dans un seul sous-arbre.

```text
def est_present(self, indice_recherche) :
    """renvoie True si l'indice de priorité indice_recherche
    (int) passé en paramètre est déjà l'indice d'un nœud
    de l'arbre, False sinon"""
    if self.est_vide():
        return False
    elif self.racine.indice == indice_recherche:
        return True
    elif indice_recherche < self.racine.indice:
        return self.racine.gauche.est_present(indice_recherche)
    else:
        return self.racine.droite.est_present(indice_recherche)
```

(Méthode à placer, indentée, dans la classe `ABR`.)

**Question 5.a.** Parcours infixe de l’arbre de la figure 1 : 6, 8, 10, 12, 13, 14.

**Question 5.b.** Dans un ABR, le parcours infixe donne les indices dans l’ordre croissant : la tâche prioritaire (plus petit indice) est donc le **premier** élément obtenu par ce parcours.

**Question 6.**

```text
def tache_prioritaire(self):
    """renvoie la tache du noeud situé le plus
    à gauche de l'ABR supposé non vide"""
    if self.racine.gauche.est_vide():#pas de nœud plus à gauche
        return self.racine.tache
    else:
        return self.racine.gauche.tache_prioritaire()
```

**Question 7.** Arbre obtenu après chaque étape (la tâche prioritaire est le nœud le plus à gauche) :

|  |  |  |  |  |
|:--:|:--:|:--:|:--:|:--:|
| ![](figures/0a2ab1faeeb61ef9.svg){ .tikz loading=lazy } | ![](figures/89f4bd52fded4295.svg){ .tikz loading=lazy } | ![](figures/7defd89e10e9cd49.svg){ .tikz loading=lazy } | ![](figures/89f4bd52fded4295.svg){ .tikz loading=lazy } | ![](figures/818c84eccf3d6491.svg){ .tikz loading=lazy } |
| étape 1 | étape 2 | étape 3 | étape 4 | étape 5 |
|  |  |  | (8 supprimé) |  |
| ![](figures/a0a4a78b8f6275b9.svg){ .tikz loading=lazy } | ![](figures/0a2ab1faeeb61ef9.svg){ .tikz loading=lazy } | ![](figures/4fc390c52314947e.svg){ .tikz loading=lazy } | ![](figures/4ad4a321b25bb1f5.svg){ .tikz loading=lazy } | ![](figures/a2ebd05fc0039403.svg){ .tikz loading=lazy } |
| étape 6 | étape 7 | étape 8 | étape 9 | étape 10 |
| (11 remplacé | (12 supprimé) |  |  | (14 remplacé |
| par son sous-arbre droit) |  |  |  | par son sous-arbre droit) |

## Corrigé — session 2023 — Sujet zéro B 2023

<span id="sb-2023-SujetZero-B-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-SujetZero-B)

<span id="sb-2023-SujetZero-B-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Le répertoire courant `fiches` a pour chemin absolu `/home/documents/fiches`. Conviennent :

- la **commande 1** (chemin absolu, correct) ;

- la **commande 5** : `..` remonte dans `documents`, puis on descend dans `collections/timbres`.

Les commandes 2, 4 et 6 cherchent `collections`, `documents` ou `timbres` dans `fiches` (qui ne les contient pas) ; la commande 3 cherche `timbres` directement sous la racine.

**Question 1.b.** `cd /home/documents/collections/timbres`  
(ou, depuis la racine, avec un chemin relatif : `cd home/documents/collections/timbres`).

**Question 2.a.** Pour FastEthernet, $d = 100~\text{Mbit/s} = 10^{8}$ bit/s, donc $C = \dfrac{10^{8}}{10^{8}} = 1$.

**Question 2.b.** Pour FTTH, $d = 10~\text{Gbit/s} = 10^{10}$ bit/s, donc $C = \dfrac{10^{8}}{10^{10}} = 0{,}01$.

Le routeur G n’est relié qu’à F (liaison FastEthernet, coût 1). Il reste à aller de A à F au moindre coût : en n’empruntant que des liaisons FTTH, A $\to$ B $\to$ C $\to$ E $\to$ F coûte $4 \times 0{,}01 = 0{,}04$ (toute route passant par A–D ou D–E coûte au moins 1).

La route est donc **A $\to$ B $\to$ C $\to$ E $\to$ F $\to$ G**, de coût $0{,}04 + 1 = 1{,}04$.

**Question 3.** Les descripteurs sont `nom_timbre`, `annee_fabrication` et `nom_collectionneur`. Valeurs associées :

- `nom_timbre` : Gustave Eiffel, Marianne, Alan Turing ;

- `annee_fabrication` : 1950, 1989, 2012 ;

- `nom_collectionneur` : Dupont, Durand, Dupont.

**Question 4.a.** Une clé primaire d’une relation est un attribut (ou un ensemble d’attributs) dont la valeur identifie de façon unique chaque enregistrement (chaque ligne) : deux lignes ne peuvent pas avoir la même valeur de clé primaire.

**Question 4.b.** Non : la valeur « Gustave Eiffel » apparaît deux fois.

**Question 4.c.** Non : la valeur 1989 apparaît deux fois.

**Question 4.d.** On ajoute à la relation un nouvel attribut, par exemple `id_timbre` (entier), qui prend une valeur différente pour chaque timbre : il sert de clé primaire.

On peut aussi accepter : prendre le couple (`nom`, `annee_fabrication`) comme clé primaire, unique sur cet extrait (mais rien ne garantit qu’il le restera).

**Question 5.a.** La requête remplace la valeur de `ref_licence` par `’Ythpswz’` pour toutes les lignes dont le nom est « Dupond », c’est-à-dire pour Jean-Pierre Dupond et Alexandra Dupond. La relation devient :

| **ref_licence** | **nom** | **prenom**  | **annee_naissance** | **nbre_timbres** |
|:---------------:|:-------:|:-----------:|:-------------------:|:----------------:|
|     Hqdfapo     | Dupuis  |   Daniel    |        1953         |        53        |
|     Ythpswz     | Dupond  | Jean-Pierre |        1961         |       157        |
|     Qdfqnay     |  Zaouï  |    Jamel    |        1973         |       200        |
|     Aerazri     | Pierre  |    Jean     |        1967         |       130        |
|     Ythpswz     | Dupond  |  Alexandra  |        1960         |        61        |

**Question 5.b.** Après cette requête, deux lignes ont la même valeur `’Ythpswz’` pour `ref_licence` : cet attribut n’identifie plus chaque ligne de façon unique, il ne peut donc plus être une clé primaire.

!!! remarque "Attention"

    Si `ref_licence` était déclarée clé primaire, le SGBD refuserait cette requête (contrainte d’unicité violée) et la table ne serait pas modifiée. On a répondu, comme le suppose la question, en considérant qu’aucune contrainte n’est déclarée.

**Question 6.**

```text
SELECT nom, prenom, nbre_timbres
FROM collectionneurs
WHERE annee_naissance >= 1963 ;
```

Sur l’extrait, on obtient Zaouï Jamel (200) et Pierre Jean (130).

<span id="sb-2023-SujetZero-B-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Une fonction récursive est une fonction qui s’appelle elle-même dans sa propre définition. Elle doit comporter au moins un cas de base (sans appel récursif) pour que les appels s’arrêtent.

**Question 1.b.** Après l’affichage de 0, la fonction appelle `compte_rebours(-1)`. Dans cet appel, la condition `n >= 0` est fausse : rien n’est affiché et aucun nouvel appel récursif n’est lancé. Cet appel se termine, puis tous les appels en attente se terminent à leur tour : le programme s’arrête.

**Question 2.**

```text
def fact(n):
    """ Renvoie le produit des nombres entiers
    strictement positifs inférieurs ou égaux à n """
    if n == 0:
        return 1
    else:
        return n * fact(n - 1)
```

`fact(4)` renvoie bien $4 \times 3 \times 2 \times 1 \times 1 = 24$.

!!! remarque "Attention"

    La chaîne de documentation du sujet dit « inférieurs à n » : d’après la définition et l’exemple `fact(4)` renvoie 24, il faut lire « inférieurs ou égaux à n » (corrigé ci-dessus).

**Question 3.a.** Les appels successifs sont `somme_entiers_rec(3)`, `somme_entiers_rec(2)`, `somme_entiers_rec(1)` puis `somme_entiers_rec(0)` ; chacun, sauf le dernier (cas de base), affiche son paramètre avant l’appel suivant. La console affiche :

```text
3
2
1
```

**Question 3.b.** `res` reçoit $3 + (2 + (1 + 0)) = 6$.

**Question 4.**

```text
def somme_entiers(n):
    somme = 0
    for i in range(n + 1):
        somme = somme + i
    return somme
```

`range(n + 1)` parcourt les entiers de 0 à `n` compris ; `somme_entiers(4)` renvoie bien 10.

<span id="sb-2023-SujetZero-B-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Exemple d’attribut : `valeur` (ou `enfant_gauche`, `enfant_droit`). Exemple de méthode : `insert_gauche` (ou `insert_droit`, `get_valeur`, `get_gauche`, `get_droit`, `__init__`).

**Question 1.b.** `a` vaut **15** (valeur de la racine `r`). `b` est le sous-arbre gauche de `r` (un objet `ArbreBinaire` de valeur 6), donc `c` vaut **6**.

**Question 2.**

![](figures/2b5ca44095995513.svg){ .tikz loading=lazy }

**Question 3.** Ce n’est pas un arbre binaire de recherche : 13 est dans le sous-arbre gauche du nœud 12 alors que $13 > 12$ (de même, 11 est dans son sous-arbre droit alors que $11 < 12$). Il suffit d’échanger 11 et 13 :

![](figures/2382e1d10b6ce612.svg){ .tikz loading=lazy }

Tout autre ABR utilisant les valeurs {2, 3, 5, 10, 11, 12, 13} est correct.

**Question 4.** Le parcours infixe visite le sous-arbre gauche, puis la racine, puis le sous-arbre droit. L’appel `parcours_infixe(A, [ ])` renvoie :

`[1, 6, 10, 15, 16, 18, 25]`

(liste triée dans l’ordre croissant, puisque A est un arbre binaire de recherche).

## Corrigé — session 2023 — Amérique du Nord, jour 1

<span id="sb-2023-AmeriqueNord-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-AmeriqueNord-J1)

<span id="sb-2023-AmeriqueNord-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : traitement de données en table**

**Question 1.a.** `tab_lieux[0]["insee"]` vaut `"1024"` (une chaîne de caractères).

**Question 1.b.** `tab_lieux[1]["ad_lieu"]`

**Question 2.** Les propositions correctes sont la **proposition 2** et la **proposition 3**. (Dans la proposition 1, la variable `dico` n’est pas définie dans la boucle.)

**Question 3.** L’appel renvoie le nombre de lieux de covoiturage de type « Sortie autoroute » qui possèdent au moins 100 places.

**Question 4.**

```text
def insee_max_places(table):
    maxi = table[0]["nb_places"]
    code_insee = table[0]["insee"]
    for dico in table:
        if dico["nb_places"] > maxi:
            maxi = dico["nb_places"]
            code_insee = dico["insee"]
    return code_insee
```

On peut aussi accepter `maxi = 0` et `code_insee = ""` pour l’initialisation (les nombres de places sont positifs).

**Question 5.**

```text
def moyenne_par_type(table, nom_type):
    total = 0
    nb = 0
    for dico in table:
        if dico["type"] == nom_type:
            total = total + dico["nb_places"]
            nb = nb + 1
    moyenne = total / nb
    return moyenne
```

Avec la table `tab1`, on obtient $(10 + 20) / 2 = 15$. On suppose qu’il existe au moins un lieu du type demandé (sinon `nb` vaut 0 et la division provoque une erreur).

**Partie B : base de données**

**Question 6.** L’attribut `code_insee` est la clé primaire de la relation `COMMUNE` : une clé primaire identifie chaque enregistrement de façon unique, donc deux enregistrements ne peuvent pas avoir la même valeur de `code_insee` (contrainte de relation, vérifiée par le SGBD).

**Question 7.**

```text
SELECT id_lieu, code_insee
FROM LIEU
WHERE type = 'Sortie autoroute' ;
```

**Question 8.** Le département est dans la relation `COMMUNE` : il faut une jointure.

```text
SELECT COUNT(LIEU.id_lieu)
FROM LIEU
JOIN COMMUNE ON LIEU.code_insee = COMMUNE.code_insee
WHERE COMMUNE.departement = 'JURA' ;
```

**Question 9.a.** L’attribut `code_insee` de la relation `LIEU` est une clé étrangère qui référence la clé primaire de `COMMUNE`. Des lieux de covoiturage sont encore rattachés à la commune `"40714"` : supprimer cette commune laisserait ces lieux faire référence à une commune qui n’existe plus. Le SGBD refuse la suppression pour respecter la contrainte de référence (intégrité référentielle).

**Question 9.b.**

```text
UPDATE LIEU
SET code_insee = '40146'
WHERE code_insee = '40714' ;
```

La liste de mots SQL donnée en début de partie ne contient pas `UPDATE` ni `SET` : cette liste n’est qu’indicative et la mise à jour d’une table se fait avec ces mots-clés du programme. Une fois cette mise à jour faite, la requête `DELETE` de la question 9.a peut être exécutée sans erreur.

<span id="sb-2023-AmeriqueNord-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : processus**

**Question 1.** Le processus 5468 est associé à l’application **GIMP** (`/snap/gimp/393/usr/bin/gimp`), logiciel de retouche d’images.

**Question 2.** C’est le processus de PID **1770** (`gnome-shell`) : sa colonne `TIME` vaut `00:00:51`, la plus grande valeur de l’extrait.

**Question 3.** C’est le processus de PID **1611** (`systemd --user`) : il est le parent (PPID) de 5 processus (1752, 1770, 5564, 5571 et 5615), alors que les autres en ont au plus 2.

**Question 4.** Le processus `ps` (PID 5629) a pour parent le processus 5622, dont la commande est **`bash`** : la commande `ps` a été lancée depuis l’interpréteur de commandes `bash` (ouvert dans le terminal `gnome-terminal-server`, PID 5571).

**Question 5.** En remontant les PPID à partir de 5629 :

$$1 \longrightarrow 1611 \longrightarrow 5571 \longrightarrow 5622 \longrightarrow 5629$$

(`init` $\to$ `systemd --user` $\to$ `gnome-terminal-server` $\to$ `bash` $\to$ `ps`).

**Partie B : ordonnancement**

**Question 6.**

- **Prêt** : le processus dispose de toutes les ressources nécessaires et attend que l’ordonnanceur lui attribue le processeur.

- **Élu** : le processus est en cours d’exécution sur le processeur.

- **Bloqué** : le processus attend une ressource ou un événement (entrée-sortie, lecture d’un fichier, ressource détenue par un autre processus…) ; il ne peut pas s’exécuter tant que cette attente n’est pas terminée.

**Question 7.** Déroulement (quantum de 2 unités ; un processus qui arrive est placé dans la file avant le processus interrompu au même instant) :

- de 0 à 2 : $P_1$ (reste 3) ; $P_2$ arrive à 1, file : $P_2, P_1$ ;

- de 2 à 4 : $P_2$ (reste 1) ; file : $P_1, P_2$ ;

- de 4 à 6 : $P_1$ (reste 1) ; $P_3$ arrive à 5, file : $P_2, P_3, P_1$ ;

- de 6 à 7 : $P_2$ (terminé) ;

- de 7 à 9 : $P_3$ (reste 2) ; file : $P_1, P_3$ ;

- de 9 à 10 : $P_1$ (terminé) ;

- de 10 à 12 : $P_3$ (terminé).

![](figures/5598ae7537b57413.svg){ .tikz loading=lazy }

**Partie C : logique booléenne**

**Question 8.**

|  a  |  b  | a ET b | NON(a ET b) |
|:---:|:---:|:------:|:-----------:|
|  0  |  0  |   0    |      1      |
|  0  |  1  |   0    |      1      |
|  1  |  0  |   0    |      1      |
|  1  |  1  |   1    |      0      |

**Question 9.**

|  a  |  b  | NON a | NON b | (NON a) OU (NON b) |
|:---:|:---:|:-----:|:-----:|:------------------:|
|  0  |  0  |   1   |   1   |         1          |
|  0  |  1  |   1   |   0   |         1          |
|  1  |  0  |   0   |   1   |         1          |
|  1  |  1  |   0   |   0   |         0          |

La dernière colonne est identique à celle de `NON(a ET b)` (question 8) pour les quatre combinaisons possibles de `a` et `b` : les deux expressions sont donc égales (loi de De Morgan).

<span id="sb-2023-AmeriqueNord-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : programmation orientée objet**

**Question 1.**

```text
class Personnage:
    def __init__(self, nom_clan, pts_vie, pts_force):
        self.clan = nom_clan
        self.vie = pts_vie
        self.force = pts_force
```

**Question 2.** Attributs : `clan`, `vie` et `force`. Méthodes : `__init__` (le constructeur), `attaque` et `defense`.

**Question 3.**

```text
luther = Personnage("Umbrella", 100, 15)
```

**Question 4.**

```text
    def attaque(self, autre_perso):
        autre_perso.vie = autre_perso.vie - self.force
        if autre_perso.vie > 0:
            return 1
        else:
            return 0
```

Avec l’exemple de l’énoncé, `luther.attaque(rayleigh)` fait passer `rayleigh.vie` de 120 à 105 et renvoie 1.

**Question 5.** Une **pile** : la dernière action enregistrée est la première annulée (LIFO).

**Partie B : arbres binaires de recherche**

**Question 6.a.** Hauteur : 3 (avec la convention de l’énoncé, un arbre réduit à un nœud a pour hauteur 1). Taille : 6.

**Question 6.b.** $46 < 89$ : on descend à gauche ; $46 > 28$ : à droite ; $46 < 65$ : 46 devient le fils gauche de 65.

![](figures/7798a3064555ba0d.svg){ .tikz loading=lazy }

**Question 7.a.** C’est le parcours **infixe** (sous-arbre gauche, racine, sous-arbre droit).

**Question 7.b.** Les valeurs sont affichées dans l’ordre croissant :

$$11,\ 28,\ 65,\ 89,\ 214,\ 320$$

**Question 8.**

```text
def recherche_dichotomique(arbre, ref_materiel):
    if est_vide(arbre):   # référence absente de l'arbre
        return -1
    elif ref_materiel < valeur_racine(arbre)[0]:
        return recherche_dichotomique(gauche(arbre), ref_materiel)
    elif ref_materiel > valeur_racine(arbre)[0]:
        return recherche_dichotomique(droit(arbre), ref_materiel)
    else:
        # référence présente, on renvoie la quantité
        return valeur_racine(arbre)[1]
```

Sur l’arbre de l’énoncé, la recherche de la référence 28 renvoie 3, celle de 65 renvoie 0 et celle de 46 renvoie $-1$.

## Corrigé — session 2023 — Amérique du Nord, jour 2

<span id="sb-2023-AmeriqueNord-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-AmeriqueNord-J2)

<span id="sb-2023-AmeriqueNord-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.a.** La requête renvoie le nom, le prénom et le numéro (de maillot) de toutes les joueuses de l’équipe de France. Sur l’extrait : `"Lefevre"`, `"Charline"`, 15.

**Question 1.b.**

```text
SELECT nom, prenom
FROM JOUEUSE
WHERE pays = 'Argentine' AND age >= 30 ;
```

**Question 2.a.**

```text
UPDATE JOUEUSE
SET age = 33
WHERE idjoueuse = 101 ;
```

On peut aussi accepter la condition `WHERE nom = ’Lefevre’ AND prenom = ’Charline’`, mais utiliser la clé primaire garantit de ne modifier que cette joueuse.

**Question 2.b.** Les valeurs sont données dans l’ordre des attributs de la relation :

```text
INSERT INTO JOUEUSE
VALUES (105, 'Angleterre', 'Warm', 'Suzanna', 29, 6) ;
```

**Question 3.a.**

```text
SELECT DISTINCT JOUEUSE.nom
FROM JOUEUSE
JOIN SELECTION ON JOUEUSE.idjoueuse = SELECTION.idjoueuse
WHERE SELECTION.points >= 10 ;
```

(`DISTINCT` évite d’obtenir plusieurs fois le nom d’une joueuse qui a marqué au moins 10 points dans plusieurs matchs ; on peut accepter la requête sans `DISTINCT`.)

**Question 3.b.** Chaque sélection de la joueuse 305 correspond à un enregistrement de la relation `SELECTION` :

```text
SELECT COUNT(idmatch)
FROM SELECTION
WHERE idjoueuse = 305 ;
```

**Question 3.c.**

```text
SELECT DISTINCT MATCH.stade
FROM MATCH
JOIN SELECTION ON MATCH.idmatch = SELECTION.idmatch
WHERE SELECTION.idjoueuse = 305 ;
```

**Partie B**

**Question 4.** Le trajet le plus court est **G $\to$ E $\to$ C $\to$ B** (Afrique, Moyen-Orient, Asie, Océanie) : 3 sauts. B n’est relié qu’à C, et C est voisin de E, lui-même voisin de G ; les autres trajets (par exemple G $\to$ D $\to$ A $\to$ C $\to$ B) comptent au moins 4 sauts.

**Question 5.**

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table du routeur F de l’Amérique du Sud</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Routeur suivant</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">A</td>
<td style="text-align: center;">A</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">B</td>
<td style="text-align: center;">A</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">C</td>
<td style="text-align: center;">A</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">D</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">E</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">G</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

(Chemins : F–A ; F–A–C–B ; F–A–C ; F–D ; F–D–E ; F–D–G. Chacun est l’unique plus court chemin, il n’y a pas d’égalité.)

**Question 6.** Une panne du **routeur D** (Europe). Sans D, F n’est plus relié qu’à A, A n’est plus relié qu’à C (et F), et G n’est plus relié qu’à E. Le seul chemin restant entre l’Afrique et l’Amérique du Sud est G $\to$ E $\to$ C $\to$ A $\to$ F, qui passe par le routeur d’Asie C. (La panne d’une seule liaison ne suffit pas : il resterait toujours un chemin passant par D.)

<span id="sb-2023-AmeriqueNord-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Hauteur : 4 (l’arbre vide a pour hauteur 0, une feuille seule a donc pour hauteur 1). Taille : 12 nœuds.

**Question 2.a.**

![](figures/bf64762714b8c15b.svg){ .tikz loading=lazy }

**Question 2.b.**

```text
cons(12,
     cons(10,
          cons(8, arbre_vide(), arbre_vide()),
          cons(11, arbre_vide(), arbre_vide())),
     cons(14,
          arbre_vide(),
          cons(16, arbre_vide(), arbre_vide())))
```

**Question 3.a.** Parcours infixe (sous-arbre gauche, racine, sous-arbre droit), en lisant 6 comme fils gauche de 12 :

$$10,\ 15,\ 7,\ 17,\ 8,\ 11,\ 4,\ 20,\ 6,\ 12,\ 14,\ 9$$

Sur la figure, 6 est dessiné presque à la verticale sous 12 : si on le lit comme fils droit, la fin du parcours devient …, 20, 12, 6, 14, 9 (les deux lectures justifiées sont acceptables).

**Question 3.b.** C’est la **proposition 2** : on parcourt le sous-arbre gauche, puis la racine, puis le sous-arbre droit.

```text
def parcours(arbre):
    if est_vide(arbre):
        return []
    else:
        return parcours(gauche(arbre)) + [racine(arbre)] + \
               parcours(droit(arbre))
```

(La proposition 1 donne un parcours préfixe, la proposition 3 un parcours postfixe.)

**Partie B**

**Question 4.** **Arbre 1** : ce n’est pas un ABR, car 9 est dans le sous-arbre droit de la racine 11 alors que $9 \leqslant 11$.  
**Arbre 2** : ce n’est pas un ABR, car 4 est dans le sous-arbre droit de 5 (fils gauche de 6) alors que $4 \leqslant 5$.  
L’arbre 3 est bien un arbre binaire de recherche.

**Question 5.** C’est le **parcours infixe**. Pour chaque nœud, toutes les valeurs de son sous-arbre gauche sont inférieures ou égales à sa valeur et toutes celles de son sous-arbre droit lui sont supérieures. Le parcours infixe traite d’abord tout le sous-arbre gauche, puis le nœud, puis tout le sous-arbre droit : en appliquant ce raisonnement à chaque nœud (récursivement), les valeurs sont obtenues dans l’ordre croissant.

**Question 6.a.** $16 > 11$ : on descend à droite ; $16 > 15$ : à droite ; $16 \leqslant 17$ : 16 devient le fils gauche de 17.

![](figures/fab68586132c39f9.svg){ .tikz loading=lazy }

**Question 6.b.**

![](figures/33bafe1d61bf3ae7.svg){ .tikz loading=lazy }

**Question 7.** On suppose que `inserer_dans_ABR(arbre, valeur)` *renvoie* l’arbre obtenu après insertion (cohérent avec l’interface, où `cons` construit un nouvel arbre) :

```text
def tri(T):
    """ Trie le tableau de nombres T."""
    arbre = arbre_vide()
    for x in T:
        arbre = inserer_dans_ABR(arbre, x)
    return parcours(arbre)
```

L’énoncé ne précise pas si l’insertion modifie l’arbre en place ; si c’est le cas, on écrit simplement `inserer_dans_ABR(arbre, x)` dans la boucle (les deux conventions sont acceptables si elles sont explicitées). Par exemple, `tri([5, 3, 7, 8, 4, 1, 9, 2, 6])` renvoie `[1, 2, 3, 4, 5, 6, 7, 8, 9]`.

<span id="sb-2023-AmeriqueNord-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** **Proposition 3** : `ls` affiche le contenu du répertoire courant.

**Question 1.b.** Les **propositions 1 et 4** :

- `cd ../alix/cours` : chemin relatif, `..` remonte de `camille` à `home`, puis on descend dans `alix` puis `cours` ;

- `cd /home/alix/cours` : chemin absolu, valable quel que soit le répertoire courant.

Les propositions 2 et 3 cherchent `cours` ou `alix` dans `camille`, où ils n’existent pas. (Le répertoire courant est `camille` : sous UNIX les noms sont sensibles à la casse.)

**Question 1.c.**

```text
cp fich2.txt ../camille/devoirs
```

On peut aussi accepter `cp fich2.txt /home/camille/devoirs/fich2.txt`.

**Question 2.a.** Le fichier `DS1.txt` appartient à l’utilisateur `root` (groupe `root`). Camille fait partie des « autres » utilisateurs, qui n’ont que le droit de lecture (`r``-``-`) : elle n’a pas le droit d’écriture sur ce fichier, donc elle ne peut ni le modifier ni le supprimer.

!!! remarque "Attention"

    En toute rigueur, sous UNIX, la suppression d’un fichier dépend du droit d’écriture sur le répertoire qui le contient (ici `devoirs`, dont les droits ne sont pas donnés) ; la question attend la réponse simplifiée ci-dessus, fondée sur les droits du fichier.

**Question 2.b.**

```text
chmod u+x,g-r,o-r algo.py
```

(`u+x` : Camille peut exécuter le fichier ; `g-r,o-r` : le groupe et les autres ne peuvent plus le lire. Écriture équivalente : `chmod u+x,go-r algo.py`.) Les droits deviennent `-rwx``-``-``-``-``-``-`. Les modes se séparent par une virgule ; une réponse calquée sur l’exemple de l’énoncé (`chmod u+x g-r o-r algo.py`, modes séparés par des espaces) est à accepter.

**Question 3.a.**

```text
def classement_type(L):
    photos = []
    sons = []
    videos = []
    for fichier in L:
        if fichier["type"] == "photo":
            photos.append(fichier)
        elif fichier["type"] == "son":
            sons.append(fichier)
        else:
            videos.append(fichier)
    return photos, sons, videos
```

**Question 3.b.**

```text
def photo_juillet(L):
    nb = 0
    for fichier in L:
        if fichier["type"] == "photo" and fichier["mois"] == 7:
            nb = nb + 1
    return nb
```

Sur l’extrait de `fichiers_vacances`, la fonction renvoie 1 (`plage.jpg`).

**Question 3.c.** La liste `photos_vacances` n’est pas définie dans l’énoncé : on travaille sur la liste des fichiers à stocker (`fichiers_vacances`, ou la liste `photos` obtenue en 3.a), la démarche est la même. Pour stocker le plus grand *nombre* de fichiers, on utilise un algorithme glouton :

1.  convertir la capacité de la clé dans l’unité des tailles : 64 Go $= 64 \times 10^6$ ko ;

2.  trier les fichiers par taille croissante ;

3.  parcourir les fichiers dans cet ordre en ajoutant leur taille à un total : tant que le total ne dépasse pas la capacité, on copie le fichier sur la clé ; dès qu’un fichier ne rentre plus, on s’arrête (les suivants sont encore plus gros).

Prendre toujours le plus petit fichier restant donne ici le nombre maximal de fichiers : remplacer un fichier choisi par un fichier plus gros ne peut jamais permettre d’en stocker davantage.

## Corrigé — session 2023 — Liban, jour 1

<span id="sb-2023-Liban-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Liban-J1)

<span id="sb-2023-Liban-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** La fonction est appelée **3 fois** : avec `’kayak’` (appel initial), puis `’aya’`, puis `’y’` ; ce dernier appel a une longueur inférieure à 2 et renvoie `True`.

**Question 2.a.** La fonction `tester_palindrome` s’appelle elle-même (ligne 8, `return tester_palindrome(chaine)`) : elle est donc récursive.

**Question 2.b.** À chaque appel récursif, la chaîne perd deux caractères (le premier et le dernier) : sa longueur, entier positif, diminue strictement. Après un nombre fini d’appels, elle devient inférieure à 2 et on atteint le cas de base (`len(chaine) < 2`), qui ne fait pas d’appel récursif. L’exécution peut aussi s’arrêter plus tôt si deux caractères extrêmes diffèrent (`return False`).

**Question 3.a.** `TypeError` : 53235 est un entier (`int`) et non une chaîne ; dès la ligne 2, `len(chaine)` est appelé sur un entier, ce qui provoque `TypeError: object of type ’int’ has no len()`.

**Question 3.b.** On vérifie le type du paramètre avant tout appel à `len`, avec un message clair :

```text
def tester_palindrome(chaine):
    assert type(chaine) == str, "le paramètre doit être une chaîne de caractères"
    if len(chaine) < 2:
        ...
```

On peut aussi accepter : `if type(chaine) != str:` suivi d’un `print` du message d’erreur et d’un `return`, ou d’un `raise TypeError("...")`.

**Question 4.** On compare le caractère d’indice `i` avec son symétrique d’indice `n - 1 - i`, pour `i` allant de 0 à la moitié de la chaîne.

```text
def est_palindrome(chaine):
    n = len(chaine)
    for i in range(n // 2):
        if chaine[i] != chaine[n - 1 - i]:
            return False
    return True
```

Vérifications : `’kayak’`, `’abba’`, `’a’`, `’’` donnent `True` ; `’ab’`, `’abca’`, `’nsi’` donnent `False`. On peut aussi accepter une version avec deux indices `gauche` et `droite` qui se rapprochent dans une boucle `while gauche < droite`.

<span id="sb-2023-Liban-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.**

| Attribut | Type | Justification |
|:---|:---|:---|
| `num_cage` | `INT` | numéro entier |
| `taille_cage` | `CHAR(5)` | toujours 5 lettres (petit, moyen, grand) |
| `secteur_cage` | `VARCHAR(10)` | texte de longueur variable (chat, chien, rongeur) |

On peut aussi accepter `VARCHAR(t)` pour `taille_cage` et toute longueur maximale suffisante (au moins 7) pour `secteur_cage`.

**Question 1.b.** La clé primaire de `reservation` est `num_reservation` (chaque réservation a un numéro différent).

**Question 1.c.** Les clés étrangères de `reservation` sont :

- `num_client`, qui fait référence à `client(num_client)` ;

- `num_animal`, qui fait référence à `animal(num_animal)` ;

- `num_cage`, qui fait référence à `cage(num_cage)`.

Elles relient chaque réservation au client, à l’animal et à la cage concernés (ce qui permet les jointures) et garantissent l’intégrité référentielle : on ne peut pas réserver pour un client, un animal ou une cage qui n’existe pas.

**Question 2.a.** Sur l’extrait de la table `animal`, les chiens sont les animaux 320, 423 et 491 :

| nom_animal |
|:-----------|
| Api        |
| Rex        |
| Rex        |

« Rex » apparaît deux fois : ce sont deux animaux différents (423 et 491).

**Question 2.b.**

```text
SELECT client.nom_client
FROM client
JOIN reservation ON reservation.num_client = client.num_client
WHERE reservation.num_cage = 23;
```

Sur les extraits, on obtient Morel (une fois par réservation, donc 4 fois).

**Question 2.c.** La base contient 491 animaux : le nouvel animal reçoit le numéro 492. Le propriétaire (342) existe déjà, on n’insère rien dans `client`.

```text
INSERT INTO animal
VALUES (492, 'Suki', 'chat', 'petit', 342);
```

**Question 3.a.** La fonction renvoie la liste des numéros de client des réservations dont la date de *début* vaut `’2022-08-23’` : réservations 44 (client 26) et 47 (client 345). Affichage :

```text
[26, 345]
```

**Question 3.b.**

```text
    compteur = 0
    for ligne in table:
        if ligne['num_client'] == numero_client:
            compteur = compteur + 1
    return compteur
```

Avec la table de l’énoncé, `nombre_reservation(reservation, 345)` renvoie 4 et `nombre_reservation(reservation, 26)` renvoie 1.

**Question 4.a.** Coûts : Fibre $10^8/10^9 = 0{,}1$ ; Fast-Ethernet $10^8/10^8 = 1$ ; Ethernet $10^8/10^7 = 10$. Le chemin R1–R2–R5 emprunte une liaison Fast-Ethernet (R1–R2) et une liaison fibre (R2–R5) : coût $1 + 0{,}1 = 1{,}1$.

**Question 4.b.** Sans la liaison R2–R5, R2 n’est plus relié qu’à R1 et ne sert plus. Il faut aller de R1 à R5 par R4 :

- R1–R4–R5 : Ethernet + Fast-Ethernet, coût $10 + 1 = 11$ ;

- R1–R3–R4–R5 : Ethernet + Fast-Ethernet + Fast-Ethernet, coût $10 + 1 + 1 = 12$.

OSPF retient la route de coût minimal : **R1–R4–R5** (coût 11).

<span id="sb-2023-Liban-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** $15\ 5\ -$ donne $10$ ; $4\ 12\ +$ donne $16$ ; puis $10\ 16\ \times$ donne **160**. C’est l’expression $(15 - 5) \times (4 + 12) = 160$.

**Question 2.** C’est le **parcours en profondeur postfixe (ou suffixe)** : on écrit le sous-arbre gauche, puis le sous-arbre droit, puis la racine. Pour la racine $-$ : on obtient d’abord 20, puis le parcours du sous-arbre $/$ (soit $11\ 3\ +\ 5\ 2\ +\ /$), puis $-$.

**Question 3.a.** Une pile est une structure **LIFO** : *Last In, First Out* (dernier entré, premier sorti).

**Question 3.b.** Le cinquième élément de la liste est l’opérateur `x` : on dépile l’arbre $+(2, 3)$ (sous-arbre droit), puis l’arbre réduit à 6 (sous-arbre gauche), et on empile l’arbre de racine $\times$. La pile contient alors **un seul élément** :

![](figures/e271bf7e22c1b8be.svg){ .tikz loading=lazy }

**Question 3.c.** L’expression est $6 \times (2 + 3) + (94 - 1)$ :

![](figures/8992add6d3cef841.svg){ .tikz loading=lazy }

**Question 4.** Un arbre construit par l’algorithme est soit une feuille (un entier, sans sous-arbre), soit un nœud opérateur ayant deux sous-arbres.

- instruction 1 : `est_vide(droit(arb))` (le nœud est une feuille) ;

- instruction 2 : `racine(arb)` (le nombre d’une feuille, ou le symbole de l’opérateur) ;

- instruction 3 : `gauche(arb)` ;

- instruction 4 : `evaluer(droit(arb))` (appel récursif sur l’opérande droit).

```text
def evaluer(arb):
    if est_vide(gauche(arb)) and est_vide(droit(arb)):
        res = racine(arb)
    elif racine(arb) == "+":
        res = evaluer(gauche(arb)) + evaluer(droit(arb))
    elif racine(arb) == "-":
        res = evaluer(gauche(arb)) - evaluer(droit(arb))
    elif racine(arb) == "*":
        res = evaluer(gauche(arb)) * evaluer(droit(arb))
    else:
        res = evaluer(gauche(arb)) / evaluer(droit(arb))
    return res
```

L’ordre gauche puis droit compte pour $-$ et $/$. Vérification : sur l’arbre de la question 3.c, `evaluer` renvoie $6 \times 5 + 93 = 123$ ; sur l’exemple $12\ 2\ /\ 4\ -\ 5\ 3\ \times\ +$ elle renvoie 17.

*Remarque :* la fonction teste le symbole `"*"` alors que la liste de la question 3 écrit `x` ; on suppose que la multiplication est codée `"*"` dans l’arbre (sinon le nœud `x` passerait dans le `else` et serait traité comme une division).

## Corrigé — session 2023 — Liban, jour 2

<span id="sb-2023-Liban-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Liban-J2)

<span id="sb-2023-Liban-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Une clé primaire identifie chaque enregistrement de façon unique : ses valeurs sont toutes distinctes dans la table.

- relation `prestations` : `id_prestation` (un numéro différent pour chaque prestation ; `id_client`, `date` ou `employe` se répètent) ;

- relation `clients` : `id_client` (un numéro différent pour chaque client).

**Question 1.b.** C’est la relation `prestations` qui possède une clé étrangère : `id_client`. Ses valeurs font référence à la clé primaire `id_client` de la relation `clients` (elle indique chez quel client la prestation a lieu).

**Question 1.c.** `id_client` est un entier (`INT`) ; `nom` est une chaîne de caractères (`TEXT` ou `VARCHAR`).

**Question 2.a.** La requête renvoie le nom et le téléphone des clients habitant Montélimar :

| **nom**  | **telephone** |
|:---------|:--------------|
| Ouellet  | 0475016031    |
| Foucault | 0475918885    |
| Croteau  | 0475460794    |
| Rivard   | 0475339127    |

**Question 2.b.** « Plus d’une heure » : la durée (entière) est strictement supérieure à 1.

```text
SELECT date, heure_debut
FROM prestations
WHERE duree > 1 AND employe = 'Didier';
```

(On obtient 7 prestations : le 15/06/2020 à 15:00, le 16/06/2020 à 14:00, le 17/06/2020 à 09:00, le 18/11/2020 à 09:00 et à 14:00, le 19/11/2020 à 09:00 et à 14:00.)

**Question 3.** Les clients chez qui Sylvie est intervenue (5231, 5229, 5230, 5234, 5232), chacun une seule fois grâce à `DISTINCT` :

| **nom**   |
|:----------|
| Foucault  |
| Rouze     |
| Bonenfant |
| Rivard    |
| Croteau   |

**Question 4.a.** Le tarif horaire dépend du type de prestation et non de la prestation elle-même. Si on l’ajoute dans `prestations`, le même tarif est répété sur chaque ligne du même type (*redondance*) : cela occupe de la place, et surtout un changement de tarif obligerait à modifier toutes les lignes concernées, avec le risque d’oublier une ligne ou de saisir deux tarifs différents pour un même type (*incohérence* des données). De plus, on ne peut pas enregistrer le tarif d’un type de prestation qui n’a encore jamais été réalisé.

**Question 4.b.** On crée une relation `tarifs` qui associe à chaque type de prestation son tarif horaire ; l’attribut `type` de `prestations` devient une clé étrangère vers cette relation. Clés primaires soulignées, clés étrangères précédées de #.

```text
tarifs((*\underline{type}*), tarif_horaire)
prestations((*\underline{id\_prestation}*), #id_client, date, heure_debut, duree, #type, employe)
clients((*\underline{id\_client}*), nom, adresse, code_postal, ville, telephone)
```

`prestations.id_client` fait référence à `clients.id_client` et `prestations.type` fait référence à `tarifs.type`.

On peut aussi accepter : `tarifs(``id_tarif``, type, tarif_horaire)` avec une clé étrangère `#id_tarif` à la place de `type` dans `prestations`.

<span id="sb-2023-Liban-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Les liaisons sont A–B, B–D, D–E, E–F, F–G, A–C, B–C et C–F. On cherche pour chaque routeur le chemin vers G qui traverse le moins de routeurs ; la distance compte les routeurs *intermédiaires* (comme la ligne donnée : A $\to$ C $\to$ F $\to$ G traverse C et F, distance 2).

| Routeur | destination | passerelle | interface | distance |
|:--------|:------------|:-----------|:----------|:---------|
| A       | G           | C          | eth0      | 2        |
| B       | G           | C          | eth2      | 2        |
| C       | G           | F          | eth0      | 1        |
| D       | G           | E          | eth1      | 2        |
| E       | G           | F          | eth1      | 1        |
| F       | G           | G          | eth1      | 0        |

Chemins retenus : B $\to$ C $\to$ F $\to$ G ; C $\to$ F $\to$ G ; D $\to$ E $\to$ F $\to$ G (plus court que D $\to$ B $\to$ C $\to$ F $\to$ G) ; E $\to$ F $\to$ G ; F est relié directement à G (aucun routeur traversé). Si l’on comptait plutôt le nombre de sauts (convention habituelle de RIP), chaque distance serait augmentée de 1, mais la ligne pré-remplie de A impose ici le comptage des routeurs intermédiaires.

**Question 2.** Le montant brut est déjà calculé ; on applique la réduction de 10 % ou de 20 % selon la tranche, puis on renvoie le montant.

```text
    if montant >= 100 and montant < 200 :
        montant = montant - montant*0.10
    elif montant >= 200 :
        montant = montant - montant*0.20
    return montant
```

Exemples : la commande n°343 (55 €) n’a pas de réduction ; une commande de 112 € coûte 100,80 € ; une commande de 204 € coûte 163,20 €. On peut aussi écrire `montant = montant * 0.8` à la ligne 16.

**Question 3.a.** On coupe la liste en deux jusqu’à obtenir des listes d’un élément, puis on fusionne deux à deux :

![](figures/40569332113c941f.svg){ .tikz loading=lazy }

**Question 3.b.** Proposition 1 :

```text
    while i1 < len(liste1) and i2 < len(liste2):
```

On compare `liste1[i1]` et `liste2[i2]` tant qu’il reste des éléments dans *les deux* listes ; dès que l’une est épuisée, les deux boucles suivantes recopient la fin de l’autre. Avec les propositions 2 et 3, la boucle continue quand une liste est épuisée et `liste1[i1]` ou `liste2[i2]` provoque une erreur `IndexError` (par exemple pour `fusion([46, 108], [53, 55])`). La proposition 4 est fausse (elle compare `liste1[i1 + 1]` et sort de la liste) et, en plus, mal écrite (parenthèse en trop).

**Question 3.c.** On coupe la liste en son milieu, on trie récursivement chaque moitié, puis on fusionne les deux moitiés triées.

```text
def tri_fusion(liste):
    if len(liste) <= 1:
        return liste
    milieu = len(liste) // 2
    gauche = tri_fusion(liste[0:milieu])
    droite = tri_fusion(liste[milieu:len(liste)])
    return fusion(gauche, droite)
```

`tri_fusion([140,115,78,94])` renvoie bien `[78, 94, 115, 140]`, et la liste `sommes` donne `[46, 53, 55, 78, 94, 108, 115, 140]`.

<span id="sb-2023-Liban-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** **Arbre 3.** Le nœud 20 est dans le sous-arbre droit de la racine 29 (fils gauche de 46), alors que $20 < 29$ : la propriété d’ABR n’est pas respectée. (Les arbres 1 et 2 vérifient la propriété en chaque nœud.)

**Question 2.a.** Instanciation de `a0` : un seul nœud, donc deux sous-arbres vides.

```text
a0 = ABR(18, None, None)
```

Insertion des deux feuilles (12 se place à gauche de 18, 36 à droite) :

```text
a0 = a0.inserer_noeud(12)
a0 = a0.inserer_noeud(36)
```

La docstring dit que la méthode *renvoie* un nouvel ABR, d’où la réaffectation de `a0`. On peut aussi accepter `a0.inserer_noeud(12)` puis `a0.inserer_noeud(36)` si l’on comprend, comme le texte de la question, que la méthode modifie l’objet `a0` (l’énoncé est ambigu sur ce point).

**Question 2.b.** On part de la racine 3 ; chaque valeur descend à droite si elle est supérieure ou égale au nœud rencontré, à gauche sinon :

![](figures/6cf2aa925f36e835.svg){ .tikz loading=lazy }

**Question 2.c.** Avec la convention de l’énoncé (un seul nœud : hauteur 1), la hauteur est le nombre de nœuds de la plus longue branche.

- `a1` : branche 24 – 21 – 19 – 3 (ou 20), hauteur **4** ;

- `a2` : branche 3 – 20 – 21 – 23 – 32 – 35 – 39, hauteur **7**.

**Question 2.d.** (On lit la ligne 6 avec ses deux-points : `elif self.sa_droit is None:`.)

```text
    # arbre avec une racine et seulement un sous-arbre droit
```

```text
    # arbre avec une racine et deux sous-arbres (gauche et droit)
         return 1 + max(self.sa_gauche.calculer_hauteur(), self.sa_droit.calculer_hauteur())
```

La hauteur est 1 (la racine) plus la plus grande des hauteurs des deux sous-arbres. On obtient bien 4 pour `a1` et 7 pour `a2`.

**Question 3.a.** Si la valeur est à la racine, on a trouvé ; sinon on descend du côté où elle peut se trouver ; si ce côté est vide, la valeur est absente.

```text
    if v == self.valeur:
```

```text
    elif v < self.valeur and self.sa_gauche is not None:
```

```text
        return self.sa_droit.rechercher_valeur(v)
```

```text
        return False
```

**Question 3.b.** Dans `a1`, la recherche de 20 passe par 24 ($20 < 24$, à gauche), 21 ($20 < 21$, à gauche), 19 ($20 > 19$, à droite) puis 20 (trouvé) : la méthode est appelée **4 fois** (contre 7 pour 39 dans `a2`, arbre plus haut).

**Question 4.a.** Le pivot est le sous-arbre droit de racine 25. Son sous-arbre gauche (22) devient le sous-arbre droit de 20 ; l’arbre de racine 20 ainsi modifié devient le sous-arbre gauche de 25, qui devient la nouvelle racine :

![](figures/c13fe877526c32c4.svg){ .tikz loading=lazy }

**Question 4.b.** On échange les rôles de gauche et de droite dans `rotation_droite` :

```text
def rotation_gauche(self):
    """ Renvoie une instance d'un ABR apres une rotation gauche
        On suppose qu'il existe un sous-arbre droit"""
    pivot = self.sa_droit
    self.sa_droit = pivot.sa_gauche
    pivot.sa_gauche = self
    return ABR(pivot.valeur, pivot.sa_gauche, pivot.sa_droit)
```

Appliquée à l’arbre de la question 4.a, cette méthode renvoie bien l’arbre dessiné ci-dessus. On peut aussi accepter `return pivot` à la dernière ligne.

## Corrigé — session 2023 — Centres étrangers, jour 1

<span id="sb-2023-CentresEtrangers-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-CentresEtrangers-J1)

<span id="sb-2023-CentresEtrangers-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** `description`(`id_description` : INT, `resume` : TEXT (ou VARCHAR), `duree` : INT, `#id_emission` : INT)

- clé primaire : `id_description` (chaque description a un identifiant unique) ;

- clé étrangère : `id_emission`, qui fait référence à la clé primaire `id_emission` de la relation `emission`.

**Question 2.a.** La requête affiche le thème et l’année des podcasts de l’émission 10081 :

| `theme` | `annee` |
|:---|:--:|
| Le système d’enseignement supérieur français est-il juste et efficace ? | 2022 |
| Trois innovations pour la croissance future (1/3) : La révolution blockchain. | 2021 |

**Question 2.b.**

```text
SELECT theme FROM podcast WHERE annee = 2019;
```

**Question 2.c.**

```text
SELECT theme, annee FROM podcast ORDER BY annee;
```

**Question 3.a.** La requête affiche la liste des thèmes des podcasts, chaque thème n’apparaissant qu’une seule fois (sans doublon) : « Le poids de la souveraineté numérique française », présent dans les podcasts 4 et 40, n’est affiché qu’une fois (5 lignes au lieu de 6).

**Question 3.b.**

```text
DELETE FROM podcast WHERE id_podcast = 40;
```

**Question 4.a.**

```text
UPDATE emission SET animateur = 'Emmanuel L.'
WHERE nom = 'Le Temps du débat';
```

(On accepte aussi `WHERE id_emission = 10175`.)

**Question 4.b.**

```text
INSERT INTO emission VALUES (12850, 'Hashtag', 'France inter', 'Mathieu V.');
```

**Question 5.** Il faut joindre les trois relations : `podcast` et `description` sont reliées par l’intermédiaire de l’émission.

```text
SELECT podcast.theme, emission.nom, description.resume
FROM podcast
JOIN emission ON podcast.id_emission = emission.id_emission
JOIN description ON description.id_emission = emission.id_emission
WHERE description.duree < 5;
```

!!! remarque "Attention"

    Attention : la relation `description` n’indique pas le podcast décrit, seulement l’émission. L’émission 10081 ayant deux podcasts et deux résumés de 4 minutes, la requête renvoie 4 lignes, dont 2 associent un thème au résumé de l’autre podcast. C’est la réponse attendue compte tenu du schéma donné ; pour l’éviter, il faudrait ajouter dans `description` une clé étrangère `id_podcast` et faire la jointure `ON description.id_podcast = podcast.id_podcast`.

<span id="sb-2023-CentresEtrangers-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** $2 = 00000010_2$ et $13 = 8 + 4 + 1 = 00001101_2$, d’où :

`10100100.10110010.00000010.00001101`

**Question 1.b.** Avec /24, les 24 premiers bits (les trois premiers octets) forment la partie réseau ; on met à 0 les 8 bits de la partie hôte (dernier octet). L’adresse du réseau est **164.178.2.0** (164.178.2.0/24).

**Question 2.** Avec RIP on minimise le nombre de sauts. Un paquet de A vers G traverse au minimum 3 liaisons (G n’est voisin ni de B ni de D, qui sont les voisins de A). Les chemins optimaux sont :

A $\to$ B $\to$ E $\to$ G A $\to$ D $\to$ E $\to$ G A $\to$ D $\to$ F $\to$ G

**Question 3.a.** Coûts : Ethernet $10^9/10^8 = 10$ ; Fast-Ethernet $10^9/10^9 = 1$ ; Fibre $10^9/10^{10} = 0{,}1$.

![](figures/020d0465a23fb436.svg){ .tikz loading=lazy }

**Question 3.b.** On compare les coûts des chemins de A vers G :

- A $\to$ D $\to$ F $\to$ G : $10 + 1 + 1 = 12$ ;

- A $\to$ B $\to$ C $\to$ H $\to$ G : $1 + 10 + 0{,}1 + 1 = 12{,}1$ ;

- A $\to$ B $\to$ E $\to$ D $\to$ F $\to$ G : $1 + 10 + 0{,}1 + 1 + 1 = 13{,}1$ ;

- A $\to$ D $\to$ E $\to$ G : $10 + 0{,}1 + 10 = 20{,}1$ ; A $\to$ B $\to$ E $\to$ G : $21$.

Le chemin suivi avec OSPF est **A $\to$ D $\to$ F $\to$ G** (coût 12).

**Question 3.c.** Si F est en panne, les liaisons D–F et F–G disparaissent. Le meilleur chemin devient **A $\to$ B $\to$ C $\to$ H $\to$ G**, de coût $1 + 10 + 0{,}1 + 1 = 12{,}1$ (les autres chemins coûtent au moins 20,1).

<span id="sb-2023-CentresEtrangers-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Le tuple `couleurs` a 4 éléments, d’indices 0 à 3 :

```text
def ajout(f):
    couleurs = ("bleu", "rouge", "jaune", "vert")
    indice = randint(0, 3)
    enfiler(f, couleurs[indice])
    return f
```

**Question 2.** On défile jusqu’à ce que la file soit vide :

```text
def vider(f):
    while not est_vide(f):
        defiler(f)
```

**Question 3.** Chaque couleur défilée est affichée puis rangée dans `stock` ; on remet ensuite tout dans `sequence`, dans le même ordre (c’est une file) :

```text
def affich_seq(sequence):
    stock = creer_file_vide()
    ajout(sequence)
    while not est_vide(sequence) :
        c = defiler(sequence)
        affichage(c)
        time.sleep(0.5)
        enfiler(stock, c)
    while not est_vide(stock) :
        enfiler(sequence, defiler(stock))
```

**Question 4.a.** Le `...` est `==`, et les zones sont :

- ZONE A : `affich_seq(sequence)` (ajout d’une couleur et affichage) ;

- ZONE B : `defiler(sequence)` ;

- ZONE C : `enfiler(stock,c_seq)` (on garde la couleur trouvée) ;

- ZONE D : `vider(sequence)` (erreur : la boucle s’arrête) ;

- ZONE E : `while not est_vide(stock):` ;

- ZONE F : `enfiler(sequence, defiler(stock))` (on reconstitue la séquence).

```text
def tour_de_jeu(sequence):
    affich_seq(sequence)
    stock = creer_file_vide()
    while not est_vide(sequence) :
        c_joueur = saisie_joueur()
        c_seq = defiler(sequence)
        if c_joueur == c_seq:
            enfiler(stock,c_seq)
        else:
            vider(sequence)
    while not est_vide(stock):
        enfiler(sequence, defiler(stock))
```

En cas de victoire, toutes les couleurs sont passées dans `stock` puis reviennent dans `sequence` : la séquence est conservée.

!!! remarque "Attention"

    Attention (erreur du sujet) : avec les seules propositions de la liste, en cas d’erreur, les couleurs déjà trouvées par le joueur sont dans `stock` et sont remises dans `sequence` par les zones E et F : la séquence n’est donc pas complètement vidée (vérifié par exécution : séquence rouge, bleu, rouge, rouge et erreur sur la 3<sup>e</sup> couleur, il reste rouge, bleu). La complétion ci-dessus est la plus cohérente avec la liste ; pour respecter exactement l’énoncé, il faudrait ajouter `vider(stock)` dans le `else`.

**Question 4.b.** On répète le tour de jeu indéfiniment avec une boucle `while True`. En cas d’erreur, on vide aussi `stock` pour que la séquence reparte bien de zéro ; au tour suivant, `affich_seq` ajoute une nouvelle couleur à la séquence (vide ou non).

```text
def tour_de_jeu(sequence):
    while True:
        affich_seq(sequence)
        stock = creer_file_vide()
        while not est_vide(sequence):
            c_joueur = saisie_joueur()
            c_seq = defiler(sequence)
            if c_joueur == c_seq:
                enfiler(stock, c_seq)
            else:
                vider(sequence)
                vider(stock)
        while not est_vide(stock):
            enfiler(sequence, defiler(stock))
```

On peut aussi accepter : ajouter l’appel récursif `tour_de_jeu(sequence)` à la fin de la fonction (dans les deux cas, victoire ou erreur), avec `vider(stock)` dans le `else` ; mais Python limite le nombre d’appels récursifs imbriqués, la boucle est donc préférable.

## Corrigé — session 2023 — Centres étrangers, jour 2

<span id="sb-2023-CentresEtrangers-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-CentresEtrangers-J2)

<span id="sb-2023-CentresEtrangers-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.a.** La partie réseau est 192.168.5 ; l’adresse du routeur F doit commencer par 192.168.5, avec un dernier octet compris entre 1 et 254 et différent de 3 (déjà utilisé), par exemple : **192.168.5.254** (ou 192.168.5.1).

**Question 1.b.** Le dernier octet donne $2^8 = 256$ valeurs, mais 192.168.5.0 (adresse du réseau) et 192.168.5.255 (adresse de diffusion) sont réservées : on peut connecter au plus $256 - 2 =$ **254 machines** (routeur compris, soit 253 machines en plus du routeur).

**Question 2.a.** Le masque du réseau B est **255.255.240.0**.

**Question 2.b.** On prend une machine du réseau B, par exemple 192.168.2.2, et on fait un ET logique octet par octet avec le masque :

- 1<sup>er</sup> et 2<sup>e</sup> octets : le masque vaut 255 (`11111111`), l’octet est conservé : 192 et 168 ;

- 3<sup>e</sup> octet : $\begin{array}{rl} & \texttt{00000010} \quad (2)\\ \text{ET} & \texttt{11110000} \quad (240)\\ \hline = & \texttt{00000000} \quad (0) \end{array}$

- 4<sup>e</sup> octet : le masque vaut 0, le résultat est 0.

L’adresse du réseau B est **192.168.0.0** (on obtient la même chose avec 192.168.2.3).

!!! remarque "Attention"

    Remarque : avec ce masque (/20), la plage du réseau B (192.168.0.0 à 192.168.15.255) contient aussi les adresses des réseaux A, E et F : la figure est incohérente (un masque 255.255.255.0 conviendrait mieux), mais le calcul demandé reste celui-ci.

**Question 2.c.** Les quatre routeurs sont reliés en boucle : il existe toujours deux chemins entre deux réseaux. Si une liaison ou un routeur tombe en panne, les paquets peuvent passer par l’autre chemin (redondance, tolérance aux pannes). On peut aussi accepter : répartir le trafic entre plusieurs chemins.

**Partie B**

**Question 1.a.** Entre A et E : un seul chemin de longueur minimale (2 sauts), **A $\to$ B $\to$ E**.  
Entre F et B : il faut 3 sauts (F est relié à D et H, qui ne sont pas voisins de B) ; quatre chemins sont possibles :

F $\to$ D $\to$ A $\to$ B F $\to$ D $\to$ G $\to$ B F $\to$ H $\to$ E $\to$ B F $\to$ H $\to$ G $\to$ B

**Question 1.b.** Distances en nombre de sauts :

<table>
<tbody>
<tr>
<td colspan="3" style="text-align: left;">Table de routage du routeur E</td>
<td style="text-align: center;"></td>
<td colspan="3" style="text-align: left;">Table de routage du routeur G</td>
</tr>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Routeur suivant</td>
<td style="text-align: center;">Distance</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Routeur suivant</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">A</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">A</td>
<td style="text-align: center;">B ou D</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">B</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">C</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">D ou H</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">D</td>
<td style="text-align: center;">G</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">F</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">E</td>
<td style="text-align: center;">E</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">G</td>
<td style="text-align: center;">G</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">F</td>
<td style="text-align: center;">D ou H</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">H</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">1</td>
</tr>
</tbody>
</table>

(Quand deux routeurs suivants sont possibles, un seul suffit dans la table.)

**Question 2.a.** Coûts des liaisons ($10^8/\text{débit}$) : 1 Mbit/s $\to$ 100 ; 10 Mbit/s $\to$ 10 ; 100 Mbit/s $\to$ 1 ; 1 Gbit/s $\to$ 0,1 ; 10 Gbit/s $\to$ 0,01.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage du routeur F</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Routeur suivant</td>
<td style="text-align: center;">Coût total</td>
</tr>
<tr>
<td style="text-align: center;">A</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">1,1</td>
</tr>
<tr>
<td style="text-align: center;">B</td>
<td style="text-align: center;"><strong>H</strong></td>
<td style="text-align: center;">10,11</td>
</tr>
<tr>
<td style="text-align: center;">C</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;">1,1</td>
</tr>
<tr>
<td style="text-align: center;">D</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;"><strong>0,1</strong></td>
</tr>
<tr>
<td style="text-align: center;">E</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">10,1</td>
</tr>
<tr>
<td style="text-align: center;">G</td>
<td style="text-align: center;">D</td>
<td style="text-align: center;"><strong>1,1</strong></td>
</tr>
<tr>
<td style="text-align: center;">H</td>
<td style="text-align: center;">H</td>
<td style="text-align: center;">0,1</td>
</tr>
</tbody>
</table>

Justifications : B est atteint par F $\to$ H $\to$ E $\to$ B, de coût $0{,}1 + 10 + 0{,}01 = 10{,}11$ ; D est voisin direct (1 Gbit/s, coût 0,1) ; G par F $\to$ D $\to$ G, coût $0{,}1 + 1 = 1{,}1$ (le chemin F $\to$ H $\to$ G a le même coût).

**Question 2.b.** On compare les chemins de E vers D :

- E $\to$ H $\to$ F $\to$ D : $10 + 0{,}1 + 0{,}1 = 10{,}2$ ;

- E $\to$ G $\to$ D : $10 + 1 = 11$ ;

- E $\to$ B $\to$ G $\to$ D ou E $\to$ B $\to$ A $\to$ D : $0{,}01 + 10 + 1 = 11{,}01$.

Le chemin emprunté est **E $\to$ H $\to$ F $\to$ D** (coût 10,2).

<span id="sb-2023-CentresEtrangers-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.**

| `age` | `taille` | `poids` |
|:-----:|:--------:|:-------:|
|   6   |   1.70   |   100   |

**Question 1.b.**

```text
SELECT nom, age FROM animal
WHERE nom_espece = 'bonobo'
ORDER BY age;
```

**Question 2.a.** Clé primaire : `nom_espece`, car chaque espèce n’apparaît qu’une fois dans la relation et son nom l’identifie de façon unique.  
Clé étrangère : `num_enclos`, qui fait référence à la clé primaire `num_enclos` de la relation `enclos` (enclos où vivent les animaux de l’espèce).

**Question 2.b.**

- `animal`(`id_animal`, `nom`, `age`, `taille`, `poids`, `#nom_espece`)

- `enclos`(`num_enclos`, `ecosysteme`, `surface`, `struct`, `date_entretien`)

- `espece`(`nom_espece`, `classe`, `alimentation`, `#num_enclos`)

**Question 3.a.**

```text
UPDATE espece SET classe = 'mammifères'
WHERE nom_espece = 'ornithorynque';
```

**Question 3.b.** On choisit une clé non utilisée, par exemple 179 ; le petit vient de naître (âge 0), la taille est en mètres :

```text
INSERT INTO animal VALUES (179, 'Serge', 0, 0.80, 30, 'lama');
```

(Toute autre clé libre convient.)

**Question 4.a.**

```text
SELECT animal.nom, animal.nom_espece
FROM animal
JOIN espece ON animal.nom_espece = espece.nom_espece
JOIN enclos ON espece.num_enclos = enclos.num_enclos
WHERE enclos.struct = 'vivarium' and espece.alimentation = 'carnivore';
```

(La requête joint en fait trois tables, et non deux comme l’annonce l’énoncé.)

**Question 4.b.**

```text
SELECT COUNT(*)
FROM animal
JOIN espece ON animal.nom_espece = espece.nom_espece
WHERE espece.classe = 'oiseaux';
```

<span id="sb-2023-CentresEtrangers-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** `bonjour(’Alan’)` renvoie la chaîne `’Bonjour Alan !’` (en lisant `def bonjour(nom):`, car il manque les deux-points dans l’énoncé).

**Question 1.b.** `x` et `y` sont de type booléen (`bool`). `une_chaine[2]` vaut `’n’` et `une_chaine[3]` vaut `’j’`, donc `x` vaut `False` ; `une_chaine[4]` et `une_chaine[1]` valent `’o’`, donc `y` vaut `True`.

**Question 1.c.**

```text
def occurrences_lettre(une_chaine, une_lettre):
    nb = 0
    for c in une_chaine:
        if c == une_lettre:
            nb = nb + 1
    return nb
```

Par exemple, `occurrences_lettre(’Bonjour’, ’o’)` renvoie 2.

**Question 2.a.** Dans l’ordre alphabétique : chameau \< gnou \< pingouin \< python \< renard. Avec 5 nœuds, la hauteur minimale est 3 (un arbre de hauteur 2 a au plus 3 nœuds). On place le mot médian, `pingouin`, à la racine, par exemple :

![](figures/e8800bbbdca5de8d.svg){ .tikz loading=lazy }

(D’autres arbres de hauteur 3 conviennent, par exemple avec `gnou` à la racine.)

**Question 2.b.** La hauteur maximale est 5 : chaque nœud n’a qu’un fils (arbre filiforme). Par exemple, en insérant les mots dans l’ordre alphabétique :

![](figures/0b0538796d8dd067.svg){ .tikz loading=lazy }

(Tout arbre filiforme respectant la propriété d’ABR convient, par exemple l’insertion dans l’ordre alphabétique inverse.)

**Question 3.a.** `mystere` compte les nœuds : 0 pour un arbre vide, sinon 1 (la racine) plus les nœuds des deux sous-arbres. Elle renvoie donc la taille de l’arbre, c’est-à-dire le nombre de mots qu’il contient : **336531**.

**Question 3.b.** La hauteur d’un arbre vide est 0 ; sinon c’est 1 plus la plus grande des hauteurs des deux sous-arbres :

```text
def hauteur(un_abr):
    if un_abr.est_vide():
        return 0
    else:
        hg = hauteur(un_abr.sous_arbre_gauche)
        hd = hauteur(un_abr.sous_arbre_droit)
        if hg > hd:
            return 1 + hg
        else:
            return 1 + hd
```

**Question 4.a.**

```text
if len(liste_mots[i]) == longueur and liste_mots[i][position] == lettre :
```

(Le test sur la longueur doit être fait en premier : il évite une erreur d’indice sur les mots trop courts.)

**Question 4.b.** Le premier appel renvoie les mots de 3 lettres dont la lettre d’indice 2 (la dernière) est `’x’` ; le second garde parmi eux ceux dont la lettre d’indice 1 est `’a’`. On obtient les mots de 3 lettres se terminant par `’ax’` : `[’fax’, ’max’]`.

**Question 4.c.** On enchaîne trois recherches, une par lettre connue (indices 2, 3 et 4) :

```text
>>> chercher_mots(chercher_mots(chercher_mots(liste_mots_francais,5,'t',2),5,'e',3),5,'r',4)
```

On peut aussi procéder en plusieurs étapes :

```text
>>> mots_t = chercher_mots(liste_mots_francais, 5, 't', 2)
>>> mots_te = chercher_mots(mots_t, 5, 'e', 3)
>>> chercher_mots(mots_te, 5, 'r', 4)
```

## Corrigé — session 2023 — Asie, jour 2

<span id="sb-2023-Asie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Asie-J2)

<span id="sb-2023-Asie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Dans une table RIP, une destination à distance 1 est un voisin direct. On lit donc les liaisons : A–B, A–C (table de A), B–C, B–D (table de B), C–E (table de C) et D–E (table de D). Les autres lignes (distance 2) sont cohérentes avec ces six liaisons.

![](figures/286018c883a1b7fb.svg){ .tikz loading=lazy }

**Question 2.** E est relié directement à C et à D. Une table possible :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur E</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Destination</td>
<td style="text-align: left;">Passe par</td>
<td style="text-align: left;">Distance</td>
</tr>
<tr>
<td style="text-align: left;">A</td>
<td style="text-align: left;">C</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">B</td>
<td style="text-align: left;">C</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">C</td>
<td style="text-align: left;">C</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">D</td>
<td style="text-align: left;">D</td>
<td style="text-align: left;">1</td>
</tr>
</tbody>
</table>

Pour B, « passe par D » avec la distance 2 convient aussi (E–C–B et E–D–B font tous deux 2 sauts), d’où « une table possible ».

**Question 3.** Sans la liaison A–C, le seul voisin de A est B : toutes les routes passent par B.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur A</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Destination</td>
<td style="text-align: left;">Passe par</td>
<td style="text-align: left;">Distance</td>
</tr>
<tr>
<td style="text-align: left;">B</td>
<td style="text-align: left;">B</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">C</td>
<td style="text-align: left;">B</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">D</td>
<td style="text-align: left;">B</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">E</td>
<td style="text-align: left;">B</td>
<td style="text-align: left;">3</td>
</tr>
</tbody>
</table>

C est atteint par A–B–C, D par A–B–D et E par A–B–C–E (ou A–B–D–E), soit 3 sauts.

**Partie B**

**Question 1.** $10^8/10^7 = 10$ et $10^8/10^8 = 1$ :

| **Type de liaison** | Ethernet | Fast-Ethernet | Fibre  |
|:--------------------|:--------:|:-------------:|:------:|
| **Débit**           |  $10^7$  |    $10^8$     | $10^9$ |
| **Coût**            |    10    |       1       |  0,1   |

**Question 2.** Les six chemins de R1 à R4 (sans repasser par un même routeur) : R1–R5–R4 ; R1–R5–R3–R4 ; R1–R3–R4 ; R1–R3–R5–R4 ; R1–R2–R3–R4 ; R1–R2–R3–R5–R4.

**Question 3.** Avec Ethernet = 10, Fast-Ethernet = 1 et Fibre = 0,1 :

| Chemin         | Calcul                   | Coût total |
|:---------------|:-------------------------|:----------:|
| R1–R5–R4       | $10 + 10$                |     20     |
| R1–R5–R3–R4    | $10 + 1 + 10$            |     21     |
| R1–R3–R4       | $1 + 10$                 |     11     |
| R1–R3–R5–R4    | $1 + 1 + 10$             |     12     |
| R1–R2–R3–R4    | $0{,}1 + 0{,}1 + 10$     |    10,2    |
| R1–R2–R3–R5–R4 | $0{,}1 + 0{,}1 + 1 + 10$ |    11,2    |

OSPF retient le chemin de coût minimal : **R1–R2–R3–R4** (coût 10,2).

**Partie C**

**Question 1.** Avec /16, les 16 premiers bits (les deux premiers octets, 172.20) forment la partie réseau ; on met les deux autres octets à 0 : adresse du réseau `172.20.0.0` (soit `172.20.0.0/16`).

**Question 2.** Il reste $32 - 16 = 16$ bits pour la partie hôte, soit $2^{16} = 65\,536$ adresses. On retire l’adresse du réseau (172.20.0.0) et l’adresse de diffusion (172.20.255.255) : $2^{16} - 2 = 65\,534$ machines. On peut aussi accepter 65 533 si l’on retire en plus l’interface du routeur, à condition de le justifier.

**Question 3.** Toute adresse `172.20.x.y` du réseau, différente de l’adresse du réseau, de l’adresse de diffusion et des adresses déjà utilisées (172.20.14.26 pour PC1, 172.20.14.254 pour le routeur). Par exemple `172.20.14.27/16`.

**Question 4.** On écrit chaque octet sur 8 bits : $172 = 128+32+8+4$, $20 = 16+4$, $14 = 8+4+2$, $16 = 16$, d’où

$$\texttt{10101100.00010100.00001110.00010000}$$

**Question 5.** Selon le système d’exploitation : `ipconfig` sous Windows ; `ip a` (ou `ip addr`, `ifconfig`) sous Linux ; `ifconfig` sous macOS. Le système du PC2 n’étant pas précisé, toute commande correcte pour le système nommé convient.

<span id="sb-2023-Asie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Clés primaires soulignées, clé étrangère précédée de # :

`candidats(``identifiant`` : INTEGER, prenom : TEXT, nom : TEXT, email : TEXT, telephone : TEXT, moyenne : REAL, #id_etab : INTEGER)`

`etablissements(``id_etab`` : INTEGER, etablissement : TEXT, adresse : TEXT, mail : TEXT, proviseur : TEXT)`

Toute représentation équivalente (par exemple deux tableaux reliés par une flèche de `candidats.id_etab` vers `etablissements.id_etab`) convient.

**Question 1.b.** La clé étrangère de `candidats` est `id_etab` : la ligne `FOREIGN KEY("id_etab") REFERENCES "etablissements"("id_etab")` indique que cet attribut fait référence à la clé primaire `id_etab` de la relation `etablissements`. Il relie chaque candidat à son établissement, et sa valeur doit exister dans `etablissements`.

**Question 1.c.** L’établissement Acamus a pour `id_etab` 2 (figure 4).

```text
INSERT INTO candidats (identifiant, prenom, nom, email, telephone, moyenne, id_etab)
VALUES (8, 'Jacques', 'HADDY', 'jacques.haddy@gmail.com', '98 76 54 32 10', 9.75, 2);
```

Sans liste d’attributs, les valeurs doivent suivre l’ordre de création de la relation (identifiant, prenom, nom, email, telephone, moyenne, id_etab), et non l’ordre de la liste de l’énoncé. Le téléphone est de type `TEXT` : il s’écrit entre apostrophes.

**Question 2.a.** Seuls Lydie HECTOR (18.5), Mathis PARIS (19.5) et Roman LAMI (19.5) ont une moyenne strictement supérieure à 12.5 :

| prenom | nom    |
|:-------|:-------|
| Lydie  | HECTOR |
| Mathis | PARIS  |
| Roman  | LAMI   |

**Question 2.b.**

```text
SELECT nom, prenom, moyenne
FROM candidats
WHERE id_etab = 1;
```

Résultat : APPA Kevin 12.2 ; TOU Claire 9.5 ; PARIS Mathis 19.5.

**Question 2.c.** On garde les moyennes strictement inférieures à 16, triées par ordre alphabétique des noms :

| nom   | moyenne |
|:------|--------:|
| APPA  |    12.2 |
| PASTA |    11.5 |
| TARDI |    11.5 |
| TOU   |     9.5 |

**Question 3.** La consigne est mal définie (aucun attribut « notes » ; voir la remarque de l’énoncé). Lecture retenue : on classe selon la moyenne des candidats, ce qui demande une jointure entre les deux relations.

```text
SELECT etablissements.etablissement, etablissements.proviseur
FROM etablissements
JOIN candidats ON candidats.id_etab = etablissements.id_etab
ORDER BY candidats.moyenne;
```

Résultat (une ligne par candidat, donc 7 lignes) : Vinci / Gerard LECHEF (9.5), Gbrassens / Philippe STAR deux fois (11.5), Vinci / Gerard LECHEF (12.2), Acamus / Camille PREMIERE (18.5), puis Vinci et Acamus (19.5, dans un ordre quelconque). Les répétitions sont normales : les mots-clés autorisés ne permettent pas de les éliminer. On peut aussi accepter toute autre interprétation cohérente et explicitée, l’essentiel étant une jointure correcte et un `ORDER BY` sur un attribut pertinent.

<span id="sb-2023-Asie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Convention utilisée dans ce corrigé : le Départ est la position 0, la case `plateau[k]` est à la position $k+1$ et l’Arrivée à la position `len(plateau) + 1`.

**Question 1.a.** Le plus haut score est **8** : on saute $-2$, on passe par 4 et $-1$, on saute $-2$, puis on passe par 1 et 4 avant l’Arrivée ($4 - 1 + 1 + 4 = 8$, déplacements `"XSDXSDD"`).

**Question 1.b.** Il faut passer par toutes les cases (ne jamais sauter) : chaque case rapporte un nombre de points positif, donc sauter une case ne peut que faire perdre des points.

**Question 2.a.** Le score est la somme de toutes les valeurs du plateau.

```text
def parcours1(e):
    total = 0
    for valeur in e:
        total = total + valeur
    return total
```

**Question 2.b.** Depuis le Départ, chaque saut passe une case : le joueur s’arrête sur la 2<sup>e</sup>, la 4<sup>e</sup>, la 6<sup>e</sup>… case, c’est-à-dire les indices 1, 3, 5… de la liste. Comme le nombre de cases est impair, le dernier saut arrive exactement sur l’Arrivée.

```text
def parcours2(e):
    total = 0
    for i in range(1, len(e), 2):
        total = total + e[i]
    return total
```

Par exemple `parcours2([1, 2, 3, 4, 5])` renvoie $2 + 4 = 6$.

**Question 3.** On lit la chaîne de gauche à droite : `"D"` avance d’une case (1 caractère), `"XS"` avance de deux cases (2 caractères). Dès que la position atteint l’Arrivée, on renvoie le score.

```text
def score(plateau, deplacements):
    total = 0
    position = 0                 # case Départ
    arrivee = len(plateau) + 1
    i = 0                        # indice dans la chaîne
    while i < len(deplacements):
        if deplacements[i] == "D":
            position = position + 1
            i = i + 1
        else:                    # "XS"
            position = position + 2
            i = i + 2
        if position >= arrivee:
            return total
        total = total + plateau[position - 1]
    return total
```

Vérification : `score([4, -3, -1, 3, -2, -3], "DDXSDDD")` renvoie $4 - 3 + 3 - 2 - 3 = -1$.

**Question 4.**

```text
def meilleur(plateau) :
    score_max = parcours1(plateau)
    for i in range(1000) :
        d = genere(len(plateau) + 1)
        s = score(plateau, d)
        if s > score_max :
            score_max = s
    return score_max
```

`range(1000)` pour les 1000 déplacements, `s > score_max` pour garder le meilleur score. Comme `"D"` fait avancer d’une case et `"XS"` (2 caractères) de deux, la longueur d’une chaîne est le nombre de pas : il en faut `len(plateau) + 1` pour aller du Départ à l’Arrivée.

*Remarque :* le sujet est ambigu sur l’argument de `genere` (« le nombre de cases du plateau ») : avec `genere(len(plateau))`, les chaînes s’arrêtent sur la dernière case sans atteindre l’Arrivée (sur l’exemple, on obtient 3 au lieu de 4). On peut accepter toute réponse cohérente et justifiée avec les fonctions `score` et `genere` du candidat.

**Question 5.** On ajoute au hasard `"D"` ou `"XS"` tant que la longueur `n` n’est pas atteinte ; quand il ne reste qu’un caractère à placer, on est obligé d’ajouter `"D"` (sinon la chaîne aurait $n + 1$ caractères).

```text
from random import randint

def genere(n):
    d = ""
    while len(d) < n:
        if len(d) == n - 1 or randint(0, 1) == 0:
            d = d + "D"
        else:
            d = d + "XS"
    return d
```

Par exemple `genere(8)` peut renvoyer `"DXSDXSXS"`. Avec ces fonctions, `meilleur([4, -3, -1, 3, -2, -3])` renvoie 4 (en pratique, 1000 tirages suffisent largement à trouver le chemin optimal sur ce petit plateau).

## Corrigé — session 2023 — Polynésie, jour 1

<span id="sb-2023-Polynesie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Polynesie-J1)

<span id="sb-2023-Polynesie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** L’attribut `id_equipe` est la clé primaire de la table `Equipe` : deux enregistrements ne peuvent pas avoir la même valeur. Or la valeur 11 est déjà utilisée (équipe de Charnay) : l’insertion viole la contrainte de clé primaire (contrainte d’entité) et le SGBD la refuse.

**Question 1.b.** Un numéro de téléphone n’est pas un nombre sur lequel on calcule : c’est une suite de caractères. Il commence par un 0 (qui serait perdu avec un type entier), il contient ici des espaces et il peut contenir d’autres caractères (`+33`, points, tirets…). On choisit donc une chaîne de caractères `VARCHAR(20)`, de longueur suffisante pour tous les formats.

**Question 1.c.**

| **nom** | **adresse**                              | **telephone**  |
|:--------|:-----------------------------------------|:---------------|
| Lyon    | 451 cours Emile Zola, 69100 Villeurbanne | 04 05 06 07 08 |

**Question 1.d.** La requête renvoie **12** : `COUNT(*)` compte le nombre d’enregistrements (de lignes) de la table `Equipe`, c’est-à-dire le nombre d’équipes de la ligue.

**Question 1.e.**

```text
SELECT nom FROM Equipe ORDER BY nom;
```

**Question 1.f.**

```text
UPDATE Equipe SET nom = 'Tarbes' WHERE id_equipe = 4;
```

**Question 2.a.** Chaque joueuse appartient à une équipe : l’attribut `id_equipe` de `Joueuse` fait le lien avec la table `Equipe`. En le déclarant clé étrangère, le SGBD garantit l’intégrité référentielle : on ne peut associer une joueuse qu’à une équipe qui existe réellement dans la table `Equipe`.

**Question 2.b.** Des joueuses (et des matchs) font référence à cette équipe par la clé étrangère `id_equipe`. Supprimer l’équipe laisserait ces enregistrements pointer vers une équipe qui n’existe plus : le SGBD refuse la suppression (contrainte de référence). Il faut d’abord supprimer (ou rattacher à une autre équipe) les enregistrements qui y font référence, puis supprimer l’équipe.

**Question 2.c.** Le nom de l’équipe est dans la table `Equipe` : il faut une jointure.

```text
SELECT Joueuse.nom, Joueuse.prenom
FROM Joueuse
JOIN Equipe ON Joueuse.id_equipe = Equipe.id_equipe
WHERE Equipe.nom = 'Angers'
ORDER BY Joueuse.nom;
```

Sur l’extrait donné, on obtient Sigmundova Jodie Cornelie puis Slonjsak Iva.

**Question 3.a.** Un match est identifié par son numéro ; on stocke sa date, les deux équipes et les deux scores :

<table>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><strong>Match</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>id_match</span></td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">date_match</td>
<td style="text-align: left;">DATE</td>
</tr>
<tr>
<td style="text-align: left;">#id_equipe_dom</td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">#id_equipe_ext</td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">score_dom</td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">score_ext</td>
<td style="text-align: left;">INT</td>
</tr>
</tbody>
</table>

Les deux clés étrangères `Match.id_equipe_dom` (équipe qui joue à domicile) et `Match.id_equipe_ext` (équipe qui joue en déplacement) font référence à la clé primaire `Equipe.id_equipe` de la table `Equipe`.

**Question 3.b.** Villeneuve d’Ascq a l’identifiant 3 et Bourges l’identifiant 6 :

```text
INSERT INTO Match
VALUES (10, '2021-10-23', 3, 6, 73, 78);
```

**Question 4.a.** Une statistique concerne une joueuse lors d’un match :

<table>
<thead>
<tr>
<th colspan="2" style="text-align: left;"><strong>Statistique</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>#id_match</span></td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;"><span>#id_joueuse</span></td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">points</td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">rebonds</td>
<td style="text-align: left;">INT</td>
</tr>
<tr>
<td style="text-align: left;">passes_decisives</td>
<td style="text-align: left;">INT</td>
</tr>
</tbody>
</table>

La clé primaire est le couple `(id_match, id_joueuse)` (une seule ligne de statistiques par joueuse et par match). `Statistique.id_match` référence `Match.id_match` et `Statistique.id_joueuse` référence `Joueuse.id_joueuse`. L’équipe n’est pas stockée : on la retrouve grâce à la joueuse.

**Question 4.b.** Avec le schéma précédent, il faut deux jointures :

```text
SELECT Equipe.nom, Joueuse.nom, Joueuse.prenom, Statistique.points,
       Statistique.rebonds, Statistique.passes_decisives
FROM Statistique
JOIN Joueuse ON Statistique.id_joueuse = Joueuse.id_joueuse
JOIN Equipe ON Joueuse.id_equipe = Equipe.id_equipe
WHERE Statistique.id_match = 53
ORDER BY Equipe.nom;
```

!!! remarque "Attention"

    Difficulté du sujet : dans l’extrait, les joueuses d’une même équipe sont classées par points décroissants (18, 15, 10 puis 18, 12, 4), ce qu’aucun des mots clés annoncés ne permet (il faudrait `ORDER BY Equipe.nom, Statistique.points DESC`), et l’extrait ne montre que trois joueuses par équipe. On accepte donc toute requête affichant les bonnes colonnes pour les joueuses du match n° 53, quel que soit l’ordre.

<span id="sb-2023-Polynesie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Avec un quantum d’un cycle, chaque processus exécute un cycle à son tour ; le processus 20 se termine au 5<sup>e</sup> cycle, le processus 32 au 8<sup>e</sup> :

11, 20, 32, 11, 20, 32, 11, 32, 11

**Question 1.b.** Avec un quantum de deux cycles :

11, 11, 20, 20, 32, 32, 11, 11, 32

(Le processus 20 se termine dès son premier passage ; au second tour, 11 exécute ses deux derniers cycles et 32 son dernier.) On peut aussi accepter la suite des allocations du processeur : 11, 20, 32, 11, 32.

**Question 2.a.**

```text
liste_attente = [Processus(11, 4), Processus(20, 2), Processus(32, 3)]
```

**Question 2.b.**

```text
    def execute_un_cycle(self):
        self.reste_a_faire = self.reste_a_faire - 1

    def change_etat(self, nouvel_etat):
        self.etat = nouvel_etat

    def est_termine(self):
        return self.reste_a_faire == 0
```

**Question 2.c.** Le processus garde le processeur tant qu’il n’a pas épuisé son quantum et qu’il n’est pas terminé (les parenthèses permettent d’écrire la condition sur deux lignes) :

```text
def tourniquet(liste_attente, quantum):
    ordre_execution = []
    while liste_attente != []:
        processus = liste_attente.pop(0)
        processus.change_etat("En cours d'exécution")
        compteur_tourniquet = 0
        while (compteur_tourniquet < quantum
               and not processus.est_termine()):
            ordre_execution.append(processus.pid)
            processus.execute_un_cycle()
            compteur_tourniquet = compteur_tourniquet + 1
        if not processus.est_termine():
            processus.change_etat("Suspendu")
            liste_attente.append(processus)
        else:
            processus.change_etat("Terminé")
    return ordre_execution
```

Avec la liste de la question 2.a, `tourniquet(liste_attente, 1)` renvoie `[11, 20, 32, 11, 20, 32, 11, 32, 11]` et `tourniquet(liste_attente, 2)` renvoie `[11, 11, 20, 20, 32, 32, 11, 11, 32]`, conformément à la question 1.

<span id="sb-2023-Polynesie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** L’instruction `from math import sqrt` importe la fonction `sqrt` du module `math` : on peut ensuite l’appeler directement sous le nom `sqrt`.

**Question 1.b.** Les nombres réels sont représentés en machine par des flottants écrits en binaire sur un nombre limité de bits. Les nombres 0,1 et 0,2 n’ont pas d’écriture binaire finie : ils sont arrondis, et la somme calculée vaut `0.30000000000000004`, qui n’est pas égale à l’arrondi de 0,3. Il ne faut donc pas tester l’égalité de deux flottants avec `==`.

**Question 1.c.** Un tuple est un objet non modifiable (immuable) : on peut lire ses éléments (`point_A[0]` vaut 3) mais pas les modifier par affectation. Pour « changer » l’abscisse, il faut créer un nouveau tuple, par exemple `point_A = (2, point_A[1])`.

**Question 2.a.**

```text
        self.longueur = sqrt((point2[0] - point1[0])**2
                             + (point2[1] - point1[1])**2)
```

**Question 2.b.** Pour ne construire qu’un seul des segments \[AB\] et \[BA\], on associe le point d’indice `i` uniquement aux points d’indices `j > i` :

```text
def liste_segments(liste_points):
    n = len(liste_points)
    segments = []
    for i in range(n - 1):
        for j in range(i + 1, n):
            seg = Segment(liste_points[i], liste_points[j])
            segments.append(seg)
    return segments
```

On peut aussi accepter `range(n)` pour la première boucle (pour `i = n - 1`, la boucle intérieure est vide).

**Question 2.c.** Le point d’indice 0 donne $n-1$ segments, celui d’indice 1 en donne $n-2$, …, celui d’indice $n-2$ en donne 1. La liste `segments` a donc pour longueur

$$(n-1) + (n-2) + \cdots + 2 + 1 = \frac{n(n-1)}{2}.$$

**Question 2.d.** Le corps de la boucle intérieure (création d’un segment et ajout en fin de liste) se fait en temps constant et il est exécuté $\frac{n(n-1)}{2}$ fois : la complexité en temps de `liste_segments` est quadratique, en $O(n^2)$.

**Question 3.a.**

```text
def plus_court_segment(segments):
    if len(segments) == 1:
        return segments[0]
    seg_gauche = plus_court_segment(moitie_gauche(segments))
    seg_droit = plus_court_segment(moitie_droite(segments))
    if seg_gauche.longueur <= seg_droit.longueur:
        return seg_gauche
    else:
        return seg_droit
```

Comme le nuage contient au moins deux points, la liste de segments n’est jamais vide, et chaque moitié d’une liste d’au moins deux éléments contient au moins un élément : les appels récursifs aboutissent toujours au cas de base.

**Question 4.a.**

```text
nuage_points = [(3, 4), (2, 3), (-3, -1)]
```

**Question 4.b.**

```text
segments = liste_segments(nuage_points)
plus_court = plus_court_segment(segments)
print(plus_court.p1, plus_court.p2)
```

L’affichage obtenu est `(3, 4) (2, 3)` : les points A et B sont les plus proches ($AB = \sqrt{2} \approx 1{,}41$, contre $AC = \sqrt{61} \approx 7{,}81$ et $BC = \sqrt{41} \approx 6{,}40$).

## Corrigé — session 2023 — Polynésie, jour 2

<span id="sb-2023-Polynesie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Polynesie-J2)

<span id="sb-2023-Polynesie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Chaque nœud de cet arbre a au plus deux fils, et chaque fils est repéré comme fils gauche ou fils droit (le nœud 5 n’a qu’un fils droit, 1) : c’est un arbre binaire.

**Question 1.b.** Ce n’est pas un arbre binaire de recherche. Dans un ABR, toutes les valeurs du sous-arbre gauche d’un nœud sont inférieures à sa valeur et toutes celles du sous-arbre droit lui sont supérieures. Or 7 est dans le sous-arbre gauche du nœud 6 alors que $7 > 6$ (de même, 4 est dans le sous-arbre droit de 13 alors que $4 < 13$).

**Question 2.a.** Ligne 3 complétée :

```text
assert isinstance(mini, int) and isinstance(maxi, int) and mini <= maxi
```

**Question 2.b.** Chaque appel avec $\texttt{maxi} - \texttt{mini} > 2$ provoque deux appels récursifs ; les appels avec un écart de 2 sont des cas de base :

![](figures/ce71c04df1000368.svg){ .tikz loading=lazy }

Il y a donc six appels récursifs, dans l’ordre : `construire(0,4)`, `construire(0,2)`, `construire(2,4)`, `construire(4,8)`, `construire(4,6)`, `construire(6,8)`.

**Question 2.c.** Chaque cas de base `construire(a, a+2)` renvoie une feuille de valeur $a+1$ :

![](figures/b1bff45c9bd5bcfc.svg){ .tikz loading=lazy }

**Question 2.d.** `construire(0,3)` : l’écart vaut 3, la racine vaut $3//2 = 1$, le sous-arbre gauche est `construire(0,1)` (feuille 0) et le sous-arbre droit `construire(1,3)` (feuille 2).

![](figures/cc131ba3b55d1bd9.svg){ .tikz loading=lazy }

**Question 2.e.** Le parcours infixe (sous-arbre gauche, racine, sous-arbre droit) donne : 1, 2, 3, 4, 5, 6, 7. Un arbre binaire est un ABR si et seulement si son parcours infixe donne les valeurs dans l’ordre croissant : c’est le cas ici, donc l’arbre est un arbre binaire de recherche.

**Question 2.f.** Dans un ABR, le maximum est le nœud le plus à droite : on descend vers la droite tant que c’est possible.

```text
def maximum(abr):
    if abr is None:
        return None
    elif abr.droit is None:
        return abr.valeur
    else :
        return maximum(abr.droit)
```

**Question 3.a.**

- `mystere(abr_7_noeuds,5,[])` renvoie `[6, 4, 5]` ($5 < 6$ : on va à gauche ; $5 > 4$ : on va à droite ; on trouve 5) ;

- `mystere(abr_7_noeuds,6,[])` renvoie `[6]` (6 est la racine) ;

- `mystere(abr_7_noeuds,2,[])` renvoie `[]` : on passe par 6, 4 puis 3 ; comme $2 < 3$ et que 3 n’a pas de fils gauche, on atteint un arbre vide et la fonction renvoie la liste vide.

**Question 3.b.** La fonction `mystere` recherche la valeur `x` dans l’ABR. Si `x` est présente, elle renvoie la liste des valeurs des nœuds rencontrés depuis la racine jusqu’au nœud contenant `x` (le chemin d’accès à `x`) ; sinon elle renvoie une liste vide.

<span id="sb-2023-Polynesie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** L’appareil à raclette a l’`id_objet` 4. Dans la table `Possede`, il est associé aux membres 1 et 2 : il s’agit de **Mohamed Ali** et de **Fernando Alonso**.

**Question 1.b.** Le seul `id_membre` absent de la table `Possede` est 5 : il s’agit de **Harry Kane**.

**Question 2.a.**

| **nom** | **prenom** |
|:-------:|:----------:|
| Dupont  |  Antoine   |
|  Kane   |   Harry    |

**Question 2.b.**

```text
SELECT tarif FROM Objet WHERE description = 'Scie circulaire';
```

(Résultat : 15.)

**Question 2.c.**

```text
UPDATE Objet SET tarif = 15
WHERE description = 'Nettoyeur haute pression';
```

On peut aussi accepter la condition `WHERE id_objet = 1`.

**Question 2.d.**

```text
INSERT INTO Membre VALUES (6, 'Renard', 'Wendie', '69100');
```

**Question 3.a.** Une clé primaire ne peut pas prendre deux fois la même valeur. Avec le couple `(id_objet, id_membre)` comme clé primaire, un membre ne pourrait réserver un objet donné qu’**une seule fois** : il lui serait impossible de louer à nouveau le même objet à une autre date. Par exemple, les réservations 3 et 4 (la perforatrice louée deux fois par Mohamed Ali) ne pourraient pas coexister dans la table.

**Question 3.b.** L’attribut `id_membre` est une clé étrangère des tables `Possede` et `Reservation` qui référence la clé primaire de `Membre`. Or Mohamed Ali (`id_membre` 1) apparaît dans `Possede` (objets 4 et 6) et dans `Reservation` (réservations 3 et 4). Le supprimer de `Membre` laisserait ces enregistrements faire référence à un membre qui n’existe plus : la contrainte d’intégrité référentielle provoque une erreur.

**Question 3.c.** Il faut d’abord supprimer les enregistrements qui font référence à ce membre :

```text
DELETE FROM Reservation WHERE id_membre = 1;
DELETE FROM Possede WHERE id_membre = 1;
```

La requête de l’énoncé peut ensuite supprimer Mohamed Ali de la table `Membre`. L’ordre entre ces deux requêtes est indifférent, mais elles doivent précéder la suppression dans `Membre`.

**Question 4.a.**

```text
SELECT COUNT(*)
FROM Reservation
JOIN Membre ON Reservation.id_membre = Membre.id_membre
WHERE Membre.nom = 'Alonso' AND Membre.prenom = 'Fernando';
```

Avec les données de l’énoncé, le résultat est 3 (réservations 2, 5 et 6).

!!! remarque "Attention"

    Les réservations 5 et 6 de l’énoncé sont identiques (même objet, même membre, mêmes dates) : il s’agit vraisemblablement d’une ligne dupliquée. Sans elle, le résultat serait 2 ; la requête demandée reste la même.

**Question 4.b.**

```text
SELECT Membre.nom, Membre.prenom
FROM Membre
JOIN Possede ON Membre.id_membre = Possede.id_membre
JOIN Objet ON Possede.id_objet = Objet.id_objet
WHERE Objet.description = 'Appareil à raclette';
```

On retrouve Ali Mohamed et Alonso Fernando (question 1.a).

<span id="sb-2023-Polynesie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** On relie chaque processus à son parent grâce à la colonne PPID :

![](figures/9909933a0018f63a.svg){ .tikz loading=lazy }

Le processus 9617 (`/usr/lib/firefox/firefox`) est le parent des processus 9657, 9697, 9750 et 9794 ; le processus 9794 est lui-même le parent du processus 9795.

**Question 1.b.** Le premier processus de `firefox` (PID 9617) a pour PPID 8887 : il a été lancé par la commande `bash` (l’interpréteur de commandes du terminal `pts/0`).

**Question 1.c.** `kill 9617` : on supprime le processus parent de `firefox`, dont tous les autres processus `firefox` descendent. Il ne faut pas supprimer le processus 8887 (`bash`), qui n’est pas un processus de `firefox`. On peut aussi accepter la commande qui donne explicitement tous les PID : `kill 9617 9657 9697 9750 9794 9795`.

**Question 2.a.**

![](figures/ee919c22d24cbed2.svg){ .tikz loading=lazy }

Un processus prêt devient élu lors de sa mise en exécution ; s’il doit attendre une ressource (entrée-sortie…), il est bloqué et passe en attente ; au déblocage, il redevient prêt.

**Question 2.b.** Instants de terminaison lus sur le chronogramme : P3 à 5, P4 à 9, P1 à 12 et P2 à 18.

|     Processus     |    P1     |    P2     |   P3    |   P4    |
|:-----------------:|:---------:|:---------:|:-------:|:-------:|
| Temps d’exécution | $12-0=12$ | $18-2=16$ | $5-3=2$ | $9-7=2$ |

Moyenne : $\dfrac{12+16+2+2}{4} = \dfrac{32}{4} = 8$ cycles.

**Question 2.c.** À l’instant 2, P1 et P2 ont la même durée restante (6) : P1, arrivé avant, est choisi. À l’instant 4, P3 (durée restante 2) est le plus court. À l’instant 8, P1 et P4 ont tous deux une durée restante de 2 : P1, arrivé avant, est choisi.

![](figures/b2d1ebd1244bb99d.svg){ .tikz .tikz-inline loading=lazy }

**Question 2.d.** Nouveaux instants de terminaison : P3 à 6, P1 à 10, P4 à 12 et P2 à 18.

|     Processus     |    P1     |    P2     |   P3    |    P4    |
|:-----------------:|:---------:|:---------:|:-------:|:--------:|
| Temps d’exécution | $10-0=10$ | $18-2=16$ | $6-3=3$ | $12-7=5$ |

Moyenne : $\dfrac{10+16+3+5}{4} = \dfrac{34}{4} = 8{,}5$ cycles. Cette moyenne est plus grande que la précédente (8 cycles) : ce nouvel ordonnancement est **moins performant**.

**Question 3.a.** La longueur de la liste d’un processus en attente est sa durée restante. On parcourt la liste d’attente en cherchant la plus petite longueur ; la comparaison stricte `<` garde, en cas d’égalité, le premier processus trouvé, c’est-à-dire le plus ancien (la liste d’attente est dans l’ordre d’arrivée).

```text
def choix_processus(liste_attente):
    if liste_attente != []:
        mini = len(liste_attente[0])
        indice = 0
        for i in range(1, len(liste_attente)):
            if len(liste_attente[i]) < mini:
                mini = len(liste_attente[i])
                indice = i
        return indice
```

**Question 3.b.** À chaque tour, on exécute un cycle du processus choisi : on retire le premier élément de sa liste et on l’ajoute à la liste d’exécution ; si le processus est terminé (liste vide), on le retire de la liste d’attente.

```text
def ordonnancement(liste_proc):
    execution = []
    attente = scrutation(liste_proc, [])
    while attente != []:
        indice = choix_processus(attente)
        processus = attente[indice]
        execution.append(processus.pop(0))
        if processus == []:
            attente.pop(indice)
        attente = scrutation(liste_proc, attente)
    return execution
```

Avec les listes `p1` à `p4` de l’énoncé, `ordonnancement(liste_proc)` renvoie la liste suivante, qui correspond au chronogramme de la question 2 :

```text
['1.8', '1.7', '1.6', '3.2', '3.1', '1.5', '1.4', '4.2', '4.1',
 '1.3', '1.2', '1.1', '2.6', '2.5', '2.4', '2.3', '2.2', '2.1']
```

!!! remarque "Attention"

    Dans le code de l’énoncé, la fonction s’appelle `ordonancement` (un seul « n ») : on a rétabli le nom `ordonnancement` utilisé dans le texte. On suppose aussi, comme l’énoncé le suggère, que `scrutation` n’ajoute pas à la liste d’attente un processus qui s’y trouve déjà ou qui est terminé (liste vide).

## Corrigé — session 2023 — Métropole, jour 1

<span id="sb-2023-Metropole-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Metropole-J1)

<span id="sb-2023-Metropole-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Une clé primaire doit identifier chaque enregistrement de la relation : deux enregistrements différents ne peuvent pas avoir la même valeur pour cet attribut (contrainte d’unicité), et cette valeur doit toujours être renseignée.

**Question 1.b.** Une commande relie un client à un meuble :

- `idClient` contient l’`id` d’un enregistrement de `Clients` : il indique quel client a passé la commande ;

- `idMeuble` contient l’`id` d’un enregistrement de `Meubles` : il indique quel meuble est commandé.

Ces clés étrangères assurent aussi la cohérence de la base (contrainte de référence) : on ne peut pas enregistrer une commande pour un client ou un meuble qui n’existe pas.

**Question 1.c.** `Meubles (``id``, intitule, prix, stock, description)`

La clé primaire est `id` (plusieurs meubles ont le même intitulé, par exemple `’skap’`, donc `intitule` ne convient pas). Cette relation n’a pas de clé étrangère.

**Question 2.** La requête renvoie les deux armoires `’skap’` :

| id  | stock | description              |
|:---:|:-----:|:-------------------------|
| 62  |   2   | Armoire blanche 3 portes |
| 63  |   3   | Armoire noire 3 portes   |

**Question 3.**

```text
SELECT nom, prenom
FROM Clients
WHERE ville = 'Paris';
```

**Question 4.**

```text
UPDATE Meubles
SET stock = 50
WHERE id = 98;
```

On sélectionne le meuble par sa clé primaire `id` : une condition sur l’intitulé modifierait tous les meubles `’hylla’`.

**Question 5.**

```text
INSERT INTO Meubles (id, intitule, prix, stock, description)
VALUES (65, 'matta', 95.99, 25, 'Tapis vert à pois rouges');
```

La liste des attributs peut être omise si les valeurs sont données dans l’ordre du schéma.

**Question 6.** Il faut une jointure entre `Clients` et `Commandes` :

```text
SELECT Clients.nom, Clients.prenom
FROM Clients
JOIN Commandes ON Clients.id = Commandes.idClient
WHERE Commandes.date = '30/04/2021';
```

Un client qui a passé plusieurs commandes ce jour-là apparaît plusieurs fois. On peut aussi accepter `SELECT DISTINCT Clients.nom, Clients.prenom`, qui supprime ces doublons.

<span id="sb-2023-Metropole-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Chaque routeur est relié à au moins deux autres routeurs et les liaisons forment des boucles (par exemple R1-R2-R3 et R2-R3-R4-R5) : chaque liaison appartient à une boucle. Si une liaison est coupée, on peut donc toujours faire le tour de la boucle par l’autre côté : tous les routeurs restent reliés entre eux, et donc tous les sites aussi.

**Question 2.** On suit les tables à partir du routeur de SiteB : R2 envoie vers R3, R3 vers R4, R4 vers R5, et R5 est relié directement à SiteC. Le chemin est :

$$\text{SiteB} \to \text{R2} \to \text{R3} \to \text{R4} \to \text{R5} \to \text{SiteC}.$$

**Question 3.** On cherche, depuis R1, le chemin qui traverse le moins de routeurs :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur R1 (RIP)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Suivant</td>
<td style="text-align: center;">Nombre de sauts</td>
</tr>
<tr>
<td style="text-align: center;">SiteA</td>
<td style="text-align: center;">Local</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">SiteB</td>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">SiteC</td>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">SiteD</td>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

(SiteB : R1-R2 ; SiteC : R1-R2-R5 ; SiteD : R1-R3-R4.)

**Question 4.** RIP ne tient compte que du nombre de sauts, pas du débit des liaisons. D’après la question 3, les paquets de R1 vers SiteC passent par R1-R2-R5, donc par la Liaison2 qui est très lente, alors que le chemin R1-R3-R4-R5, avec un saut de plus, utilise des liaisons bien plus rapides. RIP choisit donc ici un chemin lent.

**Question 5.a.** Le coût est inversement proportionnel au débit : la liaison de débit le plus faible est celle de coût le plus élevé, la **Liaison2** (coût 1 000 000, soit un débit de $10^{10}/10^{6} = 10^{4}$ bit/s).

**Question 5.b.** SiteA est relié à R1 et SiteC à R5 (liaisons de coût 0) :

| Chemin | Liaisons | Coût |
|:---|:---|---:|
| SiteA-R1-R2-R5-SiteC | L1 + L2 | $100\,000 + 1\,000\,000 = 1\,100\,000$ |
| SiteA-R1-R2-R3-R4-R5-SiteC | L1 + L3 + L5 + L6 | $100\,000 + 5 + 5 + 10 = 100\,020$ |
| SiteA-R1-R3-R2-R5-SiteC | L4 + L3 + L2 | $50\,000 + 5 + 1\,000\,000 = 1\,050\,005$ |
| SiteA-R1-R3-R4-R5-SiteC | L4 + L5 + L6 | $50\,000 + 5 + 10 = 50\,015$ |

**Question 5.c.** Pour chaque destination, on garde le chemin de coût minimal :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur R1 (OSPF)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Suivant</td>
<td style="text-align: center;">Coût total du chemin</td>
</tr>
<tr>
<td style="text-align: center;">SiteA</td>
<td style="text-align: center;">Local</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">SiteB</td>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">50 005</td>
</tr>
<tr>
<td style="text-align: center;">SiteC</td>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">50 015</td>
</tr>
<tr>
<td style="text-align: center;">SiteD</td>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">50 005</td>
</tr>
</tbody>
</table>

SiteB : R1-R3-R2 coûte $50\,000 + 5 = 50\,005$, moins que la liaison directe R1-R2 ($100\,000$) ; SiteC : R1-R3-R4-R5 (question 5.b) ; SiteD : R1-R3-R4 coûte $50\,000 + 5$.

<span id="sb-2023-Metropole-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie 1**

**Question 1.** `nom`, `tab_voisines`, `tab_couleurs_disponibles` et `couleur_attribuee` sont tous les quatre des **attributs** de la classe `Region` (ils sont définis par `self.…` dans le constructeur).

**Question 2.** `nom_region` est une chaîne de caractères (type `str`), comme l’indique la docstring.

**Question 3.**

```text
ge = Region('Grand Est')
```

**Question 4.**

```text
    return self.tab_couleurs_disponibles[0]
```

**Question 5.**

```text
    return len(self.tab_voisines)
```

**Question 6.** Une région est coloriée dès que son attribut `couleur_attribuee` ne vaut plus `None` :

```text
    return self.couleur_attribuee is not None
```

(On peut aussi écrire `return self.couleur_attribuee != None`.)

**Question 7.** On teste la présence de la couleur avant d’appeler `remove`, qui provoquerait une erreur sinon :

```text
    if couleur in self.tab_couleurs_disponibles:
        self.tab_couleurs_disponibles.remove(couleur)
```

**Question 8.** On parcourt le tableau des voisines ; on renvoie `False` seulement après avoir tout parcouru :

```text
    for voisine in self.tab_voisines:
        if voisine == region:
            return True
    return False
```

**Partie 2**

**Question 9.**

```text
    tab = []
    for region in self.tab_regions:
        if not region.est_coloriee():
            tab.append(region)
    return tab
```

**Question 10.a.** La méthode renvoie `None` lorsque le tableau renvoyé par `renvoie_tab_regions_non_coloriees` est vide : la boucle ne s’exécute pas et `region_max` garde sa valeur initiale. C’est le cas quand toutes les régions du pays ont déjà une couleur (ou quand le pays n’a aucune région).

Dans le cas contraire, la première région non coloriée a au moins 0 voisine, donc plus que $-1$ : `region_max` est forcément modifiée.

**Question 10.b.** La région renvoyée :

- n’est pas encore coloriée ;

- possède le plus grand nombre de régions voisines parmi les régions non coloriées (en cas d’égalité, c’est la première rencontrée dans `tab_regions`, à cause de l’inégalité stricte).

**Question 11.**

```text
def colorie(self):
    region = self.renvoie_max()
    while region is not None:
        couleur = region.renvoie_premiere_couleur_disponible()
        region.couleur_attribuee = couleur
        for voisine in region.tab_voisines:
            voisine.retire_couleur(couleur)
        region = self.renvoie_max()
```

Il est inutile de tester si la couleur est dans le tableau de la voisine : `retire_couleur` ne fait rien dans le cas contraire. Testé sur les 13 régions de la France métropolitaine : aucune région n’a la même couleur qu’une de ses voisines, et quatre couleurs suffisent.

## Corrigé — session 2023 — Métropole, jour 2

<span id="sb-2023-Metropole-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Metropole-J2)

<span id="sb-2023-Metropole-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Liaisons de la figure 2 : G–H, G–E, G–A, G–B, E–F, F–A, A–B, A–D, D–C, C–H.

**Question 1.** Le coût RIP est le nombre minimal de sauts (liaisons) pour atteindre la destination.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;"><strong>Nœud B</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><strong>Destination</strong></td>
<td style="text-align: center;"><strong>Coût</strong></td>
<td style="text-align: left;"><span> exemple de chemin</span></td>
</tr>
<tr>
<td style="text-align: center;">A</td>
<td style="text-align: center;">1</td>
<td style="text-align: left;">B–A</td>
</tr>
<tr>
<td style="text-align: center;">C</td>
<td style="text-align: center;">3</td>
<td style="text-align: left;">B–A–D–C</td>
</tr>
<tr>
<td style="text-align: center;">D</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">B–A–D</td>
</tr>
<tr>
<td style="text-align: center;">E</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">B–G–E</td>
</tr>
<tr>
<td style="text-align: center;">F</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">B–A–F</td>
</tr>
<tr>
<td style="text-align: center;">G</td>
<td style="text-align: center;">1</td>
<td style="text-align: left;">B–G</td>
</tr>
<tr>
<td style="text-align: center;">H</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">B–G–H</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;"><strong>Nœud F</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><strong>Destination</strong></td>
<td style="text-align: center;"><strong>Coût</strong></td>
<td style="text-align: left;"><span> exemple de chemin</span></td>
</tr>
<tr>
<td style="text-align: center;">A</td>
<td style="text-align: center;">1</td>
<td style="text-align: left;">F–A</td>
</tr>
<tr>
<td style="text-align: center;">B</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">F–A–B</td>
</tr>
<tr>
<td style="text-align: center;">C</td>
<td style="text-align: center;">3</td>
<td style="text-align: left;">F–A–D–C</td>
</tr>
<tr>
<td style="text-align: center;">D</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">F–A–D</td>
</tr>
<tr>
<td style="text-align: center;">E</td>
<td style="text-align: center;">1</td>
<td style="text-align: left;">F–E</td>
</tr>
<tr>
<td style="text-align: center;">G</td>
<td style="text-align: center;">2</td>
<td style="text-align: left;">F–E–G</td>
</tr>
<tr>
<td style="text-align: center;">H</td>
<td style="text-align: center;">3</td>
<td style="text-align: left;">F–E–G–H</td>
</tr>
</tbody>
</table>

(La colonne « chemin » n’est pas demandée ; elle justifie les coûts.)

**Question 2.** La distance de F à H est 3 sauts. Les chemins de 3 sauts sont :

- F $\to$ A $\to$ G $\to$ H ;

- F $\to$ E $\to$ G $\to$ H.

Le chemin F $\to$ A $\to$ D $\to$ C $\to$ H fait 4 sauts : il n’est pas retenu par RIP.

**Question 3.** Z est à distance 1 de C et de H : il est relié directement à **C** et à **H**, et à aucun autre nœud (sinon une autre distance vaudrait 1).

![](figures/a08bf84a60bc559f.svg){ .tikz loading=lazy }

Vérification : Z–C–D (2), Z–H–G (2), Z–C–D–A (3), Z–H–G–B (3), Z–H–G–E (3), Z–H–G–E–F (4) : c’est bien la table de Z.

**Question 4.** OSPF choisit le chemin dont la somme des coûts est minimale. Quelques chemins de B à H :

- B–G–H : $1 + 100 = 101$ ;

- B–A–D–C–H : $10 + 10 + 10 + 10 = 40$ ;

- B–G–A–D–C–H : $1 + 10 + 10 + 10 + 10 = 41$ ;

- B–G–E–F–A–D–C–H : $1 + 1 + 1 + 1 + 10 + 10 + 10 = 34$.

Pour atteindre H, il faut passer soit par la liaison G–H (coût 100, trop chère), soit par C, donc par D puis A. Le moyen le moins cher d’aller de B à A est B–G–E–F–A (coût 4, au lieu de 10 par la liaison directe). Le paquet suit donc le chemin

$$\text{B} \to \text{G} \to \text{E} \to \text{F} \to \text{A} \to \text{D} \to \text{C} \to \text{H}$$

de coût total **34** (minimum confirmé par l’algorithme de Dijkstra).

<span id="sb-2023-Metropole-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Une clé primaire est un attribut (ou un ensemble d’attributs) qui identifie de façon unique chaque enregistrement d’une table : deux enregistrements ne peuvent pas avoir la même valeur de clé primaire (et cette valeur ne peut pas être vide).

**Question 1.b.** La valeur 3 de `id_astronaute` est déjà utilisée (astronaute MAURER). Insérer un second enregistrement avec la clé primaire 3 violerait la contrainte d’unicité de la clé primaire (contrainte d’entité) : le SGBD refuse l’insertion.

**Question 1.c.**

`Fusee (``id_fusee`` : INT, modele : TEXT, constructeur : TEXT, nb_places : INT)`

**Question 2.a.** Deux fusées sont construites par `’SpaceX’` (Falcon 9 et Starship) : la requête renvoie **2**.

**Question 2.b.**

```text
SELECT modele, constructeur
FROM Fusee
WHERE nb_places >= 4;
```

(Résultat : Falcon 9 / SpaceX, Starship / SpaceX, SLS / Boeing.)

**Question 2.c.**

```text
SELECT nom, prenom
FROM Astronaute
ORDER BY nom;
```

(Résultat : AMSTRONG Neil, MAURER Mathias, MCARTHUR Megan, PESQUET Thomas.)

**Question 3.a.** Le nouveau vol porte le numéro 5 ; la fusée `’Soyouz’` a l’identifiant 3 ; PESQUET Thomas a l’identifiant 1 et MCARTHUR Megan l’identifiant 4. Il faut une ligne de `Equipe` par astronaute.

```text
INSERT INTO Vol VALUES(5, 3, '12/04/2023');
INSERT INTO Equipe VALUES(5, 1);
INSERT INTO Equipe VALUES(5, 4);
```

!!! remarque "Attention"

    Dans l’énoncé, seul `id_vol` est souligné dans la table `Equipe`. Avec cette clé primaire, la troisième requête serait refusée (deux lignes avec `id_vol` = 5), comme le sont déjà les équipages existants. La clé primaire de `Equipe` doit être le couple (`id_vol`, `id_astronaute`) ; c’est avec cette lecture que les trois requêtes ont été vérifiées.

**Question 3.b.** On relie chaque astronaute à ses vols par la table `Equipe`, puis chaque vol à sa date par la table `Vol`.

```text
SELECT nom, prenom
FROM Astronaute
JOIN Equipe ON Astronaute.id_astronaute = Equipe.id_astronaute
JOIN Vol ON Equipe.id_vol = Vol.id_vol
WHERE Vol.Date = '25/10/2022';
```

(Résultat : PESQUET Thomas et MAURER Mathias, l’équipage du vol 2.)

<span id="sb-2023-Metropole-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**PARTIE 1**

**Question 1.** L’arbre contient 5 nœuds : sa **taille est 5**. Sa plus longue branche (`’dfifi’` – `’annieji’` – `’aalice’`) compte 3 nœuds : sa **hauteur est 3**.

**Question 2.** `’davidbg’` $<$ `’dfifi’` (`a` $<$ `f`) : on va à gauche ; `’davidbg’` $>$ `’annieji’` : à droite ; `’davidbg’` $>$ `’celine’` : à droite, il devient le fils droit de `’celine’`. `’papicoeur’` $>$ `’dfifi’` puis $>$ `’helene’` : il devient le fils droit de `’helene’`.

![](figures/8e3509ab7aaccd72.svg){ .tikz loading=lazy }

**Question 3.** Réponse **C** : le parcours en profondeur dans l’ordre **infixe** (sous-arbre gauche, racine, sous-arbre droit) donne les valeurs d’un ABR dans l’ordre croissant, ici `’aalice’`, `’annieji’`, `’celine’`, `’davidbg’`, `’dfifi’`, `’helene’`, `’papicoeur’`.

**Question 4.** Si l’identifiant est à la racine, il est présent ; s’il est plus grand que la racine, on cherche dans le sous-arbre droit, sinon dans le sous-arbre gauche.

```text
        return True
```

```text
        return self.sd().present(identifiant)
```

```text
        return self.sg().present(identifiant)
```

!!! remarque "Attention"

    Ce code suppose qu’un sous-arbre absent est un arbre *vide* (objet `ABR` pour lequel `est_vide()` renvoie `True`), ce qu’impose le test de la ligne 2. Or l’énoncé dit que `sg()` et `sd()` renvoient `None` quand le sous-arbre n’existe pas : avec cette convention, chercher un identifiant absent (par exemple `’zoe’`) appelle `None.present(...)` et provoque une `AttributeError`. On peut alors écrire, ligne 7, `return self.sd() is not None and self.sd().present(identifiant)` (et de même ligne 9 avec `sg()`). Les deux versions ont été testées.

**PARTIE 2**

**Question 5.a.** La file `f1` contient quatre éléments : `est_vide(f1)` renvoie `False`.

**Question 5.b.** `defiler(f1)` retire l’élément de tête, `’file’` (à droite) :

| ’bac’ | ’nsi’ | ’2023’ |
|:-----:|:-----:|:------:|

**Question 5.c.** Les éléments sont enfilés à la queue (à gauche) dans l’ordre de la liste ; `’castor’`, enfilé en premier, est en tête :

| ’poule’ | ’python’ | ’castor’ |
|:-------:|:--------:|:--------:|

**Question 6.** On défile tous les éléments de `f` en les comptant et en les rangeant dans `g` ; la seconde boucle remet ensuite les éléments dans `f`, dans le même ordre.

```text
    while not(est_vide(f)) :
        elt = defiler(f)
        resultat = resultat + 1
        enfiler(g , elt)
```

**Question 7.** Réponse **C** : `’2!@59fgds’` (9 caractères, au moins 8, et il contient `’!’`). `’best@’` est trop court (5 caractères) et `’paptap23’` ne contient aucun des caractères spéciaux de la liste.

**Question 8.** On enfile le nouveau mot de passe ; si la file contient alors plus de trois éléments (elle en a au plus 4), on défile le plus ancien, situé en tête.

```text
def ajouter_mot(f, mdp):
    enfiler(f, mdp)
    if longueur(f) > 3:
        defiler(f)
```

Exemple 1 : la file devient `’super’ ’bac’ ’nsi’ ’2023’`, puis `’2023’` est défilé ; exemple 2 : la file a 3 éléments, on ne défile pas.

**Question 9.**

```text
        if elt == mdp:
            present = True
```

(On ne fait pas `return True` directement : il faut d’abord vider complètement `f` dans `g` puis la reconstruire, pour qu’elle retrouve son état d’origine.)

**Question 10.** Le nouveau mot de passe doit être valide (question 7) et ne pas figurer parmi les trois derniers mots de passe (question 9).

```text
def modification(f, nv_mdp):
    if est_valide(nv_mdp) and not mot_file(f, nv_mdp):
        ajouter_mot(f, nv_mdp)
        return True
    else:
        return False
```

## Corrigé — session 2023 — La Réunion, jour 1

<span id="sb-2023-Reunion-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Reunion-J1)

<span id="sb-2023-Reunion-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Un octet est formé de **8 bits**.

**Question 1.b.** $11000000_2 = 128+64 = 192$ ; $10101000_2 = 128+32+8 = 168$ ; $00000100_2 = 4$ ; $11110001_2 = 128+64+32+16+1 = 241$. L’adresse est **192.168.4.241**.

**Question 2.a.** Avec /24, les 24 premiers bits du masque valent 1 : le masque est **255.255.255.0**.

**Question 2.b.** On garde les 24 premiers bits de l’adresse et on met les 8 bits de la partie hôte à 0 : l’adresse du réseau est **172.20.1.0**.

**Question 2.c.** La partie hôte comporte $32-24 = 8$ bits, soit $2^8 = 256$ adresses. On retire l’adresse du réseau (172.20.1.0) et l’adresse de diffusion (172.20.1.255) : on peut connecter au maximum **254 machines**.

**Question 3.a.** Dans la table de R1, la destination R5 passe par R6 ; dans la table de R6, la destination R5 passe par R5. Les données suivent le parcours **R1 $\to$ R6 $\to$ R5** (2 sauts).

**Question 3.b.** Sans la liaison R1–R6, R1 n’a plus que deux voisins, R2 et R7. Une table de routage possible (en nombre de sauts minimal) :

| Destination | passe par | nombre de sauts |
|:-----------:|:---------:|:---------------:|
|     R2      |    R2     |        1        |
|     R3      |    R2     |        2        |
|     R4      |    R2     |        2        |
|     R5      |    R2     |        3        |
|     R6      |    R7     |        2        |
|     R7      |    R7     |        1        |

Pour R5, on peut aussi accepter « passe par R7 » : les routes R1–R2–R4–R5 et R1–R7–R6–R5 comptent toutes deux 3 sauts. (La colonne « nombre de sauts » n’est pas exigée par le format des tables de l’énoncé ; elle justifie les choix.)

**Question 3.c.** Avec la table ci-dessus, les données vont de R1 à R2, puis R2 envoie vers R4 (table de R2 : R5 passe par R4), puis R4 vers R5 (table de R4 : R5 passe par R5) : **R1 $\to$ R2 $\to$ R4 $\to$ R5**. Si on a choisi R7 pour R5 à la question précédente : R1 $\to$ R7 $\to$ R6 $\to$ R5.

**Question 4.a.** $\text{débit} = \dfrac{10^8}{\text{coût}}$, d’où :

|    Liaison    |   Débit (bit/s)   |     Coût     |
|:-------------:|:-----------------:|:------------:|
|   Ethernet    | $\mathbf{10^{7}}$ |      10      |
| Fast-Ethernet |     $10^{8}$      | $\mathbf{1}$ |
|     Fibre     |     $10^{9}$      |     0,1      |

**Question 4.b.** D’après la figure 1 : R1–R7 Fast-Ethernet, R7–R6 fibre, R1–R6 Ethernet, R6–R5 Ethernet, R6–R3 Fast-Ethernet, R4–R5 Fast-Ethernet, R1–R2 fibre, R2–R3 fibre, R2–R4 fibre.

![](figures/7e0ff6cff187be2c.svg){ .tikz loading=lazy }

**Question 4.c.** Les 6 chemins simples de R1 vers R5 et leurs coûts :

| Chemin | Coût |
|:---|:---|
| R1 – R6 – R5 | $10 + 10 = 20$ |
| R1 – R7 – R6 – R5 | $1 + 0{,}1 + 10 = 11{,}1$ |
| R1 – R2 – R4 – R5 | $0{,}1 + 0{,}1 + 1 = 1{,}2$ |
| R1 – R2 – R3 – R6 – R5 | $0{,}1 + 0{,}1 + 1 + 10 = 11{,}2$ |
| R1 – R6 – R3 – R2 – R4 – R5 | $10 + 1 + 0{,}1 + 0{,}1 + 1 = 12{,}2$ |
| R1 – R7 – R6 – R3 – R2 – R4 – R5 | $1 + 0{,}1 + 1 + 0{,}1 + 0{,}1 + 1 = 3{,}3$ |

**Question 4.d.** OSPF choisit le chemin de coût total minimal : **R1 $\to$ R2 $\to$ R4 $\to$ R5**, de coût minimal **1,2**.

!!! remarque "Attention"

    Table de routage de R7 : la ligne « R4 \| R7 » de l’énoncé est impossible (un routeur n’est pas sa propre passerelle, et R4 n’est pas voisin de R7). Il faut lire « R4 \| R1 » ou « R4 \| R6 » (3 sauts dans les deux cas). Cette ligne n’intervient dans aucune question.

<span id="sb-2023-Reunion-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Les paramètres sont donnés dans l’ordre énergie, protéines, glucides, lipides :

```text
lait = Aliment(65.1, 3.32, 4.85, 3.63)
```

**Question 1.b.** `lait.energie`

**Question 1.c.** `lait.proteines = 3.4`

**Question 2.**

```text
    def energie_reelle(self, masse):
       return masse * self.energie / 100
```

Ligne 1 : le premier paramètre d’une méthode est `self` ; ligne 2 : on applique la formule de l’exemple ($245 \times 65{,}1 \div 100$). Avec `lait.energie_reelle(245)`, on obtient bien $159{,}495$ (affiché `159.49499999999998` à cause de l’arrondi des flottants).

**Question 3.a.** `nutrition['lait'].energie` (qui vaut `65.1`).

**Question 3.b.** `nutrition['lait'].energie_reelle(220)` (environ $143{,}22$ kcal).

**Question 4.** On parcourt les clés du dictionnaire `recette_gateau` et on additionne les énergies réelles de chaque ingrédient :

```text
total = 0
for ingredient in recette_gateau:
    masse = recette_gateau[ingredient]
    total = total + nutrition[ingredient].energie_reelle(masse)
```

La variable `total` contient alors l’énergie réelle du gâteau : $143{,}22 + 788{,}9 + 900 = 1832{,}12$ kcal.

On peut aussi accepter une fonction `energie_totale(recette, nutrition)` qui fait ce calcul et renvoie `total`, ou le calcul écrit directement : `nutrition['lait'].energie_reelle(220) + nutrition['farine'].energie_reelle(230)` ` + nutrition['huile'].energie_reelle(100)`.

<span id="sb-2023-Reunion-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** La clé étrangère de `musiciens` est `Code_instrument` : cet attribut fait référence à la clé primaire `Code_instrument` de la relation `instruments` (chaque valeur doit correspondre à un instrument existant).

**Question 1.b.** (clé primaire soulignée, clé étrangère précédée de #)

`musiciens(``id_mus`` : INT, Nom : TEXT, Prenom : TEXT, Mail : TEXT, Anciennete : INT, #Code_instrument : INT)`

`instruments(``Code_instrument`` : INT, type_ins : TEXT)`

**Question 2.a.** Les musiciens dont le code instrument vaut 4 :

| `Nom`    | `Prenom` |
|:---------|:---------|
| Dupuis   | Alice    |
| Tourelle | Phillipe |

**Question 2.b.**

```text
SELECT Nom, Prenom
FROM musiciens
WHERE Anciennete >= 5;
```

(Sur l’extrait : Dupont Claudine, M’bake Doume, Dupuis Alice.)

**Question 3.a.**

```text
UPDATE musiciens
SET Mail = 'tour.char@mail.fr'
WHERE Nom = 'Tourelle' AND Prenom = 'Charlène';
```

On peut aussi accepter `WHERE id_mus = 5` (plus sûr : la clé primaire désigne une seule ligne).

**Question 3.b.**

```text
SELECT musiciens.Nom, musiciens.Prenom
FROM musiciens
JOIN instruments ON musiciens.Code_instrument = instruments.Code_instrument
WHERE instruments.type_ins = 'Violon';
```

(Sur l’extrait : Dupont, Leclerc, Descarte, Fernandez, Lefevre.)

**Question 4.a.** Leclerc Jean a l’identifiant 2 ; le poste vient de lui être attribué, son ancienneté dans le poste est 0 :

```text
INSERT INTO Admin
VALUES ('Trésorier', 2, 0);
```

**Question 4.b.** On relie `Admin` à `musiciens` par `id_mus`, puis `musiciens` à `instruments` par `Code_instrument` :

```text
SELECT instruments.type_ins
FROM Admin
JOIN musiciens ON Admin.id_mus = musiciens.id_mus
JOIN instruments ON musiciens.Code_instrument = instruments.Code_instrument
WHERE Admin.Poste = 'Président';
```

Le Président est Dupuis Alice (`id_mus` 6, code 4) : la requête renvoie **Alto**.

## Corrigé — session 2023 — La Réunion, jour 2

<span id="sb-2023-Reunion-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-Reunion-J2)

<span id="sb-2023-Reunion-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** N : droite puis gauche ; S : trois fois à gauche ; I : deux fois à gauche. Le message « NSI » se code **`-o ooo oo`**.

**Question 2.** G, M, O, Q et Z commencent tous par deux tirets : ils sont dans le sous-arbre de M (fils droit de T). G = `--o` est le fils gauche de M, O = `---` son fils droit ; Z = `--oo` est le fils gauche de G et Q = `--o-` son fils droit.

![](figures/8f3770c058ae4be2.svg){ .tikz loading=lazy }

(Une branche gauche correspond à « `o` », une branche droite à « `-` ». Le sous-arbre demandé est celui de racine M ; T et la racine sont rappelés pour situer ce sous-arbre.)

**Question 3.** K = `-o-` (droite, gauche, droite) et S = `ooo` (gauche, gauche, gauche) :

```text
arbre.droite.gauche.droite = Noeud("K")
arbre.gauche.gauche.gauche = Noeud("S")
```

**Question 4.a.**

```text
def est_present(n, car) :
    if n == None :
        return False
    elif n.valeur == car :
        return True
    else :
        return est_present(n.droite, car) or est_present(n.gauche, car)
```

(On peut aussi écrire `n is None` à la ligne 2.)

**Question 4.b.** Oui, la fonction est récursive : elle s’appelle elle-même à la ligne 7 (sur les sous-arbres droit et gauche). Le cas de base est l’arbre vide (ligne 2) ou le nœud cherché (ligne 4).

**Question 4.c.** Elle traite d’abord le nœud courant (test de sa valeur), puis explore entièrement un sous-arbre avant l’autre : c’est un **parcours en profondeur préfixe**, en visitant le sous-arbre droit avant le sous-arbre gauche.

**Question 5.a.**

```text
def code_morse(n, car):
    if n.valeur == car :
        return ""
    elif est_present(n.droite, car) :
        return "-" + code_morse(n.droite, car)
    else :
        return "o" + code_morse(n.gauche, car)
```

Ligne 10 : arrivé au nœud cherché, il n’y a plus de branche à parcourir, on renvoie la chaîne vide. Ligne 14 : le caractère est présent mais pas à droite, il est donc à gauche (« `o` »).

**Question 5.b.** On ajoute le code de chaque lettre suivi d’un trait vertical, comme dans l’exemple :

```text
def morse_message(arbre, message):
    resultat = ""
    for lettre in message:
        resultat = resultat + code_morse(arbre, lettre) + "|"
    return resultat
```

Avec l’arbre complet du code Morse, `morse_message(arbre, 'PYTHON')` renvoie `'o--o|-o--|-|oooo|---|-o|'`.

!!! remarque "Attention"

    L’exemple de l’énoncé place un `|` après chaque lettre, y compris la dernière, alors que le texte parle d’un trait vertical « séparant » les lettres ; on a suivi l’exemple. La seconde ligne de l’exemple ne devrait pas commencer par `>>>` : c’est la valeur renvoyée, affichée entre apostrophes. On peut aussi accepter une version sans `|` final.

<span id="sb-2023-Reunion-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** $162 = 128 + 32 + 2$ donne $10100010$ et $4$ donne $00000100$ :

`11000000.10101000.10100010.00000100`

**Question 2.a.** Avec /24, la partie réseau est formée des 3 premiers octets : l’adresse du réseau est **192.168.16.0** et le masque **255.255.255.0**.

**Question 2.b.** Tous les bits de la partie hôte à 1 : l’adresse de diffusion est **192.168.16.255**.

**Question 2.c.** $2^8 = 256$ adresses, moins l’adresse du réseau et l’adresse de diffusion : **254 machines** au maximum.

**Question 3.a.** Liaisons du réseau : R4–R6, R6–R1, R4–R5, R5–R1, R4–R3, R3–R5, R3–R2, R5–R2.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de R5</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">passe par</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R6</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de R6</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">passe par</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

Lorsque deux routes ont la même distance, les deux passerelles sont acceptées : pour R5, R6 peut passer par R4 ou par R1 ; pour R6, R2 et R5 peuvent passer par R4 ou par R1.

**Question 3.b.** Le paquet part de PC Admin 01, passe par le Switch Admin et arrive au routeur R6. Table de R6 : R3 passe par R4 ; table de R4 : R3 passe par R3. Le parcours est donc

PC Admin 01 $\to$ Switch Admin $\to$ R6 $\to$ R4 $\to$ R3 $\to$ Switch CLG $\to$ PC CLG 01.

**Question 3.c.** Sans R4, R6 n’a plus que R1 comme voisin. La route la plus courte est **R6 $\to$ R1 $\to$ R5 $\to$ R3** (3 sauts), soit PC Admin 01 $\to$ Switch Admin $\to$ R6 $\to$ R1 $\to$ R5 $\to$ R3 $\to$ Switch CLG $\to$ PC CLG 01.

**Question 4.a.** $\text{débit} = \dfrac{10^8}{\text{coût}}$ et $\text{coût} = \dfrac{10^8}{\text{débit}}$ :

|    Liaison    |   Débit (bit/s)   |       Coût       |
|:-------------:|:-----------------:|:----------------:|
|   Ethernet    | $\mathbf{10^{7}}$ |        10        |
| Fast-Ethernet |     $10^{8}$      |   $\mathbf{1}$   |
|     Fibre     |     $10^{9}$      | $\mathbf{0{,}1}$ |

**Question 4.b.** La liaison R4–R6 n’a pas de type indiqué : son coût reste inconnu (on le trouve à la question suivante).

![](figures/9b1a926518a1b1f4.svg){ .tikz loading=lazy }

**Question 4.c.** Le coût de R6–R4–R5–R2 est $c + 10 + 0{,}1 = 11{,}1$, donc $c = 1$ : la liaison entre R6 et R4 est en **Fast-Ethernet**.

**Question 4.d.** Le Lycée général est relié à R2. Coûts des routes de R6 vers R2 : R6–R1–R5–R2 : $1 + 1 + 0{,}1 = 2{,}1$ ; R6–R1–R5–R3–R2 : $3{,}1$ ; R6–R4–R3–R2 et R6–R4–R5–R2 : $11{,}1$ ; les autres routes coûtent plus de 12. OSPF choisit la route de coût minimal $2{,}1$ :

PC Admin 01 $\to$ Switch Admin $\to$ R6 $\to$ R1 $\to$ R5 $\to$ R2 $\to$ Switch LG $\to$ PC LG 01.

<span id="sb-2023-Reunion-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Les véhicules de type citadine (sur l’extrait) :

| `id_vehicule` |
|:-------------:|
|       1       |
|       2       |
|       4       |

**Question 1.b.**

```text
SELECT immatriculation
FROM vehicule
WHERE carburant = 'diesel';
```

**Question 1.c.** Les lignes sont triées par marque (ordre alphabétique : Citroën, Peugeot, Renault, Tesla) :

| `immatriculation` | `modele` |
|:-----------------:|:--------:|
|   ML – 128 – VM   |    C3    |
|   CL – 142 – CE   |    C5    |
|   AB – 135 – YZ   |   208    |
|   JL – 526 – LM   |   508    |
|   EC – 246 – TP   |   Zoe    |
|   LC – 231 – MG   | Model X  |

L’ordre de deux véhicules de la même marque (C3/C5, 208/508) n’est pas fixé par la requête : les deux ordres sont acceptés.

**Question 1.d.**

```text
SELECT COUNT(*) FROM vehicule;
```

**Question 1.e.**

```text
SELECT nom, prenom
FROM utilisateur
ORDER BY nom;
```

**Question 2.a.** Les clés étrangères de `location` sont `id_utilisateur`, qui fait référence à la clé primaire de `utilisateur`, et `id_vehicule`, qui fait référence à la clé primaire de `vehicule` : une location relie un utilisateur existant à un véhicule existant.

**Question 2.b.** (clé primaire soulignée, clé étrangère précédée de #)

`vehicule(``id_vehicule`` : INT, immatriculation : TEXT, marque : TEXT, modele : TEXT, type : TEXT, carburant : TEXT)`

`utilisateur(``id_utilisateur`` : INT, nom : TEXT, prenom : TEXT, permis : INT, adresse : TEXT, ville : TEXT)`

`location(``id_location`` : INT, #id_utilisateur : INT, #id_vehicule : INT, date_debut : DATE, date_fin : DATE)`

**Question 2.c.** Une location d’`id_location` égal à 1 existe déjà. `id_location` étant la clé primaire, deux lignes ne peuvent pas avoir la même valeur : l’insertion viole la contrainte d’unicité de la clé primaire (contrainte de relation) et le SGBD la refuse.

**Question 3.a.**

```text
UPDATE utilisateur
SET adresse = '50 rue de la Liberté'
WHERE nom = 'DUBOIS' AND prenom = 'Louise';
```

On peut aussi accepter `WHERE id_utilisateur = 133`.

**Question 3.b.**

```text
INSERT INTO utilisateur
VALUES (137, 'LEFEBVRE', 'Gabriel', 124689, '30 ruelle des champs', 'Amiens');
```

**Question 3.c.** Pierre PETIT a l’identifiant 132 et la Tesla l’identifiant 3 :

```text
INSERT INTO location
VALUES (4, 132, 3, '2022-06-21', '2022-06-23');
```

**Question 4.** Deux jointures relient `location` aux deux autres relations :

```text
SELECT vehicule.modele, vehicule.immatriculation,
       utilisateur.nom, utilisateur.prenom
FROM location
JOIN vehicule ON location.id_vehicule = vehicule.id_vehicule
JOIN utilisateur ON location.id_utilisateur = utilisateur.id_utilisateur
WHERE location.date_debut = '2022-06-21';
```

Sur l’extrait (après l’ajout de la question 3.c) : Zoe – MARTIN Jeanne, C5 – DURAND Kevin, Model X – PETIT Pierre.

## Corrigé — session 2023 — Nouvelle-Calédonie, jour 1

<span id="sb-2023-NouvelleCaledonie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-NouvelleCaledonie-J1)

<span id="sb-2023-NouvelleCaledonie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Par exemple : SQLite, MySQL, PostgreSQL, MariaDB, Oracle Database.

**Question 2.a.** Par exemple `titrealbum` (les attributs de la table `Album` sont `albumId`, `titrealbum` et `artisteId`).

**Question 2.b.** La clé primaire identifie de manière unique chaque enregistrement (n-uplet) de la relation : deux enregistrements ne peuvent pas avoir la même valeur de clé primaire (contrainte d’entité). Sans elle, on ne pourrait pas désigner sans ambiguïté un enregistrement, ni y faire référence depuis une autre table par une clé étrangère.

**Question 2.c.** La clé étrangère `albumId` de la table `Titre` fait référence à la clé primaire `albumId` de la table `Album` : elle indique à quel album appartient chaque titre (lien entre les deux tables, utilisé pour les jointures). Le SGBD vérifie la contrainte de référence : on ne peut pas saisir pour un titre un `albumId` qui n’existe pas dans `Album`.

**Question 2.d.** L’album « Tribute » a l’`albumId` 127, le format « MPEG audio file » le `formatId` 1 et le genre « Metal » le `genreId` 2 ; les compositeurs et la durée (en ms) sont lus dans la feuille tableur.

| titreId | titre | #albumId | #formatId | #genreId | compositeurs | duree |
|:--:|:--:|:--:|:--:|:--:|:---|:--:|
| 2 | ’Paranoïd’ | 127 | 1 | 2 | ’A. F. Iommi, W. Ward, T. Butler, J. Osbourne’ | 176352 |

**Question 3.a.**

```text
SELECT * FROM Artiste WHERE artiste = 'Black Eyed Peas' ;
```

**Question 3.b.** Il faut une jointure entre `Album` et `Artiste` :

```text
SELECT Album.albumId, Album.titrealbum, Album.artisteId, Artiste.artiste
FROM Album
JOIN Artiste ON Album.artisteId = Artiste.artisteId
WHERE Artiste.artiste = 'Black Eyed Peas' ;
```

On peut aussi accepter `SELECT *` à la place de la liste des attributs (la colonne `artisteId` apparaît alors deux fois).

**Question 3.c.** D’après le résultat de la question précédente, le groupe a l’`artisteId` 169 :

```text
INSERT INTO Album (albumId, titrealbum, artisteId)
VALUES (2500, 'Translation', 169) ;
```

**Question 4.a.** Par exemple « 2 Minutes To Midnight » (compositeurs : « Adrian Smith/Bruce Dickinson »). Conviennent aussi « The Evil That Men Do » ou « Gangland ». En revanche « Machine Men », dont Adrian Smith est le seul compositeur, apparaît bien dans le résultat.

**Question 4.b.** L’attribut `compositeurs` contient une seule chaîne de caractères regroupant tous les compositeurs du titre. Le test d’égalité `compositeurs = ’Adrian Smith’` ne retient que les titres dont Adrian Smith est l’*unique* compositeur : les titres coécrits (« Adrian Smith/Bruce Dickinson », « Adrian Smith; Bruce Dickinson; Steve Harris »…) sont exclus.

On pourrait rechercher la sous-chaîne avec `WHERE compositeurs LIKE ’%Adrian Smith%’` ; la vraie solution est de mieux modéliser les données : une table `Compositeur` et une table d’association entre titres et compositeurs (un attribut ne doit contenir qu’une seule valeur).

<span id="sb-2023-NouvelleCaledonie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** $9 = (1001)_2$ : la somme des bits vaut 2 (paire), le bit de parité est **0**.  
$16 = (10000)_2$ : la somme des bits vaut 1 (impaire), le bit de parité est **1**.

**Question 1.b.** Une erreur n’est pas détectée dès qu’un nombre *pair* de bits est altéré, car la parité de la somme ne change pas. Par exemple, pour la trame 10010011 :

- deux bits de données sont inversés : 01010011 est reçue, la somme des bits de données (0101001) vaut encore 3, la parité 1 reste cohérente ;

- un bit de données et le bit de parité sont inversés en même temps : 00010010 est reçue, la somme des bits de données vaut 2 et le bit de parité reçu vaut 0, cohérent lui aussi.

**Question 2.**

```text
def calcul_parite(Liste_bits):
    somme = 0
    for bit in Liste_bits:
        somme = somme + bit
    return somme % 2
```

Avec `[0, 1, 0, 0, 1, 0, 0, 1]`, la somme vaut 3 et la fonction renvoie bien 1.

**Question 3.a.** Les données sont \[d<sub>1</sub>, d<sub>2</sub>, d<sub>3</sub>, d<sub>4</sub>\] = \[1, 0, 0, 1\].

- p<sub>1</sub> est la parité de d<sub>1</sub>, d<sub>2</sub>, d<sub>4</sub> = 1, 0, 1 : somme 2, donc p<sub>1</sub> = 0 ;

- p<sub>2</sub> est la parité de d<sub>1</sub>, d<sub>3</sub>, d<sub>4</sub> = 1, 0, 1 : somme 2, donc p<sub>2</sub> = 0 ;

- p<sub>3</sub> est la parité de d<sub>2</sub>, d<sub>3</sub>, d<sub>4</sub> = 0, 0, 1 : somme 1, donc p<sub>3</sub> = 1.

Le message \[p<sub>1</sub>, p<sub>2</sub>, d<sub>1</sub>, p<sub>3</sub>, d<sub>2</sub>, d<sub>3</sub>, d<sub>4</sub>\] est donc \[0, 0, 1, 1, 0, 0, 1\].

**Question 3.b.**

```text
def codage_hamming(donnees):
    d1 = donnees[0]
    d2 = donnees[1]
    d3 = donnees[2]
    d4 = donnees[3]
    p1 = calcul_parite([d1, d2, d4])
    p2 = calcul_parite([d1, d3, d4])
    p3 = calcul_parite([d2, d3, d4])
    return [p1, p2, d1, p3, d2, d3, d4]
```

**Question 4.a.** La liste reçue est \[p<sub>1</sub>, p<sub>2</sub>, d<sub>1</sub>, p<sub>3</sub>, d<sub>2</sub>, d<sub>3</sub>, d<sub>4</sub>\] = \[0, 0, 0, 1, 0, 0, 1\].

- c<sub>1</sub> = parité de \[p<sub>3</sub>, d<sub>2</sub>, d<sub>3</sub>, d<sub>4</sub>\] = \[1, 0, 0, 1\] : somme 2, donc c<sub>1</sub> = 0 ;

- c<sub>2</sub> = parité de \[p<sub>2</sub>, d<sub>1</sub>, d<sub>3</sub>, d<sub>4</sub>\] = \[0, 0, 0, 1\] : somme 1, donc c<sub>2</sub> = 1 ;

- c<sub>3</sub> = parité de \[p<sub>1</sub>, d<sub>1</sub>, d<sub>2</sub>, d<sub>4</sub>\] = \[0, 0, 0, 1\] : somme 1, donc c<sub>3</sub> = 1.

On obtient bien \[c<sub>1</sub>, c<sub>2</sub>, c<sub>3</sub>\] = \[0, 1, 1\].

**Question 4.b.** Un bit altéré change la valeur des bits de contrôle dans lesquels il intervient. d<sub>3</sub> intervient dans c<sub>1</sub> et c<sub>2</sub> mais pas dans c<sub>3</sub> : d<sub>3</sub> altéré donne **\[1, 1, 0\]**. d<sub>4</sub> intervient dans c<sub>1</sub>, c<sub>2</sub> et c<sub>3</sub> : d<sub>4</sub> altéré donne **\[1, 1, 1\]**.

(Lu comme un nombre binaire, le triplet \[c<sub>1</sub>, c<sub>2</sub>, c<sub>3</sub>\] donne la position du bit altéré dans le message : 1 pour p<sub>1</sub>, …, 6 pour d<sub>3</sub>, 7 pour d<sub>4</sub>.)

**Question 4.c.** Avec un seul bit de parité, on sait seulement qu’il y a eu une erreur, sans savoir quel bit est faux : il faut redemander la transmission. Avec le code de Hamming, le triplet de contrôle indique *quel* bit a été altéré : on peut donc **localiser et corriger** l’erreur (pour un bit altéré) sans retransmission.

<span id="sb-2023-NouvelleCaledonie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** L’adresse MAC (ou adresse physique) est l’identifiant d’une carte (interface) réseau, attribué par le fabricant et en principe unique au monde. Elle est codée sur 48 bits, écrits en six octets hexadécimaux (par exemple `3C:52:82:1A:F4:07`). Elle sert à acheminer les trames entre machines d’un même réseau local (couche liaison), alors que l’adresse IP sert à l’acheminement entre réseaux.

**Question 1.b.** La passerelle par défaut du téléphone est l’interface du routeur B située sur son réseau 192.168.7.0/24 : **192.168.7.130**.

**Question 1.c.** Pour communiquer avec internet, le téléphone envoie ses paquets à sa passerelle : il n’a besoin que de l’adresse MAC du **routeur B** (interface 192.168.7.130). Seul cet équipement apparaît dans sa table ARP. Le point d’accès Wifi ne fait que relayer les trames, et les équipements situés au-delà du routeur B (box, routeur A…) ne sont pas sur le réseau local du téléphone.

**Question 2.a.** Par exemple A $\to$ C $\to$ D (2 sauts) et A $\to$ B $\to$ E $\to$ D (3 sauts). (Autre route possible : A $\to$ B $\to$ G $\to$ F $\to$ C $\to$ D, 5 sauts.)

**Question 2.b.**

| **Routeur** | **Destination** | **Passerelle à utiliser** | **Nombre de sauts** |
|:-----------:|:---------------:|:-------------------------:|:-------------------:|
|      A      |        D        |             C             |          2          |
|      B      |        D        |             E             |          2          |
|      C      |        D        |    D (liaison directe)    |          1          |
|      E      |        D        |    D (liaison directe)    |          1          |
|      F      |        D        |             C             |          2          |
|      G      |        D        |             F             |          3          |
|             |        D        |             B             |          3          |

Le routeur G a deux routes de même longueur (G $\to$ F $\to$ C $\to$ D et G $\to$ B $\to$ E $\to$ D).

**Question 2.c.** Table de routage du routeur B (RIP) :

| **Destination** | **Passerelle à utiliser** | **Nombre de sauts** |
|:---------------:|:-------------------------:|:-------------------:|
|        A        |             A             |          1          |
|        C        |             A             |          2          |
|        D        |             E             |          2          |
|        E        |             E             |          1          |
|        F        |             G             |          2          |
|        G        |             G             |          1          |

**Question 2.d.** Les routeurs voisins de A (B et C) ne reçoivent plus de messages RIP de A : au bout d’un délai (temporisation, 180 s dans RIP), ils considèrent les routes passant par A comme invalides (distance infinie, 16 sauts). Ils transmettent leurs tables mises à jour à leurs voisins ; chaque routeur recalcule alors ses meilleures routes à partir des distances annoncées par ses voisins encore actifs. Ces échanges se propagent de proche en proche jusqu’à ce que toutes les tables soient de nouveau stables : le réseau a *convergé*.

**Question 2.e.** Nouvelle table de routage du routeur B après la panne de A :

| **Destination** | **Passerelle à utiliser** | **Nombre de sauts** |
|:---------------:|:-------------------------:|:-------------------:|
|        C        |             G             |          3          |
|        C        |             E             |          3          |
|        D        |             E             |          2          |
|        E        |             E             |          1          |
|        F        |             G             |          2          |
|        G        |             G             |          1          |

(Vers C : B $\to$ G $\to$ F $\to$ C ou B $\to$ E $\to$ D $\to$ C, 3 sauts dans les deux cas.)

**Question 3.a.** Avec RIP, on minimise le nombre de sauts : G $\to$ H $\to$ E (2 sauts ; les autres routes, G $\to$ B $\to$ A $\to$ F $\to$ E et G $\to$ B $\to$ C $\to$ D $\to$ E, en comptent 4).

**Question 3.b.** Avec OSPF, on minimise la somme des coûts :

- G $\to$ H $\to$ E : $3 + 5 = 8$ ;

- G $\to$ B $\to$ C $\to$ D $\to$ E : $1 + 3 + 1 + 3 = 8$ ;

- G $\to$ B $\to$ A $\to$ F $\to$ E : $1 + 1 + 3 + 1 = 6$.

La route choisie est **G $\to$ B $\to$ A $\to$ F $\to$ E** (coût 6).

**Question 3.c.** RIP minimise le nombre de routeurs traversés, sans tenir compte de la qualité des liaisons. OSPF minimise le *coût* total de la route, ce coût étant calculé à partir du débit (bande passante) des liaisons : on optimise donc la rapidité de transmission (on privilégie les liaisons à haut débit), même si la route traverse plus de routeurs.

**Question 3.d.** Table de routage du routeur B (OSPF) :

| **Destination** | **Passerelle à utiliser** | **Métrique** |
|:---------------:|:-------------------------:|:------------:|
|        A        |             A             |      1       |
|        C        |             C             |      3       |
|        D        |             C             |      4       |
|        E        |             A             |      5       |
|        F        |             A             |      4       |
|        G        |             G             |      1       |
|        H        |             G             |      4       |

(Vers E : par A, $1 + 3 + 1 = 5$ ; par C, $3 + 1 + 3 = 7$ ; par G, $1 + 3 + 5 = 9$.)

!!! remarque "Attention"

    Le document réponse du sujet intitule cette dernière table « Exercice 4. Question 3) d. » : il s’agit bien de la question 3.d de l’exercice 3.

## Corrigé — session 2023 — Nouvelle-Calédonie, jour 2

<span id="sb-2023-NouvelleCaledonie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-NouvelleCaledonie-J2)

<span id="sb-2023-NouvelleCaledonie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** La clé primaire `idbenevole` identifie de manière unique chaque bénévole : deux enregistrements de la table `Benevole` ne peuvent pas avoir la même valeur d’`idbenevole` (même si deux bénévoles ont le même nom). Elle permet aussi aux autres tables (`Collecte`…) de faire référence à un bénévole précis.

**Question 1.b.** La clé étrangère `idmission` fait référence à la clé primaire `idmission` de la table `Mission` : elle indique la mission confiée à chaque bénévole (lien entre les deux tables). Le SGBD vérifie la contrainte de référence : la valeur saisie doit exister dans la table `Mission`.

**Question 2.** Cette requête ajoute deux nouveaux bénévoles dans la table `Benevole` : Dominique POHU (Angers), affecté à la mission numéro 1, et Camille MOISY (Cholet), affectée à la mission numéro 2. La valeur de `idbenevole` n’est pas fournie : elle est attribuée automatiquement par le SGBD (clé auto-incrémentée).

!!! remarque "Attention"

    Telle qu’elle est écrite dans le sujet, la requête échoue : il manque une virgule entre les deux n-uplets de `VALUES` (après `’+336123456’, 1)`), d’où une erreur de syntaxe. Avec cette virgule, les deux insertions sont réalisées.

**Question 3.a.**

```text
SELECT * FROM Collecte WHERE annee_ventes = 2020 ;
```

**Question 3.b.**

```text
SELECT Benevole.nom, Benevole.prenom
FROM Benevole
JOIN Collecte ON Benevole.idbenevole = Collecte.idbenevole
WHERE Collecte.annee_ventes = 2020 AND Collecte.montant > 50 ;
```

**Question 3.c.**

```text
UPDATE Collecte
SET montant = 300
WHERE idbenevole = 1 AND annee_ventes = 2020 ;
```

**Question 4.a.** La requête annonce trois attributs (`idpresence`, `jour`, `nb_heures`) mais ne fournit que deux valeurs : le nombre de valeurs ne correspond pas au nombre d’attributs. Il manque la valeur de la clé primaire `idpresence`, par exemple `VALUES (1, ’11-02-2020’, 2)`.

**Question 4.b.** La table `Presence` n’a pas d’attribut `nom` : la requête échoue (colonne inconnue). Plus profondément, la table ne contient aucun lien vers les bénévoles : on ne peut pas savoir qui était présent.

Correction : ajouter à la table `Presence` une clé étrangère `idbenevole` faisant référence à la table `Benevole`, soit le schéma **Presence** (idpresence, jour, nb_heures, #idbenevole), puis faire une jointure :

```text
SELECT Benevole.nom
FROM Presence
JOIN Benevole ON Presence.idbenevole = Benevole.idbenevole
WHERE Presence.nb_heures > 2 ;
```

On peut ajouter `DISTINCT` après `SELECT` pour n’afficher qu’une fois un bénévole présent plusieurs jours.

<span id="sb-2023-NouvelleCaledonie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.**

```text
def palindrome(mot):
    """Teste si un mot est un palindrome.
    Entrée : mot (str), le mot à tester.
    Sortie : un booléen (bool), True si mot s'écrit de la même
    façon de gauche à droite et de droite à gauche, False sinon."""
    n=len(mot)
    ...
```

**Question 1.b.** La boucle effectue toujours `n//2` comparaisons de caractères (elle ne s’arrête pas à la première différence) : la complexité est **linéaire**, en $O(n)$.

**Question 1.c.** Une fonction récursive est une fonction qui s’appelle elle-même dans sa propre définition. Elle comporte un (ou plusieurs) cas de base, traité sans appel récursif, qui assure l’arrêt des appels.

**Question 1.d.**

```text
def palindrome_recursive(mot):
    if len(mot) <= 1:
        return True
    if mot[0] != mot[len(mot) - 1]:
        return False
    return palindrome_recursive(mot[1:len(mot)-1])
```

Ligne 2 : `1` ; ligne 4 : `len(mot) - 1` (ou `-1`) ; ligne 5 : `False`. Un mot vide ou d’une seule lettre est un palindrome ; sinon on compare la première et la dernière lettre, puis on recommence sur le mot privé de ces deux lettres.

**Question 2.a.**

```text
def test_mot(mot, proposition):
    resultat = ''
    for i in range(len(mot)):
        if proposition[i] == mot[i]:
            resultat = resultat + mot[i]
        else:
            resultat = resultat + '-'
    return resultat
```

On obtient bien `test_mot(’MOMIE’, ’MINCE’)` `==` `’M---E’`.

**Question 2.b.** La variable `nb_coups` n’est jamais augmentée dans la boucle : elle reste égale à 0. Conséquences :

- si le joueur ne trouve pas le mot, la condition `nb_coups < n` reste toujours vraie : la boucle ne s’arrête jamais au bout de `n` essais et le message « perdu » n’est jamais affiché (boucle infinie) ;

- si le joueur trouve le mot, le programme affiche « vous avez gagné en 0 coups » au lieu du nombre réel d’essais.

Correction : ajouter `nb_coups = nb_coups + 1` dans la boucle, juste après la saisie :

```text
    while nb_coups<n and gagne==False:
       mot_joueur=input('donner votre proposition : ')
       nb_coups=nb_coups+1
       if mot_joueur==mot:
           gagne=True
       else:
           print(test_mot(mot, mot_joueur))
```

<span id="sb-2023-NouvelleCaledonie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Au départ, `compteur` vaut 100.

- Intervalle 1 : `compteur1` prend la valeur 100.

- Intervalle 2 : `compteur2` prend la valeur 100, puis 99, et `compteur` prend la valeur 99.

- Intervalle 3 : `compteur1` vaut $100 - 1 = 99$ (P1 a lu l’ancienne valeur), puis `compteur` prend la valeur 99.

À la fin, `compteur` vaut 99 alors que deux billets ont été délivrés : la mise à jour faite par P2 a été écrasée par P1.

**Question 1.b.** Il suffit que chaque processus exécute ses trois instructions sans être interrompu, l’un après l’autre :

<table>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: left;"><strong>Processus P1</strong></th>
<th style="text-align: left;"><strong>Processus P2</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span> Intervalle de temps 1</span></td>
<td style="text-align: left;"><table>
<tbody>
<tr>
<td style="text-align: left;"><code>compteur1 </code><span class="math inline">←</span><code> compteur</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>compteur1 </code><span class="math inline">←</span><code> compteur1 -- 1</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>compteur </code><span class="math inline">←</span><code> compteur1</code></td>
</tr>
</tbody>
</table></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"><span> Intervalle de temps 2</span></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><table>
<tbody>
<tr>
<td style="text-align: left;"><code>compteur2 </code><span class="math inline">←</span><code> compteur</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>compteur2 </code><span class="math inline">←</span><code> compteur2 -- 1</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>compteur </code><span class="math inline">←</span><code> compteur2</code></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

P1 écrit 99, puis P2 lit 99 et écrit 98. (L’ordre inverse, P2 entièrement puis P1, convient aussi.)

**Question 2.a.** Le processus qui obtient le jeton `mutex` est le seul à pouvoir exécuter les trois instructions qui lisent, diminuent puis réécrivent `compteur` (section critique). L’autre processus, qui demande le verrouillage pendant ce temps, reste bloqué jusqu’au déverrouillage. La séquence « lecture – décrémentation – écriture » d’un processus ne peut donc plus être entrecoupée par celle de l’autre : chaque processus lit la valeur déjà mise à jour, et le compteur diminue bien de 1 par billet (100, puis 99, puis 98).

**Question 2.b.** Les deux processus peuvent utiliser exactement le même algorithme, avec une variable locale propre à chaque processus (nommée ici `c`) :

```text
mutex.verrouillage()
c <- compteur
c <- c - 1
compteur <- c
mutex.deverrouillage()
```

On peut aussi accepter : `mutex.verrouillage()`, `compteur `$\leftarrow$` compteur -- 1`, `mutex.deverrouillage()`.

**Question 3.** Ordonnancement par priorité (la plus petite valeur passe en premier), par quanta de 15 ms. De 0 à 15 ms, aucun processus n’est arrivé. À 15 ms, P2 (priorité 5) passe avant P3 (8) et P4 (20). À 30 ms, P1 arrive avec la même priorité que P2, à qui il reste 15 ms de service : P2, arrivé le premier, termine son service, puis P1 s’exécute. Viennent ensuite P3 puis P4.

![](figures/a2240adb111bb04f.svg){ .tikz .tikz-inline loading=lazy }

| Intervalle (ms) | 0–15 | 15–30 | 30–45 | 45–60 | 60–75 | 75–90 | 90–105 | 105–120 | 120–135 |
|:---------------:|:----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|:-------:|:-------:|
|  Processus élu  |  –   |  P2   |  P2   |  P1   |  P1   |  P3   |   P3   |   P4    |   P4    |

!!! remarque "Attention"

    Le sujet ne précise pas comment départager deux processus de même priorité. Si P1 et P2 alternent à chaque quantum (tourniquet entre processus de même priorité), on obtient : P2 (15–30), P1 (30–45), P2 (45–60), P1 (60–75), puis P3 (75–105) et P4 (105–135). Les deux diagrammes sont défendables ; la fin des processus P3 et P4 est la même.

## Corrigé — session 2023 — Amérique du Sud, jour 1

<span id="sb-2023-AmeriqueSud-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-AmeriqueSud-J1)

<span id="sb-2023-AmeriqueSud-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (5 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** On compte le nombre minimal de sauts depuis R1 ; la passerelle est le premier routeur (voisin de R1) sur un plus court chemin.

| **Destination** | **Passerelle** | **Métrique** |
|:---------------:|:--------------:|:------------:|
|       R1        |       R1       |      0       |
|       R2        |       R3       |      2       |
|       R3        |       R3       |      1       |
|       R4        |       R3       |      3       |
|       R5        |       R3       |      2       |
|       R6        |       R3       |      2       |
|       R7        |       R3       |      2       |
|       R8        |       R8       |      1       |

Pour R6, la passerelle R8 convient aussi (R1 – R8 – R6, également 2 sauts) : RIP n’en retient qu’une.

**Question 2.a.** D’après la table de la question 1 (R4 : passerelle R3, métrique 3 ; R5 : passerelle R3, métrique 2) :

```text
r4 = Routeur("R4")
r5 = Routeur("R5")
r1.ajout_destination(r4, r3, 3)
r1.ajout_destination(r5, r3, 2)
```

**Question 2.b.** On ajoute (ou on remplace) l’entrée `dest` du dictionnaire :

```text
def ajout_destination(self, dest, pasr, m):
    self.table_routage[dest] = (pasr, m)
```

**Question 3.** Les routeurs directement connectés à `self` sont les destinations de sa table de routage dont la métrique vaut 1 (la table étant supposée complète).

```text
def voisins(self):
    liste = []
    for dest in self.table_routage:
        pasr, m = self.table_routage[dest]
        if m == 1:
            liste.append(dest)
    return liste
```

Avec la table complète de R1, `r1.voisins()` renvoie bien `[r3, r8]`.

**Question 4.** Tant que la destination n’est pas atteinte, on passe à la passerelle indiquée pour `dest` dans la table du routeur courant.

```text
def calcul_route(self, dest) :
    route = [self]
    routeur_courant = route[-1]
    while routeur_courant != dest :
        routeur_courant = routeur_courant.table_routage[dest][0]
        route.append(routeur_courant)
    return route
```

Testé avec les tables complètes des huit routeurs : `r1.calcul_route(r7)` renvoie `[r1, r3, r7]` et `r1.calcul_route(r4)` renvoie `[r1, r3, r2, r4]`.

!!! remarque "Attention"

    Le sujet décrit mal la métrique `m` : c’est la distance entre le routeur `self` et la destination (la clé), pas entre la destination et la passerelle. Le corrigé suit cette lecture, la seule compatible avec la table de R1.

**Partie B**

**Question 5.** L’attribut `id` est la clé primaire de la relation `Routeur` : ses valeurs doivent être uniques. Or la table contient déjà un routeur d’`id` 3 (Al-200) : l’insertion viole la contrainte de clé primaire (contrainte d’unicité) et est refusée.

**Question 6.**

```text
SELECT nom FROM Routeur
WHERE prix >= 2500 AND prix <= 7000;
```

On peut aussi écrire `WHERE prix BETWEEN 2500 AND 7000`. Sur l’extrait : Coq6-300 et Al-200.

**Question 7.** La requête renvoie le nom des clients ayant passé une commande d’un seul exemplaire d’un routeur (`quantite = 1`). Sur l’extrait, les lignes concernées de `Commande` sont (1, 3, 1), (2, 1, 1) et (4, 4, 1), d’où :

| **nom** |
|:-------:|
|  Knuth  |
| Hooper  |
| Pouzin  |

**Question 8.**

```text
SELECT Routeur.nom FROM Routeur
JOIN Commande ON Commande.idRouteur = Routeur.id
WHERE Commande.idClient = 2
ORDER BY Routeur.nom;
```

Sur l’extrait, le client n°2 n’a acheté que le routeur 1 : la requête renvoie C6Po-1000, deux fois.

!!! remarque "Attention"

    La table `Commande` contient deux fois le couple (2, 1) alors que ce couple est déclaré clé primaire : c’est une erreur des données du sujet, qui explique le doublon. On l’éliminerait avec `SELECT DISTINCT`. Les opérateurs `AND` (question 6) et `DISTINCT` ne figurent pas dans la liste des mots clés fournie, mais sont indispensables ou naturels ici.

<span id="sb-2023-AmeriqueSud-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (3 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** On complète en partant du bas (valeurs trouvées sur fond gris) :

- le nœud 1 a pour enfants une feuille à compléter et la feuille 2 : cette feuille vaut 2 ;

- le sous-arbre de racine 1 pèse alors $1+2+2=5$ ; l’autre sous-arbre du nœud 5 est formé d’un nœud inconnu $x$ et de la feuille 1 : $x+1=5$ donc $x=4$ ;

- à droite, le nœud inconnu $y$ a pour enfants 3 et une feuille à compléter, qui vaut donc 3 ; son sous-arbre pèse $y+6$, et doit peser autant que la feuille 7 : $y=1$ ;

- le sous-arbre gauche de la racine pèse $5+5+5=15$ ; le sous-arbre droit pèse $z+7+7$ : $z=1$.

![](figures/bc305689f2147f4b.svg){ .tikz loading=lazy }

Les deux sous-arbres de la racine pèsent 15 (poids total 36) ; la solution est unique (vérifié par programme).

**Question 2.a.** La racine 4 a pour enfants 1 et 8 ; le nœud 1 a pour enfants 2 et 5.

![](figures/03ff6f8a8f941171.svg){ .tikz loading=lazy }

**Question 2.b.** Sous le nœud 1, les sous-arbres pèsent 2 et 5 : on ajoute un enfant 3 au nœud 2. Le sous-arbre de racine 1 pèse alors $1+5+5=11$ ; on ajoute un enfant 3 au nœud 8, dont le sous-arbre pèse aussi 11.

![](figures/ee145581aa28f373.svg){ .tikz loading=lazy }

Instructions à ajouter à la fin du script (les listes étant modifiées en place, `a` est mis à jour) :

```text
n2[1].append([3, []])
n8[1].append([3, []])
```

On peut aussi réécrire le script en définissant d’abord `n3 = [3, []]`, `n4 = [3, []]`, puis `n2 = [2, [n3]]` et `n8 = [8, [n4]]` avant `n1` et `a`.

**Question 3.** Lignes 7, 8 et 11 :

```text
    while not est_vide(file) :
        arbre = defiler(file)
```

```text
        p = p + arbre[0]
```

**Question 4.** Un arbre vide ou une feuille est mobile. Sinon, on compare le poids de chaque sous-arbre à celui du premier, et on vérifie récursivement que chaque sous-arbre est mobile.

```text
def est_mobile(arbre):
    if arbre == []:
        return True
    sous_arbres = arbre[1]
    if len(sous_arbres) == 0:
        return True
    p0 = poids(sous_arbres[0])
    for sa in sous_arbres:
        if poids(sa) != p0 or not est_mobile(sa):
            return False
    return True
```

Testé : renvoie `True` pour l’arbre mobile d’exemple, pour l’arbre de la question 1 et pour celui de la question 2.b, `False` pour l’arbre non mobile d’exemple et pour l’arbre `a` initial.

<span id="sb-2023-AmeriqueSud-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** L’image compte $1000 \times 1500 = 1\,500\,000$ pixels, chacun codé sur 3 octets : $1\,500\,000 \times 3 = 4\,500\,000$ octets, soit **4,5 Mo** (1 Mo $= 10^6$ octets). On accepte aussi le calcul en mébioctets : $4\,500\,000 / 2^{20} \approx 4{,}29$ Mio.

**Question 2.** $0 \leqslant i \leqslant n-1$ et $0 \leqslant j \leqslant m-1$ (soit $0 \leqslant i \lt  n$ et $0 \leqslant j \lt  m$).

**Question 3.a.** `tab_energie` est une liste (un tableau) de listes : un tableau de `n` tableaux contenant chacun `m` nombres (type Python `list`).

**Question 3.b.** La boucle sur `i` fait `n` tours et, pour chacun, la boucle sur `j` fait `m` tours avec un appel à `energie` : il y a $\mathtt{n} \times \mathtt{m}$ appels.

**Question 4.** On additionne les énergies des pixels de la couture.

```text
def calcule_energie(couture, tab_energie):
    total = 0
    for (i, j) in couture:
        total = total + tab_energie[i][j]
    return total
```

Sur le tableau $4 \times 3$ de la question 6, la couture d’indice 1 a pour énergie $4+4+2+6 = 16$ (vérifié).

**Question 5.** On garde parmi les colonnes `j - 1`, `j` et `j + 1` celles qui sont comprises entre 0 et `m - 1`.

```text
def indices_proches(m, i, j):
    indices = []
    for k in [j - 1, j, j + 1]:
        if 0 <= k and k < m:
            indices.append((i, k))
    return indices
```

Les trois appels de l’énoncé renvoient bien `[(1,0), (1,1)]`, `[(0,3), (0,4), (0,5)]` et `[(2,7), (2,8)]`.

**Question 6.** À la ligne `i`, les candidats sont les pixels de la ligne `i` proches de la colonne du dernier pixel ajouté ; on garde celui de moindre énergie.

```text
def calcule_couture(j, tab_energie) :
    n = len(tab_energie)     # hauteur de l'image
    m = len(tab_energie[0])  # largeur de l'image
    couture = []
    couture.append((0, j))   # premier pixel de la couture
    for i in range(1, n):    # i est l'indice de la ligne du
                             # prochain pixel dans la couture
        j_prec = couture[i - 1][1]   # colonne du pixel précédent
        candidats = indices_proches(m, i, j_prec)
        couture.append(min_energie(tab_energie, candidats))
    return couture
```

Testé (avec une fonction `min_energie` écrite pour l’occasion) : sur le tableau de l’énoncé, `calcule_couture(1, tab_energie)` renvoie `[(0, 1), (1, 0), (2, 1), (3, 2)]`.

**Question 7.** On calcule la couture d’indice 0, puis on la remplace chaque fois qu’une couture d’indice suivant a une énergie strictement plus petite.

```text
def meilleure_couture(tab_energie):
    m = len(tab_energie[0])
    meilleure = calcule_couture(0, tab_energie)
    e_min = calcule_energie(meilleure, tab_energie)
    for j in range(1, m):
        couture = calcule_couture(j, tab_energie)
        e = calcule_energie(couture, tab_energie)
        if e < e_min:
            meilleure = couture
            e_min = e
    return meilleure
```

Sur le tableau de l’énoncé, les coutures d’indice 0, 1 et 2 ont pour énergies 15, 16 et 14 : la fonction renvoie `[(0, 2), (1, 1), (2, 2), (3, 2)]` (vérifié, ainsi que sur 200 tableaux aléatoires).

## Corrigé — session 2023 — Amérique du Sud, jour 2

<span id="sb-2023-AmeriqueSud-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2023-AmeriqueSud-J2)

<span id="sb-2023-AmeriqueSud-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** $(2 \times 3 + 4 \times 5) \times 2$ (qui vaut 52).

**Question 2.**

![](figures/f36e84c214e5abdb.svg){ .tikz loading=lazy }

Il représente l’expression $(2 \times 3 + 4) \times (5 + 6)$.

**Question 3.a.** Parcours suffixe (sous-arbre gauche, sous-arbre droit, puis la racine) :

$$2 \quad 3 \quad \times \quad 4 \quad 5 \quad \times \quad + \quad 2 \quad \times$$

**Question 3.b.** La **proposition 3** : l’étiquette du nœud est enfilée après les parcours des deux sous-arbres. (La proposition 1 donne le parcours préfixe, la proposition 2 le parcours infixe ; vérifié par exécution.)

**Question 4.**

```text
def evalue(arbre):
    f = suffixe(arbre, File())
    p = Pile()
    while not f.est_vide() :
        elt = f.defile()
        if elt == '+' or elt == '*':
            d = p.depile()
            g = p.depile()
            p.empile(op(elt, g, d))
        else:
            p.empile(elt)
    return p.depile()
```

Testé : l’arbre de la figure 1 donne 61, celui de la figure 2 donne 52 et l’arbre `expression` de la question 2 donne 110. Le premier élément dépilé est l’opérande de droite `d`, ce qui compte pour une opération non commutative, même si ici `+` et `*` le sont.

<span id="sb-2023-AmeriqueSud-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Réseau**

**Question 1.** Igo est relié à R6, Baduk à R1 et le serveur à R4.

- Coup d’Igo, d’Igo vers le serveur : R6 a R4 pour voisin direct : Igo $\to$ R6 $\to$ R4 $\to$ serveur.

- Du serveur vers Baduk : dans la table de R4, R1 est atteint par la passerelle R5, voisine directe de R1 : serveur $\to$ R4 $\to$ R5 $\to$ R1 $\to$ Baduk.

- Coup de Baduk, de Baduk vers le serveur : dans la table de R1, R4 est atteint par la passerelle R2, voisine directe de R4 : Baduk $\to$ R1 $\to$ R2 $\to$ R4 $\to$ serveur.

- Du serveur vers Igo : R4 a R6 pour voisin direct : serveur $\to$ R4 $\to$ R6 $\to$ Igo.

**Question 2.** Sans la liaison R3 – R4, R3 n’a plus que R1, R5 et R6 pour voisins. R4 est joignable en 2 sauts par R5 (ou par R6) ; R2 reste joignable en 2 sauts, mais par R1.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;"><strong>R3</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"><strong>Destination</strong></td>
<td style="text-align: center;"><strong>Passerelle</strong></td>
<td style="text-align: center;"><strong>Métrique</strong></td>
</tr>
<tr>
<td style="text-align: center;">R1, R5, R6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

On accepte aussi R6 comme passerelle vers R4 (R3 – R6 – R4, 2 sauts).

**Partie B : Base de données**

**Question 3.a.** C’est une violation de la **contrainte de clé étrangère** (contrainte d’intégrité référentielle). La deuxième commande insère dans `Partie` une ligne dont l’attribut `tournoi` vaut 1, clé étrangère vers `Tournoi.idtournoi` ; or la table `Tournoi` est encore vide : le tournoi 1 n’existe pas et l’insertion est refusée (testé sous SQLite avec les clés étrangères activées).

**Question 3.b.** Il suffit d’insérer le tournoi avant la partie, c’est-à-dire d’exécuter les commandes dans l’ordre : `INSERT INTO Joueur ...`, puis `INSERT INTO Tournoi ...`, puis `INSERT INTO Partie ...` (les joueurs 2 et 3 et le tournoi 1 existent alors au moment d’insérer la partie).

**Question 4.a.** Le joueur 4 apparaît dans trois parties : (4, 5, 0), (5, 4, 2) et (5, 4, 3). La requête affiche `3`.

**Question 4.b.** Elle renvoie le nombre de parties jouées par le joueur d’identifiant 4 (Kitani Minuro), avec les pierres noires ou blanches.

**Question 5.**

```text
SELECT nom FROM Tournoi
WHERE pays = 'Japon'
ORDER BY nom;
```

Sur l’extrait : Honinbo, Kamakura games, Meijin, Osaka.

**Question 6.**

```text
SELECT Joueur.nom FROM Joueur
JOIN Partie ON Joueur.idjoueur = Partie.idjnoir
WHERE Partie.jour = '2016-03-15';
```

Sur l’extrait, aucune partie n’a eu lieu ce jour-là : le résultat est vide (requête testée en ajoutant une telle partie).

**Question 7.** Elle renvoie, sans doublon, le nom des joueurs ayant joué (avec les noires ou les blanches) au moins une partie du tournoi d’identifiant 3 (le Meijin). Sur l’extrait : Kitani Minuro, Go Seigen, Sakata Eio et Rin Kaiho.

<span id="sb-2023-AmeriqueSud-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (4 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.a.** Noire (`goban[2][5]` vaut 1).

**Question 1.b.** On construit `n` lignes distinctes de `n` zéros.

```text
def creer_goban_vide(n):
    assert n==9 or n==13 or n==19, "valeur de n non permise"
    goban = []
    for i in range(n):
        ligne = []
        for j in range(n):
            ligne.append(0)
        goban.append(ligne)
    return goban
```

On peut aussi écrire `return [[0 for j in range(n)] for i in range(n)]`. En revanche `[[0] * n] * n` est à éviter : les `n` lignes seraient la même liste, et poser une pierre la poserait sur toutes les lignes.

**Question 1.c.** La condition de l’assertion est fausse (11 ne vaut ni 9, ni 13, ni 19) : l’exécution s’arrête sur une erreur `AssertionError` accompagnée du message `"valeur de n non permise"`, et aucun goban n’est renvoyé.

**Question 2.** On examine les quatre intersections voisines (nord, sud, ouest, est) ; on garde celles qui sont sur le goban et libres.

```text
def libertes_pierre(go, pi, pj):
    libertes = []
    n = len(go)
    for i, j in [(pi-1, pj), (pi+1, pj), (pi, pj-1), (pi, pj+1)]:
        if est_valide(i, j, n) and go[i][j] == 0:
            libertes.append((i, j))
    return libertes
```

Le test `est_valide` doit être fait avant de lire `go[i][j]` (évaluation paresseuse du `and`). Sur le goban de l’énoncé, `libertes_pierre(goban, 4, 2)` renvoie `[(3, 2), (4, 1)]` (vérifié).

**Question 3.** Une liberté n’est comptée que si elle n’est pas encore marquée ; on la marque alors.

```text
        for i, j in libertes_pierre(go, pi, pj):
            if not marquage[i][j]:
                marquage[i][j] = True
                nb_libertes = nb_libertes + 1
```

Vérifié sur l’exemple : après la pierre `(3, 1)`, seules les cases `(3, 0)`, `(3, 2)` et `(4, 1)` sont marquées, comme dans l’énoncé ; la chaine a 7 libertés.

**Question 4.**

```text
def supprime_prisonniers(go, chaine):
    if nb_liberte_chaine(go, chaine) == 0:
        for (i, j) in chaine:
            go[i][j] = 0
        return len(chaine)
    return 0
```

Si la chaine a encore des libertés, aucune pierre n’est prisonnière : la fonction renvoie 0 sans modifier le goban. Sur l’exemple de l’énoncé, l’appel avec la chaine `[(4, 2), (3, 2), (3, 3)]` renvoie 3 et vide ces trois intersections (vérifié).

**Question 5.** On poursuit la recherche sur une voisine valide, de même couleur, et pas encore dans la chaine (sinon les appels récursifs ne s’arrêteraient pas).

```text
        if est_valide(i, j, n) and go[i][j] == couleur and (i, j) not in chaine :
            cherche_chaine(go, i, j, chaine)
```

Vérifié : `cherche_chaine(goban, 3, 1, [])` renvoie `[(3, 1), (4, 1), (2, 1), (2, 2), (2, 3)]`, comme dans l’énoncé.

## Corrigé — session 2024 — Sujet zéro A 2024

<span id="sb-2024-SujetZero-A-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-SujetZero-A)

<span id="sb-2024-SujetZero-A-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Avec le masque /24, M1 (192.168.1.1) appartient au réseau 192.168.1.0, alors que M3 (192.168.2.3) appartient au réseau 192.168.2.0. Les deux machines ne sont pas dans le même réseau local et il n’y a aucun routeur pour passer d’un réseau à l’autre : M1 ne peut pas joindre M3, d’où le message « Hôte inaccessible ».

**Question 2.** RAM : *Random Access Memory*, c’est-à-dire mémoire vive (mémoire à accès direct, volatile, qui contient les programmes en cours d’exécution et leurs données).

**Question 3.** Linux (ou GNU/Linux) est un système d’exploitation libre et open source, de type Unix, construit autour du noyau Linux créé en 1991 par Linus Torvalds. Il existe de nombreuses distributions (Debian, Ubuntu, Fedora…).

**Question 4.** Le rôle d’un routeur est de faire passer les paquets d’un réseau à un autre : il est donc relié à au moins deux réseaux différents, et il lui faut une interface réseau (avec une adresse IP dans chacun de ces réseaux) pour chaque réseau auquel il est connecté.

**Question 5.** Par exemple 192.168.1.254. Toute adresse 192.168.1.$x$ avec $x$ entre 3 et 254 convient : 192.168.1.0 est l’adresse du réseau, 192.168.1.255 l’adresse de diffusion, et 192.168.1.1 et 192.168.1.2 sont déjà attribuées à M1 et M2.

**Question 6.** La meilleure route vers N2 est celle de métrique 2, par l’interface eth1, qui mène à R3. Le paquet suit le chemin : N1 $\to$ R1 $\to$ R3 $\to$ R4 $\to$ N2.

**Question 7.** Les routes passant par l’interface eth1 (vers R3) disparaissent. N4 n’est relié qu’au routeur R3 : il devient inaccessible et n’apparaît plus dans la table. Les routes par eth2 (R2) ne passent pas par R3 et sont conservées :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage du routeur R1 après la panne de R3</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span><code>destination</code></span></td>
<td style="text-align: left;"><span><code>interface de sortie</code></span></td>
<td style="text-align: left;"><span><code>métrique</code></span></td>
</tr>
<tr>
<td style="text-align: left;">N1</td>
<td style="text-align: left;">eth0</td>
<td style="text-align: left;">0</td>
</tr>
<tr>
<td style="text-align: left;">N2</td>
<td style="text-align: left;">eth2</td>
<td style="text-align: left;">4</td>
</tr>
<tr>
<td style="text-align: left;">N3</td>
<td style="text-align: left;">eth2</td>
<td style="text-align: left;">3</td>
</tr>
</tbody>
</table>

(N2 : R1 $\to$ R2 $\to$ R6 $\to$ R5 $\to$ R4 ; N3 : R1 $\to$ R2 $\to$ R6 $\to$ R5.)

**Question 8.**

- Fibre : $d = 1~\text{Gbit/s} = 10^{9}$ bit/s, coût $= \dfrac{10^{8}}{10^{9}} = 0{,}1$ ;

- Fast-Ethernet : $d = 100~\text{Mbit/s} = 10^{8}$ bit/s, coût $= \dfrac{10^{8}}{10^{8}} = 1$ ;

- Ethernet : $d = 10~\text{Mbit/s} = 10^{7}$ bit/s, coût $= \dfrac{10^{8}}{10^{7}} = 10$.

**Question 9.** La ligne « N3 – eth2 – 0,3 » correspond au chemin R1 $\to$ R2 $\to$ R6 $\to$ R5 (tout autre chemin par R2 repasse par R6 puis par une liaison au moins aussi chère). Son coût vaut $0{,}1$ (R1-R2, Fibre) $+\ c$ (R2-R6) $+\ 0{,}1$ (R6-R5, Fibre) $= 0{,}3$, donc $c = 0{,}1$ : la liaison R2 - R6 est de type **Fibre**.

On le vérifie avec la ligne « N2 – eth2 – 1,3 » : R1-R2-R6-R5-R4 coûte $0{,}1 + 0{,}1 + 0{,}1 + 1 = 1{,}3$.

**Question 10.** La liaison R1-R3 coûte maintenant 0,1 au lieu de 10 : seules les routes par eth1 changent. On recalcule le meilleur chemin par chaque interface :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage du routeur R1 après amélioration</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span><code>destination</code></span></td>
<td style="text-align: left;"><span><code>interface de sortie</code></span></td>
<td style="text-align: left;"><span><code>métrique</code></span></td>
</tr>
<tr>
<td style="text-align: left;">N1</td>
<td style="text-align: left;">eth0</td>
<td style="text-align: left;">0</td>
</tr>
<tr>
<td style="text-align: left;">N2</td>
<td style="text-align: left;">eth1</td>
<td style="text-align: left;">0,2</td>
</tr>
<tr>
<td style="text-align: left;">N2</td>
<td style="text-align: left;">eth2</td>
<td style="text-align: left;">1,3</td>
</tr>
<tr>
<td style="text-align: left;">N3</td>
<td style="text-align: left;">eth1</td>
<td style="text-align: left;">1,2</td>
</tr>
<tr>
<td style="text-align: left;">N3</td>
<td style="text-align: left;">eth2</td>
<td style="text-align: left;">0,3</td>
</tr>
<tr>
<td style="text-align: left;">N4</td>
<td style="text-align: left;">eth1</td>
<td style="text-align: left;">0,1</td>
</tr>
<tr>
<td style="text-align: left;">N4</td>
<td style="text-align: left;">eth2</td>
<td style="text-align: left;">1,2</td>
</tr>
</tbody>
</table>

Détail par eth1 : N2 par R1-R3-R4 ($0{,}1+0{,}1$) ; N3 par R1-R3-R4-R5 ou R1-R3-R6-R5 ($0{,}1+1{,}1$) ; N4 directement derrière R3 ($0{,}1$). Ces valeurs ont été recalculées par programme (algorithme de Dijkstra), qui redonne aussi les lignes de la table de départ.

!!! remarque "Attention"

    Le sujet donne 11,3 pour la ligne « N3 – eth1 » de la table de départ, alors que le calcul donne 11,1 (voir la remarque sous la table de l’énoncé). Un élève qui retranche $10 - 0{,}1 = 9{,}9$ à la valeur donnée obtient 1,4 au lieu de 1,2 : les deux réponses sont à accepter.

**Question 11.** Les liaisons de R7 sont en Fibre (coût 0,1) et N5 est directement relié à R7.

- Table de R1 : par eth2 (vers R2), N5 est à 0,2 $= 0{,}1 + 0{,}1$ : R7 est directement relié à **R2**.

- Table de R3 : par eth2 (vers R6, liaison Fast-Ethernet de coût 1), N5 est à 1,1 $= 1 + 0{,}1$ : R7 est directement relié à **R6**.

Les autres valeurs sont cohérentes : R3 par eth3 : R3-R1-R2-R7 $= 0{,}3$ ; R3 par eth1 : R3-R4-R5-R6-R7 $= 0{,}1+1+0{,}1+0{,}1 = 1{,}3$ ; R1 par eth1 : R1-R3-R6-R7 $= 0{,}1+1+0{,}1 = 1{,}2$. (Un test de toutes les paires de routeurs possibles confirme que R2 et R6 sont la seule solution.)

L’affectation de eth1 et eth2 de R7 à R2 ou à R6 n’est pas imposée par l’énoncé ; R2 et R6 utilisent chacun une interface supplémentaire pour leur liaison avec R7.

![](figures/ece5f9271b094a2c.svg){ .tikz loading=lazy }

Figure 1 complétée : R7 (relié en Fibre à R2 et à R6) et le réseau local N5.

<span id="sb-2024-SujetZero-A-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.**

```text
def corrige(cop, corr):
    resultat = []
    for i in range(len(cop)):
        resultat.append(cop[i] == corr[i])
    return resultat
```

**Question 2.**

```text
def note(cop, corr):
    n = 0
    for i in range(len(cop)):
        if cop[i] == corr[i]:
            n = n + 1
    return n
```

`note(copTM, corr0)` renvoie bien 6.

**Question 3.**

```text
def notes_paquet(p, corr):
    notes = {}
    for nom in p:
        notes[nom] = note(p[nom], corr)
    return notes
```

L’appel `notes_paquet(p1, corr0)` redonne exactement le dictionnaire de l’énoncé (testé).

**Question 4.** Non : les clés d’un dictionnaire doivent être non mutables (hachables). Une liste est mutable, elle ne peut pas servir de clé (Python lève `TypeError: unhashable type: ’list’`). En revanche, on peut utiliser un tuple de longueur quelconque, par exemple `(’Jean’, ’Paul’, ’Martin’)`, pour inclure les prénoms secondaires.

**Question 5.** On peut attribuer à chaque candidat un **identifiant unique** (numéro de candidat, par exemple un entier ou une chaîne générée aléatoirement) et utiliser ce numéro comme clé des dictionnaires. La correspondance entre numéro et identité (nom, prénoms, date de naissance…) est conservée à part, dans un fichier ou une table protégée accessible seulement aux personnes habilitées. Cela règle les homonymies, et les copies et les notes manipulées par les programmes sont **anonymes** (pseudonymisation), ce qui limite la circulation de données personnelles (principe de minimisation du RGPD) et garantit une correction impartiale.

**Question 6.** En parcourant le dictionnaire dans l’ordre : Tom (6) prend la place `a` ; Lambert (4) la place `b` ; Carl (2) la place `c` ; Kurt (4) n’est pas supérieur à Tom ni à Lambert mais est supérieur à Carl : il prend la place `c` et Carl passe dans `d` ; Ayet (3) n’est supérieur à aucun des trois et va dans `d`. La fonction renvoie :

```text
((('Tom', 'Matt'), 6), (('Lambert', 'Ginne'), 4), (('Kurt', 'Jett'), 4),
 {('Carl', 'Roth'): 2, ('Ayet', 'Finzerb'): 3})
```

(vérifié par exécution).

**Question 7.** La fonction `enigme` renvoie un quadruplet `(a, b, c, d)` où `a`, `b` et `c` sont les couples (nom, note) des trois candidats ayant les meilleures notes, dans l’ordre décroissant des notes (le podium), et `d` est le dictionnaire des autres candidats avec leurs notes.

**Question 8.** S’il y a moins de 3 entrées, les places non attribuées gardent la valeur `None` et `d` est le dictionnaire vide. Avec deux candidats, on obtient `(meilleur, second, None, {})` ; avec un seul, `(seul, None, None, {})` ; avec un dictionnaire vide, `(None, None, None, {})`.

**Question 9.** On extrait les trois premiers, puis on recommence sur le dictionnaire des autres, jusqu’à ce qu’il soit vide.

```text
def classement(notes):
    resultat = []
    reste = notes
    while len(reste) > 0:
        a, b, c, d = enigme(reste)
        for couple in (a, b, c):
            if couple != None:
                resultat.append(couple)
        reste = d
    return resultat
```

Testé : l’exemple de l’énoncé est retrouvé à l’identique, ainsi que sur des milliers de dictionnaires aléatoires (liste toujours triée par notes décroissantes, aucun candidat perdu). `d` contient toujours strictement moins d’entrées que `reste` : la boucle termine.

**Question 10.** On cherche par dichotomie la position du dernier `True`.

```text
def renote_express2(copcorr) :
    gauche = 0
    droite = len(copcorr)
    while droite - gauche > 1 :
        milieu = (gauche + droite)//2
        if copcorr[milieu] :
            gauche = milieu
        else :
            droite = milieu
    if copcorr[gauche] :
        return gauche + 1
    else :
        return gauche
```

En fin de boucle, `droite = gauche + 1` ; si `copcorr[gauche]` vaut `True`, les réponses d’indices 0 à `gauche` sont justes et la note est `gauche + 1` ; sinon `gauche` vaut 0 (la première réponse est fausse) et la note est 0. Testé pour toutes les listes de la forme indiquée de longueur 1 à 24.

!!! remarque "Attention"

    L’indentation de la ligne 10 du code fourni est décalée d’un espace (voir la remarque sous le code de l’énoncé) : on l’aligne sur le `while`. Contrairement à `renote_express`, qui provoque une `IndexError` pour une copie entièrement juste, cette version renvoie correctement 20 dans ce cas.

**Question 11.** `renote_express` fait un tour de boucle par réponse juste : dans le pire cas, environ $n$ tours, le coût est **linéaire**, en $O(n)$. Dans `renote_express2`, la longueur de l’intervalle `droite - gauche` est divisée par 2 à chaque tour : il y a environ $\log_2(n)$ tours, le coût est **logarithmique**, en $O(\log n)$.

**Question 12.** Une réponse est juste si et seulement si `cop[i] == corr[i]`. Il suffit donc de donner à la fonction la copie `cop` et la correction `corr`, et de remplacer chaque test `copcorr[k]` par `cop[k] == corr[k]` : on ne compare que les réponses dont on a besoin, environ $\log_2(n)$ comparaisons, sans construire la liste de booléens.

```text
def note_express(cop, corr) :
    gauche = 0
    droite = len(cop)
    while droite - gauche > 1 :
        milieu = (gauche + droite)//2
        if cop[milieu] == corr[milieu] :
            gauche = milieu
        else :
            droite = milieu
    if cop[gauche] == corr[gauche] :
        return gauche + 1
    else :
        return gauche
```

(testé sur des copies de la forme de M. Tager de toutes les longueurs de 1 à 24.)

<span id="sb-2024-SujetZero-A-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Graphe pondéré G1 (non orienté, les poids sont les longueurs en km) :

![](figures/08d565a11f674074.svg){ .tikz loading=lazy }

**Question 2.** Le plus court chemin de A à D est **A – E – D**, de longueur $4 + 6 = 10$ km. Les autres chemins sont plus longs, par exemple A – E – C – D (16 km) ou A – B – F – D (19 km) (vérifié par l’algorithme de Dijkstra).

**Question 3.** En prenant les sommets dans l’ordre A, B, C, D, E, F, G, le coefficient ligne $i$, colonne $j$ est la longueur de la route entre les deux villes, et 0 s’il n’y a pas de route :

$$\begin{pmatrix}
0 & 4 & 0 & 0 & 4 & 0 & 0\\
4 & 0 & 0 & 0 & 0 & 7 & 5\\
0 & 0 & 0 & 4 & 8 & 0 & 0\\
0 & 0 & 4 & 0 & 6 & 8 & 0\\
4 & 0 & 8 & 6 & 0 & 0 & 0\\
0 & 7 & 0 & 8 & 0 & 0 & 3\\
0 & 5 & 0 & 0 & 0 & 3 & 0
\end{pmatrix}$$

La matrice est symétrique car les routes sont à double sens. On peut aussi accepter la matrice d’adjacence non pondérée (1 à la place de chaque longueur).

**Question 4.** Chaque sommet est associé à la liste de ses voisins (ici par ordre alphabétique) :

```text
G2 = {'A': ['B', 'C', 'H'],
      'B': ['A', 'I'],
      'C': ['A', 'D', 'E'],
      'D': ['C', 'E'],
      'E': ['C', 'D', 'G'],
      'F': ['G', 'I'],
      'G': ['E', 'F', 'H'],
      'H': ['A', 'G', 'I'],
      'I': ['B', 'F', 'H']}
```

**Question 5.** En traitant les voisins par ordre alphabétique : **A, B, C, H, I, D, E, G, F**.

(On visite d’abord les voisins de A : B, C, H ; puis le nouveau voisin de B : I ; ceux de C : D et E ; celui de H : G ; enfin F, voisin de I.) Tout ordre qui respecte les distances à A (A ; puis B, C, H ; puis D, E, G, I ; puis F) est aussi un parcours en largeur valable.

**Question 6.** La fonction `cherche_itineraires` s’appelle elle-même (ligne `nchemin = cherche_itineraires(G, u, end, chaine)`) : c’est une fonction récursive. Le cas de base est `start == end`.

**Question 7.** `cherche_itineraires` explore (parcours en profondeur) tous les chemins sans boucle partant de `start`, et ajoute à la liste globale `tab_itineraires` chaque itinéraire complet qui mène à `end`. Elle construit donc la liste de **tous** les itinéraires possibles entre le départ et l’arrivée, parmi lesquels `itineraires_court` choisit ensuite les plus courts.

**Question 8.**

```text
def itineraires_court(G,dep,arr):
    cherche_itineraires(G, dep, arr)
    tab_court = []
    mini = float('inf')
    for v in tab_itineraires:
        if len(v) <= mini :
            mini = len(v)
    for v in tab_itineraires:
        if len(v) == mini:
            tab_court.append(v)
    return tab_court
```

Testé sur G2 : `itineraires_court(G2, ’A’, ’F’)` renvoie bien les trois itinéraires de l’exemple.

**Question 9.** La liste `tab_itineraires` est une variable **globale**, créée une seule fois à l’exécution du programme et jamais vidée. Au deuxième appel, les itinéraires de A à F s’ajoutent à ceux de A à E trouvés au premier appel. Or `[’A’, ’C’, ’E’]` (3 villes) est plus court que tous les itinéraires de A à F (4 villes au moins) : c’est lui qui est renvoyé. Quand on réexécute le programme, `tab_itineraires` est réinitialisée à `[]` et le résultat est correct (comportement reproduit par exécution).

Pour corriger, il suffit de vider la liste au début de `itineraires_court` (avec `global tab_itineraires` puis `tab_itineraires = []`), ou mieux de la créer localement et de la passer en paramètre à `cherche_itineraires`.

**Question 10.** Un SGBD permet :

- de structurer les données en tables liées entre elles et de garantir leur cohérence (types, clés primaires et étrangères, contraintes d’intégrité) ;

- de les interroger et de les modifier facilement et efficacement avec le langage SQL ;

- de gérer les accès simultanés de nombreux utilisateurs sans perte de données, de contrôler les droits d’accès (sécurité) et d’assurer les sauvegardes.

Avec un simple fichier texte, tout cela serait à programmer soi-même et les données risqueraient d’être redondantes ou incohérentes.

**Question 11.** `ville`(`id` : INT, `nom` : TEXT, `num_dep` : TEXT, `nombre_hab` : INT, `superficie` : FLOAT)

La clé primaire est `id`. On choisit TEXT pour `num_dep` car un numéro de département n’est pas un nombre sur lequel on calcule (« 06 », et en Corse « 2A », « 2B ») ; on peut aussi accepter INT, comme le suggère la requête de la question 13.

**Question 12.** `id_ville` est une **clé étrangère** : elle fait référence à la clé primaire `id` de la table `ville` et indique dans quelle ville se trouve chaque infrastructure. Elle relie les deux tables (on peut faire une jointure) et le SGBD refuse une valeur qui ne correspond à aucune ville (intégrité référentielle).

**Question 13.** La requête renvoie les noms des villes du département 74 dont la superficie dépasse 70 km² :

|  `nom`   |
|:--------:|
| Chamonix |

(Annecy est aussi dans le 74 mais sa superficie est de 67 km².)

**Question 14.**

```text
SELECT nom
FROM sport
WHERE type = 'piscine';
```

Résultat : Richard Bozon, Mortier, Centre aquatique du lac.

**Question 15.**

```text
UPDATE sport
SET note = 7
WHERE nom = 'Ballons perdus';
```

!!! remarque "Attention"

    L’énoncé écrit « Ballon perdus » alors que la table contient « Ballons perdus » : avec le nom de l’énoncé, la requête ne modifie aucune ligne (testé). On accepte le nom de l’énoncé, celui de la table, ou la condition `WHERE id = 3`.

**Question 16.**

```text
INSERT INTO ville
VALUES (8, 'Toulouse', 31, 471941, 118);
```

On peut aussi préciser les attributs : `INSERT INTO ville (id, nom, num_dep, nombre_hab, superficie) VALUES (8, ’Toulouse’, 31, 471941, 118);` (avec `’31’` si `num_dep` est de type TEXT).

**Question 17.** Il faut une jointure pour utiliser le nom de la ville :

```text
SELECT sport.nom
FROM sport
JOIN ville ON sport.id_ville = ville.id
WHERE sport.type = 'mur d''escalade' AND ville.nom = 'Annecy';
```

Dans la chaîne SQL, l’apostrophe de « mur d’escalade » est doublée. Avec les données de l’extrait, le résultat est vide (aucun mur d’escalade à Annecy) ; la même requête pour Chamonix renvoie Trabets (testé).

## Corrigé — session 2024 — Sujet zéro B 2024

<span id="sb-2024-SujetZero-B-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-SujetZero-B)

<span id="sb-2024-SujetZero-B-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** La pyramide `ex2` a 4 niveaux :

![](figures/e7dca75965410d1b.svg){ .tikz loading=lazy }

**Question 2.** Un conduit maximal est $3 + 2 + 5 + 6$, de score **16** (en gris ci-dessous). Le conduit $3 + 2 + 9 + 2 = 16$ est aussi maximal. (Énumération des 8 conduits par programme : aucun ne dépasse 16.)

![](figures/785d42a2b6839730.svg){ .tikz loading=lazy }

**Question 3.** La pyramide de la figure 2 contient 4 conduits :

- $2 \to 5 \to 2$ (gauche, gauche), score 9 ;

- $2 \to 5 \to 3$ (gauche, droite), score 10 ;

- $2 \to 1 \to 3$ (droite, gauche), score 6 ;

- $2 \to 1 \to 9$ (droite, droite), score 12.

**Question 4.** Dans une pyramide de `n` niveaux, on part du sommet et on fait un déplacement pour descendre à chacun des `n - 1` niveaux suivants. Un conduit est donc codé par un mot binaire de `n - 1` bits, et chaque mot binaire code un conduit différent : il y a $2^{n-1}$ conduits. (Vérification : figure 2, $n = 3$ : $2^2 = 4$ conduits ; `ex2`, $n = 4$ : $2^3 = 8$.)

!!! remarque "Attention"

    L’énoncé parle d’une séquence de `n` déplacements, ce qui donnerait $2^{n}$ conduits. Comme on le voit sur la figure 2 (3 niveaux, 2 déplacements par conduit), il y a en fait `n - 1` déplacements. Une réponse $2^n$ cohérente avec le texte de l’énoncé et justifiée est à accepter ; dans les deux cas le nombre de conduits est exponentiel.

**Question 5.** Le nombre de conduits, $2^{n-1}$, est exponentiel en `n`, et calculer le score d’un conduit demande `n` additions : le coût total est de l’ordre de $n \times 2^{n-1}$. Pour seulement 100 niveaux, il y aurait $2^{99} \approx 6 \times 10^{29}$ conduits : même à un milliard de conduits par seconde, il faudrait des milliers de milliards d’années. Cette méthode n’est pas raisonnable.

**Question 6.**

```text
def score_max(i, j, p):
    if i == len(p) - 1:
        return p[i][j]
    else:
        return p[i][j] + max(score_max(i+1, j, p), score_max(i+1, j+1, p))
```

`score_max(0, 0, ex1)` renvoie 26 et `score_max(0, 0, ex2)` renvoie 16 (testé, et comparé à l’énumération de tous les conduits sur 500 pyramides aléatoires).

!!! remarque "Attention"

    L’énoncé note d’abord la fonction `score_max(i,j)` puis `score_max(i,j,p)` : on suit les relations données, avec trois paramètres. Une version à deux paramètres, où `p` est une variable globale, est aussi acceptable.

**Question 7.**

```text
def pyramide_nulle(n):
    p = []
    for i in range(n):
        p.append([0] * (i + 1))
    return p
```

Le niveau `i` contient `i + 1` nombres : `pyramide_nulle(4)` renvoie `[[0], [0, 0], [0, 0, 0], [0, 0, 0, 0]]`. (On peut aussi écrire `[[0] * (i + 1) for i in range(n)]`.)

**Question 8.**

```text
def prog_dyn(p):
   n = len(p)
   s = pyramide_nulle(n)
   # remplissage du dernier niveau
   for j in range(n):
       s[n-1][j] = p[n-1][j]
   # remplissage des autres niveaux
   for i in range(n-2, -1, -1):
       for j in range(i+1):
           s[i][j] = p[i][j] + max(s[i+1][j], s[i+1][j+1])
   # renvoie du score maximal
   return s[0][0]
```

Le dernier niveau (indice `n-1`) contient `n` nombres ; on remonte ensuite du niveau `n-2` jusqu’au niveau 0, et le niveau `i` contient `i+1` nombres. `prog_dyn(ex1)` renvoie 26 (testé, mêmes résultats que `score_max`).

**Question 9.** Chaque case de `s` est remplie une seule fois, avec un nombre constant d’opérations (une addition, un `max`, deux lectures). Le nombre de cases d’une pyramide à `n` niveaux est $1 + 2 + \cdots + n = \dfrac{n(n+1)}{2}$. La construction de la pyramide nulle coûte aussi $\dfrac{n(n+1)}{2}$ opérations. Le coût total est donc proportionnel à $n^2$ : il est quadratique.

**Question 10.** On utilise la **mémoïsation** : on garde dans un dictionnaire (ou dans une pyramide initialisée à `None`) les valeurs de `score_max` déjà calculées. Au début de chaque appel, si la valeur pour `(i, j)` est déjà connue, on la renvoie directement ; sinon on la calcule récursivement, on la stocke, puis on la renvoie.

```text
def score_max_memo(i, j, p, memo):
    if (i, j) not in memo:
        if i == len(p) - 1:
            memo[(i, j)] = p[i][j]
        else:
            memo[(i, j)] = p[i][j] + max(score_max_memo(i+1, j, p, memo),
                                         score_max_memo(i+1, j+1, p, memo))
    return memo[(i, j)]
```

Appel : `score_max_memo(0, 0, p, {})`. Chacune des $\dfrac{n(n+1)}{2}$ cases n’est calculée qu’une fois (les autres appels sont des lectures en temps constant) : le coût est quadratique (testé : mêmes résultats que `prog_dyn`).

<span id="sb-2024-SujetZero-B-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Un logiciel libre est distribué avec son code source, et sa licence garantit à chacun quatre libertés : l’utiliser, étudier son fonctionnement, le modifier et redistribuer des copies (modifiées ou non). Un logiciel propriétaire est distribué sans son code source (en général), et sa licence interdit ou restreint l’étude, la modification et la redistribution ; l’utilisateur n’a qu’un droit d’usage, souvent payant.

**Question 2.** Le système d’exploitation est le logiciel qui fait l’intermédiaire entre le matériel et les applications. Il gère les ressources de l’ordinateur : partage du processeur entre les processus (ordonnancement), gestion de la mémoire, des fichiers (système de fichiers) et des périphériques ; il gère aussi les utilisateurs et leurs droits, et fournit une interface (graphique ou en ligne de commande) pour utiliser la machine.

**Question 3.** `/home/elsa/documents/boulot/rapport.odt`

**Question 4.** `../max/images/photos_vac/photo_1.jpg`

(`..` remonte de `elsa` vers son répertoire parent `home`.)

**Question 5.** La commande copie le fichier `fiche.ods` dans le répertoire `boulot` (la destination étant un répertoire existant, la copie y est créée avec le même nom). Le fichier d’origine n’est pas supprimé :

- `documents` contient le fichier `fiche.ods` et le répertoire `boulot` ;

- `boulot` contient `rapport.odt` et `fiche.ods` (la copie).

!!! remarque "Attention"

    L’extrait du manuel ne décrit que la forme `cp fichier_source fichier_destination`, alors qu’ici la destination est un répertoire. Une réponse qui relève cette ambiguïté est à accepter.

**Question 6.**

![](figures/b812cc6fa611fcc5.svg){ .tikz loading=lazy }

Un processus créé est d’abord *prêt* ; l’ordonnanceur l’*élit* ; s’il attend une ressource, il est *bloqué* ; quand la ressource est disponible, il est débloqué et redevient *prêt*.

**Question 7.** Un processus élu qui demande une ressource non disponible immédiatement passe à l’état bloqué : par exemple, il attend une lecture sur le disque, une saisie au clavier, ou une ressource (imprimante, fichier) déjà utilisée par un autre processus.

**Question 8.** La **pile**.

**Question 9.** Par ordre de soumission, chaque processus s’exécute en entier dans l’ordre d’arrivée : P1 de 0 à 3, P2 de 3 à 9, P3 de 9 à 13, P4 de 13 à 15, P5 de 15 à 16.

![](figures/d903b01511125b61.svg){ .tikz loading=lazy }

**Question 10.** Avec un quantum de 2, le début donné (de l’instant 0 à l’instant 8) est complété ainsi :

![](figures/28f87c297e5cc2f4.svg){ .tikz loading=lazy }

Détail de la file (tête à gauche) : à l’instant 7, P5 arrive et P3 a fini son quantum, la file est P2, P4, P5, P3 (comme à l’instant 4 sur le début fourni, le processus qui arrive passe avant celui qui revient) ; P2 s’exécute de 7 à 9 (il lui reste 2 unités) et retourne en fin de file ; puis P4 de 9 à 11 (terminé), P5 de 11 à 12 (terminé), P3 de 12 à 14 (terminé) et P2 de 14 à 16 (terminé). Tout est fini à l’instant 16, comme pour la question 9 (simulation programmée).

**Question 11.** Le processus P1 obtient la ressource R1 et le processus P2 obtient la ressource R2. Puis P1 demande R2, détenue par P2 : il est bloqué en attendant que P2 la libère ; P2 demande à son tour R1, détenue par P1 : il est bloqué en attendant que P1 la libère. Chacun attend une ressource que l’autre ne libérera jamais : c’est un interblocage.

<span id="sb-2024-SujetZero-B-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `a` est la liste des notes : `[10, 8, 9, 9, 8, 10, 6, 7, 8, 8]`. `b` est le titre d’indice 2 (le troisième) : `’Fondation’`.

**Question 2.**

```text
def titre_livre(dico, id_livre):
    for i in range(len(dico['id'])):
        if dico['id'][i] == id_livre :
            return dico['titre'][i]
    return None
```

`titre_livre(dico_livres, 14)` renvoie `’Fondation’` et `titre_livre(dico_livres, 17)` renvoie `None` (testé).

!!! remarque "Attention"

    Dans le dictionnaire de l’énoncé, la liste `’id’` ne correspond pas au tableau (un `5` à la place du `17`, et les identifiants suivants décalés) : avec ces données, `titre_livre(dico_livres, 8)` renvoie `’Les Robots’` et non `’Blade Runner’`. La fonction est correcte : c’est la donnée qui est erronée.

**Question 3.**

```text
def note_maxi(dico):
    maxi = dico['note'][0]
    for n in dico['note']:
        if n > maxi:
            maxi = n
    return maxi
```

`note_maxi(dico_livres)` renvoie 10 (on suppose le dictionnaire non vide).

**Question 4.**

```text
def livres_note(dico, n):
    t = []
    for i in range(len(dico['note'])):
        if dico['note'][i] == n:
            t.append(dico['titre'][i])
    return t
```

`livres_note(dico_livres, 8)` renvoie `[’Dune’, ’Blade Runner’, ’Dragon déchu’, ’Fahrenheit 451’]`.

**Question 5.** On réutilise les deux fonctions précédentes :

```text
def livre_note_maxi(dico):
    return livres_note(dico, note_maxi(dico))
```

`livre_note_maxi(dico_livres)` renvoie `[’1984’, ’Les Robots’]` (testé).

**Partie B**

**Question 6.** Attributs : `id`, `titre`, `auteur`, `ann_pub`, `note` (un seul suffit). Méthodes : `__init__`, `get_id`, `get_titre`, `get_auteur`, `get_ann_pub` (une seule suffit).

**Question 7.** Dans la classe `Livre` :

```text
    def get_note(self):
        return self.note
```

**Question 8.** On crée une bibliothèque (si elle n’existe pas déjà), puis l’objet `Livre` correspondant à Blade Runner (ligne du tableau), qu’on ajoute à la fin de la liste des livres :

```text
ma_bibliotheque = Bibliotheque()
blade_runner = Livre(8, 'Blade Runner', 'K.Dick', 1968, 8)
ma_bibliotheque.ajout_livre(blade_runner)
```

**Question 9.**

```text
    def titre_livre(self, id_livre):
        for livre in self.liste_livre :
            if livre.get_id() == id_livre :
                return livre.get_titre()
        return None
```

On peut aussi écrire `livre.id` et `livre.titre`. Après la question 8, `ma_bibliotheque.titre_livre(8)` renvoie `’Blade Runner’` et `ma_bibliotheque.titre_livre(3)` renvoie `None` (testé).

**Partie C**

**Question 10.** Une clé primaire doit identifier chaque enregistrement de façon unique : deux lignes ne peuvent pas avoir la même valeur de clé primaire. Or plusieurs livres ont le même auteur (K.Dick, Asimov et Bradbury apparaissent deux fois) : `auteur` ne peut pas être une clé primaire.

**Question 11.** La requête renvoie les titres des livres de K.Dick :

|   `titre`    |
|:------------:|
|     Ubik     |
| Blade Runner |

(Les apostrophes typographiques de l’énoncé sont à lire comme des apostrophes droites `’K.Dick’`.)

**Question 12.**

```text
SELECT titre
FROM livres
WHERE auteur = 'Asimov' AND ann_pub > 1950;
```

Résultat : Fondation (*Les Robots*, publié en 1950, n’est pas publié *après* 1950).

**Question 13.**

```text
UPDATE livres
SET note = 10
WHERE titre = 'Ubik';
```

On peut aussi utiliser la condition `WHERE id = 4`.

**Question 14.** Avec une seule table, les informations sur un auteur (nom, prénom, année de naissance) seraient répétées pour chacun de ses livres : c’est de la **redondance**. Elle prend de la place et risque de créer des incohérences (une correction faite sur une ligne et oubliée sur une autre). Avec deux tables, chaque auteur n’est décrit qu’une seule fois et on modifie ses informations à un seul endroit.

**Question 15.** `id_auteur` est une **clé étrangère** : elle fait référence à la clé primaire `id` de la table `auteurs` et indique l’auteur de chaque livre. Elle permet de relier les deux tables par une jointure, et le SGBD refuse un `id_auteur` qui ne correspond à aucun auteur (intégrité référentielle).

**Question 16.**

```text
SELECT auteurs.nom, auteurs.prenom
FROM livres
JOIN auteurs ON livres.id_auteur = auteurs.id
WHERE livres.ann_pub > 1960;
```

Résultat (testé) : Herbert Franck, K.Dick Philip, Hamilton Peter. Si un auteur avait écrit plusieurs de ces livres, il apparaîtrait plusieurs fois (on peut alors écrire `SELECT DISTINCT`).

**Question 17.** La requête renvoie les titres des livres publiés alors que leur auteur avait moins de 30 ans (année de publication moins année de naissance de l’auteur strictement inférieure à 30). Avec ces données, elle renvoie seulement *Ubik* ($1953 - 1928 = 25$) ; *Les Robots* donne exactement 30 et n’est pas retenu (testé).

**Question 18.** Un tel annuaire contient des **données personnelles** (date de naissance, téléphone, adresse électronique…), protégées par le RGPD. L’élève devrait obtenir le consentement de chaque personne (et de ses responsables légaux pour un mineur), n’enregistrer que les données nécessaires, les sécuriser (accès réservé, mot de passe, pas de publication en ligne), informer les personnes et leur permettre de consulter, rectifier ou supprimer leurs données. Sinon, ces données pourraient être diffusées ou utilisées à mauvais escient (démarchage, harcèlement, usurpation d’identité).

## Corrigé — session 2024 — Amérique du Nord, jour 1

<span id="sb-2024-AmeriqueNord-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-AmeriqueNord-J1)

<span id="sb-2024-AmeriqueNord-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Un processus peut être **prêt** (il attend que le processeur lui soit attribué), **élu** (il est en cours d’exécution sur le processeur) ou **bloqué** (il attend une ressource ou un événement, par exemple une entrée-sortie).

**Question 2.** Sans ressource à acquérir, un processus ne peut jamais être bloqué : il est soit **prêt**, soit **élu**.

**Question 3.** On teste si la file est vide avant de défiler :

```text
    def defile(self):
        """ Renvoie le premier élément de la file et l'enlève de la file """
        if self.est_vide():
            return None
        return self.contenu.pop(0)
```

**Question 4.** À chaque cycle, le processus créé est enfilé avant que l’ordonnanceur ne choisisse le processus à exécuter (on a vérifié que cette règle redonne la figure 1) :

![](figures/52ec7c291729249b.svg){ .tikz loading=lazy }

Ordre d’exécution : p1, p1, p3, p1, p2, p3, p4, p1, p2, p3, p4, p2, p3, p4, p3 (15 cycles, soit $4 + 3 + 5 + 3$).

**Question 5.** On complète le code, en alignant la méthode `tourniquet` sur les autres méthodes (l’indentation du sujet est décalée d’un espace) :

```text
class Ordonnanceur:

    def __init__(self):
        self.temps = 0
        self.file = File()

    def ajoute_nouveau_processus(self, proc):
        '''Ajoute un nouveau processus dans la file de
          l'ordonnanceur. '''
        self.file.enfile(proc)

    def tourniquet(self):
        '''Effectue une étape d'ordonnancement et renvoie le nom
           du processus élu.'''
        self.temps += 1
        if not self.file.est_vide():
            proc = self.file.defile()
            proc.execute_un_cycle()
            if not proc.est_fini():
                self.file.enfile(proc)
            return proc.nom
        else:
            return None
```

**Question 6.** Avant chaque appel à `tourniquet`, on ajoute le processus éventuellement créé au cycle `ordo.temps` ; on s’arrête dès que `tourniquet` renvoie `None` :

```text
ordo = Ordonnanceur()
if ordo.temps in depart_proc:
    ordo.ajoute_nouveau_processus(depart_proc[ordo.temps])
nom = ordo.tourniquet()
while nom is not None:
    print(nom)
    if ordo.temps in depart_proc:
        ordo.ajoute_nouveau_processus(depart_proc[ordo.temps])
    nom = ordo.tourniquet()
```

Ce programme affiche les 15 noms dans l’ordre de la question 4.

Remarque : ce programme s’arrête dès que la file est vide ; il conviendrait mal à une situation où un processus serait créé après un moment sans aucun processus en cours, ce qui n’est pas le cas ici.

**Question 7.** On suit le chronogramme de la figure 1 ; chaque cycle exécute une ligne du tableau du processus élu :

- cycle 0 : D acquiert le fichier ; cycle 1 : D fait des calculs ;

- cycle 2 : B acquiert le clavier ;

- cycle 3 : D demande le clavier, détenu par B : D est bloqué ;

- cycle 4 : A acquiert le GPU ;

- cycle 5 : B demande le fichier, détenu par D : B est bloqué.

D attend le clavier que détient B, et B attend le fichier que détient D : aucun des deux ne peut avancer ni libérer sa ressource. C’est une situation d’**interblocage**.

<span id="sb-2024-AmeriqueNord-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Matrice d’adjacence**

**Question 1.** Le graphe est non orienté (l’amitié est réciproque) ; il a 8 sommets et 13 arêtes.

![](figures/16e0e7dc0a11fcf7.svg){ .tikz loading=lazy }

**Question 2.** La matrice est symétrique, avec des 0 sur la diagonale :

```text
# sommets :     G, J, Y, E, N, M, A, L
matrice_adj = [[0, 1, 1, 0, 1, 1, 0, 0], # G
               [1, 0, 1, 1, 0, 0, 0, 1], # J
               [1, 1, 0, 1, 1, 1, 1, 0], # Y
               [0, 1, 1, 0, 1, 0, 0, 0], # E
               [1, 0, 1, 1, 0, 0, 0, 0], # N
               [1, 0, 1, 0, 0, 0, 1, 0], # M
               [0, 0, 1, 0, 0, 1, 0, 0], # A
               [0, 1, 0, 0, 0, 0, 0, 0]] # L
```

**Question 3.** `position(sommets, ’G’)` renvoie `0` (`’G’` est le premier élément de la liste) ; `position(sommets, ’Z’)` renvoie `None`, car `’Z’` n’est pas dans la liste (dans la console, rien ne s’affiche).

**Question 4.** Le nombre d’amis de `s` est la somme des valeurs de sa ligne dans la matrice. Le dernier `return` est aligné sur la boucle (4 espaces) :

```text
def nb_amis(L, m, s):
    pos_s = position(L, s)
    if pos_s == None:
        return None
    amis = 0
    for i in range(len(m)):
        amis += m[pos_s][i]
    return amis
```

**Question 5.** La ligne de G contient quatre 1 : l’appel renvoie `4` (Gabriel a 4 amis : Jade, Yanis, Nina et Milo).

**Partie B : Dictionnaire de listes d’adjacence**

**Question 6.** `c` est une **clé** et `v` la **valeur** associée à cette clé : `d[c]` vaut `v`. Ici, les clés sont les sommets et chaque valeur est la liste des voisins (des amis) du sommet.

**Question 7.**

```text
graphe = {'G' : ['J', 'Y', 'N', 'M'],
          'J' : ['G', 'Y', 'E', 'L'],
          'Y' : ['G', 'J', 'E', 'N', 'M', 'A'],
          'E' : ['J', 'Y', 'N'],
          'N' : ['G', 'Y', 'E'],
          'M' : ['G', 'Y', 'A'],
          'A' : ['Y', 'M'],
          'L' : ['J']
         }
```

**Question 8.** Le nombre d’amis est la longueur de la liste des voisins :

```text
def nb_amis(d, s):
    return len(d[s])
```

**Question 9.** Depuis Lou, on atteint Jade, puis par Jade : Gabriel, Yanis et Emma, puis Nina. Milo et Anas ne sont plus reliés à ce groupe. Le cercle d’amis de Lou est donc : Jade, Gabriel, Yanis, Emma et Nina.

On peut aussi accepter une liste qui contient Lou elle-même, comme celle que renvoie le parcours de la question 10 : `[’L’, ’J’, ’G’, ’N’, ’Y’, ’E’]` avec le dictionnaire donné.

**Question 10.** On complète en suivant l’algorithme :

```text
def parcours_en_profondeur(d, s, visites = []):
    visites.append(s)
    for v in d[s]:
        if v not in visites:
            parcours_en_profondeur(d, v)
    return visites
```

`parcours_en_profondeur(graphe, ’L’)` renvoie `[’L’, ’J’, ’G’, ’N’, ’Y’, ’E’]` avec le dictionnaire de l’énoncé (et `[’L’, ’J’, ’G’, ’Y’, ’E’, ’N’]` avec le dictionnaire où l’amitié Gabriel-Yanis est conservée).

!!! remarque "Attention"

    Ce code ne fonctionne que pour un seul appel dans le programme : la liste par défaut `visites = []` est créée une seule fois et partagée par tous les appels, et l’appel récursif ne transmet pas `visites`. Version correcte :

    ```text
    def parcours_en_profondeur(d, s, visites=None):
        if visites is None:
            visites = []
        visites.append(s)
        for v in d[s]:
            if v not in visites:
                parcours_en_profondeur(d, v, visites)
        return visites
    ```

<span id="sb-2024-AmeriqueNord-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le séparateur est le point-virgule `;`.

**Question 2.** Certaines réponses contiennent des virgules (par exemple « Allemagne, Italie, Japon »). Avec la virgule comme séparateur, ces réponses seraient coupées en plusieurs champs. Le point-virgule n’apparaît dans aucune donnée.

**Question 3.** On reprend l’exemple en changeant le séparateur :

```text
def charger(nom_fichier):
    with open(nom_fichier, 'r') as fichier:
        donnees = list(csv.DictReader(fichier, delimiter=';'))
    return donnees
```

La fonction renvoie une liste de dictionnaires, un par ligne du fichier, dont les clés sont les descripteurs de la première ligne.

**Question 4.** C’est la fonction `sleep` du module `time` (`time.sleep(5)` met le programme en pause pendant 5 secondes, le temps de chercher la réponse).

**Question 5.** `donnees[i]` est un dictionnaire (type `dict`), par exemple `{’discipline’: ’histoire’, ’chapitre’: ’2GM’, ’question’: ’les Alliés’, ’réponse’: ’…’}`.

**Question 6.**

```text
flashcard = charger('flashcards.csv')
d = choix_discipline(flashcard)
c = choix_chapitre(flashcard, d)
entrainement(flashcard, d, c)
```

Programme testé sur l’extrait du fichier (en alignant les lignes 15 à 18 sur la boucle de la ligne 11) : choisir 1 puis 2 affiche les trois questions du chapitre « 2GM » d’histoire. Dans `choix_chapitre`, il serait plus juste d’écrire `donnees[i]` au lieu de `flashcard[i]` (lignes 23-24) : le code n’utilise pas son paramètre et ne fonctionne que parce que la variable globale `flashcard` est définie ligne 41.

**Partie B**

**Question 7.**

```text
INSERT INTO boite (id, lib, frequence)
VALUES (5, 'tous les quinze jours', 15);
```

**Question 8.** L’enregistrement a pour identifiant 5 ; c’est l’attribut `reponse` qui contient la date erronée :

```text
UPDATE flashcard
SET reponse = '7 décembre 1941'
WHERE id = 5;
```

**Question 9.**

```text
SELECT lib FROM discipline;
```

**Question 10.** Il faut une jointure entre `chapitre` et `discipline` :

```text
SELECT chapitre.lib
FROM chapitre
JOIN discipline ON chapitre.id_disc = discipline.id
WHERE discipline.lib = 'histoire';
```

**Question 11.** Une flashcard est reliée à sa discipline par l’intermédiaire de son chapitre :

```text
SELECT flashcard.id
FROM flashcard
JOIN chapitre ON flashcard.id_ch = chapitre.id
JOIN discipline ON chapitre.id_disc = discipline.id
WHERE discipline.lib = 'histoire';
```

**Question 12.**

```text
DELETE FROM flashcard
WHERE id_boite = 3;
```

Toutes ces requêtes ont été testées dans `sqlite3` sur une petite base construite d’après la description des quatre tables.

## Corrigé — session 2024 — Amérique du Nord, jour 2

<span id="sb-2024-AmeriqueNord-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-AmeriqueNord-J2)

<span id="sb-2024-AmeriqueNord-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** On utilise une variable temporaire pour ne pas perdre la valeur de `tab[i]` :

```text
def echange(tab, i, j):
    temp = tab[i]
    tab[i] = tab[j]
    tab[j] = temp
```

(En Python, on peut aussi écrire `tab[i], tab[j] = tab[j], tab[i]`.)

**Question 2.** Les deux premiers tiers vont de `i` à `j-k`, les deux derniers de `i+k` à `j` :

```text
        triStooge(tab, i, j - k)
        triStooge(tab, i + k, j)
        triStooge(tab, i, j - k)
```

**Question 3.** L’algorithme est **récursif** : la fonction `triStooge` s’appelle elle-même (lignes 6, 7 et 8). Le cas de base est atteint quand `j - i` vaut 1 (deux éléments) : il n’y a alors plus d’appel.

**Question 4.** Lors du premier appel, `i = 0` et `j = 5`, donc `k = (5 - 0 + 1) // 3 = 6 // 3 = 2`.

**Question 5.** L’appel initial fait 3 appels ; chacun d’eux porte sur 4 éléments et fait à son tour 3 appels, soit 9 appels ; chacun de ces 9 appels porte sur 3 éléments et fait 3 appels sur 2 éléments, soit 27 appels, qui ne font plus d’appel. Au total :

$$3 + 9 + 27 = 39 \text{ appels récursifs}.$$

(Nombre confirmé en exécutant le programme avec un compteur.)

**Question 6.**

- Case 1 : l’appel `triStooge(A,0,3)` a `k = 4 // 3 = 1` ; ses appels sont `(A,0,2)`, `(A,1,3)`, `(A,0,2)`. La case 1 est donc `triStooge(A,1,3)`.

- Case 2 : l’appel `triStooge(A,2,4)` a `k = 3 // 3 = 1` ; son premier appel porte sur les indices 2 à $4-1=3$ : c’est `triStooge(A,2,3)`.

- Case 3 : le troisième appel de `triStooge(A,0,5)` (avec `k = 2`) trie à nouveau les deux premiers tiers : `triStooge(A,0,3)`.

**Question 7.** On suit le tableau, dont la première ligne part de `A = [5, 6, 4, 2]`. L’appel `triStooge(A,0,3)` échange d’abord 5 et 2 (d’où `[2, 6, 4, 5]`), puis, avec `k = 1`, fait les trois appels des lignes suivantes :

| Appel              | Valeur de A avant l’appel | Valeur de A après l’appel |
|:-------------------|:--------------------------|:--------------------------|
| `triStooge(A,0,3)` | `[5, 6, 4, 2]`            | `[2, 4, 5, 6]`            |
| `triStooge(A,0,2)` | `[2, 6, 4, 5]`            | `[2, 4, 6, 5]`            |
| `triStooge(A,1,3)` | `[2, 4, 6, 5]`            | `[2, 4, 5, 6]`            |
| `triStooge(A,0,2)` | `[2, 4, 5, 6]`            | `[2, 4, 5, 6]`            |

L’énoncé annonce `A = [5, 4, 6, 2]`, mais le tableau part de `[5, 6, 4, 2]` et sa deuxième ligne n’est cohérente qu’avec cette valeur : on a suivi le tableau. (Avec `[5, 4, 6, 2]`, la deuxième ligne commencerait par `[2, 4, 6, 5]` et le résultat final serait le même.)

**Question 8.** Le tri fusion a un coût de l’ordre de $n \log_2 n$ dans le pire des cas, ce qui est strictement meilleur que $n^{8/3}$.

On peut aussi accepter le tri par insertion ou le tri par sélection : leur coût dans le pire des cas est de l’ordre de $n^{2}$, lui aussi strictement meilleur que $n^{8/3}$.

<span id="sb-2024-AmeriqueNord-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Les clients sont triés par nom, dans l’ordre alphabétique :

| nom_client | prenom_client |
|:----------:|:-------------:|
|   Dufour   |     Marc      |
|   Martin   |    Sophie     |

**Question 2.**

```text
SELECT nom_medic
FROM medicament
WHERE prix < 3;
```

Résultat : Acide acétylsalicylique et Gel hydroalcoolique 100 ml.

**Question 3.** La troisième cliente reçoit l’identifiant 3 ; le numéro de sécurité sociale (15 chiffres) est une chaîne de caractères :

```text
INSERT INTO client (id_client, nom_client, prenom_client, num_secu_sociale)
VALUES (3, 'Durand', 'Nathalie', '269054958815780');
```

**Question 4.** Deux attributs de `ordonnance` sont des clés étrangères :

- `id_client`, qui fait référence à `id_client` de la relation `client` : il indique à quel client l’ordonnance a été délivrée ;

- `id_medic`, qui fait référence à `id_medic` de la relation `medicament` : il indique quel médicament est prescrit.

Elles relient les tables entre elles (on peut faire des jointures) et garantissent la cohérence de la base : on ne peut pas saisir une ordonnance pour un client ou un médicament inexistant.

**Question 5.**

- Ligne 7 (Paracétamol) : au plus 3 comprimés par jour pendant 2 jours, soit au plus 6 comprimés ; une boîte en contient 8 : **1 boîte**.

- Ligne 8 (Acide ascorbique) : 1 comprimé par jour pendant 4 semaines, soit $4 \times 7 = 28$ comprimés ; une boîte en contient 10 : **3 boîtes** (2 boîtes ne donneraient que 20 comprimés).

**Question 6.** On considère que `quantite` est le nombre de boîtes en stock. Madame Martin emporte 3 boîtes d’Acide ascorbique :

```text
UPDATE medicament
SET quantite = quantite - 3
WHERE nom_medic = 'Acide ascorbique';
```

Le stock passe de 450 à 447. (On peut aussi écrire `SET quantite = 447` ou `WHERE id_medic = 4`.)

On peut aussi accepter la lecture où `quantite` compte les comprimés : on retire alors les $3 \times 10 = 30$ comprimés des trois boîtes (`SET quantite = quantite - 30`).

**Question 7.** Le prix est celui d’une boîte :

$$1 \times 3{,}50 + 3 \times 5{,}50 = 3{,}50 + 16{,}50 = 20 \text{ euros}.$$

**Question 8.** Le nom du médicament est dans `medicament` : il faut une jointure.

```text
SELECT medicament.nom_medic
FROM medicament
JOIN ordonnance ON medicament.id_medic = ordonnance.id_medic
WHERE ordonnance.id_ordo = 6;
```

Résultat : Acide acétylsalicylique.

Toutes les requêtes ont été testées dans `sqlite3` sur les tables de l’énoncé.

<span id="sb-2024-AmeriqueNord-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Par exemple `192.168.1.3`. Avec le masque `255.255.255.0`, les trois premiers octets forment l’adresse du réseau. Il faut :

- que l’adresse commence par `192.168.1` (même réseau qu’Alice et Bob) ;

- que le dernier octet soit différent de 0 (adresse du réseau `192.168.1.0`) et de 255 (adresse de diffusion) ;

- que l’adresse ne soit pas déjà utilisée : le dernier octet doit être différent de 1 (Alice) et de 2 (Bob).

Toute adresse `192.168.1.`$x$ avec $x$ entier compris entre 3 et 254 convient.

**Question 2.**

```text
[Transaction('Alice', 'Charlie', 10), Transaction('Bob', 'Alice', 5)]
```

**Question 3.** Le bloc0 est le premier bloc de la blockchain : aucun bloc n’a été créé avant lui, il n’a donc pas de bloc précédent. C’est la fin de la liste chaînée, marquée par `None` (`creer_bloc_0` renvoie `Bloc(liste_transactions, None)`).

**Question 4.** L’attribut `bloc_precedent` du bloc1 doit être l’objet `bloc0` lui-même (une référence vers ce bloc, de type `Bloc`).

**Question 5.** Le constructeur de `Blockchain` crée le bloc0 (on lit `def creer_bloc_0(self):` à la ligne 10, la version du sujet étant une erreur de syntaxe) :

```text
ma_blockchain = Blockchain()
bloc1 = Bloc([Transaction('Alice', 'Charlie', 50),
              Transaction('Charlie', 'Bob', 30)], ma_blockchain.tete)
bloc2 = Bloc([Transaction('Bob', 'Charlie', 20),
              Transaction('Bob', 'Charlie', 20),
              Transaction('Charlie', 'Alice', 30)], bloc1)
ma_blockchain.tete = bloc2
```

**Question 6.** Bob reçoit 100 (bloc0) et 30 de Charlie (bloc1), puis envoie deux fois 20 à Charlie (bloc2) :

$$100 + 30 - 20 - 20 = 90 \text{ nsicoin}.$$

**Question 7.** Le nouveau bloc pointe vers l’ancienne tête et devient la nouvelle tête :

```text
def ajouter_bloc(self, liste_transactions):
    self.tete = Bloc(liste_transactions, self.tete)
```

**Question 8.** Il faut utiliser l’**adresse de diffusion** (*broadcast*) du réseau local : `192.168.1.255`.

**Question 9.** On complète le code en corrigeant ses erreurs : l’attribut s’appelle `bloc_precedent`, la boucle porte sur `self.liste_transactions`, et la boucle et le `return` sont sortis du `else`, sinon les transactions du bloc0 ne seraient pas comptées :

```text
def calculer_solde(self, utilisateur):
    if self.bloc_precedent is None: # cas de base
        solde = 0
    else:
        solde = self.bloc_precedent.calculer_solde(utilisateur)
    for transaction in self.liste_transactions:
        if transaction.expediteur == utilisateur:
            solde = solde - transaction.montant
        elif transaction.destinataire == utilisateur:
            solde = solde + transaction.montant
    return solde
```

Sur la blockchain de la figure 1, on obtient 80 pour Alice, 90 pour Bob (comme à la question 6) et 130 pour Charlie.

On peut aussi accepter de laisser la boucle dans le `else` à condition de remplacer le cas de base par `solde = 100` (somme distribuée à chacun par le bloc0) : on obtient les mêmes soldes, mais cette version ne lit plus les transactions du bloc0.

**Question 10.** Le solde actuel est le solde à l’issue du dernier bloc, c’est-à-dire de la tête :

```text
ma_blockchain.tete.calculer_solde('Alice')
```

(Avec la figure 1, cet appel renvoie 80.)

**Partie B**

**Question 11.** Faire une recherche exhaustive consiste à essayer toutes les valeurs possibles, les unes après les autres (ici $0, 1, 2, 3\ldots$), en testant à chaque fois si elle convient, jusqu’à en trouver une qui convient. Le hash ne permet pas de deviner une bonne valeur : on n’a pas d’autre méthode que d’essayer.

**Question 12.** Le bloc0 n’a pas de bloc précédent : `self.bloc_precedent` vaut `None`, donc `donner_hash_precedent` exécute le `else` et renvoie la chaîne `"0"`. L’attribut `hash_bloc_precedent` du bloc0 vaut `"0"`.

**Question 13.** Chacun des 256 bits peut valoir 0 ou 1, donc il y a

$$2 \times 2 \times \cdots \times 2 = 2^{256} \text{ hash possibles}$$

(environ $1{,}16 \times 10^{77}$).

**Question 14.** On recommence tant que les deux premiers caractères du hash ne sont pas `"00"` :

```text
    while self.hash[0:2] != '00':
        self.nonce = self.nonce + 1
        self.hash = self.calculer_hash()
```

Testé avec une fonction de hachage SHA-256 pour `calculer_hash` : le bloc obtenu a bien un hash qui commence par `00`.

## Corrigé — session 2024 — Centres étrangers (groupe 1), sujet bis

<span id="sb-2024-CentresEtrangers-Bis-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-CentresEtrangers-Bis)

<span id="sb-2024-CentresEtrangers-Bis-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Un deuxième exemple à la main**

**Question 1.** À chaque tour, la nouvelle pile a pour taille le nombre de piles, et chaque pile perd une carte :

\[10\] $\rightarrow$ \[1, 9\] $\rightarrow$ \[2, 8\] $\rightarrow$ \[1, 2, 7\] $\rightarrow$ \[1, 3, 6\] $\rightarrow$ \[2, 3, 5\] $\rightarrow$ \[1, 2, 3, 4\] $\rightarrow$ \[1, 2, 3, 4\]

À partir de `[1, 2, 3, 4]`, on pioche 4 cartes, la pile de 1 disparaît, il reste `[1, 2, 3]` et on ajoute une pile de 4 : on retrouve `[1, 2, 3, 4]`. Cet état est stable.

**Un troisième exemple à la main**

**Question 2.**

\[9\] $\rightarrow$ \[1, 8\] $\rightarrow$ \[2, 7\] $\rightarrow$ \[1, 2, 6\] $\rightarrow$ \[1, 3, 5\] $\rightarrow$ \[2, 3, 4\] $\rightarrow$ \[1, 2, 3, 3\] $\rightarrow$  
\[1, 2, 2, 4\] $\rightarrow$ \[1, 1, 3, 4\] $\rightarrow$ \[2, 3, 4\] $\rightarrow$ …

On retombe sur l’état `[2, 3, 4]`, déjà rencontré, sans être passé par un état stable : la partie se termine par le cycle `[2, 3, 4]` $\rightarrow$ `[1, 2, 3, 3]` $\rightarrow$ `[1, 2, 2, 4]` $\rightarrow$ `[1, 1, 3, 4]` $\rightarrow$ `[2, 3, 4]`.

**Une classe pour la partie**

**Question 3.**

- Ligne 15 : `self.precedents.append(self.courant)`

- Ligne 22 : `self.courant = suiv`

**Question 4.** Au début de la partie, il n’y a pas encore d’état précédent : on décide que l’état n’est alors pas stable (sinon `self.precedents[-1]` provoquerait une erreur).

```text
    def est_stable(self):
        if len(self.precedents) == 0:
            return False
        return self.courant == self.precedents[-1]
```

**Question 5.**

```text
def partie_stable(nb_cartes):
    p = Partie(nb_cartes)
    while not p.est_stable() and not p.est_cyclique():
        p.suivante()
    return p.est_stable()
```

Un état stable est aussi « cyclique » (il vient d’être rencontré) : c’est pourquoi on renvoie `p.est_stable()`, qui distingue les deux fins de partie.

**Question 6.** On utilise les parties déjà étudiées, dont on connaît la fin, et quelques cas simples :

```text
assert partie_stable(15) == True    # exemple de l'énoncé
assert partie_stable(10) == True    # question 1
assert partie_stable(12) == False   # cycle de l'énoncé
assert partie_stable(9) == False    # question 2
assert partie_stable(1) == True     # [1] -> [1]
assert partie_stable(3) == True     # [3] -> [1, 2] -> [1, 2]
```

**Question 7.** Le tri par insertion. La liste `suiv` est triée sauf sa première valeur `len(valeurs)` : lors du tri par insertion, chaque élément n’a qu’à être échangé au plus une fois avec cette valeur pour trouver sa place. Le coût est alors proportionnel à la taille de la liste (coût linéaire), alors qu’un tri par sélection fait toujours un nombre de comparaisons proportionnel au carré de la taille.

<span id="sb-2024-CentresEtrangers-Bis-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** On commence par déterminer la plage d’adresses de chaque réseau :

- A : masque 255.255.248.0, soit /21 ; le troisième octet $64 = 01000\,000$ en binaire, les 3 derniers bits de cet octet sont libres : de 192.168.64.0 à 192.168.71.255 ;

- B : de 192.168.192.0 à 192.168.192.255 ; C : de 192.168.193.0 à 192.168.193.255 ;

- D : masque 255.255.254.0, soit /23 : de 192.168.128.0 à 192.168.129.255.

D’où :

- 192.168.129.3 : réseau D ;

- 192.168.194.2 : AUCUN ;

- 192.168.192.7 : réseau B ;

- 192.168.72.25 : AUCUN (72 dépasse 71, dernière valeur du troisième octet dans A).

**Question 2.** On enlève l’adresse du réseau et l’adresse de diffusion :

- réseau A : 11 bits pour les machines, $2^{11} - 2 = 2046$ machines ;

- réseau D : 9 bits pour les machines, $2^{9} - 2 = 510$ machines.

**Question 3.** 192.168.64.2 est déjà prise par R2 dans A et 192.168.192.1 par R2 dans B. Les plus petites adresses disponibles sont :

- R1 dans le réseau A : 192.168.64.1 ;

- R3 dans le réseau B : 192.168.192.2.

**Question 4.** R2 est directement relié à A et B ; il atteint C par R3 et D par R1 (un routeur à traverser dans chaque cas, comme dans les tables de R1 et R3) :

| Réseau        | Masque        | Passerelle         | Hops/Sauts |
|:--------------|:--------------|:-------------------|:----------:|
| 192.168.64.0  | 255.255.248.0 | 0.0.0.0            |     0      |
| 192.168.192.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.193.0 | 255.255.255.0 | 192.168.192.2 (R3) |     1      |
| 192.168.128.0 | 255.255.254.0 | 192.168.64.1 (R1)  |     1      |

**Question 5.** R4 reçoit la table de R1 (A à 0 saut, B à 1 saut) et celle de R3 (A à 1 saut, B à 0 saut) ; il ajoute 1 au nombre de sauts et garde, pour chaque réseau, la route la plus courte : A par R1 (1 saut, au lieu de 2 par R3) et B par R3 (1 saut, au lieu de 2 par R1).

| Réseau        | Masque        | Passerelle         | Hops/Sauts |
|:--------------|:--------------|:-------------------|:----------:|
| 192.168.193.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.128.0 | 255.255.254.0 | 0.0.0.0            |     0      |
| 192.168.64.0  | 255.255.248.0 | 192.168.128.1 (R1) |     1      |
| 192.168.192.0 | 255.255.255.0 | 192.168.193.1 (R3) |     1      |

**Question 6.** Le poste envoie directement les paquets destinés au réseau B ; tous les autres partent vers sa passerelle par défaut R2, qui applique ensuite sa table.

- 192.168.193.17 (réseau C) : R2, puis R3 ;

- 192.168.129.17 (réseau D) : R2, puis R1 ;

- 192.168.65.17 (réseau A) : R2 seulement (A est directement relié à R2) ;

- 192.168.192.27 (réseau B, celui du poste) : aucun routeur.

Remarque : pour joindre C, le paquet passe par R2 alors que R3 est dans le même réseau B ; c’est la conséquence de la table statique du poste.

**Question 7.** On passe d’un masque /23 à un masque /24 : le 9<sup>e</sup> bit de la partie machine sert à distinguer les deux sous-réseaux, de 256 adresses chacun.

- sous-réseau D1 : 192.168.128.0, masque 255.255.255.0 (/24) ;

- sous-réseau D2 : 192.168.129.0, masque 255.255.255.0 (/24).

**Question 8.** D1 (192.168.128.0) est relié à R1 (192.168.128.1) et R4 (192.168.128.2). D2 (192.168.129.0) n’est relié qu’à R1, à qui il faut une nouvelle interface : on choisit 192.168.129.1. Une fois RIP stabilisé, chaque routeur garde le chemin qui traverse le moins de routeurs. Pour R1, C est atteint en 1 saut par R4 (2 par R2) et B en 1 saut par R2 (2 par R4).

Table de routage de R1 :

| Réseau        | Masque        | Passerelle         | Hops/Sauts |
|:--------------|:--------------|:-------------------|:----------:|
| 192.168.64.0  | 255.255.248.0 | 0.0.0.0            |     0      |
| 192.168.128.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.129.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.192.0 | 255.255.255.0 | 192.168.64.2 (R2)  |     1      |
| 192.168.193.0 | 255.255.255.0 | 192.168.128.2 (R4) |     1      |

Table de routage de R4 :

| Réseau        | Masque        | Passerelle         | Hops/Sauts |
|:--------------|:--------------|:-------------------|:----------:|
| 192.168.193.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.128.0 | 255.255.255.0 | 0.0.0.0            |     0      |
| 192.168.129.0 | 255.255.255.0 | 192.168.128.1 (R1) |     1      |
| 192.168.64.0  | 255.255.248.0 | 192.168.128.1 (R1) |     1      |
| 192.168.192.0 | 255.255.255.0 | 192.168.193.1 (R3) |     1      |

<span id="sb-2024-CentresEtrangers-Bis-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La longitude est à l’indice 1 de chaque enregistrement, et le dernier point est à l’indice `-1` (ou `len(tab_trace) - 1`) :

```text
print(tab_trace[-1][1])
```

**Question 2.**

```text
def creation_trace(tab_trace):
    trace = []
    for enregistrement in tab_trace:
        pt = {}
        pt['lat'] = float(enregistrement[0])
        pt['lon'] = float(enregistrement[1])
        pt['alt'] = int(enregistrement[2])
        pt['tsp'] = int(enregistrement[3])
        trace.append(pt)
    return trace
```

**Question 3.**

```text
def valeurs_altitude(trace):
    alti = []
    for pt in trace:
        alti.append(pt['alt'])
    return alti
```

**Question 4.** On parcourt les segments (indices `i` et `i+1`) et on ajoute chaque dénivelé au bon cumul ; un dénivelé négatif est ajouté au cumul négatif avec son signe changé.

```text
def denivele(altitudes):
    pos = 0
    neg = 0
    for i in range(len(altitudes) - 1):
        d = altitudes[i+1] - altitudes[i]
        if d > 0:
            pos = pos + d
        else:
            neg = neg - d
    return (pos, neg)
```

Avec l’exemple de l’énoncé, on obtient bien `(90, 70)`. (Un segment de dénivelé nul ajoute 0, peu importe le cumul choisi.)

**Question 5.** Pour chaque segment, la durée est la différence des horodatages ; on la range selon que l’altitude monte, descend ou reste la même.

```text
def asc_desc(trace):
    asc = 0
    desc = 0
    plat = 0
    for i in range(len(trace) - 1):
        duree = trace[i+1]['tsp'] - trace[i]['tsp']
        if trace[i+1]['alt'] > trace[i]['alt']:
            asc = asc + duree
        elif trace[i+1]['alt'] < trace[i]['alt']:
            desc = desc + duree
        else:
            plat = plat + duree
    return (asc, desc, plat)
```

**Question 6.** On convertit les angles en radians avant d’appliquer la formule (on lit bien que `math.sin` renvoie le *sinus*) :

```text
import math

def distance(p1: dict, p2: dict):
    R = 6371000
    lat_a = math.radians(p1['lat'])
    lat_b = math.radians(p2['lat'])
    ecart_lon = math.radians(p1['lon'] - p2['lon'])
    c = math.sin(lat_a) * math.sin(lat_b) \
        + math.cos(lat_a) * math.cos(lat_b) * math.cos(ecart_lon)
    return R * math.acos(c)
```

Pour les deux premiers points de l’extrait, on trouve environ 31,5 m.

**Question 7.** La distance au sol et la différence d’altitude sont les deux côtés de l’angle droit d’un triangle rectangle dont l’hypoténuse est la distance cherchée :

```text
def distance_precise(p1: dict, p2: dict):
    d = distance(p1, p2)
    h = p2['alt'] - p1['alt']
    return math.sqrt(d ** 2 + h ** 2)
```

**Partie B**

**Question 8.** Seuls les deux trails du Mont Blanc ont un dénivelé positif supérieur à 1000 m :

|   `lieu`   | `dist` |
|:----------:|:------:|
| Mont Blanc |  21.3  |
| Mont Blanc |  171   |

**Question 9.**

```text
SELECT id, lieu
FROM trails
WHERE dist > 50;
```

**Question 10.**

```text
SELECT lieu, dist
FROM trails
WHERE denivele_p <> denivele_n;
```

(Sur l’échantillon, seul le trail d’`id` 1 est concerné : Mont Blanc, 21.3.)

**Question 11.**

```text
SELECT SUM(dist)
FROM trails
WHERE denivele_p > 1000;
```

(Sur l’échantillon : $21{,}3 + 171 = 192{,}3$.)

## Corrigé — session 2024 — Centres étrangers (groupe 1), jour 1

<span id="sb-2024-CentresEtrangers-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-CentresEtrangers-J1)

<span id="sb-2024-CentresEtrangers-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** L’ordinateur 3 est relié à 0 et 1, l’ordinateur 4 seulement à 0 :

```text
voisins = [[1, 2, 3, 4],
           [0, 2, 3],
           [0, 1],
           [0, 1],
           [0]]
```

**Question 2.** On ajoute le sommet 5, relié aux sommets 0 et 2 :

![](figures/9a03bb8f670eed0a.svg){ .tikz loading=lazy }

**Question 3.**

```text
voisins = [[1, 2, 3, 4, 5],
           [0, 2, 3],
           [0, 1, 5],
           [0, 1],
           [0],
           [0, 2]]
```

**Question 4.** On tire au hasard un indice valide de la liste des voisins de `s` :

```text
def voisin_alea(voisins, s):
    k = random.randrange(len(voisins[s]))
    return voisins[s][k]
```

(Il faut avoir écrit `import random` au début du programme.)

**Question 5.** La fonction `marche_alea` s’appelle elle-même à la ligne 4 : elle est donc récursive. Le cas de base est `n == 0`, et chaque appel diminue `n` de 1, ce qui garantit qu’elle se termine.

**Question 6.** Elle modélise le trajet du virus : il part de l’ordinateur `i` et, `n` fois de suite, migre vers un ordinateur voisin choisi au hasard. La fonction renvoie l’ordinateur sur lequel se trouve le virus après ces `n` migrations.

**Question 7.**

```text
def simule(voisins, i, n_tests, n_pas):
    results = [0] * len(voisins)
    for k in range(n_tests):
        fin = marche_alea(voisins, i, n_pas)
        results[fin] = results[fin] + 1
    for j in range(len(results)):
        results[j] = results[j] / n_tests
    return results
```

Remarque : avec `n_pas = 1000`, `marche_alea` empile plus de 1000 appels récursifs, ce qui dépasse la limite par défaut de Python (`RecursionError`) ; il faut l’augmenter, par exemple avec `sys.setrecursionlimit(5000)` (module `sys`).

**Question 8.** Le virus termine le plus souvent sur l’ordinateur 0 (dans 32,8 % des cas, bien plus que les autres) : c’est l’ordinateur qu’il est le plus rentable de protéger. C’est d’ailleurs l’ordinateur qui a le plus de voisins.

**Question 9.** À chaque étape, le virus avance d’une « couche » de voisins : le temps cherché est donc la plus grande distance (en nombre d’arêtes) entre `s` et un sommet du réseau. On la calcule par un parcours en largeur depuis `s` :

- on initialise un tableau `dist` à $-1$ pour tous les sommets (non contaminés), avec `dist[s] = 0`, et une file contenant `s` ;

- tant que la file n’est pas vide, on défile un sommet `u` ; pour chaque voisin `v` de `u` pas encore contaminé, on pose `dist[v] = dist[u] + 1` (il est contaminé à l’étape suivante) et on enfile `v` ;

- à la fin, le temps de propagation est la plus grande valeur du tableau `dist`.

```text
def temps_propagation(voisins, s):
    dist = [-1] * len(voisins)
    dist[s] = 0
    file = [s]
    while len(file) > 0:
        u = file.pop(0)
        for v in voisins[u]:
            if dist[v] == -1:
                dist[v] = dist[u] + 1
                file.append(v)
    t = 0
    for d in dist:
        if d > t:
            t = d
    return t
```

Par exemple, sur le réseau à 6 ordinateurs, le virus met 1 étape depuis l’ordinateur 0 et 2 étapes depuis l’ordinateur 4. (Si le réseau n’est pas connexe, certains sommets gardent la valeur $-1$ : le virus ne les atteint jamais.)

<span id="sb-2024-CentresEtrangers-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Adresses IP**

**Question 1.** 16 bits à 1 puis 16 bits à 0 : 255.255.0.0.

**Question 2.** Les machines de L2 ont des adresses 172.16.x.y/16 : la partie réseau est 172.16, d’où l’adresse du réseau 172.16.0.0.

**Question 3.** On met à 1 tous les bits de la partie machine : 172.16.255.255.

**Question 4.** La partie machine compte 16 bits, soit $2^{16} = 65\,536$ adresses, moins l’adresse du réseau et l’adresse de diffusion : $65\,536 - 2 = 65\,534$ machines (dont le routeur D, qui utilise déjà 172.16.255.254 ; il reste donc $65\,533$ adresses pour les postes).

**Partie B : Protocoles de routage**

**Question 5.** On suit les passerelles des tables à partir du routeur A (passerelle de L1) : A envoie vers 53.10.10.2, c’est-à-dire H ; H envoie vers 53.10.10.6, c’est-à-dire D ; D est connecté à L2. Chemin : L1 $\to$ A $\to$ H $\to$ D $\to$ L2.

**Question 6.** Sans la liaison H-D, D n’est plus relié qu’à C et E. Les chemins de A à D avec le moins de sauts en traversent 4 routeurs :

- A $\to$ B $\to$ C $\to$ D ;

- A $\to$ H $\to$ C $\to$ D.

(Les chemins par E, comme A $\to$ G $\to$ F $\to$ E $\to$ D, sont plus longs d’un saut.)

**Question 7.** On choisit le chemin A $\to$ B $\to$ C $\to$ D. On examine la règle vers L2 de chaque routeur :

- H utilisait la liaison rompue : sa règle change obligatoirement ; son meilleur chemin est désormais H $\to$ C $\to$ D (2 sauts, contre 3 par F et E) ;

- A passait par H ; pour suivre le chemin choisi, il passe maintenant par B ;

- B, C, D, E et F ne passaient pas par H-D : leurs règles ne changent pas ;

- G passait par H ; il peut continuer (G $\to$ H $\to$ C $\to$ D, 3 sauts, autant que G $\to$ F $\to$ E $\to$ D) : sa règle n’est pas obligatoirement modifiée.

Règles modifiées (d’après les adresses de la figure) :

| Routeur | Réseau destinataire | Passerelle  |  Interface  |
|:-------:|:-------------------:|:-----------:|:-----------:|
|    A    |         L2          | 193.55.24.2 | 193.55.24.1 |
|    H    |         L2          | 53.10.10.10 | 53.10.10.9  |

On peut aussi accepter le chemin A $\to$ H $\to$ C $\to$ D : seule la règle de H est alors modifiée (même ligne que ci-dessus), celle de A restant inchangée.

**Question 8.** $\text{coût} = 10^9 / BP$ :

- 100 Mbit/s $= 10^8$ bit/s : coût $= 10^9 / 10^8 = 10$ ;

- 1 Gbit/s $= 10^9$ bit/s : coût $= 10^9 / 10^9 = 1$ ;

- 10 Gbit/s $= 10^{10}$ bit/s : coût $= 10^9 / 10^{10} = 0{,}1$.

**Question 9.** On cherche le chemin de coût minimal de A à D. Les liaisons H-D et C-H coûtent 10, on a intérêt à passer par les liaisons à 10 Gbit/s (F-G, E-F, D-E). Quelques chemins :

- A $\to$ H $\to$ D : $1 + 10 = 11$ ;

- A $\to$ B $\to$ C $\to$ D : $1 + 1 + 1 = 3$ ;

- A $\to$ H $\to$ F $\to$ E $\to$ D : $1 + 1 + 0{,}1 + 0{,}1 = 2{,}2$ ;

- A $\to$ G $\to$ F $\to$ E $\to$ D : $1 + 0{,}1 + 0{,}1 + 0{,}1 = 1{,}3$.

Toute liaison issue de A coûte au moins 1, puis il faut encore atteindre D : le message suit L1 $\to$ A $\to$ G $\to$ F $\to$ E $\to$ D $\to$ L2, pour un coût de 1,3.

**Question 10.** Sans la liaison G-F, le meilleur chemin devient A $\to$ H $\to$ F $\to$ E $\to$ D, pour un coût de $1 + 1 + 0{,}1 + 0{,}1 = 2{,}2$ (contre 3 pour A $\to$ B $\to$ C $\to$ D et 3,2 pour A $\to$ G $\to$ H $\to$ F $\to$ E $\to$ D).

<span id="sb-2024-CentresEtrangers-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Par exemple (deux avantages suffisent) :

- les données ne sont pas dupliquées (un client est enregistré une seule fois, même s’il réserve plusieurs fois), ce qui évite les incohérences ;

- le SGBD vérifie des contraintes d’intégrité (clé primaire unique, clés étrangères qui renvoient vers des lignes existantes, types des attributs) ;

- le langage SQL permet de faire des recherches rapides et précises, même sur de gros volumes de données ;

- plusieurs utilisateurs peuvent y accéder en même temps, avec des droits différents.

**Question 2.** Ses valeurs doivent être toutes différentes (et toujours renseignées) : chaque valeur identifie une seule ligne de la relation.

**Question 3.** `id_client` fait référence à la clé primaire de la relation `Client` et `id_emplacement` à celle de la relation `Emplacement` : elles indiquent quel client a fait la réservation et pour quel emplacement. Le SGBD n’accepte une réservation que si ce client et cet emplacement existent.

**Question 4.** `Emplacement(``id_emplacement`` : INT, nom : TEXT, localisation : TEXT, tarif_journalier : FLOAT)`

La clé primaire est `id_emplacement` (entier) ; `nom` et `localisation` sont des chaînes de caractères, `tarif_journalier` un nombre décimal (flottant).

**Question 5.** Les emplacements à 25 € par jour :

| `id_emplacement` |   `nom`   | `localisation` |
|:----------------:|:---------:|:--------------:|
|        1         | myrtille  |       A4       |
|        4         | mandarine |       B1       |
|        6         |   melon   |       A2       |

**Question 6.**

```text
SELECT nom, prenom
FROM Client
WHERE ville = 'Strasbourg';
```

**Question 7.**

```text
INSERT INTO Client
VALUES (42, 'CODD', 'Edgar', '28 rue des Capucines',
        'Lyon', 'France', '0555555555');
```

**Question 8.** Il faut joindre les trois relations :

```text
SELECT Client.nom, Client.prenom,
       Reservation.nombre_personne, Reservation.date_arrivee,
       Reservation.date_depart, Emplacement.tarif_journalier
FROM Reservation
JOIN Client ON Reservation.id_client = Client.id_client
JOIN Emplacement
     ON Reservation.id_emplacement = Emplacement.id_emplacement
WHERE Reservation.id_reservation = 18;
```

**Partie B**

**Question 9.** `self` désigne l’objet (l’instance) sur lequel la méthode est appelée. Il permet d’accéder aux attributs de cet objet précis (`self.nom`, `self.date_depart`…) ; lors d’un appel comme `r.nb_jours()`, Python passe automatiquement `r` comme valeur de `self`.

**Question 10.**

```text
client01 = Client('CODD', 'Edgar', '28 rue des Capucines',
                  'Lyon', 'France', '0555555555')
```

**Question 11.** On reprend le calcul de l’exemple : tarif journalier $\times$ nombre de jours, plus la taxe de 2,20 € par personne et par jour.

```text
def montant_a_regler(triplet):
    """ renvoie le montant en euros
        à régler pour cette réservation """
    client, reservation, emplacement = triplet
    return (emplacement.tarif_journalier * reservation.nb_jours()
            + reservation.nombre_personne * 2.20 * reservation.nb_jours())
```

(La ligne 5 est écrite ici sur deux lignes grâce aux parenthèses.) Pour 4 personnes, 12 jours, à 30 € la journée, on obtient bien 465.6.

**Question 12.** Remarque préalable : dans l’énoncé, les lignes 11 à 14 de `que_des_chiffres` sont décalées par rapport à la docstring ; on les lit alignées sur elle (sinon Python refuse de charger le programme), ce qui n’est sans doute pas l’erreur visée.

L’erreur se produit à la ligne 25 : `annee` est une chaîne de caractères (par exemple `’2024’`), obtenue par `split`. La comparaison `2018 <= annee` compare un entier et une chaîne, ce que Python n’accepte pas : `TypeError`.

**Question 13.** On convertit l’année en entier avant de la comparer (la ligne 23 garantit qu’elle n’est formée que de chiffres, et la condition `len(annee) == 4`, testée avant, qu’elle n’est pas vide) ; ligne 25 :

```text
    if not(len(annee) == 4) or not(2018 <= int(annee) <= 2024):
        return False
```

**Question 14.** On vérifie que le mois fait partie de `calendrier`, puis que le numéro est formé d’exactement trois chiffres :

```text
    # Reste à faire vérifier les mois MMM
    if not(mois in calendrier):
        return False
    # Reste à faire vérifier le numéro xxx
    if not(len(numero) == 3) or not(que_des_chiffres(numero)):
        return False
    return True
```

Remarque : à la ligne 12 de l’énoncé, la chaîne `"012345789"` oublie le chiffre 6. Pour que des numéros comme `’236’` soient acceptés, il faut la corriger en `"0123456789"`. Avec ces corrections, on obtient bien les résultats des quatre exemples de l’énoncé.

## Corrigé — session 2024 — Centres étrangers, jour 2

<span id="sb-2024-CentresEtrangers-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-CentresEtrangers-J2)

<span id="sb-2024-CentresEtrangers-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A – Programmation orientée objet**

**Question 1.** Par exemple l’attribut `longueur` (les autres attributs sont `itineraire`, `largeur` et `grille`) et la méthode `remplir_grille` (`__init__`, le constructeur, est aussi une méthode).

**Question 2.** Le constructeur compte 4 caractères `’B’` (largeur) et 7 caractères `’D’` (longueur) dans `"DDBDBBDDDDB"` : `a` contient 4 et `b` contient 7.

Remarque : l’énoncé écrit `chemin_1.largueur` ; cet attribut n’existe pas et Python lève une erreur `AttributeError`. On a répondu en lisant `chemin_1.largeur`.

**Question 3.** On parcourt l’itinéraire ; `i` est le numéro de ligne (augmente vers le bas) et `j` le numéro de colonne (augmente vers la droite).

```text
    def remplir_grille(self):
        i, j = 0, 0               # Position initiale
        self.grille[0][0] = 'S'   # Case de départ marquée d'un S
        for direction in self.itineraire:
            if direction == 'D':
                j = j + 1         # Déplacement vers la droite
            elif direction == 'B':
                i = i + 1         # Déplacement vers le bas
            self.grille[i][j] = '*'  # Marquer le chemin avec '*'
        self.grille[self.largeur][self.longueur] = 'E'
```

**Question 4.**

```text
    def get_dimensions(self):
        return (self.longueur, self.largeur)
```

**Question 5.** On remplit la grille, puis on affiche chaque ligne en remplaçant les cases non visitées par des espaces, comme dans la représentation de l’énoncé :

```text
    def tracer_chemin(self):
        self.remplir_grille()
        for ligne in self.grille:
            texte = ''
            for case in ligne:
                if case == '.':
                    texte = texte + '  '
                else:
                    texte = texte + case + ' '
            print(texte)
```

Avec `Chemin("DDBDBBDDDDB").tracer_chemin()`, on obtient exactement le dessin de l’énoncé. On peut aussi accepter un affichage plus simple, par exemple `print(ligne)` pour chaque ligne de la grille.

**Partie B – Génération aléatoire d’itinéraires**

**Question 6.** Dans cette fonction, `i` compte les déplacements vers le bas (au plus `m`) et `j` ceux vers la droite (au plus `n`). On complète en ajoutant les deux-points manquants à la ligne du `while` :

```text
    while i != m and j != n:
        deplacement = choice(['D', 'B'])
        itineraire = itineraire + deplacement
        if deplacement == 'D':
            j = j + 1
        else:
            i = i + 1
```

Le chemin obtenu contient toujours `m` fois `’B’` et `n` fois `’D’`.

**Partie C – Calcul du nombre de chemins possibles**

Remarque : avec les définitions de la partie A (longueur = nombre de `D`), un itinéraire de longueur 1 et de largeur $n$ admet $n + 1$ chemins, ce qui contredit la question 7. Les questions 7 à 9 deviennent justes si $m \times n$ désigne la grille en nombre de *cases* : $m$ lignes et $n$ colonnes. C’est la lecture retenue ci-dessous.

**Question 7.** Une grille de dimension $1 \times n$ n’a qu’une ligne : le départ et l’arrivée sont sur cette ligne et on ne peut jamais descendre. Le seul chemin consiste à aller $n - 1$ fois vers la droite. Par exemple, pour $n = 4$ : `S * * E`, itinéraire `’DDD’`. Donc $N(1, n) = 1$.

**Question 8.** Considérons le dernier déplacement d’un chemin qui arrive en bas à droite :

- s’il s’agit de `B`, on arrive de la case juste au-dessus : le début du chemin est un chemin de la grille formée des $m - 1$ premières lignes, il y en a $N(m - 1, n)$ ;

- s’il s’agit de `D`, on arrive de la case juste à gauche : le début du chemin est un chemin de la grille formée des $n - 1$ premières colonnes, il y en a $N(m, n - 1)$.

Ces deux cas sont distincts et couvrent tous les chemins, donc $N(m, n) = N(m - 1, n) + N(m, n - 1)$.

**Question 9.** Les cas de base sont $N(1, n) = 1$ (question 7) et $N(m, 1) = 1$ ; sinon on applique la relation de la question 8 :

```text
def nombre_chemins(m, n):
    if m == 1 or n == 1:
        return 1
    return nombre_chemins(m - 1, n) + nombre_chemins(m, n - 1)
```

Par exemple, `nombre_chemins(2, 2)` renvoie 2 (`’DB’` et `’BD’`), et `nombre_chemins(5, 8)`, qui correspond à l’exemple de l’énoncé (4 `B` et 7 `D`), renvoie 330.

On peut aussi accepter, si $m$ et $n$ comptent les déplacements vers le bas et vers la droite (comme dans la partie B), le cas de base `if m == 0 or n == 0: return 1` avec la même relation de récurrence.

<span id="sb-2024-CentresEtrangers-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `ls documents` (chemin relatif depuis `home`).

**Question 2.** Depuis `cours`, `../..` désigne `home`, donc `../../multimedia` est le dossier `multimedia`. La commande `mv` le déplace, avec tout son contenu (`images`, `videos` et `films`), dans `/home/documents` : `multimedia` devient un fils de `documents` (au même niveau que `cours`) et `home` n’a plus qu’un seul fils, `documents`.

**Question 3.** La classe `Arbre` représente un arbre binaire : chaque nœud a au plus deux fils (gauche et droit). Or le dossier `documents` contient trois dossiers.

**Question 4.** C’est un parcours en profondeur en ordre préfixe : on affiche le nœud, puis on parcourt son sous-arbre gauche, puis son sous-arbre droit.

**Question 5.** Parcours en largeur (niveau par niveau, de gauche à droite) :

home, documents, multimedia, cours, administratif, personnel, images, videos, films.

**Partie B**

**Question 6.**

```text
    def est_vide(self):
        return len(self.fils) == 0
```

**Question 7.** On crée d’abord les dossiers les plus profonds :

```text
var_films = Dossier("films", [])
var_videos = Dossier("videos", [var_films])
var_images = Dossier("images", [])
var_multimedia = Dossier("multimedia", [var_images, var_videos])
```

**Question 8.**

```text
    def parcours(self):
        print(self.nom)
        for f in self.fils:
            f.parcours()
```

**Question 9.** Chaque appel récursif porte sur un fils, c’est-à-dire sur une arborescence qui a strictement moins de dossiers (et une hauteur plus petite) que celle de départ. Une arborescence de fichiers est finie et sans cycle : on finit par arriver à des dossiers vides, pour lesquels la boucle `for` ne fait aucun tour et donc aucun appel récursif. La méthode termine donc toujours.

**Question 10.** Il suffit d’afficher le nom du dossier *après* avoir parcouru ses fils :

```text
    def parcours(self):
        for f in self.fils:
            f.parcours()
        print(self.nom)
```

**Question 11.** `ls` n’affiche que le contenu direct du dossier (ses fils, sans le nom du dossier lui-même, et aussi les fichiers), alors que `parcours` affiche le nom du dossier puis, récursivement, tous ses descendants, à toutes les profondeurs (comme le ferait plutôt `ls -R`).

**Question 12.**

```text
    def mkdir(self, nom):
        nouveau = Dossier(nom, [])
        self.fils.append(nouveau)
```

**Question 13.**

```text
    def contient(self, nom_dossier):
        if self.nom == nom_dossier:
            return True
        for f in self.fils:
            if f.contient(nom_dossier):
                return True
        return False
```

**Question 14.** Un dossier ne connaît que ses fils, pas son parent. On parcourt donc toute l’arborescence à partir de la racine (par exemple en profondeur, comme dans `parcours`) : pour chaque dossier rencontré, on regarde si le dossier cherché fait partie de sa liste `fils`. Le premier dossier pour lequel c’est le cas est le parent ; si on ne le trouve nulle part, le dossier cherché est la racine (pas de parent) ou n’est pas dans l’arborescence. Dans le pire cas, il faut examiner tous les dossiers.

**Question 15.** On ajoute un attribut `parent` qui mémorise le dossier parent. Dans `__init__`, chaque dossier se déclare comme parent de ses fils :

```text
class Dossier:
    def __init__(self, nom, liste):
        self.nom = nom
        self.fils = liste
        self.parent = None    # mis à jour par le dossier parent
        for f in liste:
            f.parent = self
```

(Dans `mkdir`, il faut alors écrire aussi `nouveau.parent = self`.) Le parent d’un dossier `d` s’obtient directement par `d.parent`, en temps constant, au lieu de parcourir toute l’arborescence. En contrepartie, chaque dossier stocke une référence de plus, et il faut penser à mettre cet attribut à jour lors d’un déplacement de dossier.

<span id="sb-2024-CentresEtrangers-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A – Encodage binaire**

**Question 1.** $11 = 8 + 2 + 1 = 2^3 + 2^1 + 2^0$, soit $00001011$ en binaire sur 8 bits. Les bits de rang 3 (conducteur), 1 (chef d’équipe) et 0 (équipier) sont à 1, celui de rang 2 (chef d’agrès) est à 0 : c’est un chef d’équipe (donc aussi équipier) conducteur.

**Question 2.** Un chef d’agrès est aussi chef d’équipe et équipier ; on ajoute l’aptitude conducteur : $2^3 + 2^2 + 2^1 + 2^0 = 8 + 4 + 2 + 1 = 15$.

**Question 3.** $4 = 2^2$ correspond à l’aptitude chef d’agrès seule. Or un chef d’agrès est nécessairement chef d’équipe et équipier : les bits de rang 1 et 0 doivent aussi être à 1, et sa qualification vaut au moins $4 + 2 + 1 = 7$. La valeur 4 est donc impossible.

**Question 4.** Un octet compte 8 bits, dont 4 sont déjà utilisés (rangs 0 à 3) : on peut définir 4 nouvelles aptitudes (bits de rang 4 à 7).

**Question 5.** Avec des chaînes, les quatre aptitudes occupent $4 \times 10 = 40$ octets ; avec le codage binaire, toutes tiennent dans 1 octet. On économise $39$ octets sur $40$, soit $39/40 = 97{,}5~\%$ : environ 98 %.

**Partie B**

Remarque : la partie A code « conducteur » par le bit de rang 3 (valeur 8), alors que la table `personnel` et la question 10 utilisent la valeur 16. On applique ci-dessous la consigne de la question 10.

**Question 6.** Une clé primaire est un attribut (ou un groupe d’attributs) dont la valeur identifie de façon unique chaque ligne de sa table (par exemple `matricule` dans `personnel`). Une clé étrangère est un attribut d’une table qui fait référence à la clé primaire d’une autre table (par exemple `idchefagres` de `agres`, qui renvoie à un `matricule` de `personnel`) : sa valeur doit exister dans cette autre table.

**Question 7.** `idagres` est une clé étrangère qui fait référence à l’attribut `id` de la table `agres`. Or aucun agrès n’a l’identifiant 1 : la contrainte de clé étrangère (intégrité référentielle) n’est pas respectée et l’insertion est refusée.

**Question 8.** L’intervention concernée est celle d’identifiant 3 :

```text
UPDATE intervention
SET heure = '10:44:06'
WHERE jour = '2024-02-15' AND heure = '01:44:06';
```

(On peut aussi écrire `WHERE id = 3`.)

**Question 9.** La requête affiche le nom des personnels inactifs : Charlot, Red et Kevin.

**Question 10.**

```text
SELECT nom
FROM personnel
WHERE qualif >= 16 AND actif = 1;
```

(Résultat sur l’extrait : Aicha, Abdel, Mamadou, Zoe, Fred.)

**Question 11.** Requête A : affiche `2`. Elle compte le nombre d’agrès prêts à intervenir le 27 mars 2024 (les agrès 17 et 18).

Requête B : affiche `1`. Elle compte les lignes de `moyen` dont l’agrès est celui du 27 mars 2024, c’est-à-dire le nombre d’engagements en intervention des agrès de ce jour-là (ici, seul l’agrès 17 est parti, sur l’intervention 6).

**Question 12.**

```text
SELECT DISTINCT personnel.nom
FROM personnel
JOIN agres ON agres.idchefagres = personnel.matricule
WHERE agres.jour = '2024-02-15';
```

(Résultat : Aicha, Fred, Vaillante.)

**Question 13.** Il faut en plus passer par la table `moyen` (agrès réellement engagés) et la table `intervention` (jour de l’intervention) :

```text
SELECT DISTINCT personnel.nom
FROM personnel
JOIN agres ON agres.idchefagres = personnel.matricule
JOIN moyen ON moyen.idagres = agres.id
JOIN intervention ON intervention.id = moyen.idinter
WHERE intervention.jour = '2024-06-11';
```

(Résultat : Vaillante et Fatou.) On peut aussi accepter la condition `agres.jour = ’2024-06-11’` sans la jointure avec `intervention`, qui donne ici le même résultat.

## Corrigé — session 2024 — Asie, jour 1

<span id="sb-2024-Asie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Asie-J1)

<span id="sb-2024-Asie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.**

```text
m1 = Maison(1)
m2 = Maison(3.5)
```

**Question 2.**

```text
a = Antenne(2.5, 1)
```

**Question 3.** On place une maison à chacune des 9 abscisses 0, 2, 3, 4, 5, 7, 9, 10,5 et 11,5 :

![](figures/bf253c4c29676059.svg){ .tikz .tikz-inline loading=lazy }

**Question 4.**

```text
        maisons.append(m)
    return maisons
```

**Question 5.** L’antenne couvre la maison si la distance entre leurs deux positions (valeur absolue de la différence) est inférieure ou égale au rayon :

```text
def couvre(self, maison):
    distance = abs(maison.get_pos_maison() - self.get_pos_antenne())
    return distance <= self.get_rayon()
```

Vérification : `a.couvre(m1)` renvoie `False` (distance 1,5) et `a.couvre(m2)` renvoie `True` (distance 1).

**Question 6.** La première antenne est placée sur la maison en 0 ; elle couvre les maisons en 0 et 2. La maison en 3 n’est pas couverte : nouvelle antenne en 3, qui couvre 3, 4 et 5. La maison en 7 n’est pas couverte : antenne en 7, qui couvre 7 et 9. La maison en 10,5 n’est pas couverte : antenne en 10,5, qui couvre aussi 11,5. L’affichage est :

```text
[0, 3, 7, 10.5]
```

**Question 7.** La maison en 0 n’est pas couverte : antenne en $0 + 2 = 2$, qui couvre les maisons de 0 à 4. La maison en 5 n’est pas couverte : antenne en 7, qui couvre de 5 à 9. La maison en 10,5 n’est pas couverte : antenne en 12,5, qui couvre aussi 11,5. Trois antennes suffisent :

![](figures/203498f1cd9d448d.svg){ .tikz .tikz-inline loading=lazy }

**Question 8.** Seule la position des antennes change : on ajoute le rayon à la position de la maison non couverte.

```text
def strategie_2(maisons, rayon):
    antennes = [Antenne(maisons[0].get_pos_maison() + rayon, rayon)]
    for m in maisons[1:]:
        if not antennes[-1].couvre(m):
            antennes.append(Antenne(m.get_pos_maison() + rayon, rayon))
    return antennes
```

Sur la rue de la question 7, la fonction renvoie des antennes en 2, 7 et 12,5. Testée aussi sur de nombreuses rues tirées au hasard : toutes les maisons sont couvertes, avec jamais plus d’antennes qu’avec `strategie_1`.

**Question 9.** Les deux fonctions ont la même structure : une boucle qui parcourt les $n - 1$ maisons suivant la première, et pour chacune un nombre constant d’opérations (un appel à `couvre`, éventuellement la création d’une antenne et un `append`). Les deux stratégies ont donc le même coût, **linéaire** : de l’ordre de $n$ opérations. La stratégie 2 n’est pas plus coûteuse, et elle utilise souvent moins d’antennes.

<span id="sb-2024-Asie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** C’est un graphe **orienté** (les arcs ont un sens).

**Question 2.**

- \(f\) puis (g) : **possible**, il y a un arc de (f) vers (g).

- \(g\) puis (f) : **impossible**, (f) doit être réalisée avant (g).

- \(i\) puis (j) : **possible**, aucun chemin ne relie (i) et (j).

- \(j\) puis (i) : **possible**, pour la même raison.

**Question 3.** On remonte les arcs à partir de (k) : (k) dépend de (i) et (j) ; (i) dépend de (a) et (h) ; (j) dépend de (h) et (c) ; (a), (c) et (h) ne dépendent de rien. Les tâches nécessaires sont : **(a), (c), (h), (i) et (j)**.

**Question 4.** Non, le graphe de la figure 1 ne contient pas de cycle.

**Question 5.** Par exemple : 0, 2, 1, 3, 5, 4. (Il faut seulement que 0 et 2 soient avant 1, et que 3 soit avant 5, lui-même avant 4 ; d’autres ordres conviennent, comme 3, 5, 4, 2, 0, 1.)

**Question 6.** Les arcs sont $0 \to 1$, $1 \to 2$, $2 \to 3$, $3 \to 1$ et $3 \to 4$ :

![](figures/800f13e7e1c802b1.svg){ .tikz loading=lazy }

**Question 7.** Ce n’est **pas possible** : le graphe contient le cycle $1 \to 2 \to 3 \to 1$. La tâche 1 devrait être réalisée avant la tâche 2, la 2 avant la 3 et la 3 avant la 1, donc la tâche 1 devrait être réalisée avant elle-même.

**Question 8.** On a `ok = False`. Appels successifs (F pour `False`, T pour `True` ; valeurs des tableaux après le marquage du sommet au début de l’appel) :

<table>
<thead>
<tr>
<th style="text-align: left;">Appel <code>mystere</code></th>
<th style="text-align: left;">variable <code>ouverts</code></th>
<th style="text-align: left;">variable <code>fermes</code></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Avant l’appel <code>mystere</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>mystere(M,1,5,[F,F,F,F,F],</code><br />
<code>[F,F,F,F,F],None)</code></td>
<td style="text-align: left;"><code>[F,T,F,F,F]</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>mystere(M,2,5,[F,T,F,F,F],</code><br />
<code>[F,F,F,F,F],None)</code></td>
<td style="text-align: left;"><code>[F,T,T,F,F]</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>mystere(M,3,5,[F,T,T,F,F],</code><br />
<code>[F,F,F,F,F],None)</code></td>
<td style="text-align: left;"><code>[F,T,T,T,F]</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
</tr>
<tr>
<td style="text-align: left;"><code>mystere(M,1,5,[F,T,T,T,F],</code><br />
<code>[F,F,F,F,F],None)</code></td>
<td style="text-align: left;"><code>[F,T,T,T,F]</code></td>
<td style="text-align: left;"><code>[F,F,F,F,F]</code></td>
</tr>
</tbody>
</table>

Le premier voisin de 3 est 1 (`M[3][1] = 1`), et le sommet 1 est déjà ouvert : ce dernier appel renvoie `False`. Ce `False` remonte dans les appels sur 3, puis 2, puis 1, qui renvoient tous `False` sans fermer leur sommet (le sommet 4 n’est jamais visité). À la fin, `ok` vaut `False`, `ouverts` vaut `[F,T,T,T,F]` et `fermes` vaut `[F,F,F,F,F]`. (Trace vérifiée par exécution.)

**Question 9.** La fonction effectue un parcours en profondeur. Un sommet est « ouvert » tant que son traitement (l’exploration de ses successeurs) n’est pas terminé. Si l’on retombe sur un sommet ouvert, c’est qu’on a trouvé un chemin qui part de ce sommet et revient sur lui : la fonction renvoie `False` lorsque le graphe contient un **cycle** accessible depuis le sommet `s`.

**Question 10.** On empile 3, puis 2, puis 10. Le premier `depiler` renvoie 10 (le sommet), le second renvoie 2. Donc `elt` vaut **2**.

**Question 11.** Un sommet est fermé quand tous les sommets qui dépendent de lui (directement ou non) ont déjà été fermés, donc déjà empilés. Si on l’empile à ce moment-là, il se retrouve au-dessus de toutes les tâches qui doivent être faites après lui. On remplace la ligne 24 par :

```text
      resultat.empiler(s)
```

En dépilant la pile renvoyée, on obtient un ordre valable. Vérifié par exécution : pour le graphe de la figure 2, on obtient 3, 5, 4, 2, 0, 1 ; pour la recette du pain (figure 1), l’ordre obtenu respecte tous les arcs ; pour la matrice `M`, la fonction renvoie `None`. (Dans `ordre_realisation`, on aligne la ligne 10 sur la ligne 9 pour que le code s’exécute.)

<span id="sb-2024-Asie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

```text
personneA = Personne(112, 'LESIEUR', 'Isabelle', 1982, 2005)
```

**Question 2.**

```text
personneA.num_badge
```

(Cette instruction donne 112.)

**Question 3.** On considère, comme l’énoncé, que l’on est en 2024 :

```text
    def annee_anciennete(self):
        return 2024 - self.annee_entree
```

Pour Madame LESIEUR : $2024 - 2005 = 19$.

**Question 4.**

```text
    def ajouter(self, personne):
        self.liste.append(personne)
```

**Question 5.**

```text
    def effectif(self):
        return len(self.liste)
```

**Question 6.**

```text
    def donne_nom(self, num):
        for elt in self.liste:
            if elt.num_badge == num:
                return elt.nom
        return None
```

Le `return None` n’est atteint qu’après avoir parcouru toute la liste sans trouver le badge.

**Question 7.** On compte les personnes entrées exactement 10 ans avant l’année de la cérémonie :

```text
    def nb_personne_honneur(self, annee):
        nb = 0
        for elt in self.liste:
            if annee - elt.annee_entree == 10:
                nb = nb + 1
        return nb
```

Avec les trois personnes du tableau, `nb_personne_honneur(2025)` renvoie 1 (Hakim HADJI, entré en 2015).

**Question 8.** La plus grande ancienneté correspond à la plus petite année d’entrée. On parcourt la liste en gardant la plus petite année rencontrée et les badges des personnes entrées cette année-là :

```text
    def plus_anciens(self):
        badges = []
        annee_min = None
        for elt in self.liste:
            if annee_min is None or elt.annee_entree < annee_min:
                annee_min = elt.annee_entree
                badges = [elt.num_badge]
            elif elt.annee_entree == annee_min:
                badges.append(elt.num_badge)
        return badges
```

Avec le tableau, la méthode renvoie `[2122]` (Adrien VASSEUR, entré en 1980) ; si une autre personne est entrée en 1980, son badge est ajouté à la liste. Si le personnel est vide, elle renvoie une liste vide.

**Partie B**

**Question 9.** La requête donne le nom et le prénom de toutes les personnes qui travaillent dans le centre numéro 2. (Sur l’extrait : VASSEUR Adrien.)

**Question 10.**

```text
UPDATE Personnel
SET num_centre = 3
WHERE num_badge = 135;
```

**Question 11.** Avec une seule table, les informations d’un centre (nom, téléphone, ville) seraient recopiées sur la ligne de chacune des personnes qui y travaillent. Cette redondance prend de la place et provoque des incohérences : pour changer le numéro de téléphone d’un centre, il faudrait modifier toutes ces lignes, et un oubli donnerait deux numéros différents pour un même centre. Avec deux tables, chaque information n’est stockée qu’une seule fois.

**Question 12.** L’attribut `num_centre` de la table `Personnel` est une clé étrangère qui fait référence à l’attribut `num`, clé primaire de la table `Centre`. On relie une personne à son centre par une jointure sur l’égalité `Personnel.num_centre = Centre.num`.

**Question 13.**

```text
SELECT Personnel.nom
FROM Personnel
JOIN Centre ON Personnel.num_centre = Centre.num
WHERE Centre.ville = 'Lille'
  AND Personnel.annee_debut >= 2015
  AND Personnel.annee_debut <= 2020;
```

**Question 14.** Des enregistrements de la table `Personnel` (Isabelle LESIEUR, et Hakim HADJI avant sa mutation) ont encore `num_centre = 1`, qui fait référence au centre de Normandie. Supprimer ce centre violerait la contrainte de clé étrangère (contrainte de référence) : ces personnes seraient rattachées à un centre qui n’existe plus. Le SGBD refuse donc la suppression ; il faut d’abord affecter ces personnes à un autre centre.

On peut aussi accepter : la requête est mal écrite, `DELETE *` n’existe pas en SQL ; il faut écrire `DELETE FROM Centre WHERE nom = ’Normandie’;` (cette requête corrigée est alors refusée pour la raison expliquée ci-dessus).

Le code Python a été exécuté sur les trois personnes du tableau et les requêtes jouées dans `sqlite3` (avec `num_centre` déclaré clé étrangère, la suppression provoque bien l’erreur `FOREIGN KEY constraint failed`).

## Corrigé — session 2024 — Asie, jour 2

<span id="sb-2024-Asie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Asie-J2)

<span id="sb-2024-Asie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Dans une liste de taille 10, la moitié vaut 5 : un élément absolument majoritaire doit apparaître strictement plus de 5 fois. Ses effectifs possibles sont donc 6, 7, 8, 9 ou 10.

**Partie A : Calcul des effectifs de chaque élément sans dictionnaire**

**Question 2.**

```text
def effectif(val, lst):
    nb = 0
    for elt in lst:
        if elt == val:
            nb = nb + 1
    return nb
```

**Question 3.** La fonction compare `val` à chaque élément de la liste, une fois et une seule : la liste ayant 9 éléments, l’appel effectue 9 comparaisons.

**Question 4.**

```text
def majo_abs1(lst):
    n = len(lst)
    for elt in lst:
        if effectif(elt, lst) > n / 2:
            return elt
    return None
```

**Question 5.** On compte les comparaisons `elt == val` faites dans `effectif`. Le premier élément examiné est `1`, dont l’effectif est 5 ; comme $5 > 9/2 = 4{,}5$, la fonction renvoie `1` dès ce premier tour. Il n’y a eu qu’un appel à `effectif`, donc 9 comparaisons (10 si l’on compte aussi le test `> n / 2`).

On peut aussi accepter : $9 \times 9 = 81$ comparaisons pour une version qui calcule l’effectif de chacun des 9 éléments avant de conclure. La réponse doit être cohérente avec le code écrit à la question 4.

**Partie B : Calcul des effectifs de chaque élément dans un dictionnaire**

**Question 6.**

```text
def eff_dico(lst):
    dico_sortie = {}
    for elt in lst:
        if elt in dico_sortie:
            dico_sortie[elt] = dico_sortie[elt] + 1
        else:
            dico_sortie[elt] = 1
    return dico_sortie
```

**Question 7.** On calcule le dictionnaire des effectifs, puis on cherche une clé dont l’effectif dépasse strictement la moitié de la taille de la liste.

```text
def majo_abs2(lst):
    n = len(lst)
    effectifs = eff_dico(lst)
    for cle in effectifs:
        if effectifs[cle] > n / 2:
            return cle
    return None
```

**Partie C : par la méthode « diviser pour régner »**

**Question 8.** Si `n = 1`, l’unique élément apparaît 1 fois, et $1 > 1/2$ : l’élément absolument majoritaire est `lst[0]`.

**Question 9.** Notons $n_1$ et $n_2$ les tailles de `lst1` et `lst2`, avec $n_1 + n_2 = n$. Si aucune des deux listes n’a d’élément absolument majoritaire, toute valeur $x$ apparaît au plus $n_1/2$ fois dans `lst1` et au plus $n_2/2$ fois dans `lst2`. Dans `lst`, $x$ apparaît donc au plus $n_1/2 + n_2/2 = n/2$ fois, ce qui n’est pas strictement plus que la moitié : aucune valeur n’est absolument majoritaire dans `lst`.

**Question 10.** D’après la question précédente, seul un élément absolument majoritaire de `lst1` ou de `lst2` peut l’être dans `lst`. Pour tester `maj1`, on compte ses apparitions dans la liste entière `lst` (par exemple avec `effectif(maj1, lst)`) : si cet effectif est strictement supérieur à $n/2$, `maj1` est l’élément absolument majoritaire de `lst` ; sinon il ne l’est pas, et on fait le même test avec l’éventuel élément majoritaire de `lst2`.

**Question 11.** Lignes complétées : 4, 11, 13, 15 et 17.

```text
def majo_abs3(lst):
    n = len(lst)
    if n == 1:
        return lst[0]
    else:
        lst_g = lst[:n//2]
        lst_d = lst[n//2:]
        maj_g = majo_abs3(lst_g)
        maj_d = majo_abs3(lst_d)
        if maj_g is not None:
            eff = effectif(maj_g, lst)
            if eff > n/2:
                return maj_g
        if maj_d is not None:
            eff = effectif(maj_d, lst)
            if eff > n/2:
                return maj_d
```

Si aucun des deux candidats ne convient, la fonction se termine sans `return` et renvoie donc `None`. Avec les exemples de l’énoncé, `majo_abs3([1, 4, 1, 6, 1, 7, 2, 1, 1])` renvoie `1` et `majo_abs3([1, 4, 6, 1, 7, 2, 1, 1])` renvoie `None`.

<span id="sb-2024-Asie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Non. On lit l’expression de gauche à droite : `[` est ouvert, puis `(` ; la parenthèse `)` qui suit `i+1` ferme bien `(`. Mais la parenthèse `)` qui suit `-3` doit alors fermer `[`, ce qui n’est pas un couple. (On remarque aussi qu’il y a 3 parenthèses ouvrantes pour 4 fermantes.)

**Partie A**

**Question 2.**

```text
def compte_ouvrante(txt):
    nb = 0
    for c in txt:
        if c == '(' or c == '[' or c == '{':
            nb = nb + 1
    return nb
```

**Question 3.**

```text
def compte_fermante(txt):
    nb = 0
    for c in txt:
        if c == ')' or c == ']' or c == '}':
            nb = nb + 1
    return nb
```

**Question 4.**

```text
def bon_compte(txt):
    return compte_ouvrante(txt) == compte_fermante(txt)
```

**Question 5.** Par exemple `’)(’` : une ouvrante et une fermante, mais la fermante arrive avant l’ouvrante. Autre exemple : `’(]’`, où les deux parenthèses ne sont pas du même type.

**Partie B**

**Question 6.**

```text
    def empiler(self, elt):
        self.contenu.append(elt)

    def depiler(self):
        if self.est_vide():
            return "La pile est vide."
        return self.contenu.pop()
```

**Question 7.** Il faut d’abord fixer ce que l’on compte. Convention retenue (celle du code de la question 8) : pour chaque caractère, un test « est-ce une ouvrante ? », puis, si ce n’en est pas une, un test « est-ce une fermante ? » ; pour une fermante, le test `est_vide` fait par `depiler` et le test de correspondance du couple ; à la fin, un test `est_vide`.

La chaîne `’tab[2*(i + 4)] - tab[3]’` a 23 caractères : 3 ouvrantes, 3 fermantes et 17 autres caractères.

- ouvrantes : 1 comparaison chacune, soit 3 ;

- autres caractères : 2 comparaisons chacun, soit 34 ;

- fermantes : $2 + 1 + 1 = 4$ comparaisons chacune, soit 12 ;

- test final de la pile : 1.

Total : $3 + 34 + 12 + 1 = 50$ comparaisons.

Pour une chaîne de taille $n$, chaque caractère coûte au plus 4 comparaisons, d’où au plus $4n + 1$ comparaisons : le nombre de comparaisons est proportionnel à $n$ (coût linéaire). Plus précisément, le pire cas est une chaîne formée de $n/2$ ouvrantes suivies des $n/2$ fermantes correspondantes, qui demande $n/2 + 4 \times n/2 + 1 = 5n/2 + 1$ comparaisons.

On peut aussi accepter un autre décompte (par exemple un seul test par caractère et un test de correspondance par fermante, soit $23 + 3 = 26$ ici), à condition qu’il soit expliqué et qu’il conduise à un nombre de comparaisons de l’ordre de $n$.

**Question 8.**

```text
def est_bien_parenthesee(txt):
    p = Pile()
    for c in txt:
        if c == '(' or c == '[' or c == '{':
            p.empiler(c)
        elif c == ')' or c == ']' or c == '}':
            o = p.depiler()
            if not ((o == '(' and c == ')') or (o == '[' and c == ']')
                    or (o == '{' and c == '}')):
                return False
    return p.est_vide()
```

Si la pile est vide quand on rencontre une fermante, `depiler` renvoie le message `"La pile est vide."`, qui ne forme de couple avec aucune parenthèse : la fonction renvoie bien `False`. Sur les exemples de l’énoncé, on obtient `True` pour `’tab[2*(i + 4)] - tab[3]’` et `False` pour `’tab[2*(i + 4] - tab[3)’` et pour l’expression de la question 1.

<span id="sb-2024-Asie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Non : une clé primaire doit prendre des valeurs toutes différentes, or plusieurs chansons ont le même titre (Muscle Museum pour les `id` 2 et 8, Showbiz pour les `id` 3 et 9).

**Question 2.** La requête sélectionne le titre et l’album des chansons du groupe Guns N’ Roses ; il y en a une seule :

|        `titre`         |         `album`          |
|:----------------------:|:------------------------:|
| Welcome too the Jungle | Appetite for Destruction |

Remarque : dans la requête, la chaîne est écrite `’Guns N’Roses’`, sans espace après l’apostrophe. Lue strictement, elle ne correspond à aucune valeur de la table et le résultat est vide ; on a répondu en suivant l’intention évidente du sujet.

**Question 3.**

```text
SELECT titre
FROM Chanson
WHERE album = 'Showbiz'
ORDER BY titre;
```

(Résultat : Muscle Museum, Showbiz, Sunburn.)

**Question 4.** On choisit l’identifiant 10, qui n’est pas encore utilisé :

```text
INSERT INTO Chanson (id, titre, album, groupe)
VALUES (10, 'Megalomania', 'Hullabaloo', 'Muse');
```

**Question 5.**

```text
UPDATE Chanson
SET titre = 'Welcome to the Jungle'
WHERE id = 7;
```

**Partie B**

**Question 6.** Avec une seule table, le nom de l’album et le nom du groupe sont recopiés pour chaque chanson : les données sont redondantes, prennent plus de place, et une faute de frappe ou une modification (renommer un album par exemple) doit être corrigée sur de nombreuses lignes, avec un risque d’incohérence. Avec trois tables, chaque information n’est enregistrée qu’une fois, et on peut stocker des informations propres à l’album (année) ou au groupe.

**Question 7.** `id_album` est une clé étrangère : elle fait référence à la clé primaire `id` de la table `Album` et indique à quel album appartient chaque chanson. C’est elle qui permet de faire la jointure entre les tables `Chanson` et `Album`.

**Question 8.**

- `Chanson`(`id` : INT, `titre` : TEXT, `#id_album` : INT)

- `Album`(`id` : INT, `titre` : TEXT, `année` : INT, `#id_groupe` : INT)

- `Groupe`(`id` : INT, `nom` : TEXT)

`Chanson.id_album` fait référence à `Album.id`, et `Album.id_groupe` à `Groupe.id`.

**Question 9.** Le nom d’un album est l’attribut `titre` de la table `Album` :

```text
SELECT Album.titre
FROM Album
JOIN Chanson ON Chanson.id_album = Album.id
WHERE Chanson.titre = 'Showbiz';
```

(Résultat : Showbiz et Hullabaloo.)

**Question 10.**

```text
SELECT Chanson.titre, Album.titre
FROM Chanson
JOIN Album ON Chanson.id_album = Album.id
JOIN Groupe ON Album.id_groupe = Groupe.id
WHERE Groupe.nom = 'Muse';
```

**Question 11.** Cette requête compte le nombre d’albums du groupe Muse (résultat nommé `tot`) ; sur l’extrait donné, elle renvoie 4.

**Partie C**

**Question 12.**

```text
assert ordre_lex("", "a") == True
assert ordre_lex("b", "a") == False
assert ordre_lex("aaa", "aaba") == True
```

(Pour la dernière : les deux premiers caractères sont égaux, puis `"a" < "b"`.)

**Question 13.**

```text
def ordre_lex(mot1, mot2):
    if mot1 == "":
        return True
    elif mot2 == "":
        return False
    else:
        c1 = mot1[0]
        c2 = mot2[0]
        if c1 < c2:
            return True
        elif c1 > c2:
            return False
        else:
            return ordre_lex(mot1[1:], mot2[1:])
```

Remarque : avec le début imposé (`if mot1 == "": return True`), deux mots égaux donnent `True` ; la fonction teste en fait « `mot1` précède ou est égal à `mot2` ».

**Question 14.** On parcourt les deux mots en parallèle tant qu’aucun des deux n’est terminé ; si l’on sort de la boucle, le mot le plus court (ou l’un des deux s’ils sont égaux) est le premier.

```text
def ordre_lex(mot1, mot2):
    i = 0
    while i < len(mot1) and i < len(mot2):
        if mot1[i] < mot2[i]:
            return True
        elif mot1[i] > mot2[i]:
            return False
        i = i + 1
    return len(mot1) <= len(mot2)
```

## Corrigé — session 2024 — Polynésie, jour 1

<span id="sb-2024-Polynesie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Polynesie-J1)

<span id="sb-2024-Polynesie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Réseau dans un lycée**

**Question 1.** Avec le masque 255.255.255.0, seul le dernier octet sert à numéroter les machines : il offre $2^8 = 256$ adresses, de 110.217.50.0 à 110.217.50.255. L’adresse 110.217.50.0 est celle du réseau et 110.217.50.255 l’adresse de diffusion : il reste $256 - 2 = 254$ adresses, donc on peut brancher au maximum **254 machines** (routeurs compris).

**Question 2.** $217 = 128 + 64 + 16 + 8 + 1$, donc $217 = (11011001)_2$.

**Question 3.** $(110010)_2 = 32 + 16 + 2 = 50$.

**Question 4.** Le masque 255.255.255.0 indique que les trois premiers octets forment l’adresse du réseau. Pour 110.217.53.22, l’adresse du réseau est 110.217.53.0, différente de 110.217.52.0 : cette machine **ne fait pas partie** du réseau pédagogie 2 (son troisième octet vaut 53 et non 52).

**Question 5.** R1 est directement relié à P1 et à AD. Pour atteindre P2 et VS, il passe par R2, qu’il joint dans le réseau AD (adresse 110.217.54.253), en sortant par son interface de AD :

| Destination  |   Passerelle   |   Interface    |
|:------------:|:--------------:|:--------------:|
| 110.217.50.0 |    on-link     | 110.217.50.254 |
| 110.217.52.0 | 110.217.54.253 | 110.217.54.254 |
| 110.217.54.0 |    on-link     | 110.217.54.254 |
| 110.217.56.0 | 110.217.54.253 | 110.217.54.254 |

**Question 6.** Seule la route vers P2 (110.217.52.0) change. Avant, R1 l’atteignait par R2 puis R3 (deux routeurs à traverser après R1) ; désormais il l’atteint par R4 seul (un routeur), en passant par le réseau P1. La ligne devient :

| Destination  |   Passerelle   |   Interface    |
|:------------:|:--------------:|:--------------:|
| 110.217.52.0 | 110.217.50.253 | 110.217.50.254 |

La route vers VS ne change pas : par R2, il n’y a qu’un routeur à traverser, contre deux par R4 puis R3.

**Question 7.** Non, la table de R2 ne change pas. R2 atteint P1 par R1 (un seul routeur à traverser) ; le nouveau chemin R3 $\to$ R4 en ferait traverser deux. De même, R2 atteint P2 par R3 (un routeur), alors que le chemin par R1 puis R4 en ferait traverser deux. Les réseaux AD et VS restent directement reliés à R2. Le routeur R4 n’offre donc à R2 aucune route plus courte.

**Partie B : Réseaux et graphes**

**Question 8.** La fonction ne mémorise pas les sommets déjà visités. Le graphe étant non orienté, si S est adjacent à R1, alors R1 est adjacent à S : l’appel `recherche(S, R2)` peut rappeler `recherche(R1, R2)`, qui rappelle `recherche(S, R2)`, et ainsi de suite. Entre deux sommets non reliés par un chemin, la condition `R1 == R2` n’est jamais vraie : les appels récursifs s’enchaînent sans fin, jusqu’à dépasser la taille maximale de la pile d’appels (en Python : erreur `RecursionError`). La fonction ne renvoie jamais `False`.

Ce défaut apparaît aussi entre certains sommets reliés : avec les seules arêtes A–B et B–C, `recherche(’A’, ’C’)` appelle `recherche(’B’, ’C’)`, qui commence par le voisin A (ordre alphabétique) et revient à `recherche(’A’, ’C’)` : la récursion est elle aussi infinie.

**Question 9.** Il faut garder la liste des sommets déjà visités et ne lancer la recherche que depuis des sommets non encore visités. Le nombre d’appels est alors limité par le nombre de sommets du graphe.

```text
def recherche(R1, R2, visites):
    if R1 == R2:
        return True
    visites.append(R1)
    for S in adjacents(R1, G):
        if S not in visites:
            if recherche(S, R2, visites):
                return True
    return False
```

On l’appelle avec une liste vide : `recherche(R1, R2, [])`. On peut aussi accepter un parcours (en largeur ou en profondeur) depuis R1 qui marque les sommets visités, puis teste si R2 a été atteint.

<span id="sb-2024-Polynesie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Un score s’obtient avec des pénalités seules si et seulement si c’est un multiple de 3 :

```text
def possible_avec_penalites_seules(score):
    return score % 3 == 0
```

(`possible_avec_penalites_seules(15)` renvoie `True` et `possible_avec_penalites_seules(10)` renvoie `False`.)

**Question 2.** Une solution est la suite des scores successifs, en partant de 0 ; l’ordre des coups compte.

| score |           liste des solutions            | nombre de solutions |
|:-----:|:----------------------------------------:|:-------------------:|
|   0   |                  \[0\]                   |          1          |
|   1   |                   \[\]                   |          0          |
|   2   |                   \[\]                   |          0          |
|   3   |                 \[0, 3\]                 |          1          |
|   4   |                   \[\]                   |          0          |
|   5   |                 \[0, 5\]                 |          1          |
|   6   |               \[0, 3, 6\]                |          1          |
|   7   |                 \[0, 7\]                 |          1          |
|   8   |         \[0, 5, 8\], \[0, 3, 8\]         |          2          |
|   9   |              \[0, 3, 6, 9\]              |          1          |
|  10   | \[0, 7, 10\], \[0, 5, 10\], \[0, 3, 10\] |          3          |

Ce tableau a été vérifié par programme (fonction `solutions_possibles` de la question 8).

**Question 3.** $f(10-3) + f(10-5) + f(10-7) = f(7) + f(5) + f(3) = 1 + 1 + 1 = 3$, et le tableau donne bien $f(10) = 3$.

**Question 4.** D’après le tableau : $f(0) = 1$, $f(1) = 0$, $f(2) = 0$, $f(3) = 1$, $f(4) = 0$, $f(5) = 1$ et $f(6) = 1$.

**Question 5.**

```text
def nb_solutions(n):
    if n == 0 or n == 3 or n == 5 or n == 6:
        return 1
    if n == 1 or n == 2 or n == 4:
        return 0
    return nb_solutions(n - 3) + nb_solutions(n - 5) + nb_solutions(n - 7)
```

Pour $n \geqslant 7$, les arguments $n-3$, $n-5$ et $n-7$ restent positifs ou nuls, donc on retombe toujours sur un cas de base. On obtient par exemple 1, 2, 1, 3, 3 pour $n = 7$ à 11.

**Question 6.** La **mémoïsation** (programmation dynamique) : on enregistre dans un dictionnaire (ou un tableau) chaque valeur $f(n)$ déjà calculée, pour ne jamais refaire deux fois le même calcul.

**Question 7.** Le dernier coup qui mène à 11 vaut 3, 5 ou 7 points : avant ce coup, le score était $11 - 3 = 8$, $11 - 5 = 6$ ou $11 - 7 = 4$. Il suffit donc d’utiliser les lignes **8, 6 et 4** du tableau et d’ajouter 11 à la fin de chacune de leurs solutions : `[[0, 5, 8, 11], [0, 3, 8, 11], [0, 3, 6, 11]]` (la ligne 4 ne fournit aucune solution).

**Question 8.** Comme indiqué dans l’énoncé, la ligne `resultat.append(...)` ne permet pas d’obtenir la liste attendue : `append` ajouterait la liste `liste` tout entière comme un seul élément. On utilise `extend`, qui ajoute un à un les éléments de `liste` :

```text
def solutions_possibles(score):
    if score < 0:
        resultat = []
    elif score == 0:
        resultat = [[0]]
    else:
        resultat = []
        for coup in [3, 5, 7]:
            liste = solutions_possibles(score - coup)
            for solution in liste:
                solution.append(score)
            resultat.extend(liste)
    return resultat
```

`solutions_possibles(8)` renvoie bien `[[0, 5, 8], [0, 3, 8]]`. On peut aussi accepter `resultat = resultat + liste`, ou bien `resultat.append(solution)` placé à l’intérieur de la boucle `for solution`.

<span id="sb-2024-Polynesie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

- Numéro de dossard : `participants["PHILIPSEN Jasper"]`

- Classement général : `classement_general[participants["PHILIPSEN Jasper"]]`

- Temps de la quatrième étape (indice 3 de la liste) :  
  `temps_etapes[participants["PINOT Thibaut"]][3]`

**Question 2.** On additionne les temps de toutes les étapes déjà courues :

```text
def calcul_temps_total(d):
    total = 0
    for temps in temps_etapes[d]:
        total = total + temps
    return total
```

Avec les données de l’énoncé, `calcul_temps_total(1)` renvoie $15781 + 17199 + 16995 + 15928 = 65903$.

**Question 3.** Le programme réalise un tri par insertion des couples (dossard, temps total) selon le temps, qui est l’élément d’indice 1 de chaque couple. Ligne 8 : on compare les temps ; ligne 9 : on décale vers la droite le couple plus lent ; ligne 14 : le coureur d’indice `i` dans la liste triée est classé `i + 1`.

```text
    while pos >= 0 and element[1] < classement[pos][1]:      # ligne 8
        classement[pos + 1] = classement[pos]                # ligne 9
    ...
    classement_general[classement[i][0]] = i + 1             # ligne 14
```

**Question 4.**

```text
tableau_final = []
difference_temps = 0
premier = True
for ligne in tableau_temps:
    coureur = [ligne[0]]
    coureur.append(ligne[1])
    if premier:
        temps_premier = ligne[2]
        coureur.append(temps_premier)
        premier = False
    else:
        difference_temps = ligne[2] - temps_premier
        coureur.append(difference_temps)
    tableau_final.append(coureur)
```

Avec le début de `tableau_temps`, on obtient bien `[[1, "VINGEGAARD Jonas", 65903], [3, "KELDERMAN Wilco", 84], [2, "BENOOT Tiesj", 179]]`.

**Partie B**

**Question 5.** La table `Temps` contient un temps par coureur et par étape. Un même dossard apparaît donc dans plusieurs lignes (une par étape), et une même étape dans plusieurs lignes (une par coureur) : ni `numDossard` seul ni `numEtape` seul n’identifie une ligne. En revanche, un coureur n’a qu’un temps par étape : le couple `(numDossard, numEtape)` est unique et peut servir de clé primaire.

**Question 6.** Cette requête renvoie les noms de tous les coureurs de l’équipe Cofidis.

**Question 7.**

```text
SELECT Date
FROM Etapes
WHERE Type = 'contre-la-montre';
```

**Question 8.**

```text
SELECT directeurSportif
FROM Equipes
JOIN Coureurs ON Coureurs.Equipe = Equipes.nomEquipe
WHERE nomCoureur = 'BARDET Romain';
```

**Question 9.** `numEtape` est, dans la table `Temps`, une clé étrangère qui fait référence à la clé primaire `numEtape` de la table `Etapes`. Au moment de la première insertion, l’étape 5 n’existe pas encore dans `Etapes` : la contrainte de référence (intégrité référentielle) n’est pas respectée et le SGBD refuse l’insertion.

Par ailleurs, la date `05/07/2023` n’est pas écrite entre apostrophes : elle serait lue comme une division et non comme une date ; il faudrait écrire `’2023-07-05’`.

**Question 10.** Il faut inverser l’ordre des deux requêtes : insérer d’abord l’étape 5 dans la table `Etapes`, puis le temps du coureur dans la table `Temps`.

```text
INSERT INTO Etapes VALUES (5, 'Montagne', 'Pau', 'Laruns', '2023-07-05');
INSERT INTO Temps VALUES (1, 5, 14267);
```

**Question 11.**

```text
SELECT SUM(tempsRéalisé)
FROM Temps
JOIN Coureurs ON Temps.numDossard = Coureurs.numDossard
WHERE nomCoureur = 'BARDET Romain';
```

## Corrigé — session 2024 — Polynésie, jour 2

<span id="sb-2024-Polynesie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Polynesie-J2)

<span id="sb-2024-Polynesie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le plus court chemin est **Mp – Ar – Ax – Nc**, de longueur $80 + 76 + 176 = 332$ km. (Les suivants sont Mp – Ni – Ar – Ax – Nc, 338 km, et Mp – Ni – Av – Ax – Nc, 359 km.)

**Question 2.** Il faut au moins trois routes : les voisins de Mp (Ni et Ar) ne sont pas voisins de Nc. Les deux chemins à trois arêtes sont **Mp – Ar – Ax – Nc** et **Mp – Ar – Mr – Nc**.

**Partie B**

**Question 3.** On range ici les voisins de chaque sommet par ordre alphabétique :

```text
G = {
    'Ar': ['Ax', 'Mp', 'Mr', 'Ni'],
    'Av': ['Ax', 'Mr', 'Ni'],
    'Ax': ['Ar', 'Av', 'Di', 'Mr', 'Nc', 'To'],
    'Di': ['Ax', 'Nc'],
    'Mp': ['Ar', 'Ni'],
    'Mr': ['Ar', 'Av', 'Ax', 'Nc', 'To'],
    'Nc': ['Ax', 'Di', 'Mr', 'To'],
    'Ni': ['Ar', 'Av', 'Mp'],
    'To': ['Ax', 'Mr', 'Nc']
}
```

Le graphe étant non orienté, chaque arête apparaît deux fois (par exemple `’Ax’` est dans la liste de `’Av’` et `’Av’` dans celle de `’Ax’`).

**Question 4.** LIFO : *Last In, First Out* (dernier entré, premier sorti). FIFO : *First In, First Out* (premier entré, premier sorti).

**Question 5.** Une file est une structure **FIFO** : le premier élément enfilé est le premier défilé.

**Question 6.** Avec le dictionnaire de la question 3, `parcours(G, ’Av’)` renvoie :

```text
['Av', 'Ax', 'Mr', 'Ni', 'Ar', 'Di', 'Nc', 'To', 'Mp']
```

On visite d’abord Av, puis ses voisins (Ax, Mr, Ni), puis les voisins non encore vus de Ax (Ar, Di, Nc, To), et enfin Mp, voisin de Ar. L’ordre exact dépend de l’ordre des voisins dans les listes du dictionnaire.

**Question 7.** **Proposition A : parcours en largeur** (la file fait traiter les sommets par distance croissante au sommet de départ).

**Question 8.** On remplace la liste `visite` par un dictionnaire des distances : un voisin découvert depuis `s` est à une arête de plus que `s`.

```text
def distance(graphe, sommet):
    f = creerFile()
    enfiler(f, sommet)
    dist = {sommet: 0}
    while not estVide(f):
        s = defiler(f)
        for v in graphe[s]:
            if not (v in dist):
                dist[v] = dist[s] + 1
                enfiler(f, v)
    return dist
```

Comme le parcours est en largeur, la première fois qu’un sommet est découvert, c’est par un chemin ayant le moins d’arêtes possible. On retrouve bien `distance(G, ’Mp’)[’Nc’]` $= 3$.

**Question 9.** Avec le dictionnaire de la question 3 :

```text
{'Av': 0, 'Ax': 1, 'Mr': 1, 'Ni': 1, 'Ar': 2, 'Di': 2, 'Nc': 2, 'To': 2, 'Mp': 2}
```

(L’ordre des clés peut changer avec celui des listes d’adjacence, pas les valeurs.)

**Question 10.** Comme le signale l’énoncé, si la liste `visite` contient déjà `s` au départ, le sommet `s` dépilé au premier tour est considéré comme déjà visité et rien n’est empilé : la fonction renverrait `[’Av’]`. On suit donc la version corrigée, où la liste `visite` est créée vide :

```text
def parcours2(G, s):
    p = creerPile()
    empiler(p, s)
    visite = []
    while not estVide(p):
        x = depiler(p)
        if x not in visite:
            visite.append(x)
            for v in G[x]:
                empiler(p, v)
    return visite
```

**Question 11.** Il s’agit d’un parcours en profondeur. Avec le dictionnaire de la question 3, on obtient :

```text
['Av', 'Ni', 'Mp', 'Ar', 'Mr', 'To', 'Nc', 'Di', 'Ax']
```

Le dernier voisin empilé étant le premier dépilé, on part de Av vers Ni (dernier de sa liste), puis Mp, Ar, Mr, To, Nc, Di et enfin Ax. Tout autre parcours en profondeur depuis Av, obtenu avec un autre ordre des voisins, est acceptable. Avec l’algorithme pris à la lettre (liste `visite` contenant `s` au départ), le résultat serait `[’Av’]`.

<span id="sb-2024-Polynesie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

- Le nœud initial est appelé **racine**.

- Un nœud qui n’a pas de fils est appelé **feuille**.

- Un arbre binaire est un arbre dans lequel chaque nœud a **au maximum** deux fils.

- Un arbre binaire de recherche est un arbre binaire dans lequel tout nœud est associé à une clé qui est :

  - supérieure à chaque clé de tous les nœuds de son **sous-arbre gauche** ;

  - inférieure à chaque clé de tous les nœuds de son **sous-arbre droit**.

**Question 2.** Parcours préfixe de l’arbre n<sup>o</sup> 1 (racine, puis sous-arbre gauche, puis sous-arbre droit) : 1, 0, 2, 3, 4, 5, 6.

**Question 3.** Parcours suffixe de l’arbre n<sup>o</sup> 2 (sous-arbre gauche, sous-arbre droit, puis racine) : 0, 1, 2, 6, 5, 4, 3.

**Question 4.** Parcours infixe de l’arbre n<sup>o</sup> 3 : 0, 1, 2, 3, 4, 5, 6 (dans un arbre binaire de recherche, le parcours infixe donne toujours les clés dans l’ordre croissant).

**Question 5.** Il suffit d’insérer chaque clé après celle de son père, par exemple dans l’ordre d’un parcours préfixe :

```text
arbre_no1 = ABR()
arbre_no2 = ABR()
arbre_no3 = ABR()
for cle_a_inserer in [1, 0, 2, 3, 4, 5, 6]:
    arbre_no1.inserer(cle_a_inserer)
for cle_a_inserer in [3, 2, 1, 0, 4, 5, 6]:
    arbre_no2.inserer(cle_a_inserer)
for cle_a_inserer in [3, 1, 0, 2, 5, 4, 6]:
    arbre_no3.inserer(cle_a_inserer)
```

D’autres ordres conviennent (par exemple `[3, 5, 4, 6, 1, 0, 2]` pour l’arbre n<sup>o</sup> 3), pourvu que la racine soit insérée en premier et chaque clé après ses ancêtres.

**Question 6.** Avec cette méthode, un arbre vide a pour hauteur $-1$ et un arbre réduit à sa racine a pour hauteur 0 : la hauteur est le nombre d’arêtes de la plus longue branche.

- `arbre_no1` : branche 1 – 2 – 3 – 4 – 5 – 6, hauteur **5** ;

- `arbre_no2` : branches 3 – 2 – 1 – 0 et 3 – 4 – 5 – 6, hauteur **3** ;

- `arbre_no3` : toutes les branches ont deux arêtes, hauteur **2**.

**Question 7.** On nomme la méthode `est_presente` partout (l’énoncé utilise les deux noms) :

```text
def est_presente(self, cle_a_rechercher):
    if self.est_vide():
        return False
    elif cle_a_rechercher == self.cle():
        return True
    elif cle_a_rechercher < self.cle():
        return self.sag().est_presente(cle_a_rechercher)
    else:
        return self.sad().est_presente(cle_a_rechercher)
```

**Question 8.** La clé 7 est plus grande que toutes les clés : la recherche descend toujours à droite jusqu’à un sous-arbre vide. Le nombre d’appels récursifs est donc égal au nombre de nœuds de la branche la plus à droite : 6 pour l’arbre n<sup>o</sup> 1 (1, 2, 3, 4, 5, 6), 4 pour l’arbre n<sup>o</sup> 2 (3, 4, 5, 6) et 3 pour l’arbre n<sup>o</sup> 3 (3, 5, 6). C’est donc `arbre_no3.est_presente(7)` qui nécessite le moins d’appels récursifs.

**Partie B**

**Question 9.** En corrigeant la parenthèse en trop de la ligne 4, la méthode renvoie `True` lorsque la différence entre la hauteur du sous-arbre gauche et celle du sous-arbre droit vaut au plus 1 en valeur absolue. Un arbre est donc *partiellement équilibré* si l’arbre est vide, ou si les hauteurs de ses deux sous-arbres (gauche et droit de la racine) diffèrent d’au plus 1. Seule la racine est examinée, pas les autres nœuds.

**Question 10.**

- Arbre n<sup>o</sup> 1 : le sous-arbre gauche (0) a pour hauteur 0, le sous-arbre droit (2 – 3 – 4 – 5 – 6) a pour hauteur 4 ; l’écart vaut 4 : **non** partiellement équilibré.

- Arbre n<sup>o</sup> 2 : les sous-arbres 2 – 1 – 0 et 4 – 5 – 6 ont tous les deux pour hauteur 2 ; l’écart vaut 0 : partiellement équilibré.

- Arbre n<sup>o</sup> 3 : les deux sous-arbres ont pour hauteur 1 ; l’écart vaut 0 : partiellement équilibré.

Les arbres n<sup>o</sup> 2 et n<sup>o</sup> 3 sont partiellement équilibrés.

**Question 11.**

- L’arbre n<sup>o</sup> 1 n’est pas partiellement équilibré, donc pas équilibré.

- Dans l’arbre n<sup>o</sup> 2, le sous-arbre gauche de racine 2 a un sous-arbre gauche (1 – 0) de hauteur 1 et un sous-arbre droit vide de hauteur $-1$ : écart de 2. Ce sous-arbre n’est pas équilibré, donc l’arbre n<sup>o</sup> 2 non plus.

- Dans l’arbre n<sup>o</sup> 3, chaque nœud a deux sous-arbres de même hauteur (1 et 1 pour la racine, 0 et 0 pour les nœuds 1 et 5, $-1$ et $-1$ pour les feuilles) : il est équilibré.

Seul l’arbre n<sup>o</sup> 3 est équilibré.

**Question 12.** On traduit la définition : un arbre vide est équilibré ; sinon, il doit être partiellement équilibré et ses deux sous-arbres doivent être équilibrés.

```text
def est_equilibre(self):
    if self.est_vide():
        return True
    return (self.est_partiellement_equilibre()
            and self.sag().est_equilibre()
            and self.sad().est_equilibre())
```

Sur les trois arbres, cette méthode renvoie `False`, `False` et `True`.

<span id="sb-2024-Polynesie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Le réseau informatique d’un hôpital**

**Question 1.** Le service de neurologie est relié à R4 et le service d’imagerie à R2. Avec RIP, on cherche le moins de sauts possible ; il en faut trois, par l’un des deux chemins :

- R4 – R8 – R1 – R2 ;

- R4 – R8 – R7 – R2.

**Question 2.** Le coût RIP est le nombre de sauts depuis R2 :

<table>
<thead>
<tr>
<th colspan="2" style="text-align: left;">Nœud R2</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Coût</td>
</tr>
<tr>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R5</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">R6</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R7</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">R8</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">R9</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

(R5, R8 et R9 sont voisins de R1 ; R3 se joint par R9 ou R8, R4 et R6 par R8.)

**Question 3.** $d = 10~\text{Gbit/s} = 10^{10}$ bit/s, donc $c = \dfrac{10^{8}}{10^{10}} = 10^{-2} = 0{,}01$.

**Question 4.** Les coûts sont : 0,01 pour une liaison FTTH, $\dfrac{10^{8}}{10^{8}} = 1$ pour une liaison à 100 Mbit/s, et 0,1 pour les liaisons indiquées. Le chemin de coût minimal est **R4 – R8 – R9 – R1 – R2**, de coût $0{,}1 + 0{,}1 + 0{,}01 + 0{,}01 = 0{,}22$. Les chemins de la question 1 coûtent bien plus : R4 – R8 – R1 – R2 coûte $0{,}1 + 1 + 0{,}01 = 1{,}11$ et R4 – R8 – R7 – R2 coûte $0{,}1 + 1 + 0{,}1 = 1{,}2$.

**Partie B : le dossier médical d’un patient**

**Question 5.** La requête affiche le nom et le prénom des patients dont le numéro de sécurité sociale commence par 1, c’est-à-dire les hommes. Avec la table donnée : Tardus Kylian et Montpart Vincent.

**Question 6.** Les dates étant de la forme `JJ/MM/AAAA`, on cherche celles qui se terminent par 2023 :

```text
SELECT DISTINCT num_SS
FROM hospitalisation
WHERE service = 'orthopédique' AND date LIKE '%2023';
```

(`DISTINCT` évite d’afficher plusieurs fois un patient hospitalisé plusieurs fois.)

**Question 7.**

```text
SELECT type, date
FROM examen
JOIN patient ON examen.num_SS = patient.num_SS
WHERE patient.nom = 'Baujean' AND patient.prenom = 'Emma';
```

**Question 8.** Il faut relier les patients aux médecins par la table `consultation` :

```text
SELECT DISTINCT patient.nom, patient.prenom
FROM patient
JOIN consultation ON patient.num_SS = consultation.num_SS
JOIN medecin ON consultation.id_medecin = medecin.id_medecin
WHERE medecin.nom = 'ARNOS' AND medecin.prenom = 'Pierre';
```

**Partie C : la sécurité des mots de passe d’un médecin**

**Question 9.** (La ligne 16 est lue avec une indentation de 4 espaces.)

```text
    if len(mdp) < 12:                                     # ligne 2
        if caractere.isdigit():                           # ligne 10
        if caractere in liste_symboles:                   # ligne 12
    if majuscules < 2 or chiffres < 2 or symboles < 2:    # ligne 14
```

La fonction complétée renvoie `True` pour `’@20!HôPiTaL&24#’`.

**Question 10.** On tire des caractères tant que le mot de passe n’a pas la longueur voulue ou qu’un des minimums n’est pas atteint, en comptant chaque catégorie :

```text
    while len(mdp) < n or majuscules < nbr_m or chiffres < nbr_c or symboles < nbr_s:  # l. 9
        if c.isupper():                       # ligne 13
            majuscules = majuscules + 1       # ligne 14
        if c.isdigit():                       # ligne 15
            chiffres = chiffres + 1           # ligne 16
        if c in liste_symboles:               # ligne 17
            symboles = symboles + 1           # ligne 18
        mdp = mdp + c                         # ligne 19
```

Le mot de passe obtenu respecte toujours les minimums ; il a au moins `n` caractères, mais il peut être plus long si les minimums ne sont pas atteints au bout de `n` tirages (le squelette ne permet pas de rejeter un caractère). On suppose bien sûr $\texttt{nbr\_m} + \texttt{nbr\_c} + \texttt{nbr\_s} \leqslant \texttt{n}$.

**Question 11.** (La ligne 19 est lue avec une indentation de 4 espaces.)

```text
    while i < len(mot):                                   # ligne 5
        if mot[i].isdigit():                              # ligne 6
            while i < len(mot) and mot[i].isalpha():      # ligne 15
                chaine = chaine + mot[i]                  # ligne 16
            trouve.append(chaine)                         # ligne 18
```

Le test `i < len(mot)` de la ligne 15 est indispensable : sans lui, un mot de passe qui se termine par une lettre provoquerait une erreur (indice hors de la chaîne). `recherche_mot(’@20!NeUrO&24#’)` renvoie bien `[’neuro’]`. En revanche, le second exemple de l’énoncé ne peut pas être obtenu : le code travaille sur le mot de passe mis en minuscules et ne coupe qu’aux chiffres et aux symboles, donc `recherche_mot(’Chef!14NeuroA@85!’)` renvoie `[’chef’, ’neuroa’]`.

**Question 12.** Un mot de passe extra fort est un mot de passe fort qui ne contient aucun mot de 4 lettres ou plus du dictionnaire :

```text
def mdp_extra_fort(mdp):
    if not mdp_fort(mdp):
        return False
    for mot in recherche_mot(mdp):
        if len(mot) >= 4 and mot in dicoFR:
            return False
    return True
```

`mdp_extra_fort(’@20!HôPiTaL&24#’)` renvoie `False`, car « hôpital » est dans `dicoFR`. On peut aussi accepter une fonction qui ne teste pas `mdp_fort` et vérifie seulement l’absence de mots du dictionnaire.

## Corrigé — session 2024 — Métropole, jour 1

<span id="sb-2024-Metropole-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Metropole-J1)

<span id="sb-2024-Metropole-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Remarque : l’arc site1 $\to$ site5 vaut 2 sur la figure mais 3 dans le code (`(s5,3)`). On suit ici le code (valeur 3) et on indique entre parenthèses ce qui change avec la valeur 2.

**Question 1.** La ligne 9, `s2.predecesseurs = []`, indique que site2 n’a aucun prédécesseur : aucun site ne contient de lien vers site2 (aucun arc n’arrive sur site2 dans le graphe).

**Question 2.** Les prédécesseurs d’un site sont les sites qui ont un lien vers lui, avec le nombre de liens :

```text
s4.predecesseurs = [(s1,1), (s2,2)]
s5.predecesseurs = [(s1,3), (s3,3), (s4,6)]
```

(Avec la valeur de la figure, on écrit `(s1,2)` dans la ligne 12.)

**Question 3.** `s2.successeurs[1]` est le tuple d’indice 1 de la liste, c’est-à-dire `(s3,5)`, et l’élément d’indice 1 de ce tuple est `5`. L’expression vaut donc **5** : c’est le nombre de liens hypertextes du site2 vers le site3.

**Question 4.** site1 est cité 4 fois par site2 et 2 fois par site4 : sa popularité vaut $4 + 2 = \mathbf{6}$.

**Question 5.** On additionne les nombres de liens de tous les prédécesseurs :

```text
    def calculPopularite(self):
        self.popularite = 0
        for predecesseur in self.predecesseurs:
            self.popularite = self.popularite + predecesseur[1]
        return self.popularite
```

On obtient bien 3 pour site4 et 6 pour site1.

**Question 6.** On ajoute à la fin de la liste et on retire au début : le premier élément entré est le premier sorti. C’est une **file** (structure FIFO).

**Question 7.** Un parcours utilisant une file est un **parcours en largeur**.

**Question 8.** On part de s1 (noirci), puis on traite ses successeurs s3, s4, s5 dans l’ordre de la liste ; leurs successeurs sont déjà tous noirs. site2 n’est jamais atteint, car aucun arc n’y mène. L’appel renvoie la liste `[s1, s3, s4, s5]`, c’est-à-dire les objets des sites site1, site3, site4 et site5, dans cet ordre.

**Question 9.** Quand on trouve un site plus populaire, on mémorise sa popularité et le site :

```text
            maxPopularite = site.popularite
            siteLePlusPopulaire = site
```

**Question 10.** Après le parcours, les popularités sont : site1 : 6, site3 : $3 + 5 + 4 = 12$, site4 : 3, site5 : $3 + 3 + 6 = 12$ (11 avec la valeur de la figure). site3 est rencontré avant site5 et la comparaison est stricte : site5 ne le remplace pas. La ligne affiche `’site3’` (dans les deux cas).

**Question 11.** Du point de vue du temps de calcul, le code convient : le parcours en largeur traite chaque site une fois et chaque lien une fois (le `pop(0)` sur une liste Python coûte toutefois un temps proportionnel à sa longueur ; une vraie file, par exemple `deque`, serait préférable), et `lePlusPopulaire` parcourt la liste une seule fois. Quelques milliers de sites se traitent en une fraction de seconde.

En revanche, le parcours ne visite que les sites atteignables depuis le site de départ : comme site2 ici, un site vers lequel aucun lien ne mène depuis ce départ n’est pas traité et ne peut pas être trouvé. Pour un grand nombre de sites, il faut donc relancer le parcours depuis chaque site encore blanc (ou simplement calculer la popularité de tous les sites d’une liste complète), et remettre les couleurs à `’blanche’` avant un nouveau calcul.

<span id="sb-2024-Metropole-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

**Question 1.** Par exemple (deux parmi) :

- le stockage durable (persistance) des données et leur accès efficace par des requêtes ;

- le respect des contraintes d’intégrité (clés primaires, clés étrangères, types) ;

- la gestion des droits d’accès des utilisateurs (sécurité) ;

- la gestion des accès simultanés de plusieurs utilisateurs sans incohérence.

**Question 2.** RIP choisit la route qui traverse le moins de routeurs. Le bureau 1 est relié à B, et le prestataire à A ; le chemin le plus court est B $\to$ E $\to$ A (trois routeurs). Route : Bureau 1 $\to$ B $\to$ E $\to$ A $\to$ Prestataire.

**Question 3.** OSPF choisit la route de coût total minimal entre C et A. Deux routes ont le même coût minimal :

- C $\to$ I $\to$ G $\to$ F $\to$ D $\to$ A : $0{,}1 + 1 + 0{,}1 + 0{,}1 + 1 = 2{,}3$ ;

- C $\to$ I $\to$ H $\to$ F $\to$ D $\to$ A : $0{,}1 + 1 + 0{,}1 + 0{,}1 + 1 = 2{,}3$.

(La requête part donc de Bureau 2, passe par l’une de ces deux routes et arrive au Prestataire.) Les autres routes coûtent plus, par exemple C $\to$ I $\to$ G $\to$ E $\to$ D $\to$ A coûte $3{,}11$ et C $\to$ H $\to$ F $\to$ D $\to$ A coûte $3{,}2$.

### Partie B

**Question 4.** Une clé primaire doit identifier chaque client de façon unique. Aucun autre attribut ne le garantit : deux clients peuvent avoir le même nom, le même prénom, la même date de naissance ou le même pays. On ajoute donc un identifiant entier `id_client`, différent pour chaque client.

**Question 5.** Une clé étrangère est un attribut d’une relation dont les valeurs doivent être des valeurs de la clé primaire d’une autre relation : elle crée un lien entre les deux relations et garantit que l’on ne fait référence qu’à des enregistrements existants.

- `reservations` : `id_client` référence `id_client` de `clients`, et `nom_croisiere` référence `nom` de `croisieres` ;

- `croisieres` : `escale_1`, `escale_2`, `escale_3` et `escale_4` référencent chacune `nom` de `villes`.

(`clients` et `villes` n’ont pas de clé étrangère.) Remarque : comme `nom_croisiere` référence un nom, son type doit être `TEXT` et non `INT`.

**Question 6.** Les escales de `croisieres` sont des clés étrangères vers `villes`. Or les quatre nouvelles villes n’existent pas encore dans la table `villes` : l’insertion de la croisière viole la contrainte de clé étrangère. De plus, la requête de l’IA écrit « Puerto sebo » au lieu de « Puerto saibo ».

Solution : ajouter d’abord les quatre villes dans `villes` (avec leurs coordonnées réelles ; les valeurs ci-dessous sont des exemples), puis la croisière, avec les bons noms et des apostrophes droites :

```text
INSERT INTO villes VALUES ('Puerto saibo', 10.5, -66.9),
                          ('Puerto kifecho', 11.2, -65.3),
                          ('Puerto kifebo', 12.1, -68.9),
                          ('Puerto repo', 13.4, -61.2);
INSERT INTO croisieres (nom, escale_1, escale_2, escale_3, escale_4)
VALUES ('Croisière Puerto', 'Puerto saibo', 'Puerto kifecho',
        'Puerto kifebo', 'Puerto repo');
```

### Partie C

**Question 7.** La première requête recherche l’identifiant du client Jean Barc, né le 29 juin 1972, de nationalité allemande (il faut lire `SELECT id_client`, l’attribut `id` n’existant pas) : on obtient ici 1243. La seconde affiche les identifiants de toutes les réservations faites par le client 1243 : le gestionnaire voit ainsi combien de croisières ce client a réservées, c’est-à-dire sa fidélité.

**Question 8.** On fait une jointure entre `reservations` et `clients` :

```text
SELECT reservations.id_reservation
FROM reservations
JOIN clients ON reservations.id_client = clients.id_client
WHERE clients.nom = 'Barc' AND clients.prenom = 'Jean'
  AND clients.date_naissance = '1972/06/29'
  AND clients.pays = 'Allemagne';
```

**Question 9.**

```text
UPDATE reservations
SET nom_croisiere = 'Croisière Puerto'
WHERE id_reservation = 20456;
```

**Question 10.**

```text
SELECT clients.nom, clients.prenom, clients.date_naissance
FROM clients
JOIN reservations ON clients.id_client = reservations.id_client
WHERE reservations.nom_croisiere = 'Croisière Piano'
   OR reservations.nom_croisiere = 'Croisière Puerto';
```

(Un client ayant plusieurs réservations de ces croisières apparaît plusieurs fois ; on peut écrire `SELECT DISTINCT` pour l’éviter.)

<span id="sb-2024-Metropole-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A : la classe `Chien`

**Question 1.**

```text
chien40 = Chien(40, 'Duke', 'wheel dog', 10)
```

**Question 2.**

```text
    def changer_role(self, nouveau_role):
        """Change le rôle du chien avec la valeur passée en
           paramètre."""
        self.role = nouveau_role
```

**Question 3.** Duke est le chien numéro 40 :

```text
chien40.changer_role('leader')
```

### Partie B : la classe `Equipe`

**Question 4.** On reconstruit la liste en gardant tous les chiens sauf celui dont le numéro est `numero` :

```text
    def retirer_chien(self, numero):
        nouvelle_liste = []
        for chien in self.liste_chiens:
            if chien.id_chien != numero:
                nouvelle_liste.append(chien)
        self.liste_chiens = nouvelle_liste
```

**Question 5.** Helka a le numéro 46 :

```text
eq11.retirer_chien(46)
```

L’attelage contient alors les chiens 42, 44 et 45.

**Question 6.** `chaine[0]` vaut `’4’` et `chaine[2] + chaine[3]` vaut `’36’` : la fonction renvoie $4 + \dfrac{36}{60} = 4 + 0{,}6 =$ **4.6** (la durée en heures, sous forme décimale).

**Question 7.** On additionne les durées converties des 9 étapes :

```text
def temps_course(equipe):
    total = 0
    for temps in equipe.liste_temps:
        total = total + convert(temps)
    return total
```

Avec la liste donnée en exemple, on obtient environ 41,03 heures (41 h 02 min).

### Partie C : classement à l’issue d’une étape

**Question 8.** On insère les équipes dans l’ordre eq1, eq2, …, eq11 : une équipe strictement plus rapide va à gauche, sinon à droite. Par exemple, eq3 (3h09) est plus rapide que eq1 (4h36) et que eq2 (3h57) : elle va à gauche de eq2.

![](figures/6449dad207f27ad9.svg){ .tikz loading=lazy }

(eq6 et eq10 sont les fils droits respectifs de eq3 et eq6, eq11 est le fils gauche de eq9 et eq7 le fils droit de eq5.)

**Question 9.** Le **parcours infixe** (sous-arbre gauche, puis nœud, puis sous-arbre droit) donne les équipes de la plus rapide à la plus lente : eq3, eq6, eq10, eq2, eq11, eq9, eq1, eq5, eq7, eq4, eq8.

**Question 10.** La fonction `inserer` s’appelle elle-même (lignes 8 et 13), sur le sous-arbre gauche ou droit, tant qu’elle n’a pas trouvé de place libre : c’est une fonction récursive. Le cas de base est celui où le sous-arbre concerné est vide (`None`) : on y place alors le nouveau nœud.

**Question 11.**

```text
            arb.gauche = Noeud(eq)
```

```text
            inserer(arb.gauche, eq)
```

```text
            inserer(arb.droit, eq)
```

(La liste passée à `construction_arbre` contient en fait des objets `Equipe`, et non `Noeud` : c’est `Noeud(liste[0])` et `inserer` qui créent les nœuds.)

**Question 12.** L’équipe gagnante est la plus rapide, c’est-à-dire le nœud le plus à gauche de l’arbre : on descend à gauche tant que c’est possible.

```text
        return arbre.racine.nom_equipe
```

```text
        return est_gagnante(arbre.gauche)
```

Sur l’arbre de la question 8, on obtient le nom de l’équipe eq3 (3h09).

### Partie D : classement général

**Question 13.**

- eq2 n’a qu’un fils (eq3, à droite) : on relie eq3 directement à eq1, à la place de eq2.

- eq5 a deux fils : on le remplace par son successeur, le minimum de son sous-arbre droit (de racine eq6), c’est-à-dire le nœud le plus à gauche de ce sous-arbre : **eq9**. eq9 étant une feuille, on la retire simplement de son ancienne place.

![](figures/26f95a99a21fe018.svg){ .tikz loading=lazy }

L’ordre infixe est conservé : eq11, eq3, eq4, eq1, eq10, eq8, eq9, eq6, eq7.

**Question 14.** L’arbre est rangé selon le temps cumulé (`temps_course`) : on descend à gauche si l’équipe cherchée est strictement plus rapide que le nœud, à droite sinon (les égalités sont à droite), et on s’arrête quand on trouve l’équipe ou quand on tombe sur un arbre vide.

```text
def rechercher(arbre, equipe):
    if arbre is None:
        return False
    if arbre.racine == equipe:
        return True
    if temps_course(equipe) < temps_course(arbre.racine):
        return rechercher(arbre.gauche, equipe)
    else:
        return rechercher(arbre.droit, equipe)
```

On peut aussi accepter une recherche dans tout l’arbre, sans utiliser l’ordre (plus simple mais plus lente, car elle peut visiter tous les nœuds) :

```text
def rechercher(arbre, equipe):
    if arbre is None:
        return False
    if arbre.racine == equipe:
        return True
    return rechercher(arbre.gauche, equipe) or rechercher(arbre.droit, equipe)
```

Sur `a_final`, les deux versions renvoient `True` pour eq1 et `False` pour eq2 et eq5.

## Corrigé — session 2024 — Métropole, jour 2

<span id="sb-2024-Metropole-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-Metropole-J2)

<span id="sb-2024-Metropole-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A – Bases de données**

**Question 1.** Non. Une clé primaire doit prendre une valeur différente pour chaque enregistrement. Or Bob peut posséder plusieurs albums d’un même artiste : la valeur de `Nom_artiste` se répéterait dans la relation CD. C’est pour cela qu’on utilise l’identifiant `id_album`.

**Question 2.** Les artistes dont le pays est la Finlande :

| Nom_artiste |
|:-----------:|
|  Nightwish  |
| The Rasmus  |

**Question 3.** Les années des albums dont l’artiste joue du Metal (Metallica, Nightwish et Iron Maiden), une ligne par album :

| Annee |
|:-----:|
| 1986  |
| 2001  |
| 1986  |

**Question 4.**

```text
UPDATE CD
SET Annee = 2000
WHERE Titre_album = 'Wishmaster';
```

(On peut aussi utiliser la condition `WHERE id_album = 4`.)

**Question 5.** Il faut joindre les trois relations : le style est dans `Artiste` et le numéro d’étagère dans `Rangement`.

```text
SELECT CD.Titre_album
FROM CD
JOIN Artiste ON CD.Nom_artiste = Artiste.Nom_artiste
JOIN Rangement ON CD.id_album = Rangement.id_album
WHERE Artiste.Style = 'Metal' AND Rangement.Numero_etagere = 1;
```

Sur les extraits donnés, cette requête ne renvoie aucun titre : les albums de l’étagère 1 sont du Rap et du Rock.

**Question 6.** Une clé étrangère doit toujours faire référence à un enregistrement existant. On ne peut donc pas supprimer un enregistrement encore référencé par une autre relation. Il faut supprimer :

1.  d’abord la ligne de `Rangement` (elle référence l’album 5 de CD) ;

2.  puis l’album dans `CD` (il référence l’artiste The Rasmus) ;

3.  enfin l’artiste dans `Artiste`, qui n’est alors plus référencé.

Requête de suppression de l’album dans la relation CD :

```text
DELETE FROM CD
WHERE id_album = 5;
```

(ou `WHERE Titre_album = ’Dead Letters’`).

**Partie B – Sécurisation**

**Question 7.** Dans un chiffrement symétrique, la **même clé** sert à chiffrer et à déchiffrer le message : l’émetteur et le destinataire doivent tous les deux connaître cette clé secrète, et personne d’autre.

**Question 8.** Dans un chiffrement asymétrique, chaque personne possède une paire de clés : une **clé publique**, connue de tous, et une **clé privée**, gardée secrète. Un message chiffré avec la clé publique ne peut être déchiffré qu’avec la clé privée correspondante (et inversement). Il n’y a donc pas de secret à partager au préalable.

**Question 9.** Le serveur chiffre la clé C avec la **clé publique de Bob** et envoie le résultat à l’ordinateur de Bob. Seul Bob possède la clé privée correspondante : il est le seul à pouvoir déchiffrer le message et récupérer C. Ensuite, le client et le serveur utilisent C pour le chiffrement symétrique de la connexion, plus rapide (c’est le principe de HTTPS/TLS).

<span id="sb-2024-Metropole-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A – Quelques outils**

**Question 1.**

```text
class Marchandise:
    def __init__(self, p: int, v: int) -> 'Marchandise':
        assert v > 0, "le volume doit être strictement positif"
        self.prix = p
        self.volume = v
```

**Question 2.** Le prix est le premier paramètre, le volume le second :

```text
m1 = Marchandise(20, 7)
```

**Question 3.**

```text
    def ratio(self) -> float:
        return self.prix / self.volume
```

(La division est possible car le volume est strictement positif, grâce à l’assertion.)

**Question 4.**

```text
def prixListe(tab: list) -> int:
    total = 0
    for marchandise in tab:
        total = total + marchandise.prix
    return total
```

**Partie B – Première approche de rangement**

**Question 5.** Volumes : $m_1$ : 20 L, $m_2$ : 70 L, $m_3$ : 40 L, $m_4$ : 50 L. Combinaisons d’au plus 100 L :

|    Combinaison     | Volume (L) | Prix (€) |
|:------------------:|:----------:|:--------:|
| aucune marchandise |     0      |    0     |
|       $m_1$        |     20     |    40    |
|       $m_2$        |     70     |   210    |
|       $m_3$        |     40     |   160    |
|       $m_4$        |     50     |    50    |
|    $m_1$, $m_2$    |     90     |   250    |
|    $m_1$, $m_3$    |     60     |   200    |
|    $m_1$, $m_4$    |     70     |    90    |
|    $m_3$, $m_4$    |     90     |   210    |

Les autres combinaisons dépassent 100 L ($m_2$ et $m_3$ : 110 L ; $m_2$ et $m_4$ : 120 L ; $m_1$, $m_3$, $m_4$ : 110 L…). Le prix maximal est obtenu avec $m_1$ et $m_2$ : **250 €** (pour 90 L).

**Question 6.** Il s’agit d’un algorithme **glouton** : à chaque étape, on fait le choix qui paraît le meilleur sur le moment (la marchandise de plus grand prix volumique qui rentre), sans revenir en arrière. L’exemple montre qu’il ne donne pas toujours la solution optimale (200 € au lieu de 250 €).

**Question 7.** Il s’agit d’un tri par insertion dans l’ordre décroissant : on décale vers la droite les marchandises de ratio plus petit que celui de `marchandise`.

```text
def tri(tab: list) -> None:
    n = len(tab)
    for i in range(1, n):
        marchandise = tab[i]
        j = i-1
        while j >= 0 and marchandise.ratio() > tab[j].ratio():
            tab[j+1] = tab[j]
            j = j - 1
        tab[j+1] = marchandise
```

Le test `j >= 0` doit être placé en premier pour ne pas accéder à `tab[-1]`.

**Question 8.** C’est le **tri par insertion** ; son coût dans le pire des cas est **quadratique**.

**Question 9.** `volume` joue le rôle du volume restant :

```text
def charge(tab: list, volume: int) -> list:
    tri(tab)
    chargement = []
    n = len(tab)
    for i in range(n):
        if tab[i].volume <= volume:
            chargement.append(tab[i])
            volume = volume - tab[i].volume
    return chargement
```

Avec les quatre marchandises et 100 L, on obtient bien $[m_3, m_1]$ pour 200 €.

**Partie C – Rangement optimisé par récursivité**

**Question 10.** Attention : dans le code, la variable `option1` correspond à l’option où l’on n’utilise pas la marchandise `i` et `option2` à celle où on l’utilise (elle commence par `[tab[i]]`) ; on complète d’après le contenu des variables.

```text
def chargeOptimale(tab: list, v_restant: int, i: int) -> list:
    if i >= len(tab):
        return []
    else:
        if tab[i].volume > v_restant:
            return chargeOptimale(tab, v_restant, i+1)
        else:
            option1 = chargeOptimale(tab, v_restant, i+1)
            option2 = [tab[i]] + chargeOptimale(tab, v_restant - tab[i].volume, i+1)
            if prixListe(option1) > prixListe(option2):
                return option1
            else:
                return option2
```

L’appel `chargeOptimale(tab, 100, 0)` renvoie $[m_2, m_1]$ (en ordre décroissant de ratio), soit 250 €, la solution optimale trouvée à la question 5.

<span id="sb-2024-Metropole-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A – Analyse des classes `Piste` et `Domaine`**

**Question 1.** Les attributs de la classe `Piste` sont :

- `nom` : chaîne de caractères (`str`) ;

- `denivele` : entier (`int`), en mètres ;

- `longueur` : nombre flottant (`float`), en kilomètres (certaines longueurs sont données sous forme d’entier, comme 3) ;

- `couleur` : chaîne de caractères (`str`) ;

- `ouverte` : booléen (`bool`).

**Question 2.**

```text
    def set_couleur(self):
        if self.denivele >= 100:
            self.couleur = 'noire'
        elif self.denivele >= 70:
            self.couleur = 'rouge'
        elif self.denivele >= 40:
            self.couleur = 'bleue'
        else:
            self.couleur = 'verte'
```

Grâce aux `elif`, chaque test n’est fait que si les précédents sont faux : par exemple, la deuxième condition revient à $70 \leqslant$ dénivelé $< 100$.

**Question 3.** **Proposition D** : `get_pistes` renvoie l’attribut `pistes`, une liste d’objets de type `Piste` (on appelle d’ailleurs `piste.set_couleur()` sur chacun de ses éléments).

**Question 4.**

```text
for piste in lievre_blanc.get_pistes():
    if piste.get_couleur() == 'verte':
        piste.ouverte = False
```

Ici, les pistes Verneys, Esseillon et Hermine sont fermées.

**Question 5.** On suit l’ordre des paramètres annoncé (`couleur` puis `lst`) :

```text
def pistes_de_couleur(couleur, lst):
    noms = []
    for piste in lst:
        if piste.get_couleur() == couleur:
            noms.append(piste.get_nom())
    return noms
```

L’appel `pistes_de_couleur(’noire’, lievre_blanc.get_pistes())` renvoie `[’Petit Bonheur’, ’Forêt’, ’Duvallon’]`. Remarque : l’exemple de l’énoncé passe les arguments dans l’ordre inverse ; il suffit alors d’écrire l’en-tête `def pistes_de_couleur(lst, couleur):`.

**Question 6.**

```text
def semi_marathon(L):
    distance = 0
    liste_pistes = lievre_blanc.get_pistes()
    for nom in L:
        for piste in liste_pistes:
            if piste.get_nom() == nom:
                distance = distance + piste.get_longueur()
    return distance > 21.1
```

Pour `entrainement2` : $1{,}8 + 10{,}1 + 3{,}4 = 15{,}3$ km, la fonction renvoie `False`. Pour `entrainement1`, la piste s’appelle `’Château enneigé’` (avec un accent) dans le programme : avec ce nom, on obtient $2{,}5 + 10{,}7 + 5{,}5 + 6{,}8 = 25{,}5$ km et `True`. Écrit sans accent comme dans l’exemple, le nom ne correspond à aucune piste et la fonction renverrait `False`.

**Partie B – Recherche par force brute**

**Question 7.**

```text
print(domaine['E']['F'])
```

Cette instruction affiche `10.1`.

**Question 8.** Les voisins de `s` sont les clés du dictionnaire `G[s]` :

```text
def voisins(G, s):
    liste = []
    for sommet in G[s]:
        liste.append(sommet)
    return liste
```

**Question 9.**

```text
def longueur_chemin(G, chemin):
    precedent = chemin[0]
    longueur = 0
    for i in range(1, len(chemin)):
        longueur = longueur + G[precedent][chemin[i]]
        precedent = chemin[i]
    return longueur
```

Pour `[’B’, ’E’, ’F’, ’H’]` : $1{,}8 + 10{,}1 + 3{,}4 = 15{,}3$.

**Question 10.** La fonction `parcours` s’appelle elle-même (ligne 7), avec un chemin plus long d’un sommet. Les appels s’arrêtent d’eux-mêmes quand tous les voisins du dernier sommet sont déjà dans le chemin (la boucle n’effectue alors aucun appel).

**Question 11.** On garde les chemins qui partent de `depart` et se terminent par `arrivee`, en n’ajoutant pas un chemin déjà présent dans le résultat.

```text
def parcours_dep_arr(G, depart, arrivee):
    liste = parcours(G, depart)
    resultat = []
    for chemin in liste:
        if chemin[0] == depart and chemin[-1] == arrivee:
            if chemin not in resultat:
                resultat.append(chemin)
    return resultat
```

Remarque : un premier appel à `parcours` ne renvoie en fait aucun doublon. Les doublons apparaissent lors des appels suivants, car la liste par défaut `lst_chemins = []` est créée une seule fois et conserve les chemins des appels précédents, y compris ceux qui partent d’un autre sommet : d’où le test `chemin[0] == depart`.

**Question 12.**

```text
def plus_court(G, depart, arrivee):
    liste_chemins = parcours_dep_arr(G, depart, arrivee)
    chemin_plus_court = liste_chemins[0]
    minimum = longueur_chemin(G, chemin_plus_court)
    for chemin in liste_chemins:
        longueur = longueur_chemin(G, chemin)
        if longueur < minimum:
            minimum = longueur
            chemin_plus_court = chemin
    return chemin_plus_court
```

`plus_court(domaine, ’D’, ’A’)` renvoie `[’D’, ’C’, ’B’, ’F’, ’G’, ’A’]`, de longueur $2{,}5 + 3 + 4{,}6 + 2{,}6 + 7{,}5 = 20{,}2$ km.

**Question 13.** Le chemin le plus court n’est pas forcément le plus rapide : en ski de fond, la vitesse dépend beaucoup du dénivelé (une montée raide se fait lentement), de la difficulté de la piste et de son état (enneigement, piste fermée…). Ici, le chemin trouvé emprunte les pistes noires Petit Bonheur et Forêt, à fort dénivelé.

Un meilleur critère serait le **temps de parcours estimé** de chaque piste, calculé à partir de sa longueur et de son dénivelé (ou de sa couleur), en ne gardant que les pistes ouvertes ; on cherche alors le chemin de durée minimale.

## Corrigé — session 2024 — Métropole (remplacement, septembre), jour 1

<span id="sb-2024-MetropoleRemplacement-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-MetropoleRemplacement-J1)

<span id="sb-2024-MetropoleRemplacement-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une chaîne de caractères, par exemple `CHAR(5)` (ou `VARCHAR(5)`, `TEXT`). Un type entier ne convient pas : il ferait perdre le zéro initial des codes postaux comme 01000 ou 06000, et on ne fait jamais de calcul sur un code postal.

**Question 2.** La requête voulue compte les numéros de téléphone différents de la table : les cinq numéros sont distincts, le résultat est **5**.

Remarque : écrit entre apostrophes, `’Telephone’` est en réalité une chaîne constante, la même pour chaque ligne ; exécutée telle quelle (SQLite), la requête renvoie donc 1. La requête correcte est `SELECT COUNT(DISTINCT Telephone) FROM Agences;`, qui renvoie 5.

**Question 3.** Une clé primaire doit identifier chaque enregistrement de façon unique. Il faudrait donc que deux agences n’aient jamais le même numéro de téléphone (et que chaque agence en ait un), et que cela reste vrai pour toutes les agences ajoutées plus tard.

**Question 4.** Relation `couple_voitures_agences`(`id` : INT, `#id_agence` : INT, `#id_voiture` : INT), où `id_agence` fait référence à `id_agence` de la table `Agences` et `id_voiture` à `id_voiture` de la table `Voitures`.

On peut aussi accepter de prendre le couple (`id_agence`, `id_voiture`), ou `id_voiture` seul si une voiture n’est que dans une agence à la fois, comme clé primaire.

**Question 5.** L’agence Deep Place a pour identifiant 5 :

```text
INSERT INTO couple_voitures_agences (id_agence, id_voiture)
VALUES (5, 2);
```

(si la clé `id` n’est pas auto-incrémentée, on la donne aussi : `INSERT INTO couple_voitures_agences VALUES (1, 5, 2);`).

**Question 6.** L’agence s’appelle « Le Carosse » dans la table, avec l’identifiant 2 :

```text
UPDATE couple_voitures_agences
SET id_agence = 2
WHERE id_voiture = 2;
```

Remarque : l’énoncé écrit « Le Carrosse » ; une requête qui chercherait ce nom dans la table `Agences` ne trouverait rien, d’où l’utilisation de l’identifiant.

**Question 7.**

```text
SELECT Voitures.type, Voitures.marque, Agences.Agence
FROM Voitures
JOIN couple_voitures_agences
  ON Voitures.id_voiture = couple_voitures_agences.id_voiture
JOIN Agences
  ON couple_voitures_agences.id_agence = Agences.id_agence;
```

**Partie B**

**Question 8.** Il faut deux insertions : la voiture dans `Voitures`, puis le couple dans `couple_voitures_agences`. Comme `id_voiture` est auto-incrémenté, la voiture qui vient d’être insérée a le plus grand identifiant : on le récupère dans la seconde requête avec la sous-requête `SELECT MAX(id_voiture) FROM Voitures` (on suppose que personne d’autre n’insère de voiture au même moment).

```text
def insert_voiture(liste_valeurs, id_agence):
    marque, modele, kilometrage, nombre_places, type_v, carburant = liste_valeurs
    requete1 = ("INSERT INTO Voitures (marque, modele, kilometrage, "
                + "nombre_places, type, carburant) VALUES ('"
                + marque + "', '" + modele + "', " + str(kilometrage) + ", "
                + str(nombre_places) + ", '" + type_v + "', '" + carburant + "')")
    if not execute_requete_insert(requete1):
        return False
    requete2 = ("INSERT INTO couple_voitures_agences (id_agence, id_voiture) "
                + "VALUES (" + str(id_agence) + ", "
                + "(SELECT MAX(id_voiture) FROM Voitures))")
    return execute_requete_insert(requete2)
```

Avec l’exemple de l’énoncé, la Fiat reçoit l’identifiant 11 et le couple (3, 11) est enregistré ; la fonction renvoie `True`.

**Question 9.**

- `liste_valeurs` doit contenir exactement six valeurs, dans l’ordre des attributs de `Voitures` (sans `id_voiture`) : `marque`, `modele`, `type` et `carburant` des chaînes de caractères (sans apostrophe, qui casserait la requête), `kilometrage` un entier positif ou nul et `nombre_places` un entier strictement positif ;

- `id_agence` doit être un entier qui est l’identifiant d’une agence existant dans la table `Agences` (contrainte de clé étrangère).

<span id="sb-2024-MetropoleRemplacement-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** P2 est dans le même réseau local L1 que P1, relié à l’interface 1 de R1 (192.168.1.1/24) : son adresse est de la forme 192.168.1.$x$. Par exemple **192.168.1.11**. Il faut éviter 192.168.1.0 (adresse du réseau), 192.168.1.255 (adresse de diffusion), 192.168.1.1 (routeur R1) et 192.168.1.10 (P1).

**Question 2.** L2 est relié à l’interface 3 de R9, d’adresse 192.168.18.1/24 : l’adresse du réseau L2 est **192.168.18.0/24**. Avec 8 bits pour la partie hôte, il y a $2^8 = 256$ adresses, moins l’adresse du réseau (192.168.18.0) et celle de diffusion (192.168.18.255), soit 254 adresses de machines. L’une est déjà prise par le routeur R9 (192.168.18.1) : il reste **253** adresses possibles pour P3 et P4.

**Partie B**

**Question 3.**

```text
G = {
    'R1': ['R2', 'R3', 'R4', 'R6'],
    'R2': ['R1', 'R3', 'R5'],
    'R3': ['R1', 'R2', 'R5', 'R6'],
    'R4': ['R1', 'R6'],
    'R5': ['R2', 'R3', 'R6', 'R7'],
    'R6': ['R1', 'R3', 'R4', 'R5', 'R7', 'R8'],
    'R7': ['R5', 'R6', 'R8', 'R9'],
    'R8': ['R6', 'R7', 'R9'],
    'R9': ['R7', 'R8']
}
```

**Question 4.** Avec RIP, on cherche pour chaque destination le chemin qui a le moins de sauts.

| Destination | Suivant | Nombre de sauts |
|:------------|:--------|:----------------|
| R2          | R2      | 1               |
| R3          | R3      | 1               |
| R4          | R4      | 1               |
| R5          | R2      | 2               |
| R6          | R6      | 1               |
| R7          | R6      | 2               |
| R8          | R6      | 2               |
| R9          | R6      | 3               |

Pour R5, les suivants R3 ou R6 conviennent aussi (2 sauts dans les trois cas).

**Question 5.** Par exemple P1 $\to$ S1 $\to$ R1 $\to$ R6 $\to$ R7 $\to$ R9 $\to$ S2 $\to$ P3 (le chemin par R1 $\to$ R6 $\to$ R8 $\to$ R9 convient aussi). Entre les routeurs, le paquet fait **3 sauts** (R1$\to$R6, R6$\to$R7, R7$\to$R9), ce qui est le minimum, conformément à la ligne R9 de la table de R1.

**Question 6.** Ligne $i$, colonne $j$ : 1 s’il y a une liaison entre R$(i+1)$ et R$(j+1)$, 0 sinon.

```text
M = [[0, 1, 1, 1, 0, 1, 0, 0, 0],
     [1, 0, 1, 0, 1, 0, 0, 0, 0],
     [1, 1, 0, 0, 1, 1, 0, 0, 0],
     [1, 0, 0, 0, 0, 1, 0, 0, 0],
     [0, 1, 1, 0, 0, 1, 1, 0, 0],
     [1, 0, 1, 1, 1, 0, 1, 1, 0],
     [0, 0, 0, 0, 1, 1, 0, 1, 1],
     [0, 0, 0, 0, 0, 1, 1, 0, 1],
     [0, 0, 0, 0, 0, 0, 1, 1, 0]]
```

**Question 7.** Le degré d’un sommet est la somme des coefficients de sa ligne.

```text
def degre(MATRICE):
    d = []
    for ligne in MATRICE:
        cpt = 0
        for valeur in ligne:
            cpt = cpt + valeur
        d.append(cpt)
    return d
```

**Question 8.** `degre(M)` renvoie `[4, 3, 4, 2, 4, 6, 4, 3, 2]`.

(La somme vaut 32, soit deux fois le nombre d’arêtes, 16.)

**Question 9.** Seuls deux sommets ont un degré impair : R2 et R8 (degré 3). Le graphe étant connexe, il admet une chaîne eulérienne : le robot peut parcourir chaque fibre optique une et une seule fois. Il doit partir de R2 et finir en R8 (ou l’inverse).

**Partie C**

**Question 10.** Coût des liaisons : 100 Mb/s $= 10^8$ bit/s donne $C = 1$ ; 50 Mb/s donne $C = \dfrac{10^8}{5\times 10^7} = 2$ ; 10 Mb/s donne $C = 10$.

Le chemin de coût minimal de R1 à R9 est R1 $\to$ R2 $\to$ R5 $\to$ R6 $\to$ R7 $\to$ R9, de coût $1 + 1 + 1 + 1 + 2 = \mathbf{6}$. Le paquet suit donc la route P1 $\to$ S1 $\to$ R1 $\to$ R2 $\to$ R5 $\to$ R6 $\to$ R7 $\to$ R9 $\to$ S2 $\to$ P3.

Les autres chemins coûtent plus : par exemple R1-R3-R5-R6-R7-R9 ou R1-R4-R6-R7-R9 coûtent 7, et tout chemin par une liaison à 10 Mb/s coûte au moins 10.

<span id="sb-2024-MetropoleRemplacement-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.**

| Étage | Écriture *Maya* | Valeur du “chiffre” de l’étage | Valeur dans la conversion |
|:--:|:--:|:---|:---|
| 3 | ![](img/sb_2024_MetropoleRemplacement_J1_annexe_etage3.png){ .photo loading=lazy style="height:33px" } | $1\times 5 + 3\times 1 = 8$ | $8\times 20^2 = 3200$ |
| 2 | ![](img/sb_2024_MetropoleRemplacement_J1_annexe_etage2.png){ .photo loading=lazy style="height:42px" } | $2\times 5 + 1\times 1 = 11$ | $11\times 20^1 = 220$ |
| 1 | ![](img/sb_2024_MetropoleRemplacement_J1_annexe_etage1.png){ .photo loading=lazy style="height:35px" } | $3\times 5 = 15$ | $15\times 20^0 = 15$ |

**Question 2.** En additionnant les valeurs des trois étages : $8\times 20^2 + 11\times 20 + 15 = 3200 + 220 + 15 = 3435$.

Inversement, $3435 = 171\times 20 + 15$, puis $171 = 8\times 20 + 11$ et $8 = 0\times 20 + 8$ : les chiffres en base 20 sont 15 (trois traits), 11 (deux traits et un point) et 8 (un trait et trois points), du bas vers le haut, ce qui est bien la figure 2.

**Question 3.** L’étage du bas est empilé en premier :

```text
M = Maya()
M.ajouter([0, 0, 3])
M.ajouter([0, 1, 2])
M.ajouter([0, 3, 1])
```

**Question 4.**

```text
    def nbEtages(self):
        """ renvoie le nombre de chiffres de la pile """
        return len(self.nombre)
```

**Question 5.** La coquille vaut 0, chaque point 1 et chaque trait 5. (On lit la modélisation avec `c = 1` quand il y a une coquille, comme dans les exemples.)

```text
def valeurChiffre(L):
    return L[1] + 5 * L[2]
```

On obtient bien `valeurChiffre([0, 2, 3])` $= 2 + 15 = 17$ et `valeurChiffre([1, 0, 0])` $= 0$.

**Question 6.** Le sommet de la pile est l’étage le plus haut, de poids $20^{n-1}$ s’il y a $n$ étages ; on dépile en divisant le poids par 20 à chaque étage.

```text
    def MayaToDec(self):
        coeff = 20**(self.nbEtages() - 1)
        ch_Dec = 0
        while not self.estVide():
            ch_Maya = self.retirer()
            ch_Dec = ch_Dec + (valeurChiffre(ch_Maya)) * coeff
            coeff = coeff // 20
        return ch_Dec
```

Remarque : cette méthode vide la pile de l’objet (après l’appel, `M.nombre` vaut `[]`).

**Question 7.** Pour $n$ non nul, il y a $n // 5$ traits et $n \% 5$ points ; pour 0, une coquille.

```text
def decompChiffre(n):
    if n == 0:
        return [1, 0, 0]
    return [0, n % 5, n // 5]
```

Exemples : $17 = 3\times 5 + 2$ donne `[0, 2, 3]`, et 0 donne `[1, 0, 0]`.

**Question 8.** La liste renvoyée par `DecToVige` commence par le chiffre des unités, qui doit être en bas de la pile : on l’empile en premier.

```text
def DecToMaya(n):
    M = Maya()
    for a in DecToVige(n):
        M.ajouter(decompChiffre(a))
    return M
```

Avec `DecToVige(3435)` $=$ `[15, 11, 8]`, on obtient bien `[[0, 0, 3], [0, 1, 2], [0, 3, 1]]`.

**Question 9.** Multiplier par 20 revient à décaler tous les chiffres d’un étage vers le haut et à mettre un zéro (une coquille) en bas, comme on ajoute un 0 à droite en base 10.

```text
    def multiplie(self):
        resultat = Maya()
        resultat.ajouter([1, 0, 0])
        for chiffre in self.nombre:
            resultat.ajouter(chiffre)
        return resultat
```

L’objet de départ n’est pas modifié. (Pour le nombre 0, il faudrait renvoyer 0 lui-même plutôt que deux coquilles.)

**Question 10.** On suppose corrigées les deux erreurs de syntaxe signalées (indentation des lignes 4 à 7, et `p + t == 0` à la ligne 13).

- `mystere([0, 1, 1], [0, 3, 1], 0)` : $p = 4 \% 5 = 4$ et la retenue reste 0 ; $t = 2 \% 4 = 2$, retenue 0 ; pas de coquille. Résultat : `([0, 4, 2], 0)` (on a bien $6 + 8 = 14$).

- `mystere([0, 1, 1], [0, 4, 2], 0)` : $1 + 4 = 5$ donc $p = 0$ et retenue 1 ; $1 + 2 + 1 = 4$ donc $t = 0$ et retenue 1 ; $p + t = 0$ avec une retenue, d’où une coquille. Résultat : `([1, 0, 0], 1)` (on a bien $6 + 14 = 20$ : chiffre 0 et retenue 1).

La fonction additionne deux chiffres *Maya* et une retenue : 5 points donnent un trait, 4 traits donnent une retenue de 20 pour l’étage supérieur.

**Question 11.** On additionne les étages du bas vers le haut en propageant la retenue avec `mystere`. S’il reste une retenue à la fin, on ajoute un étage contenant un point.

```text
    def somme(self, maya2):
        if self.nbEtages() == maya2.nbEtages():
            resultat = Maya()
            ret = 0
            for i in range(self.nbEtages()):
                chiffre, ret = mystere(self.nombre[i], maya2.nombre[i], ret)
                resultat.ajouter(chiffre)
            if ret == 1:
                resultat.ajouter([0, 1, 0])
            return resultat
```

Remarque : la dernière condition de `mystere` est fausse dans certains cas : par exemple $1 + 0$ donne `[1, 1, 0]` (coquille et point) et $0 + 0$ donne `[0, 0, 0]` (sans coquille). Pour que `somme` soit toujours juste, on remplace cette condition par `if p + t == 0:` (le chiffre obtenu est nul exactement quand il n’y a ni point ni trait).

## Corrigé — session 2024 — Métropole (remplacement), jour 2

<span id="sb-2024-MetropoleRemplacement-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2024-MetropoleRemplacement-J2)

<span id="sb-2024-MetropoleRemplacement-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : boucle `while`**

**Question 1.** `i` prend successivement les valeurs 7, 8, 9, 10. Quand `i` vaut 10, la condition `i != 10` est fausse, la boucle s’arrête : `f1(7)` termine (et renvoie 10).

**Question 2.** Oui : `i` vaut $-2, -1, 0, \ldots, 10$ ; après 12 tours de boucle, `i` vaut 10 et la boucle s’arrête. `f1(-2)` renvoie **10**.

**Question 3.** `i` prend les valeurs 12, 13, 14, 15, 16… `i` augmente à chaque tour et est déjà plus grand que 10 : il ne vaudra jamais 10. L’appel `f1(12)` ne termine pas.

**Question 4.** `i` augmente de 1 à chaque tour en partant de $n$ : il atteint 10 si et seulement si $n \leqslant 10$. L’appel `f1(n)` termine pour tous les entiers $n \leqslant 10$ (et renvoie alors 10).

**Partie B : fonction récursive**

**Question 5.** Oui : $\texttt{f2(4)} = 4 + \texttt{f2(2)} = 4 + 2 + \texttt{f2(0)} = 4 + 2 + 0$. `f2(4)` renvoie **6**.

**Question 6.** Non : `f2(5)` appelle `f2(3)`, qui appelle `f2(1)`, puis `f2(-1)`, `f2(-3)`… L’argument diminue de 2 à chaque appel en restant impair : il ne vaut jamais 0, le cas de base n’est jamais atteint et les appels récursifs ne s’arrêtent pas. (En pratique, Python s’arrête avec une erreur `RecursionError`, lorsque la pile d’appels est pleine.)

**Question 7.** En partant d’un entier naturel $n$, on passe par $n-2$, $n-4$… : on atteint 0 si et seulement si $n$ est pair. `f2(n)` termine exactement pour les entiers naturels **pairs**.

**Question 8.** Une fonction qui s’appelle elle-même sans jamais atteindre de cas de base :

```text
def infini(n):
    return infini(n)
```

**Partie C : le problème de l’arrêt**

**Question 9.** Si `arret(code_paradoxe, code_paradoxe)` renvoie `True`, la prochaine instruction est `infini(42)` (ligne 3). Cet appel ne termine pas, donc `paradoxe(code_paradoxe)` **ne termine pas**. Or `arret` avait répondu `True`, c’est-à-dire « l’appel termine » : sa réponse est fausse.

**Question 10.** Si `arret(code_paradoxe, code_paradoxe)` renvoie `False`, la prochaine instruction est `return 0` (ligne 5). L’appel `paradoxe(code_paradoxe)` renvoie 0 : il **termine**. Or `arret` avait répondu `False`, c’est-à-dire « l’appel ne termine pas » : là encore sa réponse est fausse.

**Question 11.** `arret(code_paradoxe, code_paradoxe)` doit renvoyer `True` ou `False`, et dans les deux cas la réponse est contredite par le comportement réel de `paradoxe(code_paradoxe)`. Il est donc impossible qu’une fonction `arret` donne toujours la bonne réponse : elle ne peut pas exister. C’est le raisonnement par l’absurde de Turing (1936) : le problème de l’arrêt est **indécidable**.

<span id="sb-2024-MetropoleRemplacement-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Chaque pile est dessinée avec son sommet en haut.

**Fin de l’étape 1** : on a dépilé 1, 2, 3 de `jeu` et empilé dans `moitie1`.  
![](figures/c46ce2b748a8bf27.svg){ .tikz loading=lazy }

**Fin de l’étape 2** : on a dépilé 4, 5, 6 et empilé dans `moitie2`.  
![](figures/dc513206b465f09a.svg){ .tikz loading=lazy }

**Fin de l’étape 3** : on a empilé dans `jeu`, dans l’ordre, 3, 6, 2, 5, 1, 4.  
![](figures/84b614be0fc99167.svg){ .tikz loading=lazy }

**Question 2.** Le sommet doit être 1 et le bas $n$ : on empile d’abord $n$, puis $n-1$, …, jusqu’à 1.

```text
def produire_jeu(n):
    resultat = Pile()
    for i in range(n, 0, -1):
        resultat.empile(i)
    return resultat
```

(On peut aussi écrire `for i in range(n):` et `resultat.empile(n - i)`.)

**Question 3.** En numérotant les lignes à partir de `def` (ligne 1) :

- ligne 3 : il manque les parenthèses pour créer la pile : `m2 = Pile()` ;

- ligne 4 : chaque moitié contient $n/2$ cartes : `for i in range(n // 2):` ;

- ligne 6 : de même, `for i in range(n // 2):` (sinon on dépilerait une pile vide).

```text
def scinder_jeu(p, n):
    m1 = Pile()
    m2 = Pile()
    for i in range(n // 2):
        m1.empile(p.depile())
    for i in range(n // 2):
        m2.empile(p.depile())
    return m1, m2
```

**Question 4.** Les deux moitiés ont la même taille : à chaque tour on prend un élément de `m1` puis un de `m2`.

```text
def recombiner(m1, m2):
    jeu = Pile()
    while not m1.est_vide():
        jeu.empile(m1.depile())
        jeu.empile(m2.depile())
    return jeu
```

**Question 5.**

```text
def faro(p, n):
    m1, m2 = scinder_jeu(p, n)
    return recombiner(m1, m2)
```

Avec le jeu de 6 cartes, on obtient bien la pile de sommet 4, puis 1, 5, 2, 6, 3.

**Question 6.**

```text
# piles différentes mais de même taille
p3 = Pile()
p3.empile(1)
p3.empile(2)
p4 = Pile()
p4.empile(2)
p4.empile(1)
assert not identiques(p3, p4)
# piles identiques
p5 = Pile()
p5.empile(1)
p5.empile(2)
assert identiques(p3, p5)
assert identiques(Pile(), Pile())
```

`p3` et `p4` contiennent les mêmes éléments dans un ordre différent ; `p3` et `p5` sont identiques (le dernier test vérifie aussi le cas de deux piles vides).

**Question 7.** On applique le mélange jusqu’à retrouver le jeu initial, en comptant les mélanges (au moins un). Comme `identiques` ne modifie pas les piles, on peut garder une pile `initial` pour la comparaison.

```text
def ordre_faro(n):
    initial = produire_jeu(n)
    jeu = faro(produire_jeu(n), n)
    nb = 1
    while not identiques(jeu, initial):
        jeu = faro(jeu, n)
        nb = nb + 1
    return nb
```

Par exemple, `ordre_faro(6)` renvoie 3 et `ordre_faro(52)` renvoie 52 avec ce mélange.

<span id="sb-2024-MetropoleRemplacement-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Configuration réseau dans la DMZ**

**Question 1.** Une adresse IPv4 est composée de **4 octets** (32 bits).

**Question 2.** Avec le masque 255.255.255.0, les adresses attribuables vont de 172.16.0.1 à 172.16.0.254 (172.16.0.0 est l’adresse du réseau, 172.16.0.255 celle de diffusion).

- `Serveur_web` : `172.16.0.1` ;

- `Serveur_BDD` : `172.16.0.2`.

**Question 3.** La commande `ping` envoie un message (requête ICMP « echo ») à une adresse IP et attend la réponse : elle permet de tester si une machine est joignable depuis le poste, c’est-à-dire si la liaison réseau entre les deux fonctionne (et de mesurer le temps d’aller-retour).

**Question 4.** `PC_A1` communique avec `PC_A2` (même réseau 192.168.1.0/24) mais pas avec sa passerelle. En effet, la passerelle par défaut 192.168.0.254 n’appartient pas au réseau 192.168.1.0/24 du poste : le poste ne peut pas la joindre directement, et ne peut donc envoyer aucun paquet hors de son réseau local. La passerelle doit être l’interface du routeur A située dans le réseau du bâtiment A : il faut configurer la passerelle par défaut **192.168.1.254**.

**Partie B : Routage**

**Question 5.** Le serveur d’impression est dans le réseau 192.168.2.0, relié au routeur D. On suit les tables : A envoie vers 10.0.0.2 (B), B vers 10.0.2.1 (C), C vers 10.0.3.2 (D), et D est directement relié au réseau 192.168.2.0.

`PC_A1 -> A -> B -> C -> D -> Serveur_impression`

**Question 6.** Les tables sont statiques : elles ne changent pas quand la liaison est coupée. Les paquets suivent `PC_A1 -> A -> B -> C`, puis C les envoie toujours vers 10.0.3.2 (D) par la liaison coupée : ils sont perdus et **n’arrivent pas** à destination, alors qu’il existait un autre chemin par E.

**Question 7.** La métrique est le nombre de routeurs à traverser après C pour atteindre un routeur directement relié au réseau de destination (comme pour les lignes déjà remplies).

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur <code>C</code></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Destination</td>
<td style="text-align: left;">Prochain saut</td>
<td style="text-align: left;">Métrique</td>
</tr>
<tr>
<td style="text-align: left;">172.16.0.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">192.168.0.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">192.168.1.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">192.168.2.0</td>
<td style="text-align: left;">10.0.3.2</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">192.168.3.0</td>
<td style="text-align: left;">10.0.4.2</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">10.0.0.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">10.0.1.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">10.0.2.0</td>
<td style="text-align: left;"><span class="math inline">−</span></td>
<td style="text-align: left;"><span class="math inline">−</span></td>
</tr>
<tr>
<td style="text-align: left;">10.0.3.0</td>
<td style="text-align: left;"><span class="math inline">−</span></td>
<td style="text-align: left;"><span class="math inline">−</span></td>
</tr>
<tr>
<td style="text-align: left;">10.0.4.0</td>
<td style="text-align: left;"><span class="math inline">−</span></td>
<td style="text-align: left;"><span class="math inline">−</span></td>
</tr>
<tr>
<td style="text-align: left;">10.0.5.0</td>
<td style="text-align: left;">10.0.3.2</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;">0.0.0.0</td>
<td style="text-align: left;">10.0.2.2</td>
<td style="text-align: left;">2</td>
</tr>
</tbody>
</table>

Pour 10.0.5.0 (liaison D–E), D et E y sont tous deux reliés : le prochain saut 10.0.4.2 (E), avec la même métrique 1, est aussi correct.

**Question 8.** Le chemin qui traverse le moins de routeurs est le même que précédemment : `PC_A1 -> A -> B -> C -> D -> Serveur_impression`.

**Question 9.** RIP ne tient compte que du nombre de routeurs traversés, pas du débit des liaisons. Or la liaison C–D n’a qu’un débit de 10 Mb/s, alors que le détour C–E–D utilise deux liaisons à 1 Gb/s, cent fois plus rapides. De même, la liaison A–B n’est qu’à 100 Mb/s, alors que le passage par `Routeur_intranet` (1 Gb/s puis 10 Gb/s) est plus rapide. Un protocole qui tient compte de la bande passante (comme OSPF) choisirait plutôt `A -> Routeur_intranet -> B -> C -> E -> D`.

**Question 10.** Le réseau 10.0.3.0 n’est plus accessible directement depuis C, et la route vers 192.168.2.0 passe désormais par E. La ligne modifiée devient :

| 192.168.2.0 | 10.0.4.2 |  2  |
|:-----------:|:--------:|:---:|

(Si C passait par D pour 10.0.5.0, cette ligne devient aussi 10.0.4.2 avec la métrique 1.)

Nouveau chemin : `PC_A1 -> A -> B -> C -> E -> D -> Serveur_impression`.

**Partie C : Exploitation de la base de données**

**Question 11.**

```text
SELECT titre_parution FROM parution;
```

(On peut ajouter `DISTINCT` pour n’avoir chaque titre qu’une fois.)

**Question 12.** Cette requête renvoie, pour chaque page mise en forme en police Arial de taille 12, le numéro de la parution à laquelle elle appartient et son numéro de page, le tout trié par numéro de parution croissant.

**Question 13.**

```text
SELECT num_image, titre_image, poids
FROM image
WHERE poids > 1000;
```

**Question 14.** Cette requête renvoie les numéros des parutions qui comportent (sur au moins une de leurs pages) une image dont le titre contient « Appolo ». Un même numéro peut apparaître plusieurs fois s’il y a plusieurs images de ce type.

Remarque : écrite telle quelle, la requête est refusée par le SGBD, car `num_parution` existe dans les tables `parution` et `page` (nom ambigu). Il faut écrire `SELECT parution.num_parution` (ou `SELECT DISTINCT parution.num_parution`).

**Question 15.** Elle ajoute à la table `image` une image de numéro 2923, intitulée « Volcans du massif central », avec un descriptif vide, de 400 sur 400 et d’un poids de 1430 ko. Si une image de numéro 2923 existait déjà, l’insertion serait refusée (clé primaire en double).

**Question 16.** L’apostrophe de « d’attraction » est doublée à l’intérieur de la chaîne SQL :

```text
INSERT INTO texte
VALUES (2754, 'Vulcania', 'Parc d''attraction', 250);
```

**Question 17.** Le texte numéro 2034 est supprimé de la table `texte`. Comme aucune ligne de `comporte_texte` ne le référence, la contrainte de clé étrangère est respectée et la suppression est acceptée (si une page le référençait, la suppression serait refusée).

**Question 18.**

```text
DELETE FROM comporte_texte WHERE num_texte = 2034;
```

## Corrigé — session 2025 — Amérique du Nord, jour 1

<span id="sb-2025-AmeriqueNord-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-AmeriqueNord-J1)

<span id="sb-2025-AmeriqueNord-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Oui. On suit les réponses : « Feuilles simples ? » non, « Disposées de façon alternée ? » oui, « Bord denté ? » oui. On arrive à la feuille **Sorbier**.

**Question 2.** Non. On suit : « Feuilles simples ? » oui, « Disposées de façon alternée ? » oui, « Insérées en hélice ? » oui, « En forme d’ovale ? » non : on arrive à une feuille vide. Aucun végétal connu de l’arbre ne présente ces caractéristiques.

**Question 3.** On construit l’arbre à partir des feuilles, en écrivant les questions exactement comme les clés de `folia_sorbier` :

```text
arbre_2 = Noeud('Simples ?',
                Feuille_resultat([]),
                Noeud('Alternées ?',
                      Noeud('Bord denté ?',
                            Feuille_resultat(['Sorbier']),
                            Feuille_resultat(['Robinier', 'Noyer'])),
                      Feuille_resultat([])))
```

**Question 4.**

```text
    def est_resultat(self):        # dans la classe Noeud
        return False
```

**Question 5.**

```text
    def est_resultat(self):        # dans la classe Feuille_resultat
        return True
```

**Question 6.** Une feuille permet d’identifier les végétaux de sa liste :

```text
    def nb_vegetaux(self):         # dans la classe Feuille_resultat
        return len(self.vegetaux)
```

**Question 7.** Les végétaux identifiables à partir d’un nœud sont ceux de ses deux sous-arbres :

```text
    def nb_vegetaux(self):         # dans la classe Noeud
        return self.sioui.nb_vegetaux() + self.sinon.nb_vegetaux()
```

Par exemple, `arbre_2.nb_vegetaux()` renvoie 3 (sorbier, robinier, noyer).

**Question 8.**

```text
    def liste_questions(self):     # dans la classe Feuille_resultat
        return []
```

**Question 9.** La question du nœud, suivie des questions de ses deux sous-arbres :

```text
    def liste_questions(self):     # dans la classe Noeud
        return ([self.question] + self.sioui.liste_questions()
                + self.sinon.liste_questions())
```

`arbre_2.liste_questions()` renvoie `[’Simples ?’, ’Alternées ?’, ’Bord denté ?’]`.

**Question 10.** On vérifie que chaque question de l’arbre est une clé du dictionnaire :

```text
def est_bien_renseigne(dico_vegetal, arbre):
    for question in arbre.liste_questions():
        if not (question in dico_vegetal):
            return False
    return True
```

`est_bien_renseigne(folia_sorbier, arbre_2)` renvoie `True`.

**Question 11.** On garde l’ordre des paramètres annoncé (`dico_vegetal`, puis `arbre`) : l’exemple s’écrit donc `identifier_vegetaux(folia_sorbier, arbre_2)`. On descend dans l’arbre en suivant les réponses du dictionnaire jusqu’à une feuille :

```text
def identifier_vegetaux(dico_vegetal, arbre):
    if arbre.est_resultat():
        return arbre.vegetaux
    if dico_vegetal[arbre.question]:
        return identifier_vegetaux(dico_vegetal, arbre.sioui)
    else:
        return identifier_vegetaux(dico_vegetal, arbre.sinon)
```

`identifier_vegetaux(folia_sorbier, arbre_2)` renvoie `[’Sorbier’]`. On peut aussi accepter l’ordre de l’exemple (`arbre`, puis `dico_vegetal`), à condition de l’utiliser aussi dans les appels récursifs.

<span id="sb-2025-AmeriqueNord-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.**

```text
    def passer_transit(self):      # dans la classe Colis
        self.etat = 'transit'
```

**Question 2.**

```text
def ajouter_colis(liste, colis):
    if colis.poids <= 25:
        liste.append(colis)
    else:
        print('Dépassement du poids maximal autorisé')
```

**Question 3.**

```text
def nb_colis(liste):
    return len(liste)
```

Avec `liste_colis` contenant `colisA` et `colisB`, on obtient 2.

**Question 4.**

```text
def poids_total(liste):
    total = 0
    for c in liste :
        total = total + c.poids
    return total
```

Pour `liste_colis`, on obtient $5{,}0 + 10{,}25 = 15{,}25$.

**Question 5.**

```text
def liste_colis_etat(liste, statut):
    resultat = []
    for c in liste:
        if c.etat == statut:
            resultat.append(c)
    return resultat
```

**Question 6.** C’est un **tri par sélection** : à chaque tour, on cherche le colis le plus lourd parmi ceux qui restent et on le place en position `i`. Son coût dans le pire des cas est **quadratique**, en $O(n^2)$ (il fait $(n-1) + (n-2) + \dots + 1 = \frac{n(n-1)}{2}$ comparaisons).

**Question 7.** Par exemple le **tri fusion**, de coût $O(n \log n)$ dans le pire des cas. On peut aussi citer le tri par insertion, de coût $O(n^2)$ dans le pire des cas.

**Question 8.**

```text
def chargement_glouton(liste, rang, capacite):
    if rang == len(liste):
        return []
    elif liste[rang].poids <= capacite:
        return [liste[rang]] + chargement_glouton(liste, rang + 1,
                                                  capacite - liste[rang].poids)
    else:
        return chargement_glouton(liste, rang + 1, capacite)
```

Le premier appel est `chargement_glouton(liste, 0, capacite)`. Si le colis de rang `rang` rentre, on le charge et la capacité restante diminue de son poids ; sinon, on le laisse et on passe au suivant.

**Question 9.** Chaque appel récursif augmente `rang` de 1 : pour une liste de $n$ colis, il y a $n + 1$ appels imbriqués. Python limite la profondeur de la pile d’appels (environ 1 000 appels par défaut) : si la liste contient trop de colis, cette limite est dépassée et on obtient l’erreur `RecursionError`.

**Question 10.** Comme le signale l’énoncé, on parcourt **tous** les colis et on ajoute chaque colis qui rentre encore dans le camion (sans s’arrêter au premier colis trop lourd), comme le fait la version récursive :

```text
def chargement_glouton2(liste, capacite):
    colis_a_charger = []
    charge = 0
    for c in liste:
        if charge + c.poids <= capacite:
            colis_a_charger.append(c)
            charge = charge + c.poids
    return colis_a_charger
```

Par exemple, avec une capacité de 10 kg et des colis de 8, 5 et 2 kg, on charge 8 et 2 kg, comme `chargement_glouton`. Ce résultat ne maximise pas toujours le poids chargé : avec des colis de 6, 5 et 5 kg, le glouton ne charge que 6 kg alors que 10 kg étaient possibles.

<span id="sb-2025-AmeriqueNord-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : base de données**

**Question 1.** L’attribut `annee` contient des années (nombres entiers) : il est de type `INT`.

**Question 2.** L’association accueille des enfants de 0 à 18 ans : on peut imposer que l’année de naissance soit comprise entre l’année en cours moins 18 et l’année en cours (par exemple entre 2007 et 2025 pour l’année 2025). Cela évite des saisies absurdes comme 1012 ou 2112.

**Question 3.** L’attribut `num_parent` : c’est une clé étrangère qui fait référence à l’attribut `tel` de la table **parent** (sa valeur doit être le téléphone d’un parent existant).

**Question 4.** On choisit `tel` comme clé primaire de la table **parent**. Un numéro de téléphone identifie un seul parent, alors que plusieurs parents peuvent avoir le même nom ou le même code postal. C’est d’ailleurs l’attribut vers lequel pointe la clé étrangère `num_parent`.

**Question 5.** Le téléphone erroné `33600782812` est utilisé comme valeur de `num_parent` par au moins un enfant. Si on modifie la clé primaire `tel` dans la table **parent**, ces lignes de la table **enfant** feraient référence à un parent qui n’existe plus : la contrainte de référence (intégrité référentielle) serait violée, d’où l’erreur.

**Question 6.**

```text
INSERT INTO parent VALUES ('Bauges', 33619782812, 73340);
UPDATE enfant SET num_parent = 33619782812 WHERE num_parent = 33600782812;
DELETE FROM parent WHERE tel = 33600782812;
```

On crée d’abord le parent avec le bon numéro, puis on rattache ses enfants à ce numéro ; l’ancien parent n’est alors plus référencé et peut être supprimé.

**Question 7.** Les enfants nés avant 2014, par année croissante :

|  prenom  |
|:--------:|
| Nakamura |
|   Hawa   |
|   Kian   |
|  Adrien  |

Hawa et Kian étant nés tous les deux en 2012, l’ordre entre ces deux lignes peut être inversé.

**Question 8.**

```text
SELECT prenom
FROM enfant
WHERE num_parent = 3619861122
ORDER BY prenom;
```

Tous les autres numéros du sujet ont 11 chiffres et commencent par 336 : le numéro `3619861122` est sans doute mal recopié (pour `33619861122`) ; la requête s’écrit de la même façon avec le bon numéro.

**Question 9.**

```text
SELECT enfant.id, enfant.prenom
FROM enfant
JOIN parent ON enfant.num_parent = parent.tel
WHERE parent.codep = 38520;
```

**Partie B : graphes et algorithmique**

**Question 10.** La mésentente est une relation symétrique : si un enfant A ne peut pas sortir avec un enfant B, alors B ne peut pas sortir avec A. Une arête sans sens suffit donc à la représenter.

**Question 11.**

![](figures/2b65a2917309332c.svg){ .tikz loading=lazy }

**Question 12.** Le degré d’un sommet est le nombre de ses voisins :

```text
def degre(g, s):
    return len(g[s])
```

Par exemple, `degre(g1, ’Octavie’)` renvoie 3.

**Question 13.** On décale vers la droite les sommets de degré plus petit que celui du sommet courant, puis on place ce dernier dans la case libérée :

```text
        while j >= 0 and degre(g, sommets[j]) < degre(g, sommet_courant):
            sommets[j + 1] = sommets[j]
            j = j - 1
        sommets[j + 1] = sommet_courant
```

Pour `g1`, on obtient `[’Octavie’, ’Virgile’, ’Elise’, ’Pierre’, ’Raphael’, ’Sixtine’]` (degrés 3, 3, 2, 2, 2, 0).

**Question 14.** C’est un **tri par insertion**. Dans le pire des cas (sommets rangés par degré croissant), chaque sommet est comparé à tous ceux qui le précèdent : $1 + 2 + \dots + (n-1) = \frac{n(n-1)}{2}$ comparaisons. Le coût est **quadratique**, en $n^2$.

**Question 15.** Octavie, Elise et Virgile sont deux à deux voisins : il leur faut trois couleurs différentes. On peut prendre Octavie : 0, Elise : 1, Virgile : 2 ; puis Pierre (voisin d’Octavie) : 1, Raphael (voisin de Pierre et de Virgile) : 0, et Sixtine (sans voisin) : 0.

![](figures/131f83be2704258b.svg){ .tikz loading=lazy }

Aucune arête ne relie deux sommets de même couleur (vérifié par programme). D’autres colorations à trois couleurs conviennent.

**Question 16.**

```text
def colorer_graphe(g, dc):
    # Pré-condition : les clés de dc sont les sommets
    # de g, et les valeurs de dc sont toutes à -1
    for s in dc:
        couleur = plus_petite_couleur_hors_voisins(g, dc, s)
        dc[s] = couleur
```

Les voisins pas encore colorés ont la valeur $-1$, qui n’est jamais une couleur choisie : ils ne gênent pas.

**Question 17.** On initialise le dictionnaire, puis on colore dans l’ordre des degrés décroissants :

```text
def welsh_powell(g):
    # initialisation à -1 pour tous les sommets dans le dictionnaire dc
    dc = {}
    for s in g:
        dc[s] = -1
    # coloration en suivant l'approche de Welsh-Powell
    for s in sommets_tries(g):
        couleur = plus_petite_couleur_hors_voisins(g, dc, s)
        dc[s] = couleur
    return dc
```

Pour `g1`, on obtient une coloration à trois couleurs : Octavie : 0, Virgile : 1, Elise : 2, Pierre : 1, Raphael : 0, Sixtine : 0.

## Corrigé — session 2025 — Amérique du Nord, jour 2

<span id="sb-2025-AmeriqueNord-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-AmeriqueNord-J2)

<span id="sb-2025-AmeriqueNord-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** $97 = 64 + 32 + 1$, donc `a` s’écrit `01100001` sur 8 bits.

**Question 2.** L’élément d’indice $i$ du résultat est `tab[i // 3]` : chaque bit est répété trois fois de suite (et non le message entier trois fois).

```text
[0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 1, 1, 1]
```

**Question 3.**

```text
    if x in nb_occ:
      nb_occ[x] = nb_occ[x] + 1
    else:
      nb_occ[x] = 1
```

L’exemple de la documentation donne bien `{1: 2, 0: 1}`.

**Question 4.**

```text
  for cle in dict.keys():
    if dict[cle] > valeur_max:
      cle_max = cle
      valeur_max = dict[cle]
  return cle_max
```

Comme toutes les valeurs sont positives et que `valeur_max` vaut $-1$ au départ, la première clé examinée devient toujours la clé maximale provisoire.

**Partie B**

**Question 5.** On compte les bits à 1. Lignes : 3, 2 et 2 ; colonnes : 2, 3 et 2. Seules la ligne 1 et la colonne 2 ont un nombre impair de 1 : l’erreur est à leur intersection.

|  1  | ![](figures/be77b9813d1c086e.svg){ .tikz .tikz-inline loading=lazy } |  1  |
|:---:|:---------:|:---:|
|  1  |     1     |  0  |
|  0  |     1     |  1  |

Il s’agit du bit $b_2$, qui valait `0` avant la transmission.

**Question 6.** On compte les 1 de chaque colonne et on renvoie l’indice de la première colonne qui en contient un nombre impair (avec une seule erreur, il n’y en a qu’une) :

```text
def erreur_colonne(mat):
    for j in range(len(mat[0])):
        nb_un = 0
        for i in range(len(mat)):
            nb_un = nb_un + mat[i][j]
        if nb_un % 2 == 1:
            return j
```

Avec la matrice de la question 5, la fonction renvoie 1 (deuxième colonne).

**Partie C**

**Question 7.** Le code `1010000` n’est pas dans le tableau. Le seul code du tableau qui n’en diffère que d’un bit est `1110000` (deuxième bit inversé) ; il est associé au mot `1000`. Le mot initial est donc **`1000`**.

**Question 8.**

```text
    code = [bit for bit in code_recu]
```

```text
      code[indice] = (code[indice] + 1) % 2
```

```text
        code[indice] = code_recu[indice]
```

Ligne 17 : on fait une vraie copie, pour ne pas modifier la liste reçue. Ligne 20 : le reste de la division par 2 transforme 0 en 1 et 1 en 0. Ligne 25 : on remet le bit d’origine. Les deux exemples de l’énoncé sont retrouvés.

**Question 9.** L’arbre a une hauteur 7 et il est complet : chaque suite de 7 bits mène à une feuille. Il comporte donc $2^7 =$ **128 feuilles**.

**Question 10.**

```text
  if code[i] == 0:
    return decode(arbre.gauche, code, i + 1)
  if code[i] == 1:
    return decode(arbre.droit, code, i + 1)
```

On lit le bit d’indice `i`, on descend du côté correspondant et on passe au bit suivant. Le décodage s’appelle avec `decode(arbre, code, 0)` ; par exemple, pour `0101010`, on obtient `’0010’` (testé sur l’arbre complet construit par programme).

<span id="sb-2025-AmeriqueNord-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Les bonbons sont mangés dans l’ordre `0, 3, 6, 2, 7, 5, 1`, et le bonbon restant est celui d’indice **`4`**. (Après 0, on compte trois bonbons encore présents : 1, 2, 3 ; puis 4, 5, 6 ; puis 7, 1, 2 ; puis 4, 5, 7 ; puis 1, 4, 5 ; puis 1, 4, 1.)

**Question 2.** Une erreur `NameError` signale l’utilisation d’un nom (variable, fonction…) qui n’a pas été défini. Ici, `true` n’existe pas : en Python, les booléens s’écrivent avec une majuscule. Il faut écrire :

```text
collier = [True for i in range(8)]
```

**Question 3.**

```text
def dernier(n):
    collier = [True for i in range(n)]
    indice = 0
    collier[indice] = False
    for etape in range(n-1):
        nb_bonbons_vus = 0
        while nb_bonbons_vus < 3:
            indice += 1
            if indice == n:
                indice = 0
            if collier[indice]:
                nb_bonbons_vus += 1
        collier[indice] = False
    return indice
```

Ligne 9 : on revient au début du collier après le dernier bonbon. Ligne 11 : on ne compte que les bonbons encore présents. On obtient `dernier(5)` $= 1$ et `dernier(8)` $= 4$.

**Partie B**

**Question 4.** Une file est une structure **FIFO** (premier entré, premier sorti).

**Question 5.** Après les cinq ajouts, la file contient `0 1 2 3 4`. `f.defile()` retire 0 ; les deux instructions suivantes font passer 1, puis 2, de la tête à la queue. L’affichage final est :

```text
(Tête) 3 4 1 2 (Queue)
```

Dans une vraie console, l’instruction `f.defile()` afficherait aussi la valeur renvoyée, `0`, avant cette ligne.

**Question 6.** On place tous les bonbons dans une file. On mange le premier ; puis, tant que la file n’est pas vide, on fait passer deux bonbons de la tête à la queue et on mange le suivant. Le dernier bonbon mangé est le bonbon restant.

```text
def dernier_file(n):
    f = File()
    for i in range(n):
        f.enfile(i)
    mange = f.defile()
    while not f.est_vide():
        f.enfile(f.defile())
        f.enfile(f.defile())
        mange = f.defile()
    return mange
```

Quand il ne reste qu’un bonbon, il est défilé puis renfilé deux fois avant d’être mangé : la fonction reste correcte. Elle renvoie les mêmes valeurs que `dernier` (testé pour $n$ de 1 à 39).

**Partie C**

**Question 7.** Ce sont les **attributs** de la classe `Bonbon`.

**Question 8.** `zero.succ` est `un`, donc `a` vaut `1`. `un.succ.succ` est `zero`, dont le prédécesseur est `deux`, donc `b` vaut `2`.

**Question 9.**

```text
       nouveau = Bonbon(i)
       actuel.succ = nouveau
       nouveau.pred = actuel
```

```text
   actuel.succ = premier
   premier.pred = actuel
```

Les lignes 9 et 10 referment le collier : le dernier bonbon créé est relié au premier. Pour $n = 1$, on obtient bien le bonbon seul de la figure 4.

**Question 10.** `creer_collier(4)` construit le collier 0 – 1 – 2 – 3. Les deux instructions suivantes relient directement le bonbon 3 (prédécesseur de 0) au bonbon 1 (successeur de 0) : le bonbon 0 est retiré du collier. On obtient un collier de trois bonbons commençant par le bonbon 1 :

![](figures/a27989727fd204b4.svg){ .tikz loading=lazy }

(Le successeur de 3 est 1 et le prédécesseur de 1 est 3.)

**Question 11.** **Proposition C** : `bonbon.valeur == bonbon.succ.valeur`. Quand il ne reste qu’un bonbon, son successeur est lui-même. Les propositions A, B et D utilisent des noms (`valeur.succ`, `pred`, `succ`) qui ne désignent rien et provoqueraient une erreur.

**Question 12.**

```text
def dernier_chaine(n):
   bonbon = creer_collier(n)
   while bonbon.valeur != bonbon.succ.valeur:
        bonbon.pred.succ = bonbon.succ
        bonbon.succ.pred = bonbon.pred
        bonbon = bonbon.succ.succ.succ # décalage de 3 bonbons
   return bonbon.valeur
```

Lignes 4 et 5 : on retire (on mange) le bonbon courant en reliant son prédécesseur et son successeur. Le bonbon retiré garde son attribut `succ` : à partir de lui, on avance de trois bonbons encore présents. On obtient `dernier_chaine(5)` $= 1$ et `dernier_chaine(8)` $= 4$. On peut aussi accepter la condition `bonbon.succ != bonbon` à la ligne 3.

<span id="sb-2025-AmeriqueNord-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une clé primaire doit identifier chaque ligne de manière unique. Or un même vol peut être réservé par plusieurs passagers : la valeur `AI0006` apparaît deux fois dans la table `reservation` (passagers 1 et 2). `id_vol` ne peut donc pas être une clé primaire.

**Question 2.** Le couple `(id_vol, id_passager)` : un passager ne réserve qu’une fois un même vol, donc ce couple est unique pour chaque ligne.

**Question 3.** Une clé étrangère est un attribut d’une relation qui fait référence à la clé primaire d’une autre relation. Elle permet de relier les tables entre elles (par des jointures) et garantit la cohérence des données (intégrité référentielle) : on ne peut pas y mettre une valeur qui n’existe pas dans la table référencée. Par exemple, `reservation.id_vol` fait référence à `vol.id_vol`.

**Question 4.** Les vols qui arrivent à l’aéroport CDG :

| id_vol |
|:------:|
| AI0015 |
| AI0258 |
| AI0292 |

**Question 5.**

```text
SELECT aeroport.ville
FROM vol
JOIN aeroport ON vol.aeroport_arr = aeroport.id_aeroport
WHERE vol.aeroport_dep = 'CDG';
```

On obtient Washington, Sydney et Tokyo.

**Question 6.**

```text
UPDATE passager
SET d_totale = d_totale + 6
WHERE id_passager = 5;
```

La distance totale de la passagère 5 passe de 10 à 16. On peut aussi accepter `SET d_totale = 16`.

**Question 7.** L’identifiant `AI0256` est déjà celui du vol CDG – SYD. Comme `id_vol` est la clé primaire de la table `vol`, deux lignes ne peuvent pas avoir la même valeur : l’insertion est refusée. Il faut choisir un identifiant qui n’existe pas encore, par exemple :

```text
INSERT INTO vol
VALUES ('AI0300', 'CDG', 'YUL', 6);
```

**Partie B**

**Question 8.** `graphe_airinfo[’T’][’P’]` vaut `10` : c’est la distance du vol Tokyo – Paris.

**Question 9.** Il y a une liaison directe si `ville2` est une clé du dictionnaire des voisins de `ville1` :

```text
def vol_direct(graphe, ville1, ville2):
    return ville2 in graphe[ville1]
```

**Question 10.**

```text
def liste_villes_proches(graphe, ville, d_max):
    proches = []
    for voisine in graphe[ville]:
        if graphe[ville][voisine] <= d_max:
            proches.append(voisine)
    return proches
```

Les deux exemples de l’énoncé donnent bien `[]` et `[’B’, ’S’]`.

**Question 11.**

![](figures/c91334e8bd6877ed.svg){ .tikz loading=lazy }

**Question 12.** **Proposition A**. Dans le graphe d’AirInfo, W est relié à P, et P est relié à T et S, T à B : tous les sommets sont reliés. Dans le graphe de Droidevant, aucune arête ne relie le groupe {W, P, B} au groupe {T, S} : il n’est pas connexe.

**Question 13.** La fonction `parcours` s’appelle elle-même (dernière ligne) : c’est une fonction récursive. Les appels s’arrêtent quand toutes les voisines de la ville sont déjà visitées.

**Question 14.** En suivant l’ordre des clés des dictionnaires :

- `visitees1` vaut `[’W’, ’P’, ’T’, ’B’, ’S’]` ;

- `visitees2` vaut `[’W’, ’P’, ’B’]`.

Depuis W, on va à P, puis à la première voisine non visitée de P, T, puis à B (voisine de T) ; on revient à T pour aller à S. Dans le second graphe, T et S ne sont jamais atteints.

**Question 15.** **Proposition C** : un parcours en profondeur (on va le plus loin possible avant de revenir en arrière).

**Question 16.**

```text
    visitees = []
    parcours(graphe, visitees, depart)
    return len(visitees) == len(graphe)
```

Le graphe est connexe si et seulement si le parcours depuis un sommet atteint tous les sommets.

**Question 17.** Deux lignes sont affichées :

```text
['W', 'P', 'T', 'B'] 25
['W', 'P', 'S', 'T', 'B'] 40
```

($6 + 10 + 9 = 25$ et $6 + 17 + 8 + 9 = 40$.)

**Question 18.** L’appel affiche tous les chemins qui vont de `ville` à `arrivee` sans passer deux fois par la même ville, chacun suivi de sa longueur totale (somme des poids des arêtes).

## Corrigé — session 2025 — Centres étrangers (groupe 1), jour 1

<span id="sb-2025-CentresEtrangers-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-CentresEtrangers-J1)

<span id="sb-2025-CentresEtrangers-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La balise 12 porte un triangle et un pentagone (itinéraires vert et noir) :

```text
balise12 = Balise(12, ['vert', 'noir'])
```

**Question 2.** La balise 9 est reliée aux balises 8, 11 et 12 :

```text
balise9.voisines = [balise8, balise11, balise12]
```

**Question 3.** `methode1` renvoie la liste des numéros des voisines : `[2, 5, 6]`.

**Question 4.** `methode2(’rouge’)` retire `’rouge’` de la liste des couleurs, puis `methode3(’vert’)` ajoute `’vert’` à la fin. L’affichage est `[’noir’, ’vert’]`.

**Question 5.** La boucle s’arrête quand on est arrivé à la balise de fin ; on avance vers une voisine de la bonne couleur qui n’est pas encore dans le chemin.

```text
    while balise.num_balise != balise_fin.num_balise:
        for b in balise.voisines:
            if (couleur in b.couleurs_balise) and (b not in chemin):
                balise = b
                chemin.append(balise)
```

(La consigne parle des lignes 4 à 8, mais ce sont les lignes 6 à 9 qui contiennent des trous.) Testé : `itineraire(balise1, balise12, ’vert’)` renvoie `[1, 3, 6, 7, 10, 12]` ; l’itinéraire noir donne `[1, 3, 6, 4, 5, 10, 12]` et l’itinéraire rouge de 1 à 8 donne `[1, 2, 4, 6, 11, 9, 8]`.

**Question 6.** On part de 1 et on va toujours vers la plus petite voisine non encore visitée ; quand il n’y en a plus, on revient en arrière.

- 1 $\to$ 2 $\to$ 4 $\to$ 5 $\to$ 10 $\to$ 7 $\to$ 6 $\to$ 3 ;

- 3 n’a plus de voisine libre, on revient à 6 $\to$ 11 $\to$ 9 $\to$ 8 ;

- on revient à 9 $\to$ 12.

Ordre des balises rencontrées : **1, 2, 4, 5, 10, 7, 6, 3, 11, 9, 8, 12**.

**Partie B**

**Question 7.**

```text
balise4.voisines = [(balise2, 13), (balise5, 21), (balise6, 15)]
```

**Question 8.** `mystere` renvoie la voisine non visitée la plus proche en temps. Les voisines de la balise 10 sont 5 (6 min), 7 (12 min) et 12 (7 min) : la console affiche `5`.

**Question 9.** Depuis 1 : 2 (5 min, contre 12 pour 3) ; depuis 2 : 4 (seule voisine non visitée) ; depuis 4 : 6 (15 min, contre 21 pour 5) ; depuis 6 : 11 (8 min, contre 10 pour 7 et 11 pour 3) ; depuis 11 : 9 ; depuis 9 : 12 (4 min, contre 9 pour 8). Balises rencontrées : **1, 2, 4, 6, 11, 9, 12**.

**Question 10.**

```text
    while balise_fin not in chemin:
        prochaine = mystere(balise)
        if prochaine != None:
            prochaine.visitee = True
            balise = prochaine
            chemin.append(balise)
        else:
            return None
```

Testé : on retrouve l’itinéraire de la question 9 ; de la balise 12 à la balise 1, le sportif va en 9 puis en 8 où il est bloqué, et la fonction renvoie `None`.

**Question 11.** Proposition A : algorithme glouton.

**Question 12.** Avantage : il est simple et rapide, car on ne fait qu’un choix local à chaque étape sans explorer tous les itinéraires possibles. Inconvénient : la solution obtenue n’est pas forcément la meilleure, et il peut même ne pas en trouver. Ici l’itinéraire glouton dure $5 + 13 + 15 + 8 + 16 + 4 = 61$ minutes, alors que 1 $\to$ 3 $\to$ 6 $\to$ 11 $\to$ 9 $\to$ 12 ne dure que $12 + 11 + 8 + 16 + 4 = 51$ minutes (durée minimale, vérifiée par l’algorithme de Dijkstra).

<span id="sb-2025-CentresEtrangers-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** `plateau[1]` est la deuxième ligne `[8, 14, 6, 7]` et l’élément d’indice 2 de cette ligne vaut `6` : `v = 6`.

**Question 2.**

```text
def plateau_init(n, m, cartes):
    shuffle(cartes)
    plateau = []
    for i in range(n):
        plateau.append([cartes[i+j*n] for j in range(m)])
    return plateau
```

Les indices `i+j*n` (avec $0 \leqslant i \lt  n$ et $0 \leqslant j \lt  m$) sont tous différents et compris entre 0 et $n \times m - 1$ : chaque carte est utilisée au plus une fois (tirage sans remise).

**Question 3.** On parcourt les 9 cases du carré $3 \times 3$ centré sur $(i, j)$ en gardant celles qui sont différentes de $(i, j)$ et à l’intérieur du plateau.

```text
def cartes_voisines(n, m, i, j):
    voisines = []
    for i2 in range(i-1, i+2):
        for j2 in range(j-1, j+2):
            if (i2, j2) != (i, j) and \
                i2 in range(n) and \
                j2 in range(m):
                voisines.append((i2, j2))
    return voisines
```

Testé : la carte $(0, 0)$ a 3 voisines, la carte $(1, 1)$ en a 8.

**Question 4.**

- `e1` est une chaîne valide (cases deux à deux voisines, toutes différentes) : $9 + 8 + 6 + 7 = 30$.

- `e2` n’est pas une chaîne : $(1, 2)$ et $(2, 0)$ ne sont pas voisines (deux colonnes d’écart). La somme des cartes vaudrait $14 + 6 + 12 = 32$, mais elle n’a pas de sens ici.

- `e3` n’existe pas : la case $(1, 4)$ est en dehors du plateau, qui n’a que 4 colonnes (indices 0 à 3).

**Question 5.**

```text
def chaine_evalue(plateau, chaine):
    total = 0
    for (i, j) in chaine:
        total = total + plateau[i][j]
    return total
```

Testé : 27 pour la chaîne $6 + 7 + 6 + 8$ de l’énoncé, 30 pour `e1`.

**Question 6.** Le parcours en largeur examine les chaînes par longueur croissante : d’abord toutes les chaînes d’une carte, puis toutes celles de deux cartes, etc. La première chaîne trouvée dont la somme vaut la cible est donc forcément une des plus courtes, et on peut s’arrêter dès qu’on la trouve. Un parcours en profondeur prolonge au contraire une chaîne le plus loin possible avant de revenir en arrière : la première solution trouvée peut être longue, et il faudrait explorer toutes les chaînes pour être sûr d’avoir la plus courte.

**Question 7.**

```text
def explore(plateau, cible):
    n, m = len(plateau), len(plateau[0])
    a_visiter = file_init()
    for i in range(n):
        for j in range(m):
            file_ajoute(a_visiter, [(i,j)])

    while not file_est_vide(a_visiter):
        chemin = file_retire(a_visiter)
        if chaine_evalue(plateau, chemin) == cible:
            return chemin
        dernier = chemin[-1]
        i0, j0 = dernier
        for i, j in cartes_voisines(n, m, i0, j0):
            if (i, j) not in chemin:
                file_ajoute(a_visiter,
                    chemin + [ (i,j) ])

    # Pas de solutions
    return None
```

Testé avec une file implémentée par une liste Python : pour la cible 27, la fonction renvoie `[(0, 0), (0, 1), (1, 1)]`, c’est-à-dire $6 + 7 + 14$ ; pour la cible 14 elle renvoie la chaîne d’une seule carte `[(1, 1)]` ; pour la cible 1 elle renvoie `None`.

**Question 8.** On crée au début une liste vide `solutions`. Dans la boucle, quand la somme du chemin retiré vaut la cible, au lieu de faire `return chemin`, on ajoute ce chemin à `solutions` et on continue le parcours. À la fin de la boucle (file vide), on renvoie `solutions` (liste vide s’il n’y a aucune solution).

Comme toutes les cartes sont des entiers positifs, il est inutile de prolonger un chemin dont la somme atteint ou dépasse déjà la cible : on n’ajoute ses prolongements dans la file que si sa somme est strictement inférieure à la cible, ce qui limite beaucoup le nombre de chemins explorés. (Si l’on ne veut que les solutions les plus courtes, on arrête le parcours dès qu’on retire de la file un chemin plus long que la première solution trouvée.)

<span id="sb-2025-CentresEtrangers-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** `print(enregistrement[’latitude’])` (dans la console, `enregistrement[’latitude’]` suffit).

**Question 2.** L’appel renvoie le tuple `(’2024-06-27’, ’23:36:01’)`. La première boucle recopie les 10 premiers caractères (indices 0 à 9), c’est-à-dire la date ; la seconde recopie les 8 caractères d’indices 11 à 18, c’est-à-dire l’heure sans les fractions de seconde (le caractère `’T’` d’indice 10 est sauté). La fonction renvoie les deux chaînes sous forme d’un tuple (date, horaire).

**Question 3.** `len(frames)` vaut `4` (quatre dictionnaires dans la liste) et `len(frames[1])` vaut `5` (cinq clés dans le dictionnaire).

**Question 4.**

```text
def detecter_anomalie(releve):
    return releve['altitude'] < 0 or releve['altitude'] > 35000
```

**Question 5.**

```text
def liste_num_serie(frames):
    numeros = []
    for releve in frames:
        if releve['num_serie'] not in numeros:
            numeros.append(releve['num_serie'])
    return numeros
```

Testé : `liste_num_serie(frames)` renvoie `[623, 500, 700]`.

**Question 6.** Pour $n$ points, il y a $n - 1$ trajets entre points successifs :

```text
def distance_totale(dep):
    total = 0
    for i in range(len(dep) - 1):
        total = total + distance_haversine(dep[i], dep[i+1])
    return total
```

(Testé avec une fonction `distance_haversine` écrite pour l’occasion : on retrouve 51,5 pour l’exemple et 46,1 puis 73,5 pour les deux déplacements, au dixième près selon les arrondis.)

**Question 7.** Les sous-arbres gauche et droit sont des arbres vides, c’est-à-dire des instances de `Sonde` dont tous les attributs valent `None` :

```text
sonde623 = Sonde(623, 38.38825, 27.09004, '2024-06-27',
                 Sonde(None, None, None, None, None, None),
                 Sonde(None, None, None, None, None, None))
```

On peut aussi accepter `Sonde(623, 38.38825, 27.09004, ’2024-06-27’, None, None)`, puisque l’énoncé ne précise pas ces deux arguments ; mais avec `None` comme sous-arbres, la méthode `rechercher` de la question 10 échouerait (`None` n’a pas de méthode `rechercher`).

**Question 8.** 900 $> 623$ puis $> 700$ : à droite de 700. 650 $> 623$ puis $< 700$ : à gauche de 700. 300 $< 623$ puis $< 500$ : à gauche de 500.

![](figures/549f4518989a5402.svg){ .tikz loading=lazy }

(Les nœuds ajoutés sont en trait épais.)

**Question 9.** Le parcours **infixe** (sous-arbre gauche, racine, sous-arbre droit) donne les numéros dans l’ordre croissant : 300, 500, 575, 623, 650, 700, 900.

**Question 10.**

```text
    def rechercher(self, numero):
        if self.est_vide():
            return None
        if numero == self.num_serie:
            return self
        elif numero < self.num_serie:
            return self.gauche.rechercher(numero)
        else:
            return self.droit.rechercher(numero)
```

Testé sur l’arbre de la question 8 : on retrouve la sonde 575, et `None` pour un numéro absent.

**Question 11.** La méthode `rechercher` s’appelle elle-même, sur le sous-arbre gauche ou sur le sous-arbre droit : elle est donc récursive. Ses cas de base sont l’arbre vide (on renvoie `None`) et la sonde trouvée (on renvoie `self`) ; comme on descend d’un niveau à chaque appel, on finit toujours par atteindre un cas de base.

**Question 12.** `id_abonne` : c’est un identifiant numérique attribué à chaque abonné, deux abonnés différents ont des valeurs différentes, il identifie donc chaque enregistrement. (On peut aussi accepter `email`, propre à chaque personne, alors que `nom` ou `prenom` peuvent être partagés par plusieurs abonnés.)

**Question 13.** Dans `info_recuperation` : `num_serie`, qui fait référence à la clé primaire de `sonde`, et `id_abonne`, qui fait référence à la clé primaire de `abonne`.

**Question 14.** La requête porte sur la table `abonne` (écrite `Abonnes` dans le sujet) : seuls les abonnés 32 et 24 ont un identifiant supérieur à 20.

|  `nom`  | `prenom` |
|:-------:|:--------:|
| Détoile |  Diane   |
| Girard  | Antoine  |

L’ordre des lignes n’est pas imposé (pas de `ORDER BY`).

**Question 15.** Antoine Girard est l’abonné 24 :

```text
INSERT INTO info_recuperation
VALUES (14, 480, 24, '2024-07-10', 47.230, 12.244);
```

**Question 16.**

```text
SELECT info_recuperation.num_serie, abonne.nom,
       info_recuperation.date_recup
FROM info_recuperation
JOIN abonne ON info_recuperation.id_abonne = abonne.id_abonne;
```

Les requêtes des questions 14 à 16 ont été jouées avec sqlite3 sur les extraits de l’énoncé.

## Corrigé — session 2025 — Centres étrangers (groupe 1), jour 2

<span id="sb-2025-CentresEtrangers-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-CentresEtrangers-J2)

<span id="sb-2025-CentresEtrangers-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Une clé primaire identifie de façon unique chaque enregistrement d’une table : deux lignes ne peuvent pas avoir la même valeur de clé primaire (`id_joueur` pour un joueur, `id_equipe` pour une équipe, `id_match` pour un match). C’est aussi grâce à elle que les autres tables peuvent faire référence à un enregistrement par une clé étrangère (par exemple `j_1` dans `equipe` désigne un `id_joueur`).

**Question 2.** Sans `id_match`, la clé primaire de `match` serait le couple (`eq_1`, `eq_2`). On ne pourrait alors pas enregistrer deux matchs entre les deux mêmes équipes (match retour, match de classement, finale…), puisque ces deux lignes auraient la même clé primaire.

**Question 3.**

| `prenom` |
|:--------:|
|  Henri   |
|  Laure   |
| Brigitte |
|  Laure   |

(joueurs 26, 27, 29 et 30, nés avant 1985 ; Laure apparaît deux fois).

**Question 4.**

```text
SELECT DISTINCT prenom FROM joueur WHERE ann_naiss < 1985;
```

**Question 5.**

```text
SELECT nom, ann_naiss, num_port FROM joueur WHERE commune = 'Bois-Plage';
```

**Question 6.** On fait la jointure entre `joueur` et `equipe` sur la clé étrangère `j_1` :

```text
SELECT joueur.nom, joueur.prenom
FROM joueur
JOIN equipe ON equipe.j_1 = joueur.id_joueur
WHERE equipe.nom = 'Les Kangourous';
```

**Question 7.**

```text
UPDATE equipe SET points = 5 WHERE nom = 'Volley Warriors';
```

(On peut aussi utiliser la condition `WHERE id_equipe = 10`.)

**Question 8.**

```text
DELETE FROM joueur WHERE id_joueur = 35;
```

!!! remarque "Attention"

    Le joueur 35 est le joueur `j_4` de l’équipe 10 : si le SGBD vérifie les clés étrangères, cette suppression est refusée tant que l’équipe 10 fait référence à lui. Il faut d’abord modifier la ligne de l’équipe 10 (par exemple remplacer `j_4` par l’identifiant du joueur qui le remplace) avant de supprimer le joueur.

**Question 9.**

```text
SELECT id_match FROM match WHERE eq_1 = 12 OR eq_2 = 12;
```

**Question 10.** Il faut deux jointures : du match vers son équipe 1, puis de cette équipe vers son joueur 1.

```text
SELECT match.id_match
FROM match
JOIN equipe ON match.eq_1 = equipe.id_equipe
JOIN joueur ON equipe.j_1 = joueur.id_joueur
WHERE joueur.commune = 'Bois-Plage';
```

**Question 11.** Le match est gagné par l’équipe 1 lorsque `eq_gagnante` est égal à `eq_1`. Un joueur peut avoir gagné plusieurs matchs : on utilise `DISTINCT`.

```text
SELECT DISTINCT joueur.nom, joueur.prenom
FROM match
JOIN equipe ON match.eq_1 = equipe.id_equipe
JOIN joueur ON equipe.j_1 = joueur.id_joueur
WHERE match.eq_gagnante = match.eq_1
ORDER BY joueur.nom, joueur.prenom;
```

Toutes les requêtes ont été testées avec sqlite3 sur les extraits de l’énoncé complétés par quelques lignes (équipes 3 et 12, équipe « Les Kangourous », matchs supplémentaires).

<span id="sb-2025-CentresEtrangers-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

**Question 1.** $\texttt{0x45} + \texttt{0x57}$ : $5 + 7 = 12$, c’est-à-dire `C` en hexadécimal, et $4 + 5 = 9$. La somme vaut `0x9C` (soit 156), qui tient sur un octet : la clé de `’EW’` est **`0x9C`**.

**Question 2.** Les deux clés sont **égales** : `’SAC’` et `’CAS’` contiennent exactement les mêmes lettres, et l’addition ne dépend pas de l’ordre des termes, donc la somme des codes ASCII (et son octet de poids faible) est la même.

**Question 3.**

```text
def code_hachage(mot):
    somme = 0
    for caractere in mot:
        somme = somme + ord(caractere)
    return somme % 0x100
```

Testé : on retrouve 234 pour `’NSI’`, 44 pour `’ADMINISTRATEUR’`, ainsi que les clés des premiers mots du dictionnaire `d`.

**Question 4.** `0x100` vaut 256. `somme % 0x100` est le reste de la division de `somme` par 256 : c’est exactement l’octet de poids faible de la somme (les deux derniers chiffres hexadécimaux), les octets de poids fort étant supprimés. La clé est donc un entier compris entre 0 et 255 (de `0x00` à `0xFF`).

### Partie B

**Question 5.** Dans le pire cas (le mot doit être placé à la fin de la liste), la boucle compare `mot` à chacun des $n$ mots de la liste : il y a $n$ comparaisons. L’ordre de grandeur est linéaire, en $O(n)$.

**Question 6.** `c in dico` (expression booléenne qui vaut `True` si la clé est présente).

**Question 7.**

```text
def ajouter_mot_dict(dict_mots, mot):
    cle = code_hachage(mot)
    if cle in dict_mots:
        ajouter_mot_liste(dict_mots[cle], mot)
    else:
        dict_mots[cle] = [mot]
```

La liste `dict_mots[cle]` est modifiée en place par `ajouter_mot_liste`, il n’est donc pas nécessaire de la réaffecter. Testé : `’SAC’` et `’CAS’` se retrouvent dans la même liste `[’CAS’, ’SAC’]`.

### Partie C

!!! remarque "Attention"

    Telle qu’elle est écrite, la fonction `est_present` ne respecte pas sa spécification (ligne 6 : `0` au lieu de `debut`, et `fin` traité comme un indice inclus), et la liste de l’exemple n’est pas triée. Une version correcte, avec `fin` exclu, est :

```text
def est_present(liste, mot, debut, fin):
    if debut >= fin:
        return False
    milieu = (debut + fin) // 2
    if liste[milieu] > mot:
        return est_present(liste, mot, debut, milieu)
    elif liste[milieu] < mot:
        return est_present(liste, mot, milieu + 1, fin)
    else:
        return True
```

(Vérifiée sur 2000 tests aléatoires en la comparant à `mot in liste[debut:fin]`.)

**Question 8.** Avec le code de l’énoncé :

- premier appel : `debut = 0`, `fin = 5` ; `milieu = 2`, `’PYTHON’ > ’NSI’` : on cherche à gauche ;

- deuxième appel : `debut = 0`, `fin = 1` ; `milieu = 0`, `’FONCTION’ < ’NSI’` : on cherche à droite ;

- troisième appel : `debut = 1`, `fin = 1` ; `milieu = 1`, `liste[1]` vaut `’NSI’` : la fonction renvoie `True`.

Les couples (`debut`, `fin`) successifs sont donc (0, 5), (0, 1) et (1, 1). On obtient les mêmes appels avec la liste triée `[’FONCTION’, ’NSI’, ’OBJET’, ’PYTHON’, ’RAM’]`.

**Question 9.** À chaque étape, une seule comparaison avec le mot du milieu permet d’éliminer la moitié des mots restants (ceux qui sont du mauvais côté, puisque la liste est triée). La zone de recherche est divisée par deux à chaque appel, alors qu’une recherche simple n’élimine qu’un mot par comparaison et peut devoir examiner toute la liste.

**Question 10.** Le nombre de comparaisons est de l’ordre de $\log_2(n)$ (complexité logarithmique) : c’est le nombre de fois qu’on peut diviser $n$ par 2 avant d’arriver à 1. Par exemple, une vingtaine de comparaisons suffit pour un million de mots.

**Question 11.** On calcule la clé du mot : si elle n’est pas dans le dictionnaire, le mot est absent ; sinon on cherche le mot par dichotomie dans la liste associée.

```text
def mot_present(dict_mots, mot):
    cle = code_hachage(mot)
    if cle not in dict_mots:
        return False
    liste = dict_mots[cle]
    return est_present(liste, mot, 0, len(liste))
```

Testé avec la version corrigée de `est_present` : tous les mots ajoutés sont trouvés, et `’ZZZ’`, `’ACS’` (même clé que `’SAC’`) ne le sont pas. (Avec le code de l’énoncé, qui considère `fin` comme inclus, il faudrait appeler `est_present(liste, mot, 0, len(liste) - 1)`.)

<span id="sb-2025-CentresEtrangers-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Par exemple $3 \rightarrow 9 \rightarrow 1 \rightarrow 2 \rightarrow 4 \rightarrow 8$ : 8 a pour seuls diviseurs 1, 2 et 4, déjà utilisés, et aucun multiple entre 1 et 9, donc le chemin n’est pas prolongeable. Les chemins $3 \rightarrow 9 \rightarrow 1 \rightarrow 2 \rightarrow 8 \rightarrow 4$ et $3 \rightarrow 9 \rightarrow 1 \rightarrow 2 \rightarrow 6$ conviennent aussi (ce sont les trois seules possibilités, vérifié par programme).

### Partie A : Modélisation du jeu par un graphe

**Question 2.** `valeur` prend successivement les valeurs 1, 2, 3, 4, 5, 6, 7, 8 et 9 (`range(1, 10)`).

**Question 3.** `jeu_9[0]` est le premier sommet créé : `jeu_9[0].valeur` vaut `1`.

**Question 4.** On relie `self` au sommet `s` si `s` est un autre sommet que `self` (`s != self`, un entier n’est pas relié à lui-même) et si `s.valeur` divise `self.valeur`, c’est-à-dire si le reste de la division de `self.valeur` par `s.valeur` est nul.

**Question 5.** (On lit `jeu_9[5].relier_diviseurs(jeu_9)`, la variable `jeu` n’existant qu’à l’intérieur de `creer_jeu`.) `jeu_9[5]` représente l’entier 6, dont les diviseurs (autres que lui-même) sont 1, 2 et 3. `jeu_9[5].diviseurs` contient donc la liste des trois objets `Sommet` représentant 1, 2 et 3, c’est-à-dire `[jeu_9[0], jeu_9[1], jeu_9[2]]`.

**Question 6.** Au moment où on crée le sommet `valeur`, la liste `jeu` contient déjà tous les entiers plus petits, donc tous ses diviseurs ; on relie le nouveau sommet à ceux-ci (ce qui l’ajoute aussi dans leurs listes de multiples) :

```text
        sommet.relier_diviseurs(jeu)
```

**Question 7.**

```text
        return [sommet.valeur for sommet in self.diviseurs]
```

Testé : `jeu_9[7].lister_diviseurs()` renvoie `[1, 2, 4]`. Remarque : `jeu_9[1].lister_multiples()` renvoie `[4, 6, 8]` (les multiples de 2), et non `[4, 8]` comme indiqué dans l’énoncé.

**Question 8.** Le sommet représentant 3 est `jeu_9[2]` ; son seul diviseur est 1 et ses multiples sont 6 et 9.

```text
l_div_3 = jeu_9[2].lister_diviseurs()
l_mult_3 = jeu_9[2].lister_multiples()
assert 1 in l_div_3
assert 6 in l_mult_3
assert 9 in l_mult_3
```

On peut ajouter `assert len(l_div_3) == 1` et `assert len(l_mult_3) == 2` pour vérifier qu’il n’y a pas de voisin en trop.

### Partie B : Structure de file

**Question 9.** C’est une précondition : on ne peut défiler que si la file n’est pas vide. Si on appelle `defiler` sur une file vide, le programme s’arrête avec une `AssertionError` au lieu de lire une case qui n’existe pas (`IndexError`) ou de rendre l’attribut `decalage` incohérent.

**Question 10.** Les éléments présents sont ceux de la liste à partir de l’indice `decalage` :

```text
    def taille(self) :
        """Renvoie le nombre d'éléments présents dans
        la file"""
        return len(self.donnees) - self.decalage
```

**Question 11.**

```text
f = File()
f.enfiler(1)
f.enfiler(2)
f.enfiler(3)
assert f.taille() == 3
assert f.defiler() == 1
assert f.defiler() == 2
assert f.defiler() == 3
assert f.est_vide()
```

### Partie C : Résolution du jeu

**Question 12.**

```text
    while not f.est_vide():
        chemin = f.defiler()
        dernier = chemin[-1]
        voisins = dernier.diviseurs + dernier.multiples
        prolongeable = False
        for voisin in voisins:
            if voisin not in chemin:
                prolongeable = True
                f.enfiler(chemin + [voisin])
```

Testé : pour le jeu à 9 entiers on obtient bien 377 chemins non prolongeables, et pour 10 à 14 sommets les valeurs du tableau de l’énoncé (800, 925, 5279, 5935, 9896).

**Question 13.**

```text
def valeurs_chemin(chemin):
    valeurs = []
    for sommet in chemin:
        valeurs.append(sommet.valeur)
    return valeurs
```

(ou en une ligne : `return [sommet.valeur for sommet in chemin]`).

**Question 14.** (La fonction utilisée est `valeurs_chemin`, écrite à la question 13.)

```text
chemins = []
for chemin in rechercher_chemins(jeu_9):
    chemins.append(valeurs_chemin(chemin))
```

**Question 15.** On cherche d’abord la longueur maximale, puis on garde les chemins qui l’atteignent.

```text
def extraire_plus_longs_chemins(L_chemins):
    longueur_max = 0
    for chemin in L_chemins:
        if len(chemin) > longueur_max:
            longueur_max = len(chemin)
    resultat = []
    for chemin in L_chemins:
        if len(chemin) == longueur_max:
            resultat.append(chemin)
    return resultat
```

La fonction renvoie toujours une liste de chemins : pour le premier exemple de l’énoncé, elle renvoie `[[1, 3, 6, 2, 4, 8]]` ; pour le second, `[[3, 1, 5], [4, 1, 7]]`. Pour le jeu à 9 entiers, on obtient 16 chemins de 8 nombres, par exemple $4, 8, 2, 6, 3, 9, 1, 5$.

**Question 16.** Non. Le programme énumère *tous* les chemins non prolongeables et garde dans la file tous les chemins partiels, or leur nombre augmente très vite avec le nombre de sommets (de façon exponentielle) : d’après le tableau, il est multiplié par plus de 25 entre 9 et 14 sommets, et en poursuivant l’exécution on dépasse le million de chemins dès 20 sommets. Le temps de calcul et la mémoire nécessaires deviennent rapidement trop grands : le programme ne permet de résoudre le jeu que pour un petit nombre de sommets.

## Corrigé — session 2025 — Asie, jour 1

<span id="sb-2025-Asie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Asie-J1)

<span id="sb-2025-Asie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** La boucle s’exécute 10 fois : à chaque tour `x` diminue de 1 et `y` augmente de 1. Elle s’arrête quand `x` vaut 0. Après exécution : `x = 0` et `y = 20` (ce qui est cohérent avec `x + y` qui vaut 20 dans la suite de l’énoncé).

**Question 2.** Le code source d’un programme Python est un texte : une suite de caractères (lettres, chiffres, espaces, retours à la ligne…) enregistrée dans un fichier. Ce texte peut donc être stocké dans une variable de type `str`, et c’est l’interpréteur qui lui donne un sens en l’exécutant.

**Question 3.**

- `programme3` **termine** : `x` prend les valeurs 10, 8, 6, 4, 2, 0 et la condition `x != 0` devient fausse.

- `programme4` **ne termine pas** : `x` augmente (12, 14, …) et reste toujours strictement positif.

- `programme5` **termine** : la condition `x < 0` est fausse dès le départ, le corps de la boucle n’est jamais exécuté.

- `programme6` **ne termine pas** : `x` prend les valeurs 10, 6, 2, $-2$, $-6$… et ne vaut jamais 0.

**Question 4.** `arret_essai1` exécute le programme puis renvoie `True`. Si le programme termine, elle renvoie bien `True` ; mais si le programme ne termine pas, `exec(programme)` ne rend jamais la main : `arret_essai1` ne termine pas non plus et ne renvoie jamais `False`. Elle ne répond donc pas au problème, puisque `arret` doit s’arrêter dans tous les cas.

**Question 5.** L’algorithme de Boyer-Moore place le motif sous le texte et compare les caractères **de droite à gauche**, en partant de la fin du motif. En cas de différence, on ne décale pas le motif d’une seule position : grâce à une table calculée à l’avance sur le motif (position de la dernière occurrence de chaque caractère dans le motif), on le décale directement pour aligner le caractère du texte qui a provoqué l’échec avec sa dernière occurrence dans le motif, ou on saute au-delà de ce caractère s’il n’apparaît pas dans le motif. On évite ainsi beaucoup de comparaisons inutiles, surtout pour les longs motifs.

**Question 6.** On teste toutes les positions possibles du mot `"while"` (5 caractères) :

```text
def arret_essai2(programme):
    n = len(programme)
    for i in range(n - 4):
        if programme[i:i+5] == "while":
            return False
    return True
```

On peut aussi utiliser la fonction fournie : `return not recherche("while", programme)`.

**Question 7.**

- Le programme suivant ne contient pas `while`, donc `arret_essai2` renvoie `True`, et pourtant il ne s’arrête pas : la liste s’allonge à chaque tour, la boucle `for` ne finit jamais.

  ```text
  L = [0]
  for x in L:
      L.append(x + 1)
  ```

  (Une fonction récursive sans cas de base pose le même problème.)

- `programme5` contient `while`, donc `arret_essai2` renvoie `False`, et pourtant il s’arrête (la boucle n’est jamais exécutée). De même pour `programme3`, ou pour un programme où `"while"` n’apparaît que dans un commentaire.

**Question 8.**

```text
def terminaison_inverse(programme):
    if arret(programme):
        boucle_infinie()
```

Si `programme` termine, `arret` renvoie `True` et on part dans une boucle infinie ; sinon la fonction se termine immédiatement.

**Question 9.** Exécuter `programme_paradoxal` revient à exécuter l’appel `terminaison_inverse(programme_paradoxal)`.

- Si `programme_paradoxal` termine, alors `arret(programme_paradoxal)` vaut `True` et `terminaison_inverse` appelle `boucle_infinie()` : le programme paradoxal ne termine pas. Contradiction.

- S’il ne termine pas, alors `arret(programme_paradoxal)` vaut `False` et `terminaison_inverse` se termine aussitôt : le programme paradoxal termine. Contradiction.

Dans les deux cas on aboutit à une contradiction : le programme paradoxal ne peut ni terminer ni ne pas terminer.

**Question 10.** La seule hypothèse faite est l’existence de la fonction `arret`. Elle mène à une contradiction, donc elle est fausse : il est impossible d’écrire une fonction `arret` qui décide, pour tout programme, s’il termine ou non. Le problème de l’arrêt est **indécidable** (résultat de Turing, 1936).

**Question 11.** Non. Le raisonnement n’utilise rien de propre à Python : seulement le fait qu’un programme est une donnée (un texte) qu’on peut passer à un autre programme, et qu’on peut écrire un test et une boucle infinie. Il s’applique donc à tout langage de programmation (et à tout modèle de calcul équivalent aux machines de Turing) : c’est une limite fondamentale du calcul, pas une limitation du langage.

<span id="sb-2025-Asie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A : Coder du texte

**Question 1.** `txt` contient 10 caractères (S, I, X, l’espace, A, N, A, N, A, S), chacun codé sur un octet : la taille est de **10 octets**, soit $10 \times 8 =$ **80 bits**.

**Question 2.** D’après la table : S = 53, I = 49, X = 58, espace (SP) = 20, A = 41, N = 4E. D’où :

`53 49 58 20 41 4E 41 4E 41 53`

### Partie B : Compression de Huffman

**Question 3.**

|       Symbole        |  S  |  I  |  X  | SP (espace) |  A  |  N  |
|:--------------------:|:---:|:---:|:---:|:-----------:|:---:|:---:|
| Nombre d’occurrences |  2  |  1  |  1  |      1      |  3  |  2  |

**Question 4.** La somme des nombres d’occurrences ($2+1+1+1+3+2 = 10$) est le nombre total de caractères du texte, c’est-à-dire sa longueur (ici aussi sa taille en octets).

**Question 5.**

```text
def occurrence(texte):
    dico = {}
    for lettre in texte:
        if lettre in dico:
            dico[lettre] = dico[lettre]+1
        else:
            dico[lettre] = 1
    return dico
```

(Testé : on retrouve le dictionnaire de l’énoncé pour `"DEECDDEBFACCECCEDBAEE"`, et `{’S’: 2, ’I’: 1, ’X’: 1, ’ ’: 1, ’A’: 3, ’N’: 2}` pour `txt`.)

**Question 6.** D’après la figure 2, l’arbre le plus prioritaire est celui de plus petit poids, le premier extrait est greffé à gauche, et un nouvel arbre est inséré avant les arbres de poids supérieur ou égal au sien. On range les symboles de même poids dans l’ordre de leur apparition dans le texte.

- Étape 0 : I(1), X(1), SP(1), S(2), N(2), A(3).

- Étape 1 : greffe de I et X (poids 2), insérée avant S : SP(1), \[I,X\](2), S(2), N(2), A(3).

- Étape 2 : greffe de SP et \[I,X\] (poids 3), insérée avant A : S(2), N(2), \[SP,\[I,X\]\](3), A(3).

- Étape 3 : greffe de S et N (poids 4) : \[SP,\[I,X\]\](3), A(3), \[S,N\](4).

- Étape 4 : greffe de \[SP,\[I,X\]\] et A (poids 6) : \[S,N\](4), \[\[SP,\[I,X\]\],A\](6).

- Étape 5 : greffe des deux derniers arbres : racine de poids 10.

![](figures/fa44685720d56c23.svg){ .tikz loading=lazy }

Comme plusieurs symboles ont le même nombre d’occurrences, d’autres ordres de départ donnent d’autres arbres, tout aussi corrects : ils conduisent tous à un texte codé de même longueur (25 bits, vérifié par programme sur tous les ordres possibles).

**Question 7.** Le poids de la racine est la somme des poids de toutes les feuilles, c’est-à-dire le nombre total de caractères du texte : 10.

**Question 8.** On utilise un parcours en profondeur (par exemple préfixe) depuis la racine, en mémorisant le chemin suivi : on ajoute 0 quand on descend à gauche, 1 quand on descend à droite, et quand on arrive sur une feuille, le chemin obtenu est le code de son symbole.

**Question 9.** Avec l’arbre de la question 6 :

| Symbole |  S  |  N  |  A  | SP  |  I   |  X   |
|:-------:|:---:|:---:|:---:|:---:|:----:|:----:|
|  Code   | 00  | 01  | 11  | 100 | 1010 | 1011 |

**Question 10.** Les feuilles de l’arbre ne sont pas toutes à la même profondeur : les codes n’ont donc pas tous le même nombre de bits (ici de 2 à 4 bits). Les symboles les plus fréquents sont près de la racine et ont les codes les plus courts, les symboles rares ont les codes les plus longs.

**Question 11.** On remplace chaque caractère de `SIX ANANAS` par son code :

`00 1010 1011 100 11 01 11 01 11 00`

soit `0010101011100110111011100`, c’est-à-dire 25 bits.

**Question 12.** Le texte passe de 80 bits à 25 bits. Le taux de compression vaut

$$\frac{80 - 25}{80} = \frac{55}{80} = 0{,}6875 \approx 69\ \%.$$

Cette valeur est bien comprise entre 20 % et 90 % : l’assertion de l’introduction est vérifiée sur cet exemple (il faudrait toutefois aussi transmettre la table de codage pour pouvoir décoder).

<span id="sb-2025-Asie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

!!! remarque "Attention"

    Un nom comme `numero-licence` n’est pas un identifiant SQL valide (il est lu comme une soustraction). Dans les requêtes ci-dessous, les attributs sont écrits avec un tiret bas (`numero_licence`, `id_kimono`…) ; une réponse utilisant les noms de l’énoncé est évidemment correcte. Toutes les requêtes ont été testées avec sqlite3.

**Question 1.** Un kimono est en cours de location lorsque la date de fin est la chaîne vide :

```text
SELECT id_kimono FROM location WHERE fin = '';
```

**Question 2.**

```text
SELECT COUNT(id_kimono) FROM kimono WHERE taille_kimono = 130;
```

(`COUNT(*)` convient aussi.)

**Question 3.** On fait une jointure entre `adherent` et `location` et on ne garde que la location du kimono 42 qui n’est pas terminée :

```text
SELECT nom, prenom
FROM adherent
JOIN location ON adherent.numero_licence = location.numero_licence
WHERE location.id_kimono = 42 AND location.fin = '';
```

**Question 4.**

```text
UPDATE adherent
SET taille_adherent = taille_adherent + 10
WHERE taille_adherent < 160;
```

**Question 5.** Le kimono 25 est peut-être référencé dans `location` (clé étrangère) : il faut d’abord supprimer ces locations, puis le kimono lui-même.

```text
DELETE FROM location WHERE id_kimono = 25;
DELETE FROM kimono WHERE id_kimono = 25;
```

Dans l’ordre inverse, la seconde suppression serait refusée tant qu’une location fait référence au kimono 25.

### Partie B

**Question 6.** `’M12102021NIRRE01’` (M pour masculin, date 12/10/2021, NIRRE pour les cinq premières lettres de NIRRER, et 01 s’il n’y a pas d’homonyme).

**Question 7.** Date de naissance : 23/09/1974 (adhérent de sexe masculin). Le nom de famille commence par MARTI : par exemple MARTIN ou MARTINEZ.

**Question 8.** `’STEPHANIE’`

**Question 9.** `tab_adherents[0][’numero-licence’]`

**Question 10.**

```text
def nombre_adherents(table, annee):
    compteur = 0
    for adherent in table:
        if adherent['annee'] == annee:
            compteur = compteur + 1
    return compteur
```

**Question 11.** On cherche d’abord la plus petite année de naissance, puis on garde tous les adhérents nés cette année-là. On part de `’2025’`, plus grande que toutes les années possibles.

```text
def adherent_plus_age(table):
    annee_min = '2025'
    for adherent in table:
        if adherent['annee'] < annee_min:
            annee_min = adherent['annee']
    resultat = []
    for adherent in table:
        if adherent['annee'] == annee_min:
            resultat.append(adherent)
    return resultat
```

**Question 12.** On reconstruit les 14 premiers caractères attendus (sexe, date JJMMAAAA, cinq premières lettres du nom, déjà en majuscules dans la table) et on les compare au début du numéro de licence :

```text
def verification_licence(adherent):
    attendu = adherent['sexe'] + adherent['jour'] + adherent['mois'] \
              + adherent['annee'] + extraire(adherent['nom'], 0, 5)
    numero = adherent['numero-licence']
    return extraire(numero, 0, 14) == attendu
```

Les fonctions des questions 10 à 12 ont été testées sur les deux adhérentes de l’énoncé et sur quelques adhérents ajoutés (dont deux nés la même année la plus ancienne, et un numéro de licence volontairement faux).

## Corrigé — session 2025 — Asie, jour 2

<span id="sb-2025-Asie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Asie-J2)

<span id="sb-2025-Asie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Accès et modification des données**

**Question 1.**

```text
        self.jour = jour
        self.mois = mois
        self.annee = annee
```

**Question 2.** `Date(1, 5, 2000)` représente le 1<sup>er</sup> mai 2000 (jour 1, mois 5, année 2000).

**Question 3.** `d = Date(19, 6, 2024)`

**Question 4.**

```text
    def get_annee(self):
        return self.annee
```

**Question 5.**

```text
    def set_mois(self, mois):
        self.mois = mois
```

**Question 6.** Février est le deuxième mois : il est à l’indice 1 de la liste.

```text
if self.est_bissextile():
      self.nb_jours_par_mois[1] = 29
```

**Partie B : sur l’année de l’instance courante**

**Question 7.**

```text
    def est_bissextile(self):
        if self.annee % 400 == 0:
            return True
        if self.annee % 4 == 0 and self.annee % 100 != 0:
            return True
        return False
```

(Testé : 2000 et 2024 sont bissextiles, 1900, 2025 et 2100 ne le sont pas.) On peut aussi écrire en une ligne : `return (self.annee % 4 == 0 and self.annee % 100 != 0) or self.annee % 400 == 0`.

**Question 8.** La méthode part de `nb_jours = 20` puis ajoute les mois précédents en remontant : `mois` vaut 1 (février, 28 jours, 2001 n’est pas bissextile) puis 0 (janvier, 31 jours). La console affiche `79` ($20 + 28 + 31$).

**Question 9.**

```text
def nb_jours_restants(self):
    j = 365
    if self.est_bissextile():
        j = 366
    return j - self.nb_jours_passes()
```

**Partie C : entre deux dates**

!!! remarque "Attention"

    Pour exécuter `nb_jours_depuis`, il faut écrire `Date(1, 1, annee)` (avec une majuscule) et aligner le dernier `return` sur le `for`. Par ailleurs, la méthode est fausse quand `other` est plus tôt dans la même année que `self` (il faudrait alors renvoyer `self.nb_jours_passes() - other.nb_jours_passes()`). Ces défauts ne changent pas les résultats demandés ci-dessous.

**Question 10.**

```text
>>> d1.nb_jours_depuis(d2)
0
>>> d1.nb_jours_depuis(d3)
-1
>>> d1.nb_jours_depuis(d4)
-1
>>> d1.nb_jours_depuis(d5)
731
```

- `d2` est la même date que `d1` : 0.

- `d3` (15 juillet 2024) est postérieure à `d1` dans la même année : $-1$.

- `d4` est dans une année postérieure : $-1$.

- `d5` (15 juin 2022) : `d1.nb_jours_passes()` $= 31+29+31+30+31+15 = 167$, `d5.nb_jours_restants()` $= 365 - 166 = 199$, puis on ajoute l’année 2023 (365 jours) : $167 + 199 + 365 = 731$ (deux ans, dont le 29 février 2024).

**Question 11.** On compare la date à celle du 1<sup>er</sup> janvier 1970 :

```text
def timestamp(self):
    d = Date(1, 1, 1970)
    return self.nb_jours_depuis(d) * 24 * 3600
```

Pour `Date(1, 1, 2024)` on obtient `1704067200`, qui est le timestamp du 1<sup>er</sup> janvier 2024 à minuit en temps universel (UTC) ; la valeur 1704063600 de l’énoncé correspond à minuit à l’heure de Paris (UTC+1), une heure plus tôt.

<span id="sb-2025-Asie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** C’est l’**ordonnanceur** (*scheduler*) du système d’exploitation.

**Question 2.** Un processus peut être **prêt** (il attend que le processeur lui soit attribué), **élu** (il est en cours d’exécution sur le processeur) ou **bloqué** (il attend une ressource, par exemple la fin d’une entrée-sortie). On ajoute parfois les états « nouveau » (en cours de création) et « terminé ».

**Question 3.** Proposition 2 : une **file**. Parmi les processus de même priorité, le premier arrivé doit être le premier servi (FIFO), ce qui est équitable : aucun processus n’est doublé par un processus arrivé après lui.

**Question 4.**

```text
class Processus:
    def __init__(self, PID, priorite, temps_CPU):
        self.priorite = priorite
        self.PID = PID
        self.temps_utilisation = 0
        self.temps_CPU = temps_CPU
```

**Question 5.** Dans la simulation de l’énoncé, un processus est ajouté au début de sa file et c’est le dernier élément de la file qui est élu.

```text
Cycle 1: CPU=P1  liste_files=[[P3, P2], [], []]
Cycle 2: CPU=P2  liste_files=[[P3], [P1], []]
Cycle 3: CPU=P3  liste_files=[[], [P2, P1], []]
Cycle 4: CPU=P3  liste_files=[[], [P2, P1], []]
Cycle 5: CPU=P1  liste_files=[[], [P2], [P3]]
```

- Cycle 3 : P2 est interrompu (P3 de même priorité 0 attend), passe en priorité 1 et rejoint P1 dans la deuxième file ; P3 est élu.

- Cycle 4 : seuls des processus de priorité 1 attendent, moins prioritaires que P3 (priorité 0) : P3 continue, sa priorité passe à 1. Les files ne changent pas.

- Cycle 5 : P2 et P1 ont la même priorité 1 que P3 : P3 est retiré, passe en priorité 2 et va dans la troisième file ; le plus ancien de la file de priorité 1, P1, est élu.

**Question 6.** À chaque fois qu’il s’exécute, le processus long voit sa valeur de priorité augmenter de 1 : au bout de quelques cycles elle vaut 4, puis éventuellement davantage, et elle ne diminue jamais. Or de nouveaux processus courts arrivent sans cesse avec la priorité 0 et occupent les files de priorité 0 à 3 : il y a toujours un processus plus prioritaire que le processus long qui attend. Il n’est donc plus jamais élu : c’est un phénomène de **famine**. (Une simulation avec un processus de durée 1000 et des processus courts renouvelés le confirme : il reste bloqué en priorité 4 après seulement 4 unités de temps d’exécution.)

**Question 7.** Pendant qu’il attend, le `temps_d_attente` du processus long augmente à chaque cycle. Dès qu’il dépasse `Max_Temps`, sa priorité est relevée ; en attendant assez longtemps, elle redevient la meilleure possible (0) et le processus finit par être élu. Chaque fois qu’il est élu, son temps d’utilisation augmente : il finit donc par atteindre 1000 et le processus termine. Plus aucun processus ne peut attendre indéfiniment.

**Question 8.** Les files sont rangées par priorité croissante : la première file non vide donne la meilleure priorité, qui est son indice.

```text
def meilleur_priorite(liste_files):
    for i in range(len(liste_files)):
        if len(liste_files[i]) > 0:
            return i
    return None
```

Sur l’exemple `[[], [p2], [p3, p1]]`, la fonction renvoie bien 1.

**Question 9.** On prend le plus ancien processus de la première file non vide (le dernier de la liste, comme dans la simulation de la question 5) :

```text
def prioritaire(liste_files):
    i = meilleur_priorite(liste_files)
    if i is None:
        return None
    return liste_files[i].pop()
```

**Question 10.** On convient que `gerer` renvoie le processus en cours d’exécution à la fin du cycle (`None` s’il n’y en a pas) et que `p` vaut `None` si aucun processus n’est en cours. On utilise une fonction auxiliaire qui place un processus au début de la file correspondant à sa priorité (en créant la file si besoin).

```text
def ajouter(p, liste_files):
    while len(liste_files) <= p.priorite:
        liste_files.append([])
    liste_files[p.priorite].insert(0, p)

def gerer(p, liste_files):
    if p is None:
        # aucun processus en cours : on en élit un (s'il y en a)
        return prioritaire(liste_files)
    if p.temps_utilisation == p.temps_CPU:
        # processus terminé : on le retire du processeur
        return None
    p.temps_utilisation = p.temps_utilisation + 1
    meilleure = meilleur_priorite(liste_files)
    ancienne_priorite = p.priorite
    p.priorite = p.priorite + 1
    if meilleure is not None and meilleure <= ancienne_priorite:
        # un processus au moins aussi prioritaire attend
        ajouter(p, liste_files)
        return prioritaire(liste_files)
    return p
```

En appelant `gerer` à chaque cycle à partir de `CPU = None` et `liste_files = [[P3, P2, P1], [], []]`, on retrouve exactement la simulation de la question 5.

\forestset{
  interne/.style={draw, rectangle, font=, inner sep=2pt},
  feuille/.style={draw, circle, inner sep=0pt, minimum size=4.2mm, font=},
  non/.style={edge label={node[midway,above left=-1pt,font=]{Non}}},
  oui/.style={edge label={node[midway,above right=-1pt,font=]{Oui}}},
  eN/.style={edge label={node[midway,left=-1pt,font=]{N}}},
  eO/.style={edge label={node[midway,right=-1pt,font=]{O}}},
}

<span id="sb-2025-Asie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

```text
SELECT nom_patient, prenom FROM Patient WHERE age > 60;
```

(Sur les données de l’énoncé : Woods Caroll.)

**Question 2.** Les symptômes sont dans la table `Symptome` :

```text
UPDATE Symptome SET toux = 'Non' WHERE nom_patient = 'Heartman';
```

**Question 3.** On joint `Diagnostic` et `Symptome` sur le nom du patient :

```text
SELECT COUNT(*)
FROM Diagnostic
JOIN Symptome ON Diagnostic.nom_patient = Symptome.nom_patient
WHERE Diagnostic.nom_maladie = 'Covid-19' AND Symptome.toux = 'Oui';
```

**Question 4.** (On lit `INSERT INTO Patient`, la table s’appelant `Patient`.) L’attribut `nom_patient` est la clé primaire de `Patient`, et la valeur `’Douglas’` y figure déjà (Bob Douglas). Deux enregistrements ne peuvent pas avoir la même clé primaire : la contrainte d’unicité est violée et l’insertion est refusée (sqlite3 : « UNIQUE constraint failed: Patient.nom_patient »).

**Question 5.** Le nom de famille ne permet pas d’identifier un patient. On peut prendre comme clé primaire de `Patient` le numéro de sécurité sociale `numero_secu`, propre à chaque personne, et remplacer dans `Symptome` et `Diagnostic` l’attribut `nom_patient` par `numero_secu` (clé primaire et clé étrangère vers `Patient`) :

`Patient(``numero_secu``, nom_patient, prenom, age)`

`Symptome(``#numero_secu``, toux, fievre, nausee, anosmie)`

`Diagnostic(``#numero_secu``, #nom_maladie)`

On peut aussi accepter : ajouter à `Patient` un identifiant entier unique `id_patient` servant de clé primaire (et de clé étrangère dans les autres tables).

**Partie B**

**Question 6.** Toux : oui (à droite), fièvre : oui (à droite), nausée : non (à gauche), anosmie : non (à gauche) : on arrive sur une feuille $+$. Le diagnostic est **positif**.

**Question 7.** L’assertion vérifie que le nœud n’est pas une feuille : seul un nœud interne porte un symptôme. Si on appelle `symptome` sur une feuille, le programme s’arrête avec une erreur `AssertionError` au lieu de renvoyer un diagnostic comme s’il s’agissait d’un symptôme.

**Question 8.** Attribut : `valeur` (ou `gauche`, `droit`). Méthode : `est_feuille` (ou `symptome`, `diagnostic`).

**Question 9.** (Le dictionnaire `patient` donné en exemple est celui du patient de la question 6.)

```text
def applique(arbre, patient):
    if arbre.est_feuille():
        return arbre.diagnostic()
    else:
        if patient[arbre.symptome()]:
            return applique(arbre.droit, patient)
        else:
            return applique(arbre.gauche, patient)
```

Testé sur l’arbre de la figure 1 : on retrouve le diagnostic négatif de l’exemple de l’énoncé et le diagnostic positif de la question 6.

**Question 10.** L’arbre est complet sur 5 niveaux : $1 + 2 + 4 + 8 + 16 = 31$ nœuds (15 nœuds internes et 16 feuilles).

**Question 11.** On applique la règle en partant du bas. Parmi les huit nœuds `anosmie`, six ont deux feuilles identiques et sont remplacés par une feuille ; puis, sous « toux oui, fièvre oui », le nœud `nausee` a maintenant deux feuilles $+$ et est remplacé à son tour par $+$. Aucune autre réduction n’est possible. On obtient un arbre de taille 17 :

\begin{forest}
for tree={s sep=2mm, l sep=7mm, anchor=north}
[toux, interne
  [fievre, interne, non
    [nausee, interne, non
      [anosmie, interne, non [$-$, feuille, eN] [$+$, feuille, eO]]
      [$-$, feuille, oui]]
    [nausee, interne, oui
      [$+$, feuille, non]
      [$-$, feuille, oui]]]
  [fievre, interne, oui
    [nausee, interne, non
      [$+$, feuille, non]
      [anosmie, interne, oui [$-$, feuille, eN] [$+$, feuille, eO]]]
    [$+$, feuille, oui]]]
\end{forest}

(Vérifié par programme : l’arbre réduit donne le même diagnostic que l’arbre de départ pour les 16 combinaisons de symptômes.)

**Question 12.** On réduit d’abord les deux sous-arbres, puis on teste le nœud lui-même (en utilisant l’attribut `droit` de la classe `Noeud`) :

```text
def reduire(self):
    """fonction récursive qui réduit la taille d'un arbre de
    décision sans changer les décisions prises"""
    if self.est_feuille():
        return
    self.gauche.reduire()
    self.droit.reduire()
    if self.gauche.est_feuille() and self.droit.est_feuille() \
       and self.gauche.valeur == self.droit.valeur :
        self.valeur = self.gauche.valeur
        self.gauche = None
        self.droit = None
```

!!! remarque "Attention"

    La dernière ligne de l’énoncé est `self.droite = ...` : il faut écrire `self.droit = None`, sinon le nœud n’est jamais reconnu comme une feuille et la réduction ne remonte pas dans l’arbre.

**Partie C**

**Question 13.**

```text
def verifie(num_secu):
    n = num_secu // 100
    k = num_secu % 100
    return (n + k) % 97 == 0
```

Les quatre numéros de l’exercice sont bien formés ; en changeant le dernier chiffre de 207053523800187, la fonction renvoie `False`.

**Question 14.** Il faut que $n + k$ soit un multiple de 97. Si $r$ est le reste de la division de $n$ par 97, il suffit d’ajouter $97 - r$ :

```text
def cle(n):
    return 97 - n % 97
```

Par exemple, `cle(2070535238001)` renvoie 87, la clé de l’énoncé. La clé obtenue est comprise entre 1 et 97, donc s’écrit bien sur deux chiffres.

## Corrigé — session 2025 — Polynésie, jour 1

<span id="sb-2025-Polynesie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Polynesie-J1)

<span id="sb-2025-Polynesie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** $R_1$ est directement relié à $R_2$, $R_4$ et $R_5$ (aucun routeur traversé) ; $R_6$ n’est relié qu’à $R_5$ et $R_4$ :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage <span class="math inline"><em>R</em><sub>1</sub></span> (RIP)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">destination</td>
<td style="text-align: center;">prochain saut</td>
<td style="text-align: center;">distance</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>3</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>4</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>4</sub></span></td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>5</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>5</sub></span></td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>6</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>5</sub></span></td>
<td style="text-align: center;">1</td>
</tr>
</tbody>
</table>

(Pour $R_3$, le prochain saut $R_4$ convient aussi, avec la même distance 1.)

**Question 2.** La requête suit la route $LAN_1 \to R_1 \to R_5 \to R_6 \to$ Internet : un seul routeur intermédiaire ($R_5$) entre $R_1$ et $R_6$.

**Question 3.** Les coûts valent 100 pour 1 Mbps, 10 pour 10 Mbps et 1 pour 100 Mbps. Les liaisons à 1 Mbps sont très coûteuses : les meilleurs chemins passent par $R_2$ puis par les liaisons à 100 Mbps.

<table>
<thead>
<tr>
<th colspan="4" style="text-align: left;">Table de routage <span class="math inline"><em>R</em><sub>1</sub></span> (OSPF)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">destination</td>
<td style="text-align: center;">prochain saut</td>
<td style="text-align: center;">distance</td>
<td style="text-align: left;">chemin (détail)</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">10</td>
<td style="text-align: left;"><span class="math inline"><em>R</em><sub>1</sub><em>R</em><sub>2</sub></span> : 10</td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>3</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">11</td>
<td style="text-align: left;"><span class="math inline"><em>R</em><sub>1</sub><em>R</em><sub>2</sub><em>R</em><sub>3</sub></span> : <span class="math inline">10 + 1</span></td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>4</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">12</td>
<td style="text-align: left;"><span class="math inline"><em>R</em><sub>1</sub><em>R</em><sub>2</sub><em>R</em><sub>3</sub><em>R</em><sub>4</sub></span> : <span class="math inline">10 + 1 + 1</span></td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>5</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">13</td>
<td style="text-align: left;"><span class="math inline"><em>R</em><sub>1</sub><em>R</em><sub>2</sub><em>R</em><sub>3</sub><em>R</em><sub>4</sub><em>R</em><sub>5</sub></span> : <span class="math inline">10 + 1 + 1 + 1</span></td>
</tr>
<tr>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>6</sub></span></td>
<td style="text-align: center;"><span class="math inline"><em>R</em><sub>2</sub></span></td>
<td style="text-align: center;">14</td>
<td style="text-align: left;"><span class="math inline"><em>R</em><sub>1</sub><em>R</em><sub>2</sub><em>R</em><sub>3</sub><em>R</em><sub>4</sub><em>R</em><sub>5</sub><em>R</em><sub>6</sub></span> : <span class="math inline">10 + 1 + 1 + 1 + 1</span></td>
</tr>
</tbody>
</table>

(Par exemple, $R_1R_4$ direct coûte 100 et $R_1R_2R_4$ coûte 20, plus que 12.)

**Question 4.** $LAN_1 \to R_1 \to R_2 \to R_3 \to R_4 \to R_5 \to R_6 \to$ Internet (coût 14).

**Question 5.** Sans $R_2$, $R_1$ ne peut sortir que par une liaison à 1 Mbps (coût 100), vers $R_4$ ou vers $R_5$. La nouvelle route est $LAN_1 \to R_1 \to R_5 \to R_6 \to$ Internet, de distance $100 + 1 = 101$ (le chemin $R_1R_4R_5R_6$ coûte 102).

**Partie B**

**Question 6.** $168 = (10101000)_2$, $1 = (00000001)_2$, $100 = (01100100)_2$ :

|   machine (binaire)   | 11000000 | 10101000 | 00000001 | 01100100 |
|:---------------------:|:--------:|:--------:|:--------:|:--------:|
|   masque (binaire)    | 11111111 | 11000000 | 00000000 | 00000000 |
|   réseau (binaire)    | 11000000 | 10000000 | 00000000 | 00000000 |
| réseau (déc. pointée) |   192    |   128    |    0     |    0     |

L’adresse du réseau est `192.128.0.0`.

**Question 7.**

|     réseau (binaire)     | 11000000 | 10000000 | 00000000 | 00000000 |
|:------------------------:|:--------:|:--------:|:--------:|:--------:|
|     masque (binaire)     | 11111111 | 11000000 | 00000000 | 00000000 |
|   complément du masque   | 00000000 | 00111111 | 11111111 | 11111111 |
|   broadcast (binaire)    | 11000000 | 10111111 | 11111111 | 11111111 |
| broadcast (déc. pointée) |   192    |   191    |   255    |   255    |

L’adresse de broadcast est `192.191.255.255`.

**Question 8.** Le masque `255.255.0.0` garde les deux premiers octets :

- adresse du réseau : `172.16.0.0` ;

- adresse de broadcast : `172.16.255.255` ;

- il reste 16 bits pour numéroter les machines, soit $2^{16} = 65\,536$ adresses, moins l’adresse du réseau et celle de broadcast : $65\,534$ adresses de machines. La passerelle `172.16.255.254` en occupe déjà une : le serveur peut donc distribuer $65\,533$ adresses.

*Remarque : l’énoncé ne précise pas s’il faut décompter la passerelle ; la réponse $65\,534$ est aussi acceptable si on ne la retire pas.*

**Question 9.**

```text
            tmp.append(ip[i] & crible[i])
        return ".".join([str(x) for x in tmp])
```

`join` attend des chaînes de caractères : il faut convertir les entiers avec `str`. On obtient bien `’192.128.0.0’` pour l’exemple.

**Question 10.** On ajoute 1 au dernier octet ; s’il atteint 256, il repasse à 0 et on propage une retenue sur l’octet précédent. Les octets sont traités de droite à gauche, donc chaque nouvel octet est placé *devant* la liste :

```text
            valeur, retenue = somme % 256, somme // 256
            liste_suivante = [str(valeur)] + liste_suivante
```

Les deux exemples du docstring donnent bien `’192.168.1.101’` et `’192.168.2.0’`.

<span id="sb-2025-Polynesie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** État de départ : ![](figures/e31edb45bcf1252f.svg){ .tikz .tikz-inline loading=lazy }. On peut jouer :

- la case 1 (toujours jouable) : on y pose un pion, d’où ![](figures/79c8d6b793ea58bd.svg){ .tikz .tikz-inline loading=lazy } ;

- la case 3, qui suit la première case remplie (la case 2) : on enlève son pion, d’où ![](figures/fd7a583b8e29f10a.svg){ .tikz .tikz-inline loading=lazy }.

**Question 2.**

```text
def initialiser(n):
    tab = []
    for i in range(n):
        tab.append(False)
    return tab
```

**Question 3.**

```text
def victoire(tab):
    for etat_case in tab:
        if etat_case == False:
            return False
    return True
```

**Question 4.**

```text
def indice_premiere_case_occupee(tab):
    for i in range(len(tab)):
        if tab[i]:
            return i
    return None
```

**Question 5.** La case d’indice 0 est toujours jouable ; une autre case n’est jouable que si le baguenaudier n’est ni vide ni rempli et si elle suit la première case remplie :

```text
def coup_valide(tab, case):
    if case < 0 or case >= len(tab):
        return False
    if case == 0:
        return True
    premiere = indice_premiere_case_occupee(tab)
    if premiere is None or victoire(tab):
        return False
    return case == premiere + 1
```

Sur la situation de la figure 1, seules les cases d’indices 0 et 3 (cases 1 et 4) sont jouables. On peut aussi accepter une version sans le test `victoire(tab)` : il ne change le résultat que pour un baguenaudier entièrement rempli.

**Question 6.**

```text
def changer_case(tab, case):
    if coup_valide(tab, case):
        tab[case] = not tab[case]
    return tab
```

Les trois exemples de l’énoncé sont vérifiés.

**Question 7.**

```text
        print('Vider case ' + str(n))
```

**Question 8.** `vider(3)` appelle `vider(1)`, affiche « Vider case 3 », appelle `remplir(1)` puis `vider(2)` (qui appelle `vider(0)`, affiche « Vider case 2 », appelle `remplir(0)` et `vider(1)`). Affichage :

```text
Vider case 1
Vider case 3
Remplir case 1
Vider case 2
Vider case 1
```

**Question 9.** Pour remplir $n$ cases : on remplit les $n-1$ premières, on vide les $n-2$ premières (la case $n-1$ reste remplie et est la première remplie), on remplit la case $n$, puis on remplit à nouveau les $n-2$ premières.

```text
def remplir(n):
    if n == 1:
        print('Remplir case 1')
    elif n > 1:
        remplir(n-1)
        vider(n-2)
        print('Remplir case ' + str(n))
        remplir(n-2)
```

En simulant les coups affichés, `remplir(3)` et `remplir(4)` redonnent exactement les suites d’états des figures 2 et 3, et chaque coup est valide.

**Question 10.** Non, ce code n’est pas adapté.

- Le nombre de coups double environ à chaque case ajoutée (1, 2, 5, 10, 21, 42… coups pour $n = 1, 2, 3\ldots$, de l’ordre de $2^{n+1}/3$) : pour 2000 cases, il faudrait de l’ordre de $10^{600}$ affichages, ce qui ne se terminerait jamais en pratique.

- De plus, `vider(2000)` commence par une chaîne de 1000 appels imbriqués (`vider(1998)`, `vider(1996)`…) : la limite de récursion de Python (1000 par défaut) est dépassée et le programme s’arrête sur une `RecursionError`.

<span id="sb-2025-Polynesie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `gen_mdp(12, True, True, False)` (toute longueur supérieure ou égale à 8 convient).

**Question 2.** D’après la table ASCII, les minuscules ont les codes 97 à 122, les majuscules 65 à 90, et les caractères spéciaux encadrés les codes 33 à 47 et 58 à 64 :

```text
    minuscules = [chr(i) for i in range(97, 123)]
    majuscules = [chr(i) for i in range(65, 91)]
    caracteres_speciaux = [chr(i) for i in range(33, 48)] \
                          + [chr(i) for i in range(58, 65)]
```

**Question 3.**

```text
    if cont_min:
        jeu_caracteres = jeu_caracteres + minuscules
    if cont_maj:
        jeu_caracteres = jeu_caracteres + majuscules
    if cont_spe:
        jeu_caracteres = jeu_caracteres + caracteres_speciaux
```

**Question 4.** On tire un indice au hasard entre 0 et `n - 1` :

```text
        mot_de_passe = mot_de_passe + jeu_caracteres[randint(0, n - 1)]
```

**Question 5.** Avec `gen_mdp(12, True, False, True)`, chaque caractère est tiré au hasard dans l’ensemble des minuscules et des caractères spéciaux. Rien n’oblige le mot de passe obtenu à contenir au moins un caractère de chaque catégorie : il peut, par hasard, n’être formé que de minuscules (ou que de caractères spéciaux), ce que le site refusera.

**Partie B**

**Question 6.** L’attribut `mot_de_passe` est la clé primaire de la table `compte` : deux enregistrements ne peuvent pas avoir la même valeur pour cet attribut. Le SGBD refuserait donc l’insertion d’un second compte avec un mot de passe déjà présent.

**Question 7.**

```text
SELECT url FROM site;
```

**Question 8.**

```text
UPDATE compte
SET mot_de_passe = 'yhTS?d@UTJe'
WHERE mot_de_passe = '@rDfohpj!&';
```

**Question 9.** Un mot de passe non renouvelé depuis plus d’un an au 20 mars 2025 a une date de renouvellement antérieure au 20 mars 2024 :

```text
SELECT DISTINCT id_site
FROM compte
WHERE renouvellement < '2024-03-20';
```

**Question 10.** Avec le format AAAA-MM-JJ, l’ordre lexicographique des chaînes est le même que l’ordre chronologique des dates (on compare d’abord l’année, puis le mois, puis le jour). Ce n’est pas le cas avec JJ-MM-AAAA : par exemple `’02-01-2025’` \< `’15-06-2020’` alors que le 2 janvier 2025 est postérieur au 15 juin 2020. Les comparaisons et les tris sur `renouvellement` sont donc corrects.

**Question 11.**

```text
SELECT compte.utilisateur, compte.mot_de_passe
FROM compte
JOIN site ON site.id = compte.id_site
WHERE site.nom_site = 'Votremailp'
ORDER BY compte.renouvellement;
```

**Question 12.** Les informations d’un site (nom, URL) ne sont stockées qu’une seule fois, même si Alice y a plusieurs comptes : on évite la redondance, et un changement d’URL se fait en modifiant une seule ligne, sans risque d’incohérence entre plusieurs copies.

**Partie C**

**Question 13.** Depuis le répertoire `Documents`, on remonte dans `home` avec `..` :

```text
chiffrement('gestionnaire.db', '../Perso/secret.db', '../Perso/cle')
```

(Les chemins absolus `’/home/Documents/gestionnaire.db’`, `’/home/Perso/secret.db’` et `’/home/Perso/cle’` conviennent aussi.)

**Question 14.** $\texttt{A3} = 1010\,0011$ et $\texttt{59} = 0101\,1001$, donc $\texttt{A3}~\text{XOR}~\texttt{59} = 1111\,1010$, soit **FA** en hexadécimal.

**Question 15.** On examine les quatre cas possibles :

| `a` | `b` | `a XOR b` | `(a XOR b) XOR b` |
|:---:|:---:|:---------:|:-----------------:|
|  0  |  0  |     0     |         0         |
|  0  |  1  |     1     |         0         |
|  1  |  0  |     1     |         1         |
|  1  |  1  |     0     |         1         |

La dernière colonne est égale à la colonne `a` : $(a \text{ XOR } b) \text{ XOR } b = a$.

**Question 16.** Le chiffrement est **symétrique** : la même clé sert à chiffrer et à déchiffrer. D’après la question 15, appliquer à nouveau le XOR avec la clé au fichier chiffré redonne le fichier d’origine (il suffit d’appeler `chiffrement` sur `secret.db` avec la même clé).

**Question 17.** Les droits `-rw-r--r--` donnent le droit de lecture au groupe `eleves` et à tous les autres utilisateurs : n’importe qui sur la machine peut copier `secret.db` et tenter de le déchiffrer. Alice doit retirer ces droits avec `chmod 600 secret.db` (ou `chmod go-r secret.db`), pour obtenir `-rw-------`. Elle doit surtout protéger de la même façon le fichier `cle` : si un autre utilisateur peut le lire, il déchiffre le fichier immédiatement.

**Partie D**

**Question 18.**

- P1 : respectée. Le mot de passe est la clé primaire de `compte` : deux comptes ne peuvent pas avoir le même mot de passe.

- P2 : partiellement respectée. `gen_mdp` produit des mots de passe aléatoires de la longueur voulue, avec minuscules, majuscules et caractères spéciaux, mais jamais de chiffres, et sans garantir la présence de chaque catégorie (question 5).

- P3 : à surveiller. Alice ne communique pas ses mots de passe, mais tant que les droits du fichier chiffré (et de la clé) laissent les autres utilisateurs le lire, ses mots de passe sont exposés ; une fois les droits corrigés, la pratique est respectée.

- P4 : respectée. Alice construit justement un gestionnaire de mots de passe, qui les mémorise dans une base et les génère aléatoirement.

## Corrigé — session 2025 — Polynésie, jour 2

<span id="sb-2025-Polynesie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Polynesie-J2)

<span id="sb-2025-Polynesie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : La classe `Carte`**

**Question 1.**

```text
class Carte:
    def __init__(self, valeur):
        self.valeur = valeur
        self.TdB = self.calcul_TdB()
```

**Question 2.** Les règles se cumulent : on additionne les têtes de bœuf de chaque règle vérifiée, et on en met une seule si aucune règle ne s’applique.

```text
    def calcul_TdB(self):
        tdb = 0
        if self.valeur % 11 == 0:
            tdb = tdb + 5
        if self.valeur % 10 == 0:
            tdb = tdb + 3
        if self.valeur % 10 == 5:
            tdb = tdb + 2
        if tdb == 0:
            tdb = 1
        return tdb
```

On obtient bien 7 pour la carte 55, et par exemple 5 pour 22, 3 pour 100, 2 pour 15 et 1 pour 7.

**Question 3.**

```text
    def est_superieure_a(self, autre):
        return self.valeur > autre.valeur
```

**Partie B : La classe `Paquet`**

**Question 4.**

```text
        for carte in self.contenu:
            print(carte.valeur)
```

```text
        self.contenu.append(carte)
```

**Question 5.**

```text
    def nombre_TdB(self):
        total = 0
        for carte in self.contenu:
            total = total + carte.TdB
        return total
```

**Question 6.** On fait 10 tours ; à chaque tour, chaque joueur reçoit la première carte restante du paquet, qui en est retirée avec `pop(0)` :

```text
    def distribuer(self, nbr):
        paquets = [Paquet([]) for i in range(nbr)]
        for tour in range(10):
            for j in range(nbr):
                carte = self.contenu.pop(0)
                paquets[j].ajouter_carte(carte)
        return paquets
```

Avec 2 joueurs, chacun reçoit 10 cartes et il en reste 84 dans le paquet initial.

**Partie C : La classe `Joueur`**

**Question 7.** `J1 = Joueur("Joueur 1", L[0])`

**Question 8.**

```text
jeu = [Carte(i) for i in range(1, 105)]
```

```text
jeu_initial = Paquet(jeu)
```

```text
distri = jeu_initial.distribuer(2)
```

<span id="sb-2025-Polynesie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

```text
SELECT nom
FROM champignon
WHERE lamelle = 'oui' AND couleur = 'orange';
```

**Question 2.** Un champignon sans pied a un pied de longueur 0, et la taille 15 doit être comprise entre la taille minimale et la taille maximale du chapeau :

```text
SELECT nom
FROM champignon
WHERE pied_min = 0 AND pied_max = 0
  AND chapeau_min <= 15 AND chapeau_max >= 15;
```

**Question 3.** C’est l’attribut `id_ordre`.

**Question 4.**

```text
SELECT champignon.nom
FROM champignon
JOIN ordre ON ordre.id = champignon.id_ordre
WHERE ordre.classe = 'agaricomycètes';
```

**Question 5.** L’ordre des amanitales a l’identifiant 4 :

```text
INSERT INTO champignon (id, nom, id_ordre, lamelle, couleur,
                        chapeau_min, chapeau_max, pied_min, pied_max)
VALUES (56, 'amanite solitaire', 4, 'oui', 'blanc', 6, 20, 4, 10);
```

(Sans la liste des attributs, il faut donner les valeurs dans l’ordre des colonnes de la table.)

**Question 6.**

- ordre (id, nom, classe)

- toxicite (id_tox, type, effets)

- champignon (id, nom, #id_ordre, lamelle, couleur, chapeau_min, chapeau_max, pied_min, pied_max, #id_toxicite)

où `#id_ordre` référence `ordre.id` et `#id_toxicite` référence `toxicite.id_tox`.

**Question 7.** La toxicité « très toxique » a l’identifiant 1 :

```text
UPDATE champignon
SET id_toxicite = 1
WHERE nom = 'amanite citrine';
```

**Question 8.**

```text
SELECT champignon.nom
FROM champignon
JOIN ordre ON ordre.id = champignon.id_ordre
JOIN toxicite ON toxicite.id_tox = champignon.id_toxicite
WHERE ordre.nom = 'amanitales' AND toxicite.type = 'très toxique';
```

**Partie B**

**Question 9.**

```text
for e in liste_champi:
    if e.saison == 'été':
        print(e.nom)
```

**Question 10.** L’attribut `cuisson` du lactaire délicieux vaut `’12 minutes à feu moyen’`. Le test `c.cuisson == 'feu moyen'` compare les deux chaînes en entier : elles ne sont pas égales (la première contient d’autres caractères), donc le résultat est `False`, même si l’information « feu moyen » figure bien dans la cuisson.

*Remarque : tel qu’il est écrit, ce programme ne peut pas s’exécuter, car `return` n’est permis qu’à l’intérieur d’une fonction ; on raisonne en supposant ces lignes placées dans une fonction.*

**Question 11.** On cherche le mot `’moyen’` dans le texte de la cuisson, sans exiger l’égalité des chaînes :

```text
def cuisson_feu_moyen(liste_champi):
    for c in liste_champi:
        if c.nom == 'Lactaire délicieux':
            return recherche_textuelle(c.cuisson, 'moyen')
```

Pour le lactaire délicieux, cette fonction renvoie `True`. (`recherche_textuelle` cherche un seul mot ; c’est pourquoi on cherche `’moyen’` plutôt que `’feu moyen’`.) On peut aussi accepter `recherche_textuelle(c.cuisson, 'feu moyen')` si l’on admet que la fonction sait aussi chercher une expression de plusieurs mots.

<span id="sb-2025-Polynesie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une pile fonctionne selon le principe « dernier entré, premier sorti » (LIFO) : on ajoute (empiler) et on retire (dépiler) les éléments au même endroit, le sommet. L’élément retiré est toujours le dernier ajouté.

**Question 2.** Une file fonctionne selon le principe « premier entré, premier sorti » (FIFO) : on ajoute (enfiler) les éléments en queue et on les retire (défiler) en tête. L’élément retiré est toujours le plus ancien.

**Question 3.** La relation « être voisin » est symétrique : si un mot diffère d’un autre d’une seule lettre, l’inverse est vrai aussi. Une arête sans orientation suffit donc pour relier deux mots voisins.

**Question 4.** *gars* et *mars* sont voisins, *mars* et *mors*, *mors* et *ours*, *ours* et *purs*. Toutes les autres paires de mots sont à distance 2 (par exemple *mars* et *ours*). Le graphe est donc une chaîne :

![](figures/f1621dafacf954e8.svg){ .tikz loading=lazy }

**Partie B**

**Question 5.**

```text
def chaine_vers_tab(mot):
    tab_lettres = []
    for lettre in mot:
        tab_lettres.append(lettre)
    return tab_lettres
```

**Question 6.** `tab` contient au départ les quatre lettres de `mot1`. Pour chaque lettre de `mot2` qui est encore dans `tab`, on en retire une seule occurrence : chaque lettre commune aux deux mots est ainsi « appariée » une seule fois, quelle que soit sa position. À la fin, `tab` ne contient plus que les lettres de `mot1` qui n’ont pas de correspondante dans `mot2` : ce sont exactement les lettres qu’il faut changer. Comme les deux mots ont le même nombre de lettres, `len(tab)` est bien le nombre minimum de lettres à modifier, c’est-à-dire la distance. Par exemple, `distance(’mars’, ’mors’)` vaut 1 (il reste `[’a’]`).

**Question 7.**

```text
def renvoie_voisins(mot):
    tab_voisins = []
    for voisin_possible in TAB_MOTS:
        if distance(mot, voisin_possible) == 1:
            tab_voisins.append(voisin_possible)
    return tab_voisins
```

Avec `TAB_MOTS = [’gars’, ’mars’, ’mors’, ’ours’, ’purs’]`, on retrouve les résultats donnés dans la partie C. (Le mot lui-même n’est pas renvoyé, car sa distance à lui-même vaut 0.)

**Partie C**

**Question 8.** Suite de l’exécution :

- Troisième tour de boucle (`mot` vaut `’gars’`, différent de `’ours’`) :

  - on défile `’mors’` ;

  - ses voisins sont `’mars’`, déjà dans `parent`, et `’ours’`, qui n’y est pas : `’ours’` a pour parent `’mors’` et on l’enfile ;

  - `parent = {’mars’: None, ’gars’: ’mars’, ’mors’: ’mars’, ’ours’: ’mors’}` ;

  - `file_voisins` contient uniquement `’ours’`.

- Quatrième tour de boucle (`mot` vaut `’mors’`, différent de `’ours’`) :

  - on défile `’ours’` ;

  - ses voisins sont `’mors’`, déjà dans `parent`, et `’purs’`, qui a pour parent `’ours’` et que l’on enfile ;

  - `parent = {’mars’: None, ’gars’: ’mars’, ’mors’: ’mars’, ’ours’: ’mors’, ’purs’: ’ours’}` ;

  - `file_voisins` contient uniquement `’purs’`.

- La file n’est pas vide, mais `mot` vaut maintenant `’ours’`, le mot final : la boucle s’arrête et la fonction renvoie le dernier dictionnaire `parent`.

**Question 9.** On remonte de parent en parent ; le mot de départ a pour parent `None` :

```text
def renvoie_pile(parent, mot_final):
    ma_pile = Pile()
    mot = mot_final
    while mot != None:
        ma_pile.empiler(mot)
        mot = parent[mot]
    return ma_pile
```

**Question 10.** Le sommet de la pile est le mot de départ : en dépilant, on obtient les mots dans l’ordre du chemin.

```text
def construit_chemin(ma_pile):
    tab = []
    while not ma_pile.est_vide():
        mot = ma_pile.depiler()
        tab.append(mot)
    return tab
```

**Question 11.**

```text
def chercher_chemin(mot_depart, mot_final):
    parent = dic_parent(mot_depart, mot_final)
    ma_pile = renvoie_pile(parent, mot_final)
    return construit_chemin(ma_pile)
```

`chercher_chemin(’mars’, ’ours’)` renvoie `[’mars’, ’mors’, ’ours’]`.

## Corrigé — session 2025 — Métropole, jour 1

<span id="sb-2025-Metropole-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Metropole-J1)

<span id="sb-2025-Metropole-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une clé primaire doit avoir une valeur différente pour chaque enregistrement. Or le numéro de série n’est unique que pour une même marque : deux guitares de marques différentes peuvent avoir le même. C’est le cas dans l’extrait : la Gibson d’`id` 4 et la Fender d’`id` 8 ont toutes les deux le numéro `81757532`.

**Question 2.**

| `marque` |     `modele`     |
|:--------:|:----------------:|
|  Gibson  | Les Paul Goldtop |
|  Fender  |   Stratocaster   |

**Question 3.**

```text
SELECT annee
FROM inventaire
WHERE modele = 'Les Paul Standard';
```

**Question 4.**

```text
SELECT modele, annee
FROM inventaire
WHERE marque = 'Gibson'
ORDER BY annee;
```

(`ORDER BY annee` trie par ordre croissant ; on peut écrire `ORDER BY annee ASC`. On peut aussi n’afficher que la colonne `modele`.)

**Question 5.**

```text
UPDATE inventaire
SET annee = 1957
WHERE id = 1;
```

**Partie B**

**Question 6.** Une clé étrangère doit faire référence à une clé primaire qui existe déjà. On crée donc d’abord la table `marque` (sans clé étrangère), puis la table `modele` (qui fait référence à `marque`), et enfin la table `guitare` (qui fait référence à `modele`).

**Question 7.** On joint `guitare` et `modele` pour connaître le nom du modèle.

```text
SELECT guitare.num_ser, guitare.annee
FROM guitare
JOIN modele ON guitare.id_modele = modele.id
WHERE modele.nom = 'Les Paul Standard';
```

Sur l’extrait : (@90663, 1959) et (81757532, 1987).

**Question 8.**

```text
DELETE FROM guitare
WHERE id = 3;
```

**Question 9.** On insère d’abord la marque, puis le modèle, puis la guitare, pour respecter les contraintes de clés étrangères.

```text
INSERT INTO marque VALUES (3, 'BC Rich');
INSERT INTO modele VALUES (5, 'Mockingbird', 3);
INSERT INTO guitare VALUES (9, 5, 1992, '92R', 5000);
```

**Question 10.**

```text
SELECT SUM(guitare.prix)
FROM guitare
JOIN modele ON guitare.id_modele = modele.id
WHERE modele.nom = 'Stratocaster';
```

Sur l’extrait, on obtient $200\,000 + 15\,000 = 215\,000$ euros.

<span id="sb-2025-Metropole-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.**

```text
tache1 = Tache(1, 'Répondre aux e-mails', 45)
tache2 = Tache(2, 'Ranger ma chambre', 60)
```

**Question 2.**

```text
def avancer(self, n):
    self.duree_restante = self.duree_restante - n
```

**Question 3.** La tâche est terminée quand la durée restante est négative ou nulle.

```text
def est_terminee(self):
    return self.duree_restante <= 0
```

**Question 4.** La tâche 6 (priorité 2) se place après les tâches de priorité 3 et avant celles de priorité 1 ; la tâche 7 (priorité 4) se place après la tâche 3, de même priorité mais insérée avant elle :

<code>&#91;début&#93; (&lt;t3&gt;, 4) (&lt;t7&gt;, 4) (&lt;t1&gt;, 3) (&lt;t2&gt;, 3) (&lt;t6&gt;, 2) (&lt;t4&gt;, 1) (&lt;t5&gt;, 1) &#91;fin&#93;</code>

**Question 5.** `f.defiler()` renvoie le premier élément <code>(&lt;t3&gt;, 4)</code> et le retire de la file ; `f.defiler()[0]` vaut donc la tâche <code>&lt;t3&gt;</code>. La file devient :

<code>&#91;début&#93; (&lt;t1&gt;, 3) (&lt;t2&gt;, 3) (&lt;t4&gt;, 1) (&lt;t5&gt;, 1) &#91;fin&#93;</code>

**Question 6.** `f.examiner()` renvoie <code>(&lt;t3&gt;, 4)</code> sans le retirer ; `f.examiner()[1]` vaut donc `4` (la priorité). La file est inchangée :

<code>&#91;début&#93; (&lt;t3&gt;, 4) (&lt;t1&gt;, 3) (&lt;t2&gt;, 3) (&lt;t4&gt;, 1) (&lt;t5&gt;, 1) &#91;fin&#93;</code>

**Question 7.**

```text
def ajouter_file_prio(f, t, p):
    f_aux = File()
    while not f.est_vide() and f.examiner()[1] >= p:
        f_aux.enfiler(f.defiler())
    f_aux.enfiler((t, p))
    while not f.est_vide():
        f_aux.enfiler(f.defiler())
    while not f_aux.est_vide():
        f.enfiler(f_aux.defiler())
```

Le test `not f.est_vide()` doit être placé en premier : grâce à l’évaluation paresseuse du `and`, on n’appelle pas `examiner` sur une file vide.

**Question 8.** Les $m$ éléments de `f` passent tous une fois dans `f_aux` (deux premières boucles), puis les $m + 1$ éléments de `f_aux` reviennent dans `f`. Chaque opération sur une file étant en temps constant, le coût est de l’ordre de $2m + 1$ opérations : il est **linéaire** en $m$, en $O(m)$, dans tous les cas (et donc dans le pire des cas).

**Question 9.** Ordre des blocs de 25 minutes (durée restante après le bloc entre parenthèses) :

|    Bloc    | Tâche | Remarque                             |
|:----------:|:-----:|:-------------------------------------|
|     1      |  t3   | reste 65, remise en file derrière t7 |
|     2      |  t7   | reste $-5$ : terminée                |
|  3, 4, 5   |  t3   | reste 40, 15, puis terminée          |
|     6      |  t1   | reste 20, remise derrière t2         |
|     7      |  t2   | reste 35, remise derrière t1         |
|     8      |  t1   | terminée                             |
|   9, 10    |  t2   | reste 10, puis terminée              |
| 11, 12, 13 |  t6   | reste 35, 10, puis terminée          |
|     14     |  t4   | reste 5, remise derrière t5          |
|     15     |  t5   | reste 5, remise derrière t4          |
|     16     |  t4   | terminée                             |
|     17     |  t5   | terminée                             |

Soit : t3, t7, t3, t3, t3, t1, t2, t1, t2, t2, t6, t6, t6, t4, t5, t4, t5.

**Question 10.**

```text
def planning(f):
    ordre = []
    while not f.est_vide():
        tache, prio = f.defiler()
        tache.avancer(25)
        ordre.append(tache)
        if not tache.est_terminee():
            ajouter_file_prio(f, tache, prio)
    return ordre
```

Avec l’exemple de l’énoncé, on obtient bien <code>&#91;&lt;t3&gt;, &lt;t3&gt;, &lt;t3&gt;, &lt;t3&gt;, &lt;t1&gt;, &lt;t2&gt;, &lt;t1&gt;, &lt;t2&gt;, &lt;t2&gt;&#93;</code>.

<span id="sb-2025-Metropole-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Les adresses valides sont **(a) 192.168.20.2** et **(b) 192.168.20.157** : elles sont dans le réseau 192.168.20.0/24 du café 1 et ne sont ni l’adresse du réseau, ni l’adresse de diffusion, ni une adresse déjà utilisée. L’adresse (c) est impossible (261 \> 255) et l’adresse (d) appartient au réseau 192.168.24.0, qui n’est pas celui du café 1.

**Question 2.** Avec le masque 255.255.255.0, la partie machine est le dernier octet ; l’adresse de diffusion a tous ses bits machine à 1 : **192.168.20.255**.

**Question 3.** Le dernier octet permet $2^8 = 256$ adresses, dont 2 réservées (adresse du réseau 192.168.20.0 et adresse de diffusion 192.168.20.255) : il reste 254 adresses pour les machines. Quatre sont déjà utilisées après l’installation : l’interface du routeur 2 (192.168.20.1), les deux bornes (192.168.20.10 et 192.168.20.11) et la nouvelle borne. On peut donc encore connecter $254 - 4 = \textbf{250}$ machines.

**Question 4.** Il faut 8 adresses, soit $8 = 2^3$ : 3 bits suffisent pour la partie machine. La partie réseau peut donc occuper $32 - 3 = 29$ bits : la longueur maximale du masque est **29 bits** (masque 255.255.255.248). Avec 30 bits, il ne resterait que $2^2 = 4$ adresses.

**Partie B**

**Question 5.** D’après la Figure 1, le réseau 192.168.30.0 (café 2) est relié au routeur 3, joignable par l’interface 172.16.4.1 ; le réseau 172.16.1.0 relie les routeurs 1 et 4, il est joignable par le routeur 1 via l’interface 172.16.3.1.

| Réseau destination | Interface de sortie | Prochain routeur | Nombre de sauts |
|:------------------:|:-------------------:|:----------------:|:---------------:|
|    192.168.30.0    |     172.16.4.1      |    172.16.4.2    |        1        |
|     172.16.1.0     |     172.16.3.1      |    172.16.3.2    |        1        |

**Question 6.** Le réseau **192.168.10.0** (siège social) peut aussi être atteint en 2 sauts en passant par le routeur 3 puis le routeur 4 au lieu du routeur 1 puis du routeur 4. La ligne pourrait donc être :

| 192.168.10.0 | 172.16.4.1 | 172.16.4.2 |  2  |
|:------------:|:----------:|:----------:|:---:|

*Remarque :* contrairement à ce qu’annonce l’énoncé, un second réseau convient aussi : le réseau 172.16.0.0 (entre les routeurs 1 et 3) peut être atteint en 1 saut par le routeur 1, avec la ligne `172.16.0.0 | 172.16.3.1 | 172.16.3.2 | 1`. Les deux réponses sont correctes.

**Question 7.** Internet est relié au routeur 1 ; on y va donc par l’interface 172.16.3.1 :

| Réseau destination | Interface de sortie | Prochain routeur |
|:------------------:|:-------------------:|:----------------:|
|       autre        |     172.16.3.1      |    172.16.3.2    |

**Partie C**

**Question 8.**

- Fast Ethernet : $\dfrac{10^9}{10^8} = 10$ ;

- Fibre optique : $\dfrac{10^9}{10^9} = 1$.

**Question 9.** Coûts des liaisons : 1-4 Ethernet (100), 1-3 Ethernet (100), 3-4 Fibre (1), 1-2 Fast Ethernet (10), 2-3 Fast Ethernet (10). Les routes possibles du routeur 1 au routeur 4 :

- 1 $\to$ 4 : 100 ;

- 1 $\to$ 3 $\to$ 4 : $100 + 1 = 101$ ;

- 1 $\to$ 2 $\to$ 3 $\to$ 4 : $10 + 10 + 1 = 21$.

La route de coût minimal est **1 $\to$ 2 $\to$ 3 $\to$ 4**, de coût **21**.

**Question 10.** $192 = (11000000)_2$, $168 = (10101000)_2$, $20 = (00010100)_2$ et $12 = (00001100)_2$ :

```text
'11000000.10101000.00010100.00001100'
```

**Question 11.** La boucle ne s’arrête avant la fin que si deux caractères diffèrent. La dernière instruction `return` n’est donc exécutée que si les 35 caractères des deux chaînes sont identiques, c’est-à-dire si les deux adresses IP sont égales.

**Question 12.** Une adresse ne précède pas une adresse égale, d’où `False` en ligne 7.

```text
            return True
```

```text
            return False
    return False
```

**Question 13.** Attributs : `adresse_ip`, `interface`, `passerelle`, `cout`, `gauche`, `droite` (un seul suffit, par exemple `adresse_ip`). Méthode : `est_vide` (ou `__init__`).

**Question 14.** Par convention, l’arbre vide est celui dont l’adresse IP est la chaîne vide :

```text
        return self.adresse_ip == ''
```

**Question 15.** Le routeur doit chercher très souvent une destination dans sa table. Dans un arbre binaire de recherche, on descend d’un seul côté à chaque comparaison : le coût d’une recherche est proportionnel à la hauteur de l’arbre, de l’ordre de $\log_2 n$ si l’arbre est équilibré ($n$ étant le nombre de lignes), au lieu d’un coût de l’ordre de $n$ pour une recherche dans une liste non triée. L’ajout d’une ligne garde aussi les adresses ordonnées sans tout retrier.

**Question 16.** On ne crée les sous-arbres vides que si l’arbre était vide, puis on écrit une seule fois les quatre affectations :

```text
    def modifie(self, adresse_ip,
                interface, passerelle,
                cout):
        if self.est_vide():
            self.gauche = Abr('','','',0)
            self.droite = Abr('','','',0)
        self.adresse_ip = adresse_ip
        self.interface  = interface
        self.passerelle = passerelle
        self.cout       = cout
```

**Question 17.** On descend à gauche si l’adresse cherchée précède celle du nœud. Les adresses étant stockées en notation décimale pointée (comme dans les tables de routage), on les convertit en binaire avant d’appeler `precede` :

```text
        elif precede(ip_bin(adresse_ip), ip_bin(self.adresse_ip)):
```

Si l’on suppose au contraire que les adresses sont déjà stockées en notation binaire, on écrit simplement `elif precede(adresse_ip, self.adresse_ip):`.

## Corrigé — session 2025 — Métropole, jour 2

<span id="sb-2025-Metropole-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-Metropole-J2)

\forestset{
  dot/.style={circle, fill, inner sep=1.4pt},
  lf/.style={circle, draw, inner sep=1pt, minimum size=5.5mm, font=},
  un/.style={edge label={node[midway, fill=white, inner sep=1pt, font=]{1}}},
  ze/.style={edge label={node[midway, fill=white, inner sep=1pt, font=]{0}}},
}

<span id="sb-2025-Metropole-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Depuis la racine on descend à droite (0), puis à gauche (1), puis à droite (0) : l’espace est codé par `010`.

**Question 2.** On découpe le mot en descendant dans l’arbre à partir de la racine, et on revient à la racine à chaque feuille atteinte :

$$\texttt{00}\,|\,\texttt{011}\,|\,\texttt{1010}\,|\,\texttt{1111}\,|\,\texttt{11001}\,|\,\texttt{1001}
\quad\longrightarrow\quad
\texttt{e}\,\texttt{s}\,\texttt{p}\,\texttt{i}\,\texttt{o}\,\texttt{n}$$

Le texte codé est **espion**.

**Question 3.** La longueur du code d’un symbole est la profondeur de sa feuille. Un **parcours en largeur** visite les nœuds niveau par niveau, donc les feuilles par profondeur croissante : il donne les symboles par taille d’encodage croissante.

**Partie B**

**Question 4.** Le nombre total d’occurrences est $7 \times 1 + 2 \times 2 + 3 + 2 \times 4 = 22$, dont la moitié vaut 11. En parcourant le tableau dans l’ordre, les neuf premiers symboles (i, u, c, o, d, «,», p, n, j) totalisent $7 \times 1 + 2 + 2 = 11$ et les trois derniers (s, \_, e) totalisent $3 + 4 + 4 = 11$. Les deux totaux sont égaux : c’est le partage le plus équilibré possible, celui de la Figure 2.

**Question 5.** La hauteur de l’arbre de la Figure 3 est **5** (chemin de la racine jusqu’aux feuilles `o` ou `d`). Elle représente la longueur maximale, en bits, du code d’un symbole : les symboles les plus longs à coder (`o` et `d`) utilisent 5 bits.

**Question 6.** Le texte comporte 22 symboles. En ASCII, il occupe 22 octets, soit $22 \times 8 = 176$ bits.

Avec le codage de Shannon-Fano (arbre de la Figure 3), on additionne, pour chaque symbole, son nombre d’occurrences multiplié par la longueur de son code :

$$\underbrace{4 \times 4}_{\texttt{i,u,c,p}} + \underbrace{2 \times 5}_{\texttt{o,d}}
+ \underbrace{1 \times 4}_{\texttt{,}} + \underbrace{2 \times 4 + 2 \times 4}_{\texttt{n,j}}
+ \underbrace{3 \times 3}_{\texttt{s}} + \underbrace{4 \times 3}_{\texttt{\_}}
+ \underbrace{4 \times 2}_{\texttt{e}} = 75 \text{ bits},$$

soit $75 / 8 \approx 9{,}4$, donc 10 octets. On passe de 22 octets à environ 10 octets : environ deux fois moins.

**Question 7.** Dans « chiffrer », les occurrences sont : c : 1, h : 1, i : 1, e : 1, f : 2, r : 2 (total 8). On sépare en {c, h, i, e} (4) et {f, r} (4), puis {c, h, i, e} en {c, h} (2) et {i, e} (2), et ainsi de suite :

\begin{forest}
for tree={grow=south, edge={-}, l sep=7mm, s sep=4mm, anchor=center}
[, dot
  [, dot, un
    [, dot, un [c, lf, un][h, lf, ze]]
    [, dot, ze [i, lf, un][e, lf, ze]]]
  [, dot, ze [f, lf, un][r, lf, ze]]]
\end{forest}

Codes : c = `111`, h = `110`, i = `101`, e = `100`, f = `01`, r = `00`. (L’ordre des symboles de même nombre d’occurrences peut varier, ce qui donne d’autres arbres tout aussi valables.)

**Partie C**

**Question 8.**

```text
            dico[symbole] = dico[symbole] + 1
```

```text
            dico[symbole] = 1
```

**Question 9.**

```text
def somme_occ(tab):
    total = 0
    for symbole, nb_occ in tab:
        total = total + nb_occ
    return total
```

**Question 10.** On continue la recherche dans le sous-tableau qui contient le symbole :

```text
            return "1" + shannon(symbole, t1)
```

```text
            return "0" + shannon(symbole, t2)
```

**Question 11.** Chaque appel récursif porte sur `t1` ou `t2`, qui sont des parties de `tab` non vides, donc strictement plus courtes que `tab`. La longueur du tableau diminue strictement à chaque appel ; elle finit par valoir 1, et l’on est alors dans le cas de base, qui ne fait pas d’appel récursif.

*Remarque :* ce raisonnement suppose que `separe` renvoie deux sous-tableaux non vides. C’est le cas pour le texte de l’exercice, mais pas toujours avec le code donné : pour `[(’a’, 1), (’b’, 3)]`, `separe` renvoie le tableau entier et un tableau vide, et `shannon` ne termine pas. Il suffit d’écrire `while moitie > somme and i < len(tab) - 1:` dans `separe` pour garantir que `t2` n’est jamais vide.

**Question 12.**

```text
def encode_shannon(texte):
    dico = creer_dico_occ(texte)
    tab = creer_tab_trie(dico)
    mot_binaire = ""
    for symbole in texte:
        mot_binaire = mot_binaire + shannon(symbole, tab)
    return mot_binaire
```

Pour `’je pense, donc je suis’`, on obtient bien un mot de 75 bits.

<span id="sb-2025-Metropole-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Une clé primaire doit identifier chaque adhérent de façon unique. Or plusieurs adhérents peuvent porter le même nom (des membres d’une même famille, par exemple) : l’attribut `nom` ne peut donc pas être une clé primaire.

**Question 2.** La requête affiche le nom et l’éditeur de chaque jeu de la ludothèque, les lignes étant classées par ordre alphabétique du nom du jeu.

**Question 3.**

```text
SELECT nomJeu
FROM emprunt
WHERE dateRendu IS NULL;
```

**Question 4.**

```text
SELECT DISTINCT adherent.nom, adherent.prenom
FROM adherent
JOIN emprunt ON adherent.idAdherent = emprunt.idAdherent
WHERE emprunt.nomJeu = 'Catan';
```

(`DISTINCT` évite de répéter un adhérent qui a emprunté plusieurs fois le jeu.)

**Question 5.**

```text
UPDATE emprunt
SET dateRendu = '2025-06-03'
WHERE idEmprunt = 1538;
```

**Question 6.**

```text
SELECT nomJeu, categorie
FROM jeu
WHERE anneeSortie >= 2010 AND ageMinimum < 10;
```

**Question 7.** Une participation relie un adhérent à un événement. La table `participation` contient donc deux clés étrangères :

- `#idAdherent`, qui fait référence à l’attribut `idAdherent` de la table `adherent` ;

- `#nomEvenement`, qui fait référence à l’attribut `nom` (clé primaire) de la table `evenement`.

**Question 8.** On parcourt la liste `liste` construite par le programme : chaque apparition d’un jeu ajoute 1 à son compteur.

```text
dict_emprunts = {}
for nom in liste:
    if nom in dict_emprunts:
        dict_emprunts[nom] = dict_emprunts[nom] + 1
    else:
        dict_emprunts[nom] = 1
```

**Question 9.** On cherche d’abord les trois plus grands nombres d’emprunts *distincts*, puis on range sur chaque marche les jeux qui ont ce nombre d’emprunts, de la troisième à la première place.

```text
def creer_podium(dict_emprunts):
    # les trois plus grands nombres d'emprunts distincts
    meilleurs = []
    for k in range(3):
        maxi = -1
        for jeu in dict_emprunts:
            n = dict_emprunts[jeu]
            if n > maxi and not (n in meilleurs):
                maxi = n
        if maxi != -1:
            meilleurs.append(maxi)
    # marches de la troisième place à la première
    podium = []
    for k in range(len(meilleurs) - 1, -1, -1):
        marche = []
        for jeu in dict_emprunts:
            if dict_emprunts[jeu] == meilleurs[k]:
                marche.append(jeu)
        podium.append(marche)
    return podium

podium = creer_podium(dict_emprunts)
```

Avec le dictionnaire de l’exemple, on obtient `[["Agricola", "Puerto Rico", "Caylus"], ["Codenames", "Dominion"], ["Terraforming Mars"]]` (l’ordre des jeux à égalité sur une même marche est sans importance). S’il y a moins de trois nombres d’emprunts différents, le podium a simplement moins de marches.

<span id="sb-2025-Metropole-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A - La méthode du *masque jetable***

**Question 1.**

```text
  11 (L)   8 (I)   1 (B)  17 (R)   4 (E)  message
+  4 (E)  24 (Y)  16 (Q)  12 (M)  19 (T)  masque
= 15      32      17      29      23      somme
= 15 (P)   6 (G)  17 (R)   3 (D)  23 (X)  somme modulo 26
```

Le message chiffré est **PGRDX**.

**Question 2.**

```text
def indice(L, element):
    for i in range(len(L)):
        if L[i] == element:
            return i
```

**Question 3.**

```text
def lettres_vers_indices(chaine):
    resultat = []
    for caractere in chaine:
        resultat.append(indice(alphabet, caractere))
    return resultat
```

**Question 4.**

```text
    for k in range(n):
        ind = indices_msg[k] + indices_cle[k]
        if ind >= 26:
            ind = ind - 26
        indices_msg_chiffre.append(ind)
    msg_chiffre = indices_vers_lettres(indices_msg_chiffre)
    return msg_chiffre
```

**Question 5.** La clé `’GFTZ’` (4 caractères) est plus courte que le message `’RESEAU’` (6 caractères). La condition de l’assertion de la ligne 2 est fausse : l’exécution s’arrête avec une erreur `AssertionError: impossible` et aucun message chiffré n’est renvoyé.

**Question 6.** On soustrait le rang de la lettre du masque à celui de la lettre chiffrée, et on ajoute 26 si le résultat est négatif :

```text
   6 (G)  12 (M)   4 (E)   3 (D)   7 (H)  message chiffré
-  5 (F)  21 (V)   4 (E)   8 (I)  19 (T)  masque
=  1      -9       0      -5     -12      différence
=  1 (B)  17 (R)   0 (A)  21 (V)  14 (O)  différence modulo 26
```

Le message déchiffré est **BRAVO**.

**Question 7.** On fait l’opération inverse du chiffrement : pour chaque position, on soustrait le rang de la lettre de la clé au rang de la lettre du message chiffré ; si le résultat est négatif, on lui ajoute 26 (calcul modulo 26). On convertit enfin les rangs obtenus en lettres.

**Question 8.**

```text
    indices_msg_dechiffre = []
    for k in range(n):
        ind = indices_msg[k] - indices_cle[k]
        if ind < 0:
            ind = ind + 26
        indices_msg_dechiffre.append(ind)
    msg_dechiffre = indices_vers_lettres(indices_msg_dechiffre)
    return msg_dechiffre
```

**Partie B - Sécurisation des communications**

**Question 9.** Dans un chiffrement **symétrique**, la même clé (secrète, partagée par les deux interlocuteurs) sert à chiffrer et à déchiffrer. Dans un chiffrement **asymétrique**, chaque personne possède une paire de clés : une clé publique, que tout le monde peut connaître et qui sert à chiffrer, et une clé privée, gardée secrète, qui seule permet de déchiffrer ce qui a été chiffré avec la clé publique correspondante.

**Question 10.** Bob déchiffre le message avec **sa clé privée**, qu’il est le seul à posséder.

**Question 11.** La clé publique de Bob est connue de tous : n’importe qui peut chiffrer un message avec elle et l’envoyer à Bob en prétendant être Alice. Rien, dans ce protocole, ne prouve à Bob l’identité de l’expéditeur (il n’y a pas d’authentification, par exemple par une signature d’Alice). Une tierce personne placée entre eux (attaque de l’homme du milieu) peut aussi intercepter les messages d’Alice et les remplacer par les siens.

**Question 12.** HTTPS est le protocole HTTP sécurisé par TLS. Au début de la connexion :

- le serveur envoie au client son certificat, signé par une autorité de certification, qui contient sa clé publique et permet au client de vérifier l’identité du serveur ;

- le client et le serveur utilisent le chiffrement asymétrique pour se mettre d’accord sur une clé de session secrète ;

- ensuite, tous les échanges HTTP sont chiffrés avec cette clé de session, par un algorithme symétrique.

**Question 13.** Le chiffrement asymétrique seul ne suffit pas : il ne garantit pas l’identité de l’interlocuteur (question 11) et il est beaucoup plus lent que le chiffrement symétrique, donc mal adapté au chiffrement de grandes quantités de données. HTTPS combine les avantages des deux : certificats pour l’authentification du serveur, asymétrique seulement pour échanger la clé de session, puis symétrique, rapide, pour toutes les données.

**Partie C - Réseaux**

**Question 14.** Aucun des 4 paquets envoyés n’a reçu de réponse (100 % de pertes) : Marc s’est trompé d’adresse. Il a tapé 192.168.**100**.115, qui n’appartient pas au réseau 192.168.110.0/24 de l’entreprise. L’adresse du poste de Bob est 192.168.110.115 ; il faut exécuter :

```text
ping 192.168.110.115
```

**Question 15.** $11100000_2 = 128 + 64 + 32 = 224$ : le masque est **255.255.255.224**.

**Question 16.** Le masque comporte 27 bits à 1 ; il reste $32 - 27 = 5$ bits pour la partie hôte, soit $2^5 = 32$ adresses, de 192.168.110.96 à 192.168.110.127. Parmi elles, l’adresse du sous-réseau (192.168.110.96) et l’adresse de diffusion (192.168.110.127) sont réservées : on peut attribuer **30 adresses** à des machines. (Si, comme le texte de l’énoncé pour le réseau /24, on compte toutes les adresses, on trouve 32.)

**Question 17.** $134 = 128 + 4 + 2$, donc $134 = (10000110)_2$.

**Question 18.** On calcule le sous-réseau de chaque poste (ET bit à bit du dernier octet avec 224) :

- Zoé : $10000110 \text{ ET } 11100000 = 10000000 = 128$, sous-réseau 192.168.110.128 ;

- Bob : sous-réseau 192.168.110.96 (vu dans l’énoncé) ;

- Marc : $153 = (10011001)_2$, et $10011001 \text{ ET } 11100000 = 10000000 = 128$, sous-réseau 192.168.110.128.

Zoé et Marc sont dans le même sous-réseau, Bob dans un autre. C’est donc la **commande n°2** (`ping 192.168.110.153`, vers le poste de Marc) qui a reçu les 4 réponses.

*Remarque :* cette réponse suppose qu’aucune route n’est configurée entre les sous-réseaux. Si les routeurs qui les relient sont correctement configurés, le ping vers Bob pourrait lui aussi aboutir.

## Corrigé — session 2025 — Pays étrangers, sujet PE2

<span id="sb-2025-PaysEtrangers-PE2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-PaysEtrangers-PE2)

<span id="sb-2025-PaysEtrangers-PE2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Les quatre mots comptent $2 + 9 + 4 + 2 = 17$ caractères. Pour atteindre 25 caractères, il faut ajouter $25 - 17 = 8$ espaces.

**Question 2.** Il y a 3 emplacements inter-mots. $8 = 3 \times 2 + 2$ : chaque emplacement reçoit 2 espaces, et les 2 espaces restantes vont aux deux premiers emplacements (de gauche à droite). On obtient 3, 3 et 2 espaces : c’est la troisième proposition, `An---algorithm---must--be`.

**Question 3.** Il faut au moins une espace entre deux mots consécutifs, soit `nb_mots - 1` espaces au minimum :

```text
    assert nb_caracteres + nb_mots - 1 <= justification
```

**Question 4.**

```text
        return liste_mots[0] + " " * nb_espace_total
```

```text
            reponse = reponse + " " * (q + 1) \
```

```text
            reponse = reponse + " " * q \
```

Avec les quatre mots de la question 1 et une justification de 25, la fonction renvoie bien `’An   algorithm   must  be’`.

**Partie B**

**Question 5.** On parcourt les mots dans l’ordre en remplissant la ligne courante.

- On place le premier mot sur la ligne ; la longueur de la ligne est alors sa longueur.

- Pour chaque mot suivant, on calcule la longueur qu’aurait la ligne si on lui ajoutait une espace puis ce mot. Si cette longueur est inférieure ou égale à la justification, on ajoute le mot à la ligne. Sinon, on revient à la ligne après le mot précédent : le mot courant commence une nouvelle ligne, dont la longueur est celle de ce mot.

- Quand tous les mots ont été placés, la dernière ligne se termine au dernier mot.

**Question 6.**

```text
    for (debut, fin) in decoupage:
        ligne_justifiee = \
            ajout_espace(liste_mots[debut:fin], justification)
        print(ligne_justifiee)
```

**Partie C**

**Question 7.** Le nombre d’espaces supplémentaires vaut $15 - (\text{nombre de caractères}) - (\text{nombre de mots} - 1)$, et le coût en est le carré :

| début | fin + 1 | mots | caractères | espaces supplémentaires | coût |
|:-----:|:-------:|:----:|:----------:|:-----------------------:|:----:|
|   0   |    2    |  2   |     11     |            3            |  9   |
|   2   |    4    |  2   |     6      |            8            |  64  |
|   4   |    7    |  3   |     8      |            5            |  25  |
|   7   |    8    |  1   |     8      |            7            |  49  |

On retrouve bien le coût total $9 + 64 + 25 + 49 = 147$.

**Question 8.**

```text
def cout(i, j, liste_mots, justification):
    nb_caracteres = 0
    for k in range(i, j):
        nb_caracteres = nb_caracteres + len(liste_mots[k])
    nb_caracteres = nb_caracteres + (j - i - 1)  # espaces inter-mots
    if nb_caracteres > justification:
        return 1000000
    return (justification - nb_caracteres) ** 2
```

Les trois exemples de l’énoncé donnent bien 9, 1000000 et 1.

**Question 9.** Entre deux mots consécutifs, on choisit de revenir à la ligne ou non : avec $n$ mots, il y a $n - 1$ choix binaires, donc $2^{n-1}$ découpages possibles. Pour $n \geq 50$, cela fait au moins $2^{49} \approx 5{,}6 \times 10^{14}$ découpages : les tester tous prendrait beaucoup trop de temps. Ce n’est pas raisonnable.

**Question 10.** Pour chaque indice `i`, il y a un appel à `cout` avant la boucle interne, puis un appel par valeur de `j` entre `i+1` et `n-1`, soit $n - i$ appels. Au total : $n + (n-1) + \dots + 1 = \dfrac{n(n+1)}{2}$ appels, c’est-à-dire de l’ordre de $n^2$ (complexité quadratique).

**Question 11.** En notant $c(i, j)$ le coût de la ligne formée des mots d’indices $i$ à $j-1$, pour tout $i$ entre 0 et $n-1$ :

$$\texttt{cout\_mini}[i] = \min\Bigl( c(i, n)\ ;\ \min_{i \lt  j \lt  n} \bigl(c(i, j) + \texttt{cout\_mini}[j]\bigr) \Bigr)$$

`cout_mini[i]` est le coût minimal pour justifier les mots de l’indice $i$ jusqu’à la fin : soit tous ces mots tiennent sur une seule ligne, soit la première ligne s’arrête avant le mot $j$ et on justifie au mieux la suite à partir de $j$. Le calcul se fait de $i = n-1$ jusqu’à $i = 0$, car `cout_mini[i]` utilise les valeurs d’indice plus grand.

**Question 12.** Le coût du découpage optimal de tout le texte est `cout_mini[0]`. Il suffit de modifier la dernière ligne :

```text
    return decoupage, cout_mini[0]
```

(et d’indiquer `-> tuple` dans la signature). Sur les huit mots de la citation avec une justification de 15, on obtient le découpage `[(0, 2), (2, 5), (5, 8)]` de coût 19.

<span id="sb-2025-PaysEtrangers-PE2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Une feuille : par exemple le nœud `(j,1)` (ou `(e,2)`, `(u,3)`…). La racine est le nœud `( -j-f-e-l-i-p-t-a-u,19)`.

**Question 2.** Pour atteindre `p` depuis la racine, on va à droite, à droite, à gauche puis à gauche : la profondeur du nœud `p` est **4** et son code est **1100**.

**Question 3.** La longueur du code d’un caractère est égale à la profondeur de sa feuille. Les caractères les plus fréquents ont donc les codes les plus courts : comme ils reviennent souvent dans la phrase, la suite binaire obtenue est plus courte, et la compression meilleure.

**Question 4.**

```text
        self.nom = nom
        self.nb_occu = nb_occu
        self.fils_g = fils_g
        self.fils_d = fils_d
```

```text
        return '(' + self.nom + ',' + str(self.nb_occu) + ')'
```

**Question 5.**

```text
def liste_occurrences(chaine):
    dico = {}
    for c in chaine:
        if c in dico:
            dico[c] = dico[c] + 1
        else:
            dico[c] = 1
    liste_res = []
    for cle in dico:
        liste_res.append((cle, dico[cle]))
    return liste_res
```

On retrouve la liste de l’exemple, dans le même ordre (ordre de première apparition).

**Question 6.** On cherche la position `j` du premier élément de la liste triée qui a strictement plus d’occurrences, et on insère l’élément à cette position :

```text
def tri_liste(liste_a_trier):
    liste_triee = []
    for i in range(0, len(liste_a_trier)):
        element = liste_a_trier[i]
        j = 0
        while (j < len(liste_triee) and
                element[1] >= liste_triee[j][1]):
            j = j + 1
        liste_triee.insert(j, element)
    return liste_triee
```

**Question 7.** Chaque caractère devient une feuille (sans fils) :

```text
def conversion_en_noeuds(liste_tuples):
    liste_noeuds = []
    for (c, nb) in liste_tuples:
        liste_noeuds.append(Noeud(c, nb, None, None))
    return liste_noeuds
```

**Question 8.**

```text
def insere_noeud(noeud, liste_noeud):
    j = 0
    while j < len(liste_noeud) and noeud.nb_occu > liste_noeud[j].nb_occu:
        j = j + 1
    liste_noeud.insert(j, noeud)
```

**Question 9.**

```text
def construit_arbre(liste):
    while len(liste) > 1:
        noeud1 = liste.pop(0)
        noeud2 = liste.pop(0)
        nom_noeud_pere = noeud1.nom + "-" + noeud2.nom
        nb_occu_noeud_pere = noeud1.nb_occu + noeud2.nb_occu
        noeud_pere = Noeud(nom_noeud_pere, nb_occu_noeud_pere, noeud1, noeud2)
        insere_noeud(noeud_pere, liste)
    return liste[0]
```

En enchaînant `liste_occurrences`, `tri_liste`, `conversion_en_noeuds` et `construit_arbre` sur `’julie fuit la pluie’`, on obtient exactement l’arbre de la figure 1 et les codes de l’exemple de `codage_arbre`.

**Question 10.** C’est un **dictionnaire** : ses clés sont les caractères et ses valeurs les codes binaires (chaînes de caractères).

**Question 11.**

```text
def compresse(texte, codes):
    resultat = ''
    for c in texte:
        resultat = resultat + codes[c]
    return resultat
```

<span id="sb-2025-PaysEtrangers-PE2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La grande roue est l’objet `a4` : `a4.duree = 12`

**Question 2.** `a2.voisines[2]` est le tuple `(a4, 4)` (troisième voisine des Petits chevaux) et son élément d’indice 1 est **4** : il faut 4 minutes pour aller des Petits chevaux à la Grande roue.

**Question 3.** La ligne 7 indique les voisines du Train fantôme (`a3`) avec la durée du trajet : le Grand huit à 5 minutes, les Petits chevaux à 3 minutes et la Grande roue à 6 minutes.

**Question 4.**

```text
a4.voisines = [(a2,4), (a3,6)]
```

**Question 5.** Une allée entre deux attractions peut être parcourue dans les deux sens, avec la même durée : si A est voisine de B, B est voisine de A. Un graphe non orienté suffit.

**Question 6.** On additionne les durées des trois attractions et des deux trajets : $11 + 7 + 6 + 3 + 9 = 36$ minutes (Grand huit, trajet de 7 min, Petits chevaux, trajet de 3 min, Train fantôme).

**Question 7.** Il n’y a pas d’arête entre le Grand huit (`a1`) et la Grande roue (`a4`) : on ne peut pas aller directement de l’une à l’autre, donc ce tableau n’est pas un chemin du graphe.

**Question 8.**

```text
def sont_voisines(attr1, attr2):
    for (voisine, duree) in attr1.voisines:
        if voisine == attr2:
            return True
    return False
```

**Question 9.** Deux attractions consécutives du tableau doivent toujours être voisines :

```text
def est_balade(tab):
    for i in range(len(tab) - 1):
        if not sont_voisines(tab[i], tab[i + 1]):
            return False
    return True
```

**Question 10.** C’est un **parcours en profondeur** (récursif) : on explore entièrement les voisines de la première voisine avant de passer à la suivante.

**Question 11.** Avec la ligne 8 écrite à la question 4 (`a4.voisines = [(a2,4), (a3,6)]`) :

- `a4` est placée en premier ;

- on visite `a2`, voisine de `a4` : elle est ajoutée ;

- depuis `a2`, on visite `a1`, voisine de `a2` : elle est ajoutée ;

- depuis `a1`, `a2` est déjà vue ; on visite `a3`, voisine de `a1` : elle est ajoutée.

Le tableau `balade` vaut `[a4, a2, a1, a3]`.

*Remarque : la réponse dépend de l’ordre des voisines choisi à la question 4. Avec `a4.voisines = [(a3,6), (a2,4)]`, on obtient `[a4, a3, a1, a2]`.*

**Question 12.** On part de `a3`, placée en premier. Sa première voisine `a1` est ajoutée ; depuis `a1`, `a2` est voisine de `a1` et est ajoutée ; les voisines de `a2` sont déjà vues. On revient à `a3` : `a2` est déjà vue, puis on visite `a4`, mais `a4` n’est pas voisine de la dernière attraction placée (`a2`) avec les nouvelles listes : elle n’est pas ajoutée. Le tableau vaut `[a3, a1, a2, None]`.

**Question 13.** `deja_vues` est un **dictionnaire** (on l’initialise avec `{}` et on écrit `deja_vues[attr.nom] = True`). Il mémorise les attractions déjà visitées, ce qui évite de passer deux fois par la même attraction et de boucler indéfiniment sur les cycles du graphe.

**Partie B**

**Question 14.** Une clé primaire est un attribut (ou un groupe d’attributs) dont la valeur identifie chaque enregistrement d’une relation de façon unique. Une clé étrangère est un attribut d’une relation dont les valeurs doivent être des valeurs de la clé primaire d’une autre relation : elle fait le lien entre les deux relations (ici, `photo.id_visiteur` référence `visiteur.id`).

**Question 15.**

```text
SELECT DISTINCT nom, prenom
FROM visiteur
WHERE date = '2025-01-11';
```

**Question 16.** Les dates de 2024 sont comprises entre `’2024-01-01’` et `’2024-12-31’` :

```text
SELECT SUM(prix)
FROM photo
JOIN visiteur ON visiteur.id = photo.id_visiteur
WHERE visiteur.nom = 'TURING' AND visiteur.prenom = 'Alan'
  AND visiteur.date >= '2024-01-01' AND visiteur.date <= '2024-12-31';
```

**Question 17.** Ils voulaient connaître les noms et prénoms des visiteurs pris en photo sur la Grande roue à 12 h 34 le 26 juillet 2024 (par exemple pour retrouver les personnes concernées par un incident survenu à ce moment-là).

**Question 18.** Le prix ne dépend plus seulement de la photo mais du support choisi. On peut :

- créer une relation `support` (`id` : int, `nom` : text, `prix` : float) qui décrit chaque format ou support (A5, A6, poster, porte-clé…) ;

- retirer l’attribut `prix` de la relation `photo` ;

- créer une relation `achat` (`id` : int, `#id_photo` : int, `#id_support` : int, `quantite` : int) qui associe une photo à un support commandé, avec deux clés étrangères vers `photo` et `support`.

Une même photo peut ainsi être vendue sur plusieurs supports.

## Corrigé — session 2025 — Pays étrangers (sujet 4)

<span id="sb-2025-PaysEtrangers-PE4-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-PaysEtrangers-PE4)

<span id="sb-2025-PaysEtrangers-PE4-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Une clé primaire doit avoir une valeur différente pour chaque enregistrement. Or deux joueuses, Elsa et Emma, ont le même nom (Benard) : `nom` ne peut pas être une clé primaire.

**Question 2.**

```text
SELECT nom, prenom
FROM joueurs
WHERE genre = 2;
```

Résultat : Panais Lise, Benard Elsa, Benard Emma.

**Question 3.** Les identifiants 1 à 5 sont pris : on choisit 6 (Nathan est un joueur : genre 1).

```text
INSERT INTO joueurs
VALUES (6, 'Gervais', 'Nathan', 1);
```

On peut aussi écrire `INSERT INTO joueurs (id, nom, prenom, genre) VALUES (6, ’Gervais’, ’Nathan’, 1);`

**Question 4.**

```text
UPDATE competitions
SET nom = 'Open de Tours'
WHERE id = 3;
```

**Question 5.**

```text
SELECT nom, annee
FROM competitions
ORDER BY annee;
```

(`ORDER BY annee ASC` est équivalent : l’ordre croissant est l’ordre par défaut.)

**Question 6.** Les statistiques sont dans `participe`, les noms dans `joueurs` : on fait une jointure.

```text
SELECT joueurs.nom, joueurs.prenom
FROM joueurs
JOIN participe ON joueurs.id = participe.id_joueur
WHERE participe.nb_gagnant > participe.nb_fautes;
```

Résultat (testé) : Durand Enzo, Panais Lise, Benard Elsa, Benard Emma.

**Question 7.** Il faut joindre les trois tables :

```text
SELECT joueurs.nom, joueurs.prenom, competitions.nom
FROM joueurs
JOIN participe ON joueurs.id = participe.id_joueur
JOIN competitions ON competitions.id = participe.id_compet
WHERE joueurs.genre = 2 AND competitions.annee = 2023;
```

Résultat (testé) : Panais Lise – Tournoi de Blois ; Panais Lise – Open de Nantes ; Benard Elsa – Open de Nantes ; Benard Emma – Open de Nantes.

**Question 8.** Emma Benard (`id` 5) apparaît dans la table `participe`, dont l’attribut `id_joueur` est une clé étrangère vers `joueurs`. La supprimer directement laisserait une ligne de `participe` faisant référence à une joueuse qui n’existe plus : le SGBD refuse la suppression (contrainte d’intégrité référentielle). Il faut d’abord supprimer (ou modifier) les lignes de `participe` qui la concernent, puis la supprimer de `joueurs` :

```text
DELETE FROM participe WHERE id_joueur = 5;
DELETE FROM joueurs WHERE id = 5;
```

(testé sous sqlite3 avec les clés étrangères activées : la suppression directe est refusée, la suppression dans cet ordre réussit.)

**Question 9.** On insère d’abord la joueuse et la compétition, puis la participation qui fait référence aux deux (sinon les clés étrangères de `participe` ne correspondraient à rien) :

```text
INSERT INTO joueurs VALUES (7, 'Turion', 'Agathe', 2);
INSERT INTO competitions VALUES (7, 'Tournoi de Blois', 2024);
INSERT INTO participe VALUES (7, 7, 14, 15, 2);
```

Les deux premières requêtes peuvent être échangées ; la troisième doit venir en dernier.

!!! remarque "Attention"

    L’énoncé impose l’identifiant 5 pour la nouvelle compétition, mais 5 est déjà celui de l’Open de Nantes 2021 : la requête `INSERT INTO competitions VALUES (5, ’Tournoi de Blois’, 2024);` est refusée (violation de la clé primaire, testé sous sqlite3). On a donc pris une valeur libre, 7 (on ne peut pas non plus réutiliser l’identifiant 2, qui est le Tournoi de Blois de 2023). Une réponse qui suit l’énoncé avec l’identifiant 5 (et `VALUES (7, 5, 14, 15, 2)` dans `participe`) est à accepter, surtout si l’élève signale le problème.

<span id="sb-2025-PaysEtrangers-PE4-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Réseau et adressage**

**Question 1.** Les 207 machines sont numérotées à partir de la plus petite adresse disponible, 137.254.128.1 : elles occupent les adresses 137.254.128.1 à 137.254.128.207. La machine déjà connectée est donc **137.254.128.200** ; l’adresse 137.254.128.210 est libre. (Si le routeur occupait la première adresse, les machines iraient de .2 à .208 : la conclusion est la même.)

**Question 2.** Avec un masque /24, il reste $32 - 24 = 8$ bits pour numéroter les machines, soit $2^8 = 256$ adresses, dont 2 réservées (137.254.128.0 pour le réseau et 137.254.128.255 pour la diffusion) : 254 adresses utilisables. 207 machines et le routeur en occupent déjà 208 ; il reste $254 - 208 = 46$ adresses libres. Il est donc **impossible** d’ajouter 132 machines ($207 + 1 + 132 = 340 > 254$).

**Partie B : Programmation d’un protocole de routage**

**Question 3.** Le sous-réseau Navigation est relié à R1 et le sous-réseau Commerces à R7. On lit la ligne R7 du tableau : R1 envoie à R3, R3 envoie à R6, R6 envoie à R7. Le message transite par **R1, R3, R6, R7**.

**Question 4.** On lit la ligne R1 du tableau : R7 envoie à R4, R4 envoie à R6, mais R6 renvoie à R4, qui renvoie à R6, et ainsi de suite. Les paquets tournent en boucle entre R4 et R6 et n’arrivent jamais à destination (ils finissent par être détruits quand leur durée de vie, le TTL, atteint 0).

**Question 5.**

```text
g = {'R1': ['R2', 'R3'],
     'R2': ['R1', 'R3', 'R5'],
     'R3': ['R1', 'R2'],
     'R5': ['R2']}
```

**Question 6.** Une fonction récursive est une fonction qui s’appelle elle-même. Elle doit comporter au moins un cas de base, traité sans appel récursif, et chaque appel récursif doit porter sur un problème « plus petit » qui se rapproche du cas de base, pour que l’exécution se termine.

**Question 7.** On parcourt la liste de tous les chemins et on garde le plus court (le moins de routeurs) :

```text
def plus_court_chemin(graphe, r_depart, r_arrivee):
    chemins = liste_chemins(graphe, r_depart, r_arrivee)
    meilleur = chemins[0]
    for chemin in chemins:
        if len(chemin) < len(meilleur):
            meilleur = chemin
    return meilleur
```

Avec le graphe `g`, `plus_court_chemin(g, ’R1’, ’R5’)` renvoie `[’R1’, ’R2’, ’R5’]` (testé avec une fonction `liste_chemins` écrite pour l’occasion). On suppose qu’il existe au moins un chemin.

**Question 8.**

```text
def plus_court_chemin_largeur(graphe, r_depart, r_arrivee):
    dict_chemins = {}
    L = [r_depart]
    sommets_marques = [r_depart]
    dict_chemins[r_depart] = [r_depart]
    for r in L:
        for s_r in graphe[r]:
            if not s_r in sommets_marques:
                sommets_marques.append(s_r)
                dict_chemins[s_r] = dict_chemins[r] + [s_r]
                if s_r == r_arrivee :
                    return dict_chemins[s_r]
                L.append(s_r)
```

Testé sur le graphe complet du réseau : pour tous les couples de routeurs, le chemin obtenu a la même longueur que le plus court des chemins de `liste_chemins`.

**Question 9.** Pour chaque destination, la passerelle est le deuxième routeur d’un plus court chemin (le premier est le routeur lui-même) :

```text
def table_routage(graphe, routeur):
    table = {}
    for destination in graphe:
        if destination != routeur:
            chemin = plus_court_chemin_largeur(graphe, routeur,
                                               destination)
            table[destination] = chemin[1]
    return table
```

Testé sur le graphe complet du réseau (figure 1) ; par exemple, pour R7, on obtient `{’R1’: ’R4’, ’R2’: ’R4’, ’R3’: ’R4’, ’R4’: ’R4’, ’R5’: ’R6’, ’R6’: ’R6’}`, et plus aucune boucle : de R7 vers R1, R7 $\to$ R4 $\to$ R3 $\to$ R1. On peut aussi utiliser `plus_court_chemin` à la place de `plus_court_chemin_largeur`.

**Partie C : Utilisation du protocole OSPF**

**Question 10.**

- Ethernet : $\dfrac{10^9}{10 \times 10^6} = \dfrac{10^9}{10^7} = 100$ ;

- Fast Ethernet : $\dfrac{10^9}{100 \times 10^6} = \dfrac{10^9}{10^8} = 10$ ;

- Fibre : $\dfrac{10^9}{500 \times 10^6} = \dfrac{10^9}{5 \times 10^8} = 2$.

**Question 11.** Le chemin de coût minimal est **R1, R3, R2, R5, R6, R4, R7**, de coût $2 + 2 + 10 + 2 + 2 + 2 = 20$. Les liaisons Ethernet (coût 100) sont évitées ; les autres chemins coûtent au moins 26 (par exemple R1, R2, R5, R6, R4, R7 : $10 + 10 + 2 + 2 + 2 = 26$). Résultat confirmé par l’algorithme de Dijkstra et par l’énumération de tous les chemins.

**Question 12.** Pour chaque destination, on cherche le chemin de coût minimal depuis R2 et on note le premier routeur après R2 :

| Destination | Suivant | chemin choisi (coût)                  |
|:------------|:--------|:--------------------------------------|
| R1          | R3      | R2-R3-R1 (4, au lieu de 10 en direct) |
| R2          | –       | (le routeur lui-même)                 |
| R3          | R3      | R2-R3 (2)                             |
| R4          | R5      | R2-R5-R6-R4 (14)                      |
| R5          | R5      | R2-R5 (10)                            |
| R6          | R5      | R2-R5-R6 (12)                         |
| R7          | R5      | R2-R5-R6-R4-R7 (16)                   |

(Pour chaque destination, ce chemin est l’unique chemin de coût minimal, vérifié par programme.) La troisième colonne n’est pas demandée.

<span id="sb-2025-PaysEtrangers-PE4-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `[31, 45, 108, 127, 421]`

(31 et 45 sont conservés ; 41, 28 et 37 sont plus petits que 45 et éliminés ; 108 et 127 sont conservés ; 2 et 124 sont plus petits que 127 et éliminés ; 421 est conservé.)

**Question 2.** Un algorithme de tri doit renvoyer *tous* les éléments de la série, rangés dans l’ordre. Le tri dictatorial élimine des éléments : la liste obtenue est triée, mais ce n’est pas une permutation de la série de départ (par exemple, il ne reste que 3 des 6 éléments de `[5, 2, 6, 8, 3, 7]`).

**Question 3.** Appel `tri_dictatorial([8, 2, 9, 6, 12])` :

- au départ, `serie_triee = [8]` ;

- `i = 1` : `2 >= 8` est faux, rien n’est ajouté ;

- `i = 2` : `9 >= 2` est vrai, `serie_triee = [8, 9]` ;

- `i = 3` : `6 >= 9` est faux, rien n’est ajouté ;

- `i = 4` : `12 >= 6` est vrai, `serie_triee = [8, 9, 12]`.

La fonction renvoie `[8, 9, 12]`, ce qui est le bon résultat pour cette série.

**Question 4.** La liste est vide : l’élément d’indice 0 n’existe pas, donc l’accès `serie[0]` à la ligne 2 provoque l’erreur `IndexError: list index out of range` (indice en dehors de la liste). D’après l’algorithme, une série vide n’est pas modifiée : il faut renvoyer une liste vide. On ajoute au début de la fonction :

```text
    if len(serie) == 0:
        return []
```

!!! remarque "Attention"

    La trace d’erreur de l’énoncé cite la ligne `result = [serie[0]]`, alors que la ligne 2 du code d’Edgar est `serie_triee = [serie[0]]` : il s’agit de la même instruction, seul le nom de la variable diffère.

**Question 5.** Un test ne vérifie le programme que pour les entrées testées. Or il y a en général une infinité (ou un nombre gigantesque) d’entrées possibles : on ne peut pas toutes les tester. Un bug peut se cacher dans un cas non testé (comme la liste vide à la question 4, ou la série de la question 6 alors que la question 3 donnait un résultat juste). Pour prouver qu’un programme est correct, il faut une preuve (par exemple avec un invariant de boucle).

**Question 6.** Edgar compare chaque élément à l’élément *précédent de la série* (`serie[i - 1]`) au lieu de le comparer au *dernier élément conservé*. Ici, 3 est comparé à 2 (qui a été éliminé) et non à 8 : il est conservé à tort. Il faut comparer avec le dernier élément de `serie_triee` :

```text
def tri_dictatorial(serie):
    if len(serie) == 0:
        return []
    serie_triee = [serie[0]]
    for i in range(1, len(serie)):
        if serie[i] >= serie_triee[len(serie_triee) - 1]:
            serie_triee.append(serie[i])
    return serie_triee
```

(On peut aussi écrire `serie_triee[-1]`.) Testé : `[8, 2, 3, 5, 12]` donne `[8, 12]`, l’exemple `[5, 2, 6, 8, 3, 7]` donne `[5, 6, 8]` sans modifier la liste, et les résultats sont conformes à l’algorithme sur des milliers de séries aléatoires.

**Partie B**

**Question 7.** On crée les maillons en partant du dernier :

```text
m8 = Maillon(8, None)
m0 = Maillon(0, m8)
m1 = Maillon(1, m0)
ma_liste = Liste(m1)
```

**Question 8.**

- `m1.valeur == 1` renvoie `True` ;

- `m1.suivant.valeur == 8` renvoie `False` (`m1.suivant` est `m0`, de valeur 0) ;

- `m1.suivant.suivant == None` renvoie `False` (c’est `m8`) ;

- `m1.suivant.suivant.suivant == None` renvoie `True` (`m8` est le dernier maillon).

**Question 9.** `m1.suivant = m8` (ou `ma_liste.tete.suivant = m8`) : le maillon `m0` est alors « sauté ».

**Question 10.**

```text
def tri_dictatorial_chaine(chaine):
    maillon = chaine.tete
    while maillon.suivant != None :
        if maillon.valeur <= maillon.suivant.valeur :
            maillon = maillon.suivant
        else:
            maillon.suivant = maillon.suivant.suivant
```

`maillon` est toujours le dernier maillon conservé. Si son suivant n’est pas plus petit, on le conserve et on avance ; sinon on le retire de la chaîne en le « sautant », sans avancer. (Testé sur des milliers de listes chaînées aléatoires.)

**Partie C**

**Question 11.** Une pile est une structure de données de type LIFO (*Last In, First Out*) : le dernier élément empilé est le premier dépilé. On n’accède qu’à l’élément du sommet : on empile au sommet et on dépile depuis le sommet.

**Question 12.**

```text
si p n'est pas vide :
    on crée une pile intermédiaire p2 vide ;
    on dépile p, on stocke l'élément obtenu dans la variable
        dernier_conservé et on l'empile dans p2 ;
    tant que p n'est pas vide :
        on dépile p et on stocke l'élément obtenu dans la variable candidat ;
        si candidat est supérieure ou égal à dernier_conservé :
            dernier_conservé prend la valeur de candidat et l'empile dans p2
    tant que p2 n'est pas vide :
        on dépile p2 et on empile l'élément obtenu dans p ;
```

La série est lue du sommet vers le fond de `p` ; les éléments conservés sont rangés dans `p2`, puis remis dans `p`, ce qui rétablit leur ordre de départ (premier élément conservé au sommet).

**Question 13.**

```text
def tri_dictatorial_pile(p):
    if not p.est_vide():
        p2 = Pile()
        dernier_conserve = p.depiler()
        p2.empiler(dernier_conserve)
        while not p.est_vide():
            candidat = p.depiler()
            if candidat >= dernier_conserve:
                dernier_conserve = candidat
                p2.empiler(candidat)
        while not p2.est_vide():
            p.empiler(p2.depiler())
```

Testé avec une classe `Pile` écrite à partir d’une liste Python : une pile contenant, du sommet vers le fond, 5, 2, 6, 8, 3, 7 contient ensuite 5, 6, 8 (5 au sommet) ; résultats conformes à l’algorithme sur des milliers de piles aléatoires, pile vide comprise.

## Corrigé — session 2025 — Métropole (remplacement), jour 1

<span id="sb-2025-MetropoleRemplacement-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-MetropoleRemplacement-J1)

<span id="sb-2025-MetropoleRemplacement-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** La passerelle des machines du réseau `192.168.2.0/24` est le routeur **R2**, par son interface **G0** (la seule interface de R2 reliée à ce réseau).

**Question 2.** Avec le masque /16, la partie machine occupe les deux derniers octets. L’adresse de diffusion est `172.16.255.255` ; la dernière adresse disponible, attribuée à la passerelle, est donc `172.16.255.254`.

**Question 3.** Avec /30, il reste 2 bits pour la partie machine, soit $2^2 = 4$ adresses :

- `50.50.50.4` : adresse du réseau ;

- `50.50.50.5` : interface G2 de R1 (déjà attribuée) ;

- `50.50.50.6` : seule adresse libre, attribuée à l’interface **G0 de R4** ;

- `50.50.50.7` : adresse de diffusion.

**Question 4.** Lignes manquantes (métrique RIP = nombre de routeurs à traverser après R1) :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Lignes complétées (protocole RIP)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Réseau de destination</td>
<td style="text-align: left;">Interface de sortie</td>
<td style="text-align: left;">Métrique</td>
</tr>
<tr>
<td style="text-align: left;"><code>192.168.2.0/24</code></td>
<td style="text-align: left;">G3</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;"><code>192.168.3.0/24</code></td>
<td style="text-align: left;">G3</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;"><code>50.50.50.20/30</code></td>
<td style="text-align: left;">G1</td>
<td style="text-align: left;">1</td>
</tr>
<tr>
<td style="text-align: left;"><code>50.50.50.24/30</code></td>
<td style="text-align: left;">G2</td>
<td style="text-align: left;">1</td>
</tr>
</tbody>
</table>

192.168.2.0 est derrière R2 (G3) ; 192.168.3.0 derrière R2 puis R3. Le réseau `50.50.50.20/30` relie R4 et R5 : il est atteint avec la métrique 1 par G1 (R5) comme par G2 (R4), on garde G1, de numéro le plus faible. Le réseau `50.50.50.24/30` est atteint par R4 (G2).

**Question 5.**

```text
              ((192, 168,  2,  0, 24), 'G3', 1),
              ((192, 168,  3,  0, 24), 'G3', 2),
```

```text
              ((50,   50, 50, 20, 30), 'G1', 1),
              ((50,   50, 50, 24, 30), 'G2', 1)
```

**Question 6.** Un masque /30 commence par 30 bits à 1 : les trois premiers octets valent 255 et le dernier vaut $(1111\,1100)_2 = 252$.

```text
>>> mask_for_size(30)
(255, 255, 255, 252)
```

**Question 7.** $50 = (0011\,0010)_2$ et $6 = (0000\,0110)_2$.

```text
adresse IP :  00110010.00110010.00110010.00000110
masque     :  11111111.11111111.11111111.11111100
           &  -----------------------------------
              00110010.00110010.00110010.00000100
```

Le résultat est `50.50.50.4` : l’adresse `50.50.50.6/30` appartient au réseau `50.50.50.4/30`.

**Question 8.**

```text
def is_in_network(address, network):
    network_mask = mask_for_size(network[4])
    for i in range(4):
        if et_bit_a_bit(network_mask[i], address[i]) != network[i]:
            return False
    return True
```

**Question 9.** On parcourt la table de routage et on renvoie l’interface de la première ligne dont le réseau contient l’adresse de destination.

```text
def choose_interface(t_routage, destination_ip):
    for ligne in t_routage:
        reseau = ligne[0]
        if is_in_network(destination_ip, reseau):
            return ligne[1]
    return None
```

**Question 10.** Avec $\text{coût} = \dfrac{10^{10}}{\text{débit}}$ :

- Fast Ethernet (100 Mb/s $= 10^{8}$ bit/s) : coût $= 10^{10}/10^{8} = 100$ ;

- Gigabit Ethernet (1 Gb/s $= 10^{9}$ bit/s) : coût $= 10^{10}/10^{9} = 10$ ;

- Fibre (10 Gb/s $= 10^{10}$ bit/s) : coût $= 10^{10}/10^{10} = 1$.

**Question 11.** Coûts des liaisons : R1-R2 = 10, R1-R4 = 100, R1-R5 = 10, R2-R3 = 10, R2-R4 = 1, R4-R5 = 10, R4-R6 = 1.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Lignes complétées (protocole OSPF)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Réseau de destination</td>
<td style="text-align: left;">Interface de sortie</td>
<td style="text-align: left;">Métrique</td>
</tr>
<tr>
<td style="text-align: left;"><code>192.168.2.0/24</code></td>
<td style="text-align: left;">G3</td>
<td style="text-align: left;">10</td>
</tr>
<tr>
<td style="text-align: left;"><code>172.16.0.0/16</code></td>
<td style="text-align: left;">G3</td>
<td style="text-align: left;">12</td>
</tr>
<tr>
<td style="text-align: left;"><code>10.0.0.0/8</code></td>
<td style="text-align: left;">G1</td>
<td style="text-align: left;">10</td>
</tr>
<tr>
<td style="text-align: left;"><code>50.50.50.20/30</code></td>
<td style="text-align: left;">G1</td>
<td style="text-align: left;">10</td>
</tr>
</tbody>
</table>

Justification des chemins :

- `192.168.2.0/24` : R1 $\to$ R2, coût 10 ;

- `172.16.0.0/16` : R1 $\to$ R2 $\to$ R4 $\to$ R6, coût $10 + 1 + 1 = 12$ (au lieu de 100 + 1 par G2 ou $10 + 10 + 1 = 21$ par G1) ;

- `10.0.0.0/8` : R1 $\to$ R5, coût 10 ;

- `50.50.50.20/30` : ce réseau est directement relié à R5, d’où le coût 10 par G1 (par G3 : R1 $\to$ R2 $\to$ R4, coût 11).

<span id="sb-2025-MetropoleRemplacement-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La plus grande base de `carte_B` a une taille de **3** ; elle est issue de la cellule `carte_B[0][1]`, de coordonnées `(0,1)` (lignes 0 à 2, colonnes 1 à 3). Il n’y a pas de carré de taille 4 puisque la carte contient des 0.

**Question 2.** Un carré constructible de `taille` cases de côté contient $\texttt{taille}\times\texttt{taille}$ cellules qui valent toutes 1 : la somme vaut $\texttt{taille}^2$.

**Question 3.** On fait la somme des cellules du carré et on la compare à $\texttt{taille}^2$.

```text
def est_constructible(carte, i_coin, j_coin, taille):
    s = 0
    for i in range(i_coin, i_coin + taille):
        for j in range(j_coin, j_coin + taille):
            s = s + carte[i][j]
    return s == taille * taille
```

**Question 4.**

```text
def plus_grande_base_exhaustive(carte):
    n = len(carte)
    # les tailles vont de n à 1, de -1 en -1
    for taille in range(n, 0, -1):
        i = 0
        while i + taille <= n:
            j = 0
            while j + taille <= n:
                if est_constructible(carte, i, j, taille):
                    return (taille, i, j)
                j = j + 1
            i = i + 1
```

**Question 5.** D’après la figure 1, le nombre de carrés à étudier croît très vite avec la largeur de la carte : environ 9 millions de carrés pour une carte de largeur 300 (il augmente comme $n^3$). De plus, tester un carré de taille $t$ demande $t^2$ additions. Pour une grande carte, le nombre d’opérations devient énorme et le temps de calcul beaucoup trop long : la méthode exhaustive est inutilisable en pratique.

**Partie B**

**Question 6.**

```text
aux_B = [
    [1, 3, 2, 1],
    [0, 2, 2, 1],
    [0, 1, 2, 1],
    [1, 0, 1, 1],
]
```

On retrouve bien la base de taille 3 issue de la cellule `(0,1)`.

**Question 7.**

- `carte_C[0][3]` vaut 0, donc $a = 0$.

- `carte_C[1][0]` vaut 1, donc $b = 1 + \min(3, 0, 2) = 1$ (valeurs de `aux_C[2][0]`, `aux_C[1][1]`, `aux_C[2][1]`).

- `carte_C[3][3]` vaut 1, donc $c = 1 + \min(2, 2, 2) = 3$ (valeurs de `aux_C[4][3]`, `aux_C[3][4]`, `aux_C[4][4]`).

- `carte_C[4][0]` vaut 1, donc $d = 1 + \min(1, 2, 1) = 2$ (valeurs de `aux_C[5][0]`, `aux_C[4][1]`, `aux_C[5][1]`).

**Question 8.**

```text
        aux[n - 1][k] = carte[n - 1][k]
        aux[k][n - 1] = carte[k][n - 1]
```

```text
        for j in range(n - 2, -1, -1):
            if carte[i][j] == 1:
```

**Question 9.** On cherche la valeur maximale de `aux` et sa position.

```text
    for i in range(n):
        for j in range(n):
            if aux[i][j] > taille_max:
                taille_max = aux[i][j]
                i_max = i
                j_max = j
    return (taille_max, i_max, j_max)
```

**Question 10.** La réponse est **3,6 secondes**. Le calcul de `aux` puis la recherche du maximum parcourent chacun une fois les $n \times n$ cellules, avec un nombre constant d’opérations par cellule : le coût est quadratique en $n$. En passant de $n = 1\,000$ à $n = 3\,000$, la largeur est multipliée par 3, donc le temps est multiplié par $3^2 = 9$ : $0{,}4 \times 9 = 3{,}6$ secondes.

<span id="sb-2025-MetropoleRemplacement-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A. Corrélation avec la présence des plantes**

**Question 1.** Une clé primaire est un attribut (ou un ensemble d’attributs) dont la valeur identifie de façon unique chaque enregistrement d’une table : deux lignes de la table ne peuvent pas avoir la même valeur de clé primaire.

**Question 2.** Plusieurs papillons ont le même habitat (par exemple Monarque, Citron de Provence et Petite Tortue vivent tous dans les « Prairies ») : l’attribut `habitat` ne permet pas d’identifier un papillon de façon unique, il ne peut donc pas être une clé primaire.

**Question 3.** La requête renvoie la taille du Machaon : `85`.

**Question 4.**

```text
UPDATE papillon
SET taille = 50
WHERE nomCo = 'Petite Tortue';
```

(On peut aussi utiliser la condition `WHERE num = 462`.)

**Question 5.**

```text
SELECT nomCo
FROM papillon
WHERE habitat = 'Prairies' AND taille < 55;
```

**Question 6.** La seule plante de la zone « Asie » (zone 4) est le coquelicot ; la requête renvoie `Papaver rhoeas`.

**Question 7.** On joint les deux tables sur l’attribut `habitat`.

```text
SELECT papillon.nomCo, plante.nomCo
FROM papillon
JOIN plante ON papillon.habitat = plante.habitat
WHERE papillon.taille < 55;
```

**Question 8.** Le seul papillon et la seule plante de la zone « Europe » (zone 6) sont le Paon-du-jour et le Lilas. La requête renvoie une ligne : `Paon-du-jour | Lilas`.

**Question 9.** On joint les tables sur la zone géographique et on garde la ligne du coquelicot.

```text
SELECT papillon.nomCo
FROM papillon
JOIN plante ON papillon.zone = plante.zone
WHERE plante.nomCo = 'Coquelicot';
```

Sur les extraits donnés, on obtient `Robert-le-Diable` (zone 4, Asie).

**Partie B. Classification d’une nouvelle espèce**

**Question 10.**

```text
        j = i
        while j > 0 and collec[j - 1]['taille'] > pap['taille']:
```

```text
            j = j - 1
```

```text
    return collec
```

**Question 11.** C’est le **tri par insertion** : on insère chaque élément à sa place dans la partie déjà triée située à sa gauche, en décalant vers la droite les éléments plus grands.

**Question 12.** Le coût est **quadratique**. Dans le pire cas (liste triée dans l’ordre décroissant), l’insertion de l’élément d’indice $i$ demande $i$ décalages ; au total $1 + 2 + \dots + (n-1) = \dfrac{n(n-1)}{2}$ décalages, ce qui est de l’ordre de $n^2$.

**Question 13.** Pour classer un nouvel élément, on calcule sa distance (selon les caractéristiques connues : taille, couleurs…) à tous les éléments déjà classés, on retient les $k$ éléments les plus proches, et on attribue au nouvel élément la classe (ici l’espèce) la plus représentée parmi ces $k$ voisins.

**Question 14.**

```text
        while j < len(seq) and chaine[i + j] == seq[j]:
```

```text
        if j == len(seq):
```

On compare les caractères de `seq` un par un avec ceux de `chaine` à partir de l’indice `i` ; si on est arrivé au bout de `seq`, tous les caractères coïncident et la séquence est trouvée à l’indice `i`.

**Question 15.** Dans l’algorithme de Boyer-Moore-Horspool, on place la séquence sous la chaîne et on compare les caractères **de droite à gauche**, en partant du dernier caractère de la séquence. En cas de différence, on regarde le caractère de la chaîne aligné avec la dernière position de la séquence : la table `decalage` (calculée une seule fois au départ) indique de combien on peut faire avancer la séquence pour aligner ce caractère avec sa dernière occurrence dans la séquence ; s’il n’apparaît pas dans la séquence, on avance de toute la longueur `n`.

Avantage : la recherche naïve avance toujours d’un seul cran, alors que Boyer-Moore-Horspool saute souvent plusieurs positions d’un coup. Il fait en général beaucoup moins de comparaisons, ce qui compte pour des chaînes d’ADN très longues.

## Corrigé — session 2025 — Métropole (remplacement), jour 2

<span id="sb-2025-MetropoleRemplacement-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-MetropoleRemplacement-J2)

<span id="sb-2025-MetropoleRemplacement-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : la clef de chiffrement**

**Question 1.** Les lettres de la clef sans doublon sont E, P, R, U, V, D, N, S, I ; on complète ensuite avec les lettres restantes de l’alphabet (sans W) dans l’ordre alphabétique :

|  E  |  P  |  R  |  U  |  V  |
|:---:|:---:|:---:|:---:|:---:|
|  D  |  N  |  S  |  I  |  A  |
|  B  |  C  |  F  |  G  |  H  |
|  J  |  K  |  L  |  M  |  O  |
|  Q  |  T  |  X  |  Y  |  Z  |

**Question 2.**

```text
    assert not ('W' in clef), "la clef ne doit pas contenir la lettre W"
```

**Question 3.** La lettre d’indice `i` de la liste va à la ligne `i // 5` et à la colonne `i % 5` :

```text
        carre[i // 5][i % 5] = liste_clef[i]
```

**Partie B : chiffrer un message**

**Question 4.** Les deux lettres sont différentes : on forme le digramme avec ces deux lettres.

```text
            digrammes.append(message[i] + message[i+1])
```

**Question 5.** `[’BO’, ’NJ’, ’OU’, ’RX’]` (le R reste seul et est complété par un X).

**Question 6.** Avec le carré PLAYFAIR :

- `BO` : même colonne, on prend les lettres du dessous : `HV` ;

- `NJ` : rectangle, on prend les coins opposés sur la même ligne : `QG` ;

- `OU` : rectangle : `NV` ;

- `RX` : rectangle : `CU`.

Le message chiffré est `HVQGNVCU`.

**Question 7.** On parcourt le carré jusqu’à trouver la lettre.

```text
def ligne_colonne(lettre, carre):
    for i in range(5):
        for j in range(5):
            if carre[i][j] == lettre:
                return (i, j)
```

**Question 8.**

```text
def sur_la_meme_ligne(digramme, carre):
    i1, j1 = ligne_colonne(digramme[0], carre)
    i2, j2 = ligne_colonne(digramme[1], carre)
    return i1 == i2
```

**Question 9.** Même colonne : on descend d’une ligne (modulo 5). Sinon : chaque lettre garde sa ligne et prend la colonne de l’autre lettre.

```text
        digramme_chiffre = carre[(i1 + 1) % 5][j1] + carre[(i2 + 1) % 5][j2]
```

```text
        digramme_chiffre = carre[i1][j2] + carre[i2][j1]
```

**Question 10.**

```text
def chiffrer_playfair(message, clef):
    carre = creer_carre(creer_liste_clef(clef))
    message_chiffre = ''
    for digramme in couper_en_digrammes(message):
        message_chiffre = message_chiffre + chiffrer_digramme(digramme, carre)
    return message_chiffre
```

L’appel `chiffrer_playfair(’VIVELANSI’, ’PLAYFAIR’)` renvoie bien `’TBTHAYOMCT’`.

<span id="sb-2025-MetropoleRemplacement-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La commande est `ls -l` : elle liste le contenu du répertoire courant au format long (permissions, nombre de liens, propriétaire, groupe, taille, date, nom).

**Question 2.** Les permissions de `verify.sh` sont `-rwxrw-r--` :

- le propriétaire (user, `alovelace`) peut lire, écrire et exécuter le fichier ;

- les membres du groupe (group, `www-data`) peuvent le lire et le modifier, mais pas l’exécuter ;

- les autres utilisateurs (other) peuvent seulement le lire.

**Question 3.** Le propriétaire de `concat.pls` est `root`. Il supprime le fichier avec la commande :

```text
rm concat.pls
```

**Question 4.** `g-wx` retire (`-`) aux membres du groupe (`g`) du fichier les droits d’écriture (`w`) et d’exécution (`x`). Les permissions de `todo.txt` passent de `-rwxrwxr--` à `-rwxr--r--` : les membres du groupe `adminsys` ne peuvent plus que lire le fichier ; les droits du propriétaire et des autres utilisateurs ne changent pas.

*Remarque :* seul le propriétaire du fichier (ici `root`) ou l’administrateur peut modifier ses permissions. Si la commande est lancée par `alovelace`, l’utilisatrice de la Figure 1, elle échoue (« Opération non permise ») et rien ne change ; la réponse ci-dessus suppose qu’elle est lancée par `root`.

**Partie B**

**Question 5.** `’rw-’` donne le motif binaire `110`, soit $1 \times 4 + 1 \times 2 + 0 \times 1 = 6$.

**Question 6.** On lit les bits de gauche à droite en multipliant à chaque fois par 2 (méthode de Horner).

```text
def bin_to_oct(motif):
    valeur = 0
    for bit in motif:
        valeur = 2 * valeur + int(bit)
    return valeur
```

On peut aussi écrire directement `return 4 * int(motif[0]) + 2 * int(motif[1]) + int(motif[2])`.

**Question 7.** Chaque `’-’` donne `’0’` et chaque lettre donne `’1’` : `mystere(’rw-r-xr--’)` renvoie `’110101100’`.

**Question 8.**

```text
  return str(bin_to_oct(user)) + str(bin_to_oct(group)) + str(bin_to_oct(other))
```

**Partie C**

**Question 9.**

```text
mon_fichier = Fichier('concat.pls', 1257, 'root', 'www-data', 'rw-r--r--')
```

**Question 10.**

```text
  def chown(self, nouveau_proprio):
    self.proprietaire = nouveau_proprio
```

**Question 11.** Le fichier est exécutable par son propriétaire si le troisième caractère de la représentation symbolique (indice 2) est `’x’`.

```text
def get_executable(fichiers, proprio):
    resultat = []
    for f in fichiers:
        if f.proprietaire == proprio and f.permission[2] == 'x':
            resultat.append(f)
    return resultat
```

<span id="sb-2025-MetropoleRemplacement-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Les requêtes utilisent les noms d’attributs des tables (`id_commande`, `date_commande`, `total_commande`, `ville`), le schéma de la Figure 1 n’étant pas cohérent avec elles sur ces noms.

**Question 1.** Boulangerie du Coin a le numéro de fournisseur 4. La catégorie et la quantité en stock ne sont pas données par l’énoncé : on choisit la catégorie `’Alimentaire’` et un stock de 0 (produit pas encore livré).

```text
INSERT INTO Produits
  (id_produit, nom, categorie, prix, quantite_stock, id_fournisseur)
VALUES (10, 'Croissant', 'Alimentaire', 0.90, 0, 4);
```

On peut aussi accepter une requête qui ne renseigne que les attributs connus (les autres prennent alors la valeur `NULL`).

**Question 2.**

```text
UPDATE Fournisseurs
SET adresse = '78 Rue des Jeux', ville = 'Elbeuf'
WHERE nom = 'Livres en Folie';
```

(Le pays reste la France ; on peut aussi écrire `WHERE id_fournisseur = 3`.)

**Question 3.** La requête affiche le nom de tous les produits de la catégorie « Alimentaire » : sur l’extrait, Yaourts blanc x 4, Lait et Pain (et Croissant s’il a été ajouté à la question 1).

**Question 4.** On affiche les lignes de `Details` des commandes dont le total est au moins 1000 € :

```text
SELECT Details.*
FROM Details
JOIN Commandes ON Details.id_commande = Commandes.id_commande
WHERE Commandes.total_commande >= 1000;
```

Sur l’extrait, on obtient les lignes 3 et 4 de `Details` (commande 2).

On peut aussi accepter : `SELECT * FROM Commandes WHERE total_commande >= 1000;` si l’on comprend « détails » au sens des informations de la commande.

**Question 5.**

```text
SELECT nom
FROM Fournisseurs
WHERE pays = 'Espagne' OR pays = 'Italie';
```

**Question 6.**

```text
SELECT DISTINCT Fournisseurs.nom
FROM Fournisseurs
JOIN Produits ON Fournisseurs.id_fournisseur = Produits.id_fournisseur
WHERE Produits.categorie = 'Alimentaire';
```

Résultat sur l’extrait : Laiteries Unies et Boulangerie du Coin. `DISTINCT` évite d’afficher deux fois Laiteries Unies, qui fournit deux produits alimentaires.

**Question 7.** Il faut joindre les quatre tables.

```text
SELECT Commandes.id_commande, Commandes.date_commande, Fournisseurs.nom
FROM Commandes
JOIN Details ON Commandes.id_commande = Details.id_commande
JOIN Produits ON Details.id_produit = Produits.id_produit
JOIN Fournisseurs ON Produits.id_fournisseur = Fournisseurs.id_fournisseur
WHERE Produits.categorie = 'Vêtement';
```

Résultat sur l’extrait : commande 2 du 08/12/2024, avec Moda e stile et Estilo Español.

**Question 8.** En appliquant l’algorithme de Dijkstra depuis T, on obtient les distances minimales : B 250, M 400, L 405, N $250 + 340 = 590$, P $405 + 465 = 870$, S $405 + 470 = 875$, puis C $\min(590 + 550,\ 870 + 300,\ 875 + 600) = 1140$.

Le plus court chemin est **Toulouse – Bordeaux – Nantes – Calais**, de longueur 1140 km (le chemin T – L – P – C mesure 1170 km).

**Question 9.** Parcours en profondeur depuis C : **C, N, B, T, L, M, P, S**.

(C $\to$ N $\to$ B $\to$ T $\to$ L $\to$ M ; M n’a plus de voisin non visité, on remonte à L $\to$ P $\to$ S.)

**Question 10.** Parcours en largeur depuis C : **C, N, P, S, B, L, T, M**.

(Voisins de C : N, P, S ; puis ceux de N : B, L ; ceux de P et de S sont déjà vus ; voisin de B : T ; voisin de L : M.)

**Question 11.** Le graphe est non orienté : on ajoute la route dans les deux sens.

```text
graphe['Lyon']['Marseille'] = 315
graphe['Marseille']['Lyon'] = 315
```

**Question 12.**

```text
def distance(graphe, ville1, ville2):
    if ville2 in graphe[ville1]:
        return graphe[ville1][ville2]
    return None
```

**Question 13.** On additionne les distances des routes successives du chemin renvoyé par `trouver_chemin` (on suppose qu’elle renvoie `None` s’il n’y a pas de chemin).

```text
def distance_totale(graphe, ville1, ville2):
    chemin = trouver_chemin(graphe, ville1, ville2)
    if chemin is None:
        return None
    total = 0
    for i in range(len(chemin) - 1):
        total = total + distance(graphe, chemin[i], chemin[i + 1])
    return total
```

**Question 14.** `graphe[’Paris’][’Nantes’]` vaut `[385, 3.47]` ; l’élément d’indice 1 est la durée : `3.47`.

**Question 15.**

```text
def ratio_duree_distance(graphe):
    for ville, connexions in graphe.items():
        for destination, valeurs in connexions.items():
            distance, duree = valeurs
            ratio = round(duree / distance, 3)
            graphe[ville][destination].append(ratio)
    return graphe
```

**Question 16.** C’est un algorithme **glouton** : à chaque étape, il fait le choix qui paraît le meilleur sur le moment (l’arête de plus petit ratio), sans revenir en arrière.

**Question 17.** On part de Toulouse et on prend à chaque étape l’arête de plus petit ratio vers une ville non encore visitée :

- Toulouse : Bordeaux (0,010), Lyon (0,012), Marseille (0,015) $\to$ Bordeaux ;

- Bordeaux : Nantes (0,012) $\to$ Nantes ;

- Nantes : Paris (0,009), Lyon (0,012), Calais (0,015) $\to$ Paris ;

- Paris : Strasbourg (0,013), Lyon (0,012), Calais (0,011) $\to$ Calais.

Chemin obtenu : **Toulouse – Bordeaux – Nantes – Paris – Calais**.

## Corrigé — session 2025 — Nouvelle-Calédonie, jour 1

<span id="sb-2025-NouvelleCaledonie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-NouvelleCaledonie-J1)

<span id="sb-2025-NouvelleCaledonie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le parcours en largeur depuis A visite d’abord A, puis tous les sommets à distance 1 de A (B, C, E, dans un ordre quelconque), puis ceux à distance 2 (D), puis ceux à distance 3 (F).

- ABCDEF : D (distance 2) est visité avant E (distance 1) : ce n’est pas un parcours en largeur ;

- **ABCEDF** : on visite A, puis ses voisins B, C, E, puis D, puis F : c’est un parcours en largeur ;

- ABCDFE : D et F sont visités avant E : ce n’est pas un parcours en largeur.

**Question 2.** F n’a qu’un voisin direct, D :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de F</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">routeur</td>
<td style="text-align: left;">nombre de sauts</td>
<td style="text-align: left;">prochain routeur</td>
</tr>
<tr>
<td style="text-align: left;">D</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
</tbody>
</table>

**Question 3.** A reçoit les tables initiales de ses voisins B, C et E. B ne lui apprend rien ; C et E lui font découvrir D, à 1 saut d’eux, donc à 2 sauts de A. Selon que A traite d’abord la table de C ou celle de E, le prochain routeur vers D est C ou E :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de A après une itération</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">routeur</td>
<td style="text-align: left;">nombre de sauts</td>
<td style="text-align: left;">prochain routeur</td>
</tr>
<tr>
<td style="text-align: left;">B</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">C</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">E</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">D</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">C (ou E)</td>
</tr>
</tbody>
</table>

**Question 4.** Après la $k$-ième itération, chaque routeur connaît toutes les routes d’au plus $k+1$ sauts. Le plus long des plus courts chemins du réseau compte 4 sauts (de B à F : B-A-C-D-F). Les tables changent donc encore lors des itérations 1, 2 et 3, et sont complètes à l’issue de la **3<sup>e</sup> itération** : à partir de là, elles ne varient plus (la 4<sup>e</sup> itération ne modifie plus rien). Une simulation en Python des itérations confirme ce résultat.

*Remarque : l’énoncé est ambigu ; si l’on comprend « la première itération qui ne modifie plus aucune table », la réponse est 4.*

**Question 5.** Avec la liaison E-F, F devient accessible depuis A en 2 sauts par E ; D reste à 2 sauts, par C ou par E :

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de A après stabilisation</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">routeur</td>
<td style="text-align: left;">nombre de sauts</td>
<td style="text-align: left;">prochain routeur</td>
</tr>
<tr>
<td style="text-align: left;">B</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">C</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">E</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;">D</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">C (ou E)</td>
</tr>
<tr>
<td style="text-align: left;">F</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">E</td>
</tr>
</tbody>
</table>

**Partie B**

**Question 6.**

```text
    def relie(self, autre):
        if autre not in self.voisins:
            self.voisins.append(autre)
            self.nb_sauts[autre] = 1
            self.prochain[autre] = None
            if self not in autre.voisins:
                autre.relie(self)
```

**Question 7.**

```text
    def relie_liste(self, lst):
        for r in lst:
            self.relie(r)
```

**Question 8.** Les liaisons de A sont déjà faites ; il reste C-E, C-D, D-E et D-F :

```text
A.relie_liste([B, C, E])
C.relie_liste([E, D])
D.relie_liste([E, F])
```

**Question 9.** Passer par `autre` coûte un saut de plus que la route connue par `autre` :

```text
    def met_a_jour_table(self, autre):
        for r in autre.nb_sauts:
            if r != self:
                if (r not in self.nb_sauts or
                    self.nb_sauts[r] > autre.nb_sauts[r] + 1):
                    self.nb_sauts[r] = autre.nb_sauts[r] + 1
                    self.prochain[r] = autre
```

**Question 10.**

```text
    def itere_rip(self):
        for voisin in self.voisins:
            self.met_a_jour_table(voisin)
```

**Question 11.**

```text
def iteration_rip(l_routeurs):
    for r in l_routeurs:
        r.itere_rip()
```

**Question 12.** On appelle `met_a_jour_table` pour chaque voisin (sans s’arrêter au premier `True`) et on retient s’il y a eu au moins une modification :

```text
    def itere_rip(self):
        modifie = False
        for voisin in self.voisins:
            if self.met_a_jour_table(voisin):
                modifie = True
        return modifie
```

**Question 13.** On recommence une itération complète tant que la précédente a modifié au moins une table :

```text
modification = True
while modification:
    modification = False
    for r in liste_routeurs:
        if r.itere_rip():
            modification = True
```

Exécuté sur le graphe de la figure 1, ce programme s’arrête et donne par exemple pour A : B, C, E à 1 saut, D à 2 sauts et F à 3 sauts (prochain routeur C), conformément à la partie A.

<span id="sb-2025-NouvelleCaledonie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Seul le lac Vert (1 266 m) est à une altitude inférieure ou égale à 2 000 m : la requête renvoie une seule ligne, `Lac Vert`.

**Question 2.** Le parking de Chamonix a l’identifiant 1 ; les randonnées 1 et 3 en partent et arrivent aux lacs 1 et 2 : on peut atteindre le **Lac Blanc** et les **Lacs Noirs**.

**Question 3.**

```text
SELECT coord_GPS
FROM parking
WHERE commune = 'Passy' AND altitude > 800 AND altitude < 1000;
```

**Question 4.** On relie les trois tables par deux jointures :

```text
SELECT lac.nom
FROM lac
JOIN rando ON rando.arrivee = lac.idL
JOIN parking ON parking.idP = rando.depart
WHERE parking.commune = 'Cordon' AND parking.altitude = 1300;
```

**Question 5.** Le lac doit être inséré **avant** la randonnée, car la clé étrangère `arrivee` de la randonnée doit référencer un lac existant :

```text
INSERT INTO lac VALUES (42, 'Lac d''Anterne', 2059);
INSERT INTO rando VALUES (100, 3, 42);
```

(Dans une chaîne SQL, l’apostrophe s’écrit en la doublant.)

**Question 6.**

```text
UPDATE lac
SET nom = 'Lac d''Anterne'
WHERE idL = 42;
```

**Question 7.** Il faut d’abord supprimer les randonnées qui partent de ce parking (elles le référencent par la clé étrangère `depart`), puis le parking lui-même :

```text
DELETE FROM rando WHERE depart = 28;
DELETE FROM parking WHERE idP = 28;
```

**Question 8.**

```text
def get_parking(randos):
    parkings = []
    for rando in randos:
        if rando.depart not in parkings:
            parkings.append(rando.depart)
    return parkings
```

**Question 9.**

```text
def get_nb_rando(parking, randos):
    nb = 0
    for rando in randos:
        if rando.depart == parking:
            nb = nb + 1
    return nb
```

**Question 10.** On utilise les deux fonctions précédentes :

```text
def nb_rando_par_parking(randos):
    resultat = {}
    for parking in get_parking(randos):
        resultat[parking] = get_nb_rando(parking, randos)
    return resultat
```

On peut aussi accepter une version en un seul parcours de la liste, qui ajoute 1 au compteur du parking de départ de chaque randonnée (en créant la clé avec la valeur 1 si elle n’existe pas encore). Sur l’exemple de l’énoncé, les deux versions renvoient `{1: 2, 2: 1}`.

<span id="sb-2025-NouvelleCaledonie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Modélisation du problème**

**Question 1.** Chaque case contient un chiffre entre 1 et 9 et une ligne compte 5 cases : la somme des cases restantes vaut au plus $5 \times 9 = 45$. Comme on garde au moins un chiffre par ligne et que les chiffres sont non nuls, cette somme vaut au moins 1. Une cible en dehors de $[1 ; 45]$ ne pourrait jamais être atteinte.

**Question 2.** La plus petite cible est **2** (on ne garde que le 2, le plus petit chiffre de la ligne). La plus grande est **25** (on garde tout : $6+4+5+8+2 = 25$).

**Question 3.**

```text
def extraireLigne(plateau, i):
    ligne = []
    for j in range(5):
        ligne.append(plateau[i][j])
    return ligne
```

(Renvoyer directement `plateau[i]` convient aussi, mais la liste renvoyée est alors la ligne du plateau elle-même et non une copie.)

**Question 4.**

```text
def extraireColonne(plateau, i):
    colonne = []
    for k in range(5):
        colonne.append(plateau[k][i])
    return colonne
```

**Partie B : Simplification du problème**

**Question 5.**

```text
solution = [[0, 9, 2, 0, 2],
            [8, 0, 0, 0, 1],
            [7, 0, 3, 2, 0],
            [0, 4, 0, 0, 2],
            [0, 0, 0, 0, 4]]
```

**Question 6.** Les cibles des lignes sont 13, 9, 12, 6 et 4. Aucun chiffre ne dépasse la cible sur L0, L1 et L2 ; sur L3 (cible 6) on élimine le 8 ; sur L4 (cible 4) on élimine les 8 et le 6 :

```text
[[7, 9, 2, 3, 2],
 [8, 6, 3, 5, 1],
 [7, 7, 3, 2, 7],
 [6, 4, 5, 0, 2],
 [0, 0, 0, 0, 4]]
```

On peut aussi accepter le plateau obtenu en appliquant ensuite la règle aux colonnes : la cible 2 de C3 élimine en plus le 3 de L0 et le 5 de L1.

**Question 7.** Ligne 4 : `cible = ciblesLignes[i]` ; ligne 10 : `cible = ciblesColonnes[j]`.

**Question 8.**

```text
def unImpair(tab):
    nb_impairs = 0
    for x in tab:
        if x % 2 == 1:
            nb_impairs = nb_impairs + 1
    return nb_impairs == 1
```

**Question 9.**

```text
def regle2(plateau, ciblesLignes, ciblesColonnes):
    for i in range(5):
        ligne = extraireLigne(plateau, i)
        cible = ciblesLignes[i]
        if cible % 2 == 0 and unImpair(ligne):
            for j in range(5):
                if plateau[i][j] % 2 == 1:
                    plateau[i][j] = 0
    for j in range(5):
        colonne = extraireColonne(plateau, j)
        cible = ciblesColonnes[j]
        if cible % 2 == 0 and unImpair(colonne):
            for i in range(5):
                if plateau[i][j] % 2 == 1:
                    plateau[i][j] = 0
```

Appliquée au plateau de la figure 1 après la règle 1, cette fonction élimine bien le 5 de la ligne L3.

**Partie C : Problème sur une ligne et représentation binaire**

**Question 10.** Le masque `[1, 1, 0, 0, 1]` garde le 1<sup>er</sup>, le 2<sup>e</sup> et le 5<sup>e</sup> élément : $1 + 2 + 2 = 5$, c’est bien la cible. Les autres masques solutions sont :

- `[0, 0, 0, 1, 0]` (on garde le 5) ;

- `[0, 1, 1, 0, 0]` ($2 + 3$) ;

- `[0, 0, 1, 0, 1]` ($3 + 2$).

**Question 11.**

```text
def somme(tab, masque):
    s = 0
    for i in range(5):
        if masque[i] == 1:
            s = s + tab[i]
    return s
```

**Question 12.** $26 = 16 + 8 + 2$, donc $26 = (11010)_2$ : `[1, 1, 0, 1, 0]`.

**Question 13.** Sur 5 bits, on a $2^5 = 32$ combinaisons possibles : le plus petit entier est $(00000)_2 = 0$ et le plus grand $(11111)_2 = 16+8+4+2+1 = 31$. Les entiers de 0 à 31 correspondent exactement aux 32 masques possibles d’une liste de 5 éléments.

**Question 14.** On obtient les bits par divisions successives par 2, en remplissant la liste par la fin :

```text
def dec2bin(n):
    bits = [0, 0, 0, 0, 0]
    for i in range(4, -1, -1):
        bits[i] = n % 2
        n = n // 2
    return bits
```

**Question 15.**

```text
def masques_solutions(tab, cible):
    solutions = []
    for n in range(32):
        masque = dec2bin(n)
        if somme(tab, masque) == cible:
            solutions.append(masque)
    return solutions
```

Par exemple, `masques_solutions([1, 2, 3, 5, 2], 5)` renvoie les quatre masques de la question 10.

**Partie D : Retour au jeu « Objectif somme »**

**Question 16.** Le masque `[1, 1, 1, 1, 1]` donne la somme de toutes les cases (les cases vides valent 0) :

```text
def teste_solution(plateau, ciblesLignes, ciblesColonnes):
    tout = [1, 1, 1, 1, 1]
    for i in range(5):
        if somme(extraireLigne(plateau, i), tout) != ciblesLignes[i]:
            return False
    for j in range(5):
        if somme(extraireColonne(plateau, j), tout) != ciblesColonnes[j]:
            return False
    return True
```

Cette fonction renvoie `True` pour la solution de la figure 1 et `False` pour le plateau de départ.

## Corrigé — session 2025 — Nouvelle-Calédonie, jour 2

<span id="sb-2025-NouvelleCaledonie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-NouvelleCaledonie-J2)

<span id="sb-2025-NouvelleCaledonie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Cryptographie symétrique**

**Question 1.** `m2 = code(m1, cle)`

**Partie B : Cryptographie asymétrique**

**Question 2.** Bob utilise sa clé associée, qu’il est le seul à connaître : `m2 = code(m1, cle2_b)`

**Question 3.** Eve connaît `m1` et la clé `cle1_b` (publiée sur Internet), mais un message chiffré avec `cle1_b` ne peut être retrouvé qu’avec l’autre clé, `cle2_b`. Or `cle2_b` n’a jamais circulé sur le réseau et on ne peut pas la déduire de `cle1_b` : Eve ne peut donc pas déchiffrer `m1`.

**Question 4.** La clé publique est `cle1_b` (diffusée à tous, elle sert à chiffrer un message pour Bob) ; la clé privée est `cle2_b` (gardée secrète par Bob, elle sert à déchiffrer). De même, pour Alice, `cle1_a` est publique et `cle2_a` est privée.

**Question 5.** Bob chiffre sa réponse avec la clé publique d’Alice, puis Alice la déchiffre avec sa clé privée :

```text
# chez Bob
r = 'Bien reçu. Rendez-vous à 16h donc.'
r1 = code(r, cle1_a)       # r1 est envoyé sur le réseau
# chez Alice
r2 = code(r1, cle2_a)      # r2 est égal à r
```

**Question 6.** Avec une seule clé (chiffrement symétrique), Alice et Bob doivent partager cette clé secrète, donc se la transmettre : si elle passe par le réseau, Eve l’intercepte, comme dans la partie A. Avec deux clés, la clé qui sert à chiffrer peut être rendue publique sans danger, et la clé qui sert à déchiffrer n’a jamais besoin de circuler : le problème de l’échange de la clé disparaît.

**Partie C : Signature**

**Question 7.** Bob calcule `code(m0_s, cle1_a)` avec la clé publique d’Alice et compare le résultat au message reçu. S’il retrouve exactement `m0`, c’est que `m0_s` a été obtenu en chiffrant `m0` avec `cle2_a`, que seule Alice possède : le message vient bien d’Alice.

Mallory, lui, ne connaît pas `cle2_a` : il ne peut pas fabriquer la signature `code(m3, cle2_a)` de son message `m3`. S’il envoie `m3` accompagné de `m0_s` (ou d’une signature inventée), Bob obtient en déchiffrant la signature un texte différent de `m3` et détecte la fraude.

**Partie D : Signature par empreinte**

**Question 8.** $1 \times |97 - 98| + 2 \times |99 - 97| = 1 + 4 = 5$.

**Question 9.**

```text
def reduction(s):
    r = 0
    for i in range(1, len(s)):
        r = r + i * abs(ord(s[i]) - ord(s[i - 1]))
    return r
```

On obtient bien 9, 62073 et 53681 pour les trois exemples de l’énoncé.

**Question 10.** Bob reçoit `m0` et `m0_s`. Il calcule lui-même l’empreinte du message reçu, `str(reduction(m0))`, puis déchiffre la signature avec la clé publique d’Alice, `code(m0_s, cle1_a)`. Si les deux chaînes sont égales, le message est authentique (il vient d’Alice et n’a pas été modifié) ; sinon, il le rejette.

**Question 11.** La signature serait plus rapide à calculer, mais elle ne protégerait plus que les dix premiers caractères : tout ce qui suit pourrait être modifié sans changer la signature. Ici, `m0` et `m3` commencent tous deux par `’Rendez-vou’` : leurs réductions sur dix caractères sont égales (1259), et Mallory pourrait envoyer `m3` avec la signature d’Alice sans être détecté. Cette approche n’est donc pas sûre. (Plus généralement, des messages différents peuvent avoir la même réduction ; une bonne empreinte doit dépendre de tout le message.)

**Partie E : Chiffrement et signature**

**Question 12.** On combine les deux mécanismes.

*Alice* :

1.  calcule la signature de son message avec sa clé privée : `s = code(str(reduction(m0)), cle2_a)` ;

2.  chiffre le message avec la clé publique de Bob : `m1 = code(m0, cle1_b)` ;

3.  envoie `m1` et `s`.

*Bob* :

1.  déchiffre le message avec sa clé privée : `m2 = code(m1, cle2_b)` ;

2.  vérifie la signature : `code(s, cle1_a) == str(reduction(m2))`. Si c’est vrai, le message vient bien d’Alice et n’a pas été modifié.

Eve ne peut pas lire `m1` (il faut `cle2_b`), et la signature ne contient que l’empreinte du message, pas son contenu. Personne d’autre qu’Alice ne peut produire une signature valide. On peut aussi accepter de chiffrer en plus la signature avec `cle1_b`.

<span id="sb-2025-NouvelleCaledonie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Une clé primaire permet d’identifier chaque enregistrement d’une table de façon unique. Contrainte : deux enregistrements de la table ne peuvent pas avoir la même valeur de clé primaire (elle doit aussi toujours être renseignée).

**Question 2.** Emile Pasteur a la référence 25145. Il apparaît dans la vente 25634 :

- date de l’achat : 18 mars 2025 (`2025/03/18`) ;

- article acheté : 5 sacs de sable (produit 89588, « Sac sable ») ;

- remise 275, « Jour fou », valable du 17 au 19 mars 2025 : il a bénéficié d’une remise de 30 %.

**Question 3.**

```text
INSERT INTO client
VALUES (25345, 'Bertaut', 'Gilles', 'gbertaut@fmail.fr', '0641424344');
```

**Question 4.**

```text
UPDATE client
SET email = 'shars@fmail.fr'
WHERE ref_client = 25322;
```

**Question 5.**

```text
SELECT DISTINCT ref_client
FROM vente
WHERE date >= '2025/01/01';
```

**Question 6.**

```text
SELECT DISTINCT client.nom, client.telephone
FROM client
JOIN vente ON vente.ref_client = client.ref_client
WHERE vente.ref_produit = 90222 AND vente.date >= '2024/09/15';
```

**Question 7.** Le téléphone est le 4<sup>e</sup> élément de la liste (indice 3) :

```text
def select_tel(client, ref_client):
    return client[ref_client][3]
```

**Question 8.** La clé `1234` n’existe pas dans le dictionnaire `client` : aucun client n’a cette référence. Pour le magasin, cela correspond à une demande portant sur un client qui n’est pas enregistré dans la base (référence erronée ou client inconnu).

**Question 9.**

```text
def select_tel(client, ref_client):
    if ref_client in client:
        return client[ref_client][3]
    return None
```

**Question 10.** Dans les listes du dictionnaire `vente`, la référence du produit est à l’indice 1 et la quantité à l’indice 3 :

```text
def nb_produits(vente, ref_produit):
    total = 0
    for ref_vente in vente:
        if vente[ref_vente][1] == ref_produit:
            total = total + vente[ref_vente][3]
    return total
```

Par exemple `nb_produits(vente, 85235)` renvoie 1.

**Question 11.** Le produit 89363 (niveau à bulle) apparaît dans la vente 25632 : l’attribut `ref_produit` de cette vente est une clé étrangère qui le référence. Si on supprimait ce produit, la vente 25632 ferait référence à un produit qui n’existe plus et la base deviendrait incohérente. Le SGBD refuse donc la suppression pour garantir l’intégrité référentielle.

**Question 12.** Avant de supprimer, on vérifie qu’aucune vente ne référence ce produit. La fonction renvoie `True` si la suppression a eu lieu, `False` si elle est refusée :

```text
def delete_prod(produit, vente, ref_produit):
    for ref_vente in vente:
        if vente[ref_vente][1] == ref_produit:
            return False
    del produit[ref_produit]
    return True
```

On peut aussi accepter un message d’erreur affiché (ou une exception levée) au lieu du booléen renvoyé.

<span id="sb-2025-NouvelleCaledonie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `e2[0]` vaut 1 : il y a une balle à lancer. Les emplacements libres sont aux indices 2, 4 et 5 : les lancers possibles sont **2, 4 et 5**.

**Question 2.** `e3[0]` vaut 0 : aucune balle dans la main, seul le lancer **0** est possible.

**Question 3.**

```text
def lancer_possible(etat, lancer):
    if lancer >= len(etat) or lancer < 0:
        return False
    if lancer == 0 and etat[0] == 1:
        return False
    if lancer > 0:
        if etat[0] == 0 or etat[lancer] == 1:
            return False
    return True
```

**Question 4.** Après le lancer de 5 : `[0, 1, 0, 1, 0, 1]` ; après l’effet de la gravité : `[1, 0, 1, 0, 1, 0]`.

**Question 5.** Pour un lancer non nul, la balle quitte la main et va à l’indice `lancer` ; puis toutes les valeurs sont décalées d’un cran vers la gauche et la dernière case devient vide :

```text
def lancer_balle(etat, lancer):
    # copie de l'état pour ne pas le modifier
    nouvel_etat = [balle for balle in etat]
    if lancer > 0:
        nouvel_etat[0] = 0
        nouvel_etat[lancer] = 1
    for i in range(len(nouvel_etat) - 1):
        nouvel_etat[i] = nouvel_etat[i + 1]
    nouvel_etat[len(nouvel_etat) - 1] = 0
    return nouvel_etat
```

Avec `e1` et un lancer de 2, on obtient bien `[0, 1, 1, 1, 0, 0]`.

**Partie B**

**Question 6.** On teste tous les lancers de 0 à la hauteur maximale :

```text
def liste_lancers_possibles(etat):
    lancers = []
    for lancer in range(len(etat)):
        if lancer_possible(etat, lancer):
            lancers.append(lancer)
    return lancers
```

**Question 7.** La fonction `calcule_sequences` s’appelle elle-même (ligne 13, `calcule_sequences(etat2, n-1)`) : elle est récursive.

**Question 8.** À chaque appel récursif, le paramètre `n` diminue de 1. Partant d’un entier positif, il finit par valoir 0 ; c’est le cas de base, où la fonction renvoie `[[]]` sans nouvel appel. Le nombre d’appels imbriqués est donc fini et la fonction se termine.

**Question 9.**

```text
        l_lancers = liste_lancers_possibles(etat)
```

```text
            etat2 = lancer_balle(etat, lancer)
```

```text
            for s in s_etat2:
                s_possibles.append([lancer] + s)
```

Avec `e1` et `n = 2`, on obtient bien `[[1, 1], [1, 4], [1, 5], [2, 0], [5, 0]]`.

**Partie C**

**Question 10.** On lit les arcs sortant de chaque état sur la figure 4 :

```text
automate = {'11000': [(3, '10100'), (2, '11000'), (4, '10010')],
            '01010': [(0, '10100')],
            '10100': [(1, '11000'), (3, '01100'), (4, '01010')],
            '01100': [(0, '11000')],
            '10010': [(1, '10100'), (2, '01100'), (4, '00110')],
            '00110': [(0, '01100')]}
```

(L’ordre des tuples dans chaque liste n’a pas d’importance.) Ce dictionnaire coïncide avec celui que l’on obtient en appliquant `liste_lancers_possibles` et `lancer_balle` à chaque état.

**Question 11.**

```text
def lancer_balle_automate(automate, etat, lancer):
    for (n, suivant) in automate[etat]:
        if n == lancer:
            return suivant
    return ''
```

**Question 12.**

```text
def parcours_sequence_depart(automate, depart, lancers):
    etat = depart
    for lancer in lancers:
        etat = lancer_balle_automate(automate, etat, lancer)
        if etat == '':
            return None
    return etat
```

**Question 13.** Un état convient si, en partant de lui, la séquence est réalisable et ramène à ce même état :

```text
def departs_siteswap(automate, lancers):
    departs = []
    for etat in automate:
        if parcours_sequence_depart(automate, etat, lancers) == etat:
            departs.append(etat)
    return departs
```

Les exemples de l’énoncé donnent bien `[’10100’]` et `[]`.

## Corrigé — session 2025 — Amérique du Sud, jour 1

<span id="sb-2025-AmeriqueSud-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-AmeriqueSud-J1)

<span id="sb-2025-AmeriqueSud-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une clé primaire doit identifier chaque enregistrement de façon unique : ses valeurs doivent être toutes distinctes. Or plusieurs exoplanètes ont la même masse : les exoplanètes 4, 6 et 7 ont toutes une `masse` égale à `0.01`. L’attribut `masse` ne peut donc pas servir de clé primaire.

**Question 2.** L’attribut `id_etoile` de la relation `Exoplanetes`. Il fait référence à la clé primaire `id_etoile` de la relation `Etoiles` : il indique, pour chaque exoplanète, l’étoile autour de laquelle elle orbite (lien entre les deux relations). Il garantit aussi la cohérence des données (contrainte de référence) : on ne peut pas associer une exoplanète à une étoile absente de la relation `Etoiles`, ni supprimer une étoile encore référencée.

**Question 3.** La requête renvoie une seule ligne, celle de l’exoplanète d’identifiant 4 :

| `masse` | `rayon` |
|:-------:|:-------:|
|  0.01   |  0.16   |

**Question 4.**

```text
SELECT id_etoile, nom
FROM Etoiles
WHERE ascension >= 100;
```

Sur l’extrait, on obtient `(3, K2-21)` et `(4, Kepler-11)`.

**Question 5.** Les valeurs sont données dans l’ordre des attributs (`id_exoplanete`, `masse`, `rayon`, `id_etoile`) : la masse 0.03 avant le rayon 0.37.

```text
INSERT INTO Exoplanetes
VALUES (9, 0.03, 0.37, 4);
```

On peut aussi nommer les attributs : `INSERT INTO Exoplanetes (id_exoplanete, masse, rayon, id_etoile) VALUES (9, 0.03, 0.37, 4);`

**Question 6.** L’identifiant de Kepler-11 étant supposé inconnu, il faut une jointure pour filtrer sur le nom de l’étoile :

```text
SELECT Exoplanetes.rayon
FROM Exoplanetes
JOIN Etoiles ON Exoplanetes.id_etoile = Etoiles.id_etoile
WHERE Etoiles.nom = 'Kepler-11';
```

Sur l’extrait : 0.16 et 0.26 (et 0.37 après l’insertion de la question 5).

**Partie B**

**Question 7.** Les ascensions sont toutes distinctes, le tri se fait donc sur la première composante :

`[(10, 30), (15, 20), (17, 14), (29, 21), (30, 63), (35, 13)]`

**Question 8.** La racine est `(11, 36)` ; son sous-arbre gauche a pour racine `(2, 35)`, qui a lui-même pour seul enfant (à gauche) `(1, 34)` ; son sous-arbre droit est la feuille `(17, 30)`.

![](figures/53e7888ec9bbe508.svg){ .tikz loading=lazy }

**Question 9.** La liste est déjà triée et contient 5 éléments. Le milieu est d’indice $(0+5)/\!/2 = 2$ : la racine est `(2, 33)`. À gauche, les indices 0 et 1 : milieu $(0+2)/\!/2 = 1$, donc `(2, 30)`, avec `(1, 33)` comme enfant gauche. À droite, les indices 3 et 4 : milieu $(3+5)/\!/2 = 4$, donc `(8, 39)`, avec `(4, 30)` comme enfant gauche.

![](figures/63f8db025c854e07.svg){ .tikz loading=lazy }

(Résultat confirmé par la fonction `construction` de la question suivante.)

**Question 10.**

```text
def construction(etoiles, debut, fin):
    if debut == fin:
        return None

    milieu = (debut + fin) // 2

    sag = construction(etoiles, debut, milieu)
    racine = etoiles[milieu]
    sad = construction(etoiles, milieu + 1, fin)

    return (sag, racine, sad)
```

Si `debut == fin`, la portion de liste est vide : l’arbre est vide (`None`). Vérifié : `construction(sorted(etoiles), 0, 6)` redonne exactement l’arbre de la figure 2.

**Question 11.** On trie d’abord la liste, puis on construit l’arbre sur toute la liste (indices 0 inclus à `len(etoiles)` exclu) :

```text
def en_arbre(etoiles):
    etoiles_triees = sorted(etoiles)
    return construction(etoiles_triees, 0, len(etoiles_triees))
```

**Question 12.** Si la position cherchée est plus petite que la racine, on cherche dans le sous-arbre gauche ; si elle est plus grande, dans le sous-arbre droit ; sinon c’est la racine.

```text
def contient(arbre, position):
    if arbre is None:
        return False

    sag, valeur, sad = arbre

    if position < valeur:
        return contient(sag, position)
    elif position > valeur:
        return contient(sad, position)
    else:
        return True
```

On peut aussi accepter : ligne 9 `elif position == valeur:`, ligne 10 `return True`, ligne 12 `return contient(sad, position)`.

<span id="sb-2025-AmeriqueSud-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Un processus est un programme en cours d’exécution : une instance d’un programme chargée en mémoire, avec son propre contexte (instructions, données, pile, valeurs des registres, fichiers ouverts…), identifiée par le système d’exploitation (PID). C’est à ce processus que le système alloue les ressources (mémoire, temps processeur, entrées/sorties).

**Question 2.** La case atteinte au « Réveil » est *prêt*, celle qui mène à « Fin » est *élu*, celle du bas est *bloqué*.

![](figures/de7ea74d0662677e.svg){ .tikz loading=lazy }

**Question 3.** Une **file** (structure FIFO, « premier entré, premier sorti ») : le premier processus entré dans la file est le premier à en sortir pour accéder au processeur.

**Question 4.** Chaque processus s’exécute jusqu’au bout, dans l’ordre d’arrivée : P1 de 0 à 4, P2 (arrivé à 2) de 4 à 6, P3 (arrivé à 3) de 6 à 10, P4 (arrivé à 4) de 10 à 12, puis le processeur est libre.

![](figures/21032ace09746d5f.svg){ .tikz loading=lazy }

**Question 5.** P4 arrive à l’instant 4 et n’accède au processeur qu’à l’instant 10 (après P1, P2 et P3) : il a attendu $10 - 4 = 6$ unités de temps.

**Partie B**

**Question 6.** Un interblocage est une situation dans laquelle plusieurs processus sont bloqués indéfiniment, chacun attendant une ressource détenue par un autre (attente circulaire). Exemple : P1 détient la ressource R1 et attend R2, tandis que P2 détient R2 et attend R1 : aucun des deux ne peut progresser.

**Question 7.**

```text
navigateurs = Priority_Queue()
```

**Question 8.** Lignes 14 et 15 :

```text
    def sortir(self):
        """Retire et renvoie le dernier élément de
           liste_priorite"""
        assert not self.est_vide(), "file vide"
        return self.liste_priorite.pop()
```

Le message de l’assertion est facultatif.

**Question 9.** La recherche dichotomique a un coût logarithmique : $O(\log_2 n)$ comparaisons, où $n$ est la longueur de `liste_priorite`, car la zone de recherche est divisée par deux à chaque tour de boucle.

**Question 10.** La liste est triée dans l’ordre *décroissant* : si la priorité du milieu est plus grande que celle d’`element`, celui-ci doit être placé à droite du milieu (`debut = milieu + 1`) ; si elle est plus petite, à gauche (`fin = milieu - 1`).

```text
    def index_insertion_element(self, element):
        """Renvoie la position/index d'insertion
           d'element dans liste_priorite triée
           par ordre décroissant
           de numéro priorité
        """
        if self.est_vide():
            return 0
        else:
            debut = 0
            fin = len(self.liste_priorite) - 1
            milieu = (debut + fin) // 2
            while debut <= fin:
                if self.liste_priorite[milieu][0] > element[0]:
                    debut = milieu + 1
                elif self.liste_priorite[milieu][0] < element[0]:
                    fin = milieu - 1
                else:
                    # cas d'égalité de priorité
                    return milieu
                milieu = (debut + fin) // 2
            return milieu + 1
```

Vérifié : avec la liste de l’exemple, on obtient bien 0 pour `(12, ’Opera’)`, 2 pour `(6, ’Brave’)` et 4 pour `(0, ’Safari’)`.

**Question 11.** On ajoute une case en fin de liste, on décale d’un cran vers la droite les éléments situés à partir de la position d’insertion, puis on place `element` :

```text
    def inserer(self, element):
        i = self.index_insertion_element(element)
        self.liste_priorite.append(element)
        j = len(self.liste_priorite) - 1
        while j > i:
            self.liste_priorite[j] = self.liste_priorite[j - 1]
            j = j - 1
        self.liste_priorite[i] = element
```

On peut aussi accepter une version par concaténation de tranches : `self.liste_priorite = self.liste_priorite[:i] + [element] + self.liste_priorite[i:]`. Les deux versions reproduisent les trois exemples de l’énoncé.

<span id="sb-2025-AmeriqueSud-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La commande affiche le contenu du répertoire `/association` : les deux répertoires `adherents` et `annonces`.

**Question 2.** `cd annonces` (chemin relatif depuis le répertoire courant `/association`). Les autres ne conviennent pas : `cd /annonces` et `cd ../annonces` désignent un répertoire `annonces` situé à la racine, qui n’existe pas ; `cd association/annonces` désigne `/association/association/annonces`, qui n’existe pas non plus.

**Question 3.** On est dans le répertoire `annonces`.

- `cp` *copie* le fichier : l’original reste dans `annonces` et une copie est créée dans `adherents/abi` ; il existe alors **2** exemplaires de `rosier_abi.html`.

- `mv` *déplace* le fichier : il disparaît de `annonces` et se retrouve dans `adherents/abi` ; il n’en existe qu’**1** exemplaire.

**Question 4.** Bachir complète le second tableau ; le lien est placé dans l’attribut `href` d’une balise <code>&lt;a&gt;</code>, comme pour le lien d’Abi (le texte du lien est libre).

```text
<h2>En échange de</h2>
<table>
    <tr><td>Nom :</td><td>Bachir</td></tr>
    <tr><td>Plante :</td><td>Orchidée noire Cymbidium</td></tr>
    <tr><td>Lien : </td><td><a
href="monsiteperso.fr/bachir/orchidee.jpg">Photo de
l'orchidée</a></td></tr>
</table>
```

**Question 5.** Les deux exécutions s’entrelacent sur une même ressource partagée (le fichier `rosier_abi.html`) sans aucune exclusion mutuelle. Exemple :

1.  Bachir (étape 1) puis Chen (étape 1) ouvrent tous les deux l’annonce vierge ;

2.  Bachir ajoute sa proposition et enregistre (étapes 2 et 3) ;

3.  Chen ajoute sa proposition dans sa version, qui ne contient pas celle de Bachir, et enregistre (étapes 2 et 3) : il écrase la réponse de Bachir ;

4.  Bachir copie l’annonce dans son répertoire (étape 4) : sa copie contient en fait la réponse de Chen ; puis il déplace l’original vers le répertoire d’Abi (étape 5) ;

5.  Chen veut à son tour copier puis déplacer l’annonce (étapes 4 et 5) : le fichier n’est plus dans `annonces`, ses commandes échouent.

Résultat incohérent : la réponse de Bachir est perdue, Abi reçoit celle de Chen, Bachir croit avoir conclu l’échange et Chen n’a pas de copie. On peut aussi accepter tout autre entrelacement correctement décrit menant à une incohérence (réponse perdue, deux personnes qui croient avoir conclu…).

**Question 6.** Il faut que la première personne « réserve » l’annonce en une seule opération avant de la modifier. Par exemple :

- Étape 1 : déplacer (`mv`) l’annonce du répertoire `annonces` vers son répertoire personnel ; si le fichier n’est plus dans `annonces`, l’annonce est déjà prise : on abandonne ;

- Étape 2 : ouvrir l’annonce dans un éditeur, ajouter ses informations, enregistrer ;

- Étape 3 : copier l’annonce complétée vers le répertoire personnel de la personne qui l’a proposée.

Un seul des deux déplacements peut réussir : une seule personne traite l’annonce. On peut aussi accepter l’utilisation d’un verrou (par exemple un fichier `rosier_abi.lock` créé avant l’étape 1 : on ne modifie l’annonce que si ce verrou n’existait pas, et on le supprime à la fin).

**Partie B**

**Question 7.** D’après la table d’Abi, Edie est à distance 2 en passant par Dana : Dana et Edie doivent donc être amis. On ajoute l’arête Dana – Edie (en pointillés ci-dessous) ; c’est la seule arête qui rend le graphe cohérent avec la table.

![](figures/c5162a47ea4bbd68.svg){ .tikz loading=lazy }

**Question 8.** Frida ne connaît qu’Abi : toutes ses routes passent par Abi, avec la distance de la table d’Abi augmentée de 1.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de Frida</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destinataire</td>
<td style="text-align: center;">Intermédiaire</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">Bachir</td>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">Chen</td>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">Dana</td>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">Edie</td>
<td style="text-align: center;">Abi</td>
<td style="text-align: center;">3</td>
</tr>
</tbody>
</table>

**Question 9.** Chacun ajoute une ligne pour la destination Frida (le reste de sa table ne change pas) :

- Abi : Frida, intermédiaire Frida, distance 1 ;

- Bachir : Frida, intermédiaire Abi, distance 2 ;

- Dana : Frida, intermédiaire Abi, distance 2 ;

- Chen : Frida, intermédiaire Bachir (ou Dana, selon la table reçue en premier), distance 3 ;

- Edie : Frida, intermédiaire Dana, distance 3 (grâce à l’arête Dana – Edie de la question 7 ; par Chen, la distance serait 4).

**Question 10.**

- **Abi**, avec la table de Frida (distances augmentées de 1 en passant par Frida) : Chen devient (Frida, 2) au lieu de (Bachir, 3) et Guy devient (Frida, 2) au lieu de (Dana, 3). Les autres lignes ne changent pas (les routes via Frida ne sont pas plus courtes).

- **Frida**, avec la table d’Abi (distances augmentées de 1 en passant par Abi) : elle ajoute la ligne Hakim, intermédiaire Abi, distance 2. Rien d’autre ne change : Bachir et Dana restent à 2 par Abi ; Chen (1), Guy (1) et Edie (2 par Guy) sont plus courts que les routes par Abi.

**Partie C**

**Question 11.**

- Hakim et Janus sont amis : **vrai** (Janus est son propre intermédiaire, à distance 1) ;

- Hakim et Ines sont amis : **faux** (Ines est à distance 2, il faut passer par Janus) ;

- Janus et Ines sont amis : **vrai** (Hakim atteint Ines en 2 rencontres en confiant la plante à Janus : Janus la remet donc directement à Ines).

**Question 12.** Ordre des lignes (numéros du listing mélangé) : 7, 3, 5, 4, 2, 1, 6.

```text
def amis(table):
    """renvoie la liste des intermédiaires de la table de routage, sans doublon"""
    liste = []
    for (intermediaire, distante) in table.values():
        if intermediaire not in liste:
            liste.append(intermediaire)
    return liste
```

Vérifié : `amis(table_abi)` renvoie `[’Abi’, ’Bachir’, ’Dana’, ’Hakim’]`.

**Question 13.** La ligne 6 teste si `ami`, la personne qui transmet sa table, n’est pas encore un destinataire (une clé) de `ma_table`. C’est le cas d’un nouvel ami, inconnu jusque-là : il faut alors créer son entrée (ligne 7), puisqu’on peut désormais lui remettre une plante directement.

**Question 14.** Un ami est atteint directement : il est son propre intermédiaire, à distance 1.

```text
        ma_table[ami] = (ami, 1)
```

**Question 15.** On compare la distance enregistrée (indice 1 du tuple) à celle obtenue en passant par l’ami ; si le passage par l’ami est strictement plus court, on retient l’ami comme intermédiaire avec cette nouvelle distance.

```text
        if ma_table[adh][1] > distance + 1:
            ma_table[adh] = (ami, distance + 1)
```

Vérifié par exécution : `maj(table_abi, ’Frida’, table_frida)` donne bien (Frida, 2) pour Chen et pour Guy, comme à la question 10.

!!! remarque "Attention"

    La ligne 12 du code fourni (`ma_table[adh] = (intermediaire, distance + 1)`) est erronée : l’intermédiaire d’une nouvelle entrée doit être `ami` (et non l’intermédiaire utilisé par l’ami), comme à la ligne 14. Cela ne change pas les réponses aux questions 13 à 15.

**Question 16.** On mémorise pendant le parcours les noms à supprimer, puis on les supprime dans une seconde boucle qui parcourt cette liste (et non plus le dictionnaire) :

```text
def nettoie(table):
    """Supprime tous les noms qui ne sont pas joignables"""
    a_supprimer = []
    for (adh, ligne) in table.items():
        if ligne[0] == None:
            a_supprimer.append(adh)
    for adh in a_supprimer:
        del table[adh]
```

On peut aussi accepter : parcourir une copie de la liste des clés (`for adh in list(table.keys()):`), ou construire un nouveau dictionnaire ne contenant que les entrées joignables et le renvoyer.

## Corrigé — session 2025 — Amérique du Sud, jour 2

<span id="sb-2025-AmeriqueSud-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2025-AmeriqueSud-J2)

<span id="sb-2025-AmeriqueSud-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La requête renvoie une seule ligne : seule la station 98818001 a ces coordonnées.

| `nom`  |
|:------:|
| NOUMEA |

**Question 2.**

```text
SELECT nom
FROM station
ORDER BY nom;
```

(`ORDER BY nom ASC` convient aussi.)

**Question 3.** L’identifiant de BOURAKE n’est pas connu : il faut une jointure. Le 2 janvier 2023 à 14 h s’écrit `’2023010214’` au format `AAAAMMJJHH`.

```text
SELECT forceVent, dirVent
FROM observation
JOIN station ON observation.idStat = station.idStat
WHERE station.nom = 'BOURAKE' AND observation.date = '2023010214';
```

**Question 4.** Chaque ligne de la table `observation` est un relevé :

```text
SELECT COUNT(idObs)
FROM observation;
```

On peut aussi accepter `COUNT(*)` ou toute autre colonne toujours renseignée de `observation`.

**Question 5.** On réunit les attributs restants des deux tables ; `idObs` reste la clé primaire (soulignée) et il n’y a plus de clé étrangère :

`meteo(``idObs`` : INT, idStat : INT, nom : TEXT, latitude : REAL, longitude : REAL, date : TEXT, temp : REAL)`

On peut aussi accepter le couple (`idStat`, `date`) comme clé primaire, puisqu’une station fait un seul relevé par heure.

**Partie B**

**Question 6.**

- `creation_liste_obs(’observations.csv’)` lit le fichier csv et renvoie la liste de ses lignes, chaque ligne étant une liste de chaînes de caractères ; la première est la ligne d’en-tête (`’ID_STATION’, ’NOM_STATION’, …`).

- `supp_champs(liste_obs)` renvoie une nouvelle liste sans le premier élément, c’est-à-dire sans la ligne d’en-tête qui contient les noms des champs.

- `transtype(liste_obs)` remplace chaque observation par la liste de ses valeurs converties dans le bon type (`int` ou `float`, le nom restant une chaîne). Elle modifie la liste en place et ne renvoie rien (`None`) : rien ne s’affiche.

- `liste_obs[0]` affiche la première observation (BELEP AEROD., le 01/01/2024 à 0 h), dont les valeurs sont désormais des nombres et non plus des chaînes : par exemple, `’163.661000’` est devenu le flottant `163.661`.

**Question 7.**

```text
import math
```

(ou `from math import …` avec les fonctions utilisées).

**Question 8.** Le nom de la station est à l’indice 1, la latitude et la longitude aux indices 2 et 3.

```text
    if obs[1] == stat_ref :
      return obs[2], obs[3]
```

La fonction complète (sans sa docstring) :

```text
def coord(l_obs , stat_ref):
  for obs in l_obs :
    if obs[1] == stat_ref :
      return obs[2], obs[3]
```

**Question 9.**

```text
fonction liste_stations(l_obs, stat_ref, dist)
    ref <- coord(l_obs, stat_ref)
    resultat <- liste vide
    pour chaque obs dans l_obs
        si distance(ref, (obs[2], obs[3])) < dist
           et obs[0] n'est pas dans resultat alors
            ajouter obs[0] à la fin de resultat
    renvoyer resultat
```

On récupère les coordonnées de la station de référence avec `coord`, on parcourt les observations, on teste la distance avec `distance` et on ajoute l’identifiant `ID_STATION` (indice 0). Le test « n’est pas dans resultat » évite les doublons (il y a une ligne par heure et par station) ; on peut aussi accepter une version sans ce test.

**Question 10.** La température est à l’indice 9 de chaque observation.

```text
def nettoyage(l_obs, stat_ref):
    stations = liste_stations(l_obs, stat_ref, 2000)
    temperatures = []
    for obs in l_obs:
        if obs[0] in stations:
            temperatures.append(obs[9])
    return temperatures
```

**Question 11.**

```text
def moyenne(L):
    somme = 0
    for x in L:
        somme = somme + x
    return somme / len(L)
```

**Question 12.** On lit le nouveau fichier, on supprime l’en-tête, on convertit les types, puis on fait la moyenne des températures renvoyées par `nettoyage` :

```text
liste_obs = creation_liste_obs('observations2.csv')
liste_obs = supp_champs(liste_obs)
transtype(liste_obs)
moyenne(nettoyage(liste_obs, 'Paris_11'))
```

<span id="sb-2025-AmeriqueSud-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** À partir de la figure 4, on verse le tube 4 dans le tube 3 (même dernière couleur 2, tube 3 non plein) : le tube 3 contient alors trois phases de couleur 2 et le tube 4 est vide. Les tubes 1, 2 et 3 sont pleins et homogènes : la partie est terminée.

![](figures/25ccdc635aa87770.svg){ .tikz .tikz-inline loading=lazy }

**Partie A : Les tubes**

**Question 2.** Une pile est une structure de données de type LIFO (*Last In, First Out* : dernier entré, premier sorti) : on n’accède qu’à l’élément situé au sommet. La méthode `empiler` ajoute un élément au sommet de la pile ; la méthode `depiler` retire l’élément du sommet (le dernier ajouté) et le renvoie.

**Question 3.** Ces lignes ne sont exécutées que si le tube n’est pas plein (`self.taille < 3`). Ligne 11 : la couleur est placée dans la première case libre, d’indice `self.taille` (les phases occupent les indices 0 à `taille - 1`, du bas vers le haut) ; elle devient la dernière couleur du tube. Ligne 12 : le tube contient une phase de plus, on augmente donc `taille` de 1.

**Question 4.** Après la décrémentation, `self.taille` est l’indice de la phase du haut :

```text
    def depiler(self):
        if self.taille > 0:
            self.taille = self.taille - 1
            couleur = self.contenu[self.taille]
            self.contenu[self.taille] = 0
            return couleur
        else:
            return -1
```

**Question 5.**

```text
    def est_plein(self):
        return self.taille == 3
```

**Question 6.**

```text
    def est_homogene(self):
        return (self.est_plein()
                and self.contenu[0] == self.contenu[1]
                and self.contenu[1] == self.contenu[2])
```

**Question 7.** La dernière couleur est celle de la phase d’indice `taille - 1` :

```text
    def derniere_couleur(self):
        if self.est_vide():
            return -1
        else:
            return self.contenu[self.taille - 1]
```

**Question 8.** On verse tant que `self` n’est pas vide, que `other` n’est pas plein, et que `other` est vide ou a la même dernière couleur que `self`. Ce dernier test, refait à chaque tour, arrête le versement dès que la dernière couleur de `self` change.

```text
    def verser(self, other):
        while (not self.est_vide()
               and not other.est_plein()
               and (other.est_vide()
                    or other.derniere_couleur()
                       == self.derniere_couleur())):
            couleur = self.depiler()
            other.empiler(couleur)
```

Vérifié par exécution : on passe bien de la figure 2 à la figure 3, puis 4, puis 5.

**Partie B : Le jeu**

**Question 9.** Le tube 1 est `etat[0]` et le tube 2 est `etat[1]` :

```text
etat[0].verser(etat[1])
```

(`tube1.verser(tube2)` convient aussi.) La phase 3 du haut du tube 1 passe sur le tube 2, qui devient plein ; le tube 1 ne contient plus que 1.

!!! remarque "Attention"

    Le code de l’état initial donné par l’énoncé (ligne 11 : `tube4.contenu = [1, 1, 2]`) ne correspond pas à la figure 2 : il faudrait `[2, 1, 1]` (2 en bas). Cela ne change rien à cette question, qui ne fait intervenir que les tubes 1 et 2.

**Question 10.** La partie est terminée quand 3 des 4 tubes sont pleins et homogènes :

```text
def gagne(etat):
    nb_homogenes = 0
    for t in etat:
        if t.est_homogene():
            nb_homogenes = nb_homogenes + 1
    return nb_homogenes >= 3
```

(Les quatre tubes ne peuvent pas être pleins en même temps : il n’y a que 9 phases.) Vérifié : `gagne` renvoie `False` pour les figures 2 à 4 et `True` pour la figure 5.

<span id="sb-2025-AmeriqueSud-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le sommet 1 est relié aux sommets 2 et 5 : la valeur associée à la clé `1` est `[2, 5]` (l’ordre des voisins est sans importance).

Pour les vérifications, le graphe complet :

```text
G = {1: [2, 5], 2: [1, 3, 4, 5], 3: [2, 4, 8], 4: [2, 3, 5, 6],
     5: [1, 2, 4, 6, 7], 6: [4, 5], 7: [5], 8: [3, 9], 9: [8]}
```

**Question 2.**

```text
def voisins(graphe, k):
    return graphe[k]
```

**Question 3.** Le degré d’un sommet est son nombre de voisins :

```text
def degre_du_sommet(graphe, sommet):
    return len(voisins(graphe, sommet))
```

**Question 4.**

```text
def degre_sommets(graphe):
    res = []
    for s in graphe:
        res.append((s, degre_du_sommet(graphe, s)))
    return res
```

**Question 5.** La boucle `for i in range(len(l_deg)+1)` fait prendre à `i` les valeurs 0 à `len(l_deg)` ; or les indices valides de la liste vont de 0 à `len(l_deg) - 1`. Au dernier tour, `l_deg[i]` (ligne 6 : `deg_max = l_deg[i][1]`) provoque l’`IndexError`. Correction de la ligne 4 :

```text
  for i in range(len(l_deg)):
```

(`range(len(l_deg) - 1)` convient aussi : le dernier élément est alors déjà à sa place.) Avec cette correction, `tri_liste([(1, 2), (2, 2), (3, 3)])` renvoie `[(3, 3), (2, 2), (1, 2)]`.

**Question 6.** Il s’agit du **tri par sélection** : à chaque étape `i`, on cherche l’élément de plus grand degré parmi ceux d’indice `i` à la fin de la liste, puis on l’échange avec l’élément d’indice `i`.

**Question 7.**

```text
def tri_sommets(graphe):
    l_deg = tri_liste(degre_sommets(graphe))
    res = []
    for (s, d) in l_deg:
        res.append(s)
    return res
```

Vérifié : `tri_sommets(G)` renvoie `[5, 2, 4, 3, 1, 6, 8, 7, 9]`.

**Question 8.** (La fonction s’appelle `coloration`.) Après la boucle des lignes 7 et 8, `coloration_sommets` est un dictionnaire (type `dict`) dont les clés sont les sommets de `G`, tous associés à `None` :

`{1: None, 2: None, 3: None, 4: None, 5: None, 6: None, 7: None, 8: None, 9: None}`

**Question 9.** Les sommets sont visités dans l’ordre 5, 2, 4, 3, 1, 6, 8, 7, 9 ; chacun reçoit la première couleur de la liste `[’Rouge’, ’Bleu’, ’Vert’, ’Jaune’]` qui n’est pas déjà portée par l’un de ses voisins :

- 5 : aucun voisin coloré, `’Rouge’` ; 2 (voisin de 5) : `’Bleu’` ;

- 4 (voisin de 2 et 5) : `’Vert’` ; 3 (voisin de 2 et 4) : `’Rouge’` ;

- 1 (voisin de 2 et 5) : `’Vert’` ; 6 (voisin de 4 et 5) : `’Bleu’` ;

- 8 (voisin de 3) : `’Bleu’` ; 7 (voisin de 5) : `’Bleu’` ; 9 (voisin de 8) : `’Rouge’`.

```text
{1: 'Vert', 2: 'Bleu', 3: 'Rouge', 4: 'Vert', 5: 'Rouge',
 6: 'Bleu', 7: 'Bleu', 8: 'Bleu', 9: 'Rouge'}
```

(Résultat obtenu par exécution ; la coloration est bien propre.)

**Partie B**

**Question 10.** Depuis `important` (dans `/home/timothee`), on remonte d’un niveau puis on descend dans `travail/TP` :

```text
cp prog1.py ../travail/TP
```

Avec un chemin absolu : `cp prog1.py /home/timothee/travail/TP`.

**Question 11.** La commande `ping` suivie de l’adresse IP de P1 :

```text
ping 190.12.10.25
```

**Question 12.** Le masque 255.255.0.0 correspond à un /16 : les adresses du réseau L2 sont de la forme 12.128.x.y. On exclut l’adresse du réseau (12.128.0.0) et l’adresse de diffusion (12.128.255.255). Par exemple : `12.128.0.1`.

**Question 13.** En suivant les passerelles vers R9 depuis R1 : R1 $\to$ R2 $\to$ R3 $\to$ R8 $\to$ R9, soit le chemin

P1 $\to$ S1 $\to$ R1 $\to$ R2 $\to$ R3 $\to$ R8 $\to$ R9 $\to$ S2 $\to$ P2.

**Question 14.** Le protocole **RIP**. Chaque passerelle de l’extrait correspond à un chemin comportant le nombre minimal de sauts (depuis R1 : 4 sauts par R2, R3, R8). Pourtant ce chemin emprunte la liaison lente à 100 Mb/s entre R2 et R3 : avec OSPF, R1 enverrait plutôt le paquet vers R5 (liaison à 10 Gb/s).

**Question 15.**

- 100 Mbit/s : $C = \dfrac{10^8}{10^8} = 1$ ;

- 1 Gbit/s : $C = \dfrac{10^8}{10^9} = 0{,}1$ ;

- 10 Gbit/s : $C = \dfrac{10^8}{10^{10}} = 0{,}01$.

**Question 16.** On cherche le chemin de R1 à R9 de coût total minimal. Quelques chemins :

- R1 – R2 – R3 – R8 – R9 : $0{,}1 + 1 + 0{,}01 + 0{,}1 = 1{,}21$ ;

- R1 – R5 – R4 – R3 – R8 – R9 : $0{,}01 + 0{,}1 + 0{,}1 + 0{,}01 + 0{,}1 = 0{,}32$ ;

- R1 – R5 – R6 – R4 – R3 – R8 – R9 : $0{,}01 + 0{,}01 + 0{,}01 + 0{,}1 + 0{,}01 + 0{,}1 = 0{,}24$.

Le dernier est le chemin de coût minimal (vérifié par l’algorithme de Dijkstra sur tout le réseau). La route empruntée est donc :

P1 $\to$ S1 $\to$ R1 $\to$ R5 $\to$ R6 $\to$ R4 $\to$ R3 $\to$ R8 $\to$ R9 $\to$ S2 $\to$ P2.

## Corrigé — session 2026 — Amérique du Nord, jour 1

<span id="sb-2026-AmeriqueNord-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-AmeriqueNord-J1)

<span id="sb-2026-AmeriqueNord-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : grille de jeu et score associé**

**Question 1.** On construit 6 lignes de 7 zéros, chaque ligne étant une nouvelle liste.

```text
class Grille:
    def __init__(self):
        self.grille = []
        for i in range(6):
            ligne = []
            for j in range(7):
                ligne.append(0)
            self.grille.append(ligne)
```

On peut aussi écrire `self.grille = [[0] * 7 for i in range(6)]`. En revanche `[[0] * 7] * 6` est faux : les 6 lignes seraient la même liste, et placer un pion modifierait les 6 lignes.

**Question 2.** On remonte dans la colonne (l’indice de ligne diminue) tant que la case est occupée.

```text
def joue(self, colonne, joueur):
    ligne = 5 # on part de la rangée la plus basse
    while ligne!=-1 and self.grille[ligne][colonne]!=0:
        ligne = ligne - 1
    if ligne != -1:
        self.grille[ligne][colonne] = joueur
        return True
    else:
        return False
```

**Question 3.** Le joueur 1 joue en colonne 2, le joueur 2 en colonne 3, puis le joueur 1 en colonne 3 (son pion se pose sur celui du joueur 2).

```text
jeu1 = Grille()
jeu1.joue(2, 1)
jeu1.joue(3, 2)
jeu1.joue(3, 1)
```

**Question 4.** On compte, pour chaque case occupée, les alignements de quatre cases qui la contiennent.

- Case $(5, 3)$, joueur 2 : 4 alignements horizontaux (débutant en colonne 0, 1, 2 ou 3), 1 vertical (lignes 2 à 5), 1 diagonal montant vers la droite et 1 montant vers la gauche : `valeur_case(5, 3)` $= 7$.

- Case $(5, 2)$, joueur 1 : 3 horizontaux (débutant en colonne 0, 1 ou 2), 1 vertical, 1 diagonal vers la droite, aucun vers la gauche (il n’y a que 3 cases) : `valeur_case(5, 2)` $= 5$.

- Case $(4, 3)$, joueur 1 : 4 horizontaux, 2 verticaux (lignes 1 à 4 et 2 à 5), et chacune des deux diagonales passant par cette case compte 5 cases, d’où 2 alignements par diagonale : `valeur_case(4, 3)` $= 4 + 2 + 2 + 2 = 10$.

Score : on ajoute les valeurs des cases du joueur 2 et on retranche celles du joueur 1 : $7 - 5 - 10 = \mathbf{-8}$.

**Question 5.**

```text
def score(self):
    total = 0
    for ligne in range(6):
        for colonne in range(7):
            if self.grille[ligne][colonne] == 2:
                total = total + valeur_case(ligne, colonne)
            elif self.grille[ligne][colonne] == 1:
                total = total - valeur_case(ligne, colonne)
    return total
```

**Partie B : algorithme min-max et création de l’arbre de coups**

**Question 6.**

```text
class Noeud:
    def __init__(self, colonne):
        self.colonne = colonne
        self.score = 0
        self.suivants = []
```

**Question 7.** On part du premier fils (il existe par hypothèse) et on garde celui de plus petit score.

```text
    def colonne_score_min(self):
        mini = self.suivants[0]
        for fils in self.suivants:
            if fils.score < mini.score:
                mini = fils
        return (mini.colonne, mini.score)
```

Initialiser le minimum à 0 serait faux (tous les scores peuvent être positifs).

**Question 8.** Le code fourni fait jouer les fils par `joueur` (ligne 12) : il n’est cohérent que si `joueur` désigne le joueur qui joue les coups des fils du nœud. Avec cette lecture, l’appel récursif se fait avec l’autre joueur, `3 - joueur`, et on prend le minimum des scores des fils lorsque ce sont des coups du joueur 1, le maximum lorsque ce sont des coups du joueur 2.

```text
    def calcule_score(self, niveau, joueur, grille):
        g = grille.gagnant()
        if g == 1:
            self.score = -(100 + 10 * (niveau_max - niveau))
        elif g == 2:
            self.score = 100 + 10 * (niveau_max - niveau)
        elif niveau == niveau_max:
            self.score = grille.score()
        else:
            for colonne in range(7):
                grille2=grille.copie_grille()
                if grille2.joue(colonne, joueur):
                    nouveau_noeud = Noeud(colonne)
                    self.suivants.append(nouveau_noeud)
                    nouveau_noeud.calcule_score(niveau + 1, 3 - joueur, grille2)
            if joueur == 1:
                self.score = self.colonne_score_min()[1]
            else:
                self.score = self.colonne_score_max()[1]
```

On joue chaque coup sur une copie de la grille (pour ne pas modifier celle du nœud), on calcule récursivement le score du fils au niveau suivant, puis le joueur des fils choisit : le joueur 1 cherche le score le plus petit, le joueur 2 le plus grand. On peut écrire `2 if joueur == 1 else 1` à la place de `3 - joueur`.

!!! remarque "Attention"

    L’énoncé décrit `joueur` comme « le joueur dont le nœud représente le coup », ce qui contredit la ligne 12 et l’alternance des coups (voir la remarque du sujet). On a suivi la seule lecture cohérente avec le code fourni. Vérifié par exécution avec `niveau_max = 2` puis 4 : le joueur 1 bloque une colonne où le joueur 2 a trois pions empilés, et joue le coup gagnant quand il en a un. Si la grille est pleine avant `niveau_max` sans gagnant, le nœud n’a pas de fils et le calcul du minimum échoue : cas non traité par le sujet.

**Question 9.** Chaque nœud a jusqu’à 7 fils : explorer 42 coups demanderait de construire un arbre d’environ $7^{42} \approx 3 \times 10^{35}$ nœuds (même en tenant compte des colonnes pleines et des parties terminées, le nombre reste astronomique). Le temps de calcul et la mémoire nécessaires pour stocker cet arbre sont hors de portée de tout ordinateur : la complexité est exponentielle en `niveau_max`.

**Partie C : choix du meilleur coup à jouer**

**Question 10.** On construit l’arbre à partir d’une racine de colonne $-1$, avec `joueur` comme joueur des fils de la racine, puis on choisit le fils de score minimal (joueur 1) ou maximal (joueur 2).

```text
def choisit_coup(grille, joueur):
    racine = Noeud(-1)
    racine.calcule_score(0, joueur, grille)
    if joueur == 1:
        colonne, score = racine.colonne_score_min()
    else:
        colonne, score = racine.colonne_score_max()
    return colonne
```

<span id="sb-2026-AmeriqueNord-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Le réseau Administration est `10.42.0.80/29` : il reste $32 - 29 = 3$ bits pour la partie machine, soit $2^3 = 8$ adresses, de 10.42.0.80 (adresse du réseau) à 10.42.0.87 (adresse de diffusion). On peut donc attribuer $8 - 2 = \mathbf{6}$ adresses, de 10.42.0.81 à 10.42.0.86. Le routeur E peut recevoir par exemple l’adresse **10.42.0.81** (ou toute adresse de .81 à .86).

**Question 2.** Le réseau Salle Gaming Online `10.42.0.64/28` a 4 bits machine : il contient les 16 adresses de 10.42.0.64 à 10.42.0.79. Comme $64 \leq 70 \leq 79$, la machine 10.42.0.70 est dans le réseau **Salle Gaming Online**. (Les autres réseaux ne contiennent pas cette adresse : DMZ de .32 à .63, Administration de .80 à .87, Application de .88 à .95, Gaming VR de .96 à .127, SGBD de .128 à .135.)

**Question 3.** Un réseau /30 contient 4 adresses : la première est l’adresse du réseau, la dernière l’adresse de diffusion.

- Réseau 10.42.0.16/30 : adresses attribuables .17 et .18, donc **C : 10.42.0.17** et **F : 10.42.0.18**.

- Réseau 10.42.0.12/30 : adresses attribuables .13 et .14, donc **C : 10.42.0.13** et **D : 10.42.0.14**.

C’est cohérent avec la table de B, où C a l’adresse 10.42.0.2 sur le réseau 10.42.0.0/30 (B a .1).

**Question 4.** C est relié directement à la Salle Gaming Online, à B (passerelle 10.42.0.1), à D (10.42.0.14) et à F (10.42.0.18). On compte les sauts comme dans la table de B.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur C</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Réseau</td>
<td style="text-align: center;">Passerelle</td>
<td style="text-align: center;">Nombre de sauts</td>
</tr>
<tr>
<td style="text-align: center;">DMZ</td>
<td style="text-align: center;">10.42.0.1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">Gaming Online</td>
<td style="text-align: center;">connecté</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">Internet</td>
<td style="text-align: center;">10.42.0.1</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">Gaming VR</td>
<td style="text-align: center;">10.42.0.18</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">Administration</td>
<td style="text-align: center;">10.42.0.1</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">Application</td>
<td style="text-align: center;">10.42.0.14</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">SGBD</td>
<td style="text-align: center;">10.42.0.14</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

Pour Administration, la route par D puis E (passerelle 10.42.0.14, 2 sauts) est aussi valable. On peut ajouter les réseaux d’interconnexion directement connectés (10.42.0.0/30, 10.42.0.12/30, 10.42.0.16/30 : connecté, 0).

**Question 5.** Le coût vaut $\dfrac{10^{10}}{d}$ avec $d$ en bit/s :

- 10 Gb/s $= 10^{10}$ bit/s : coût $1$ ;

- 1 Gb/s $= 10^{9}$ bit/s : coût $10$ ;

- 100 Mb/s $= 10^{8}$ bit/s : coût $100$.

**Question 6.** Le réseau Application est relié à D. Coûts des liaisons : A–B 1, B–C 10, B–E 10, B–D 100, C–D 1, D–E 1, D–G 1, E–G 10, C–F 1. Chemins possibles depuis A :

- A, B, D : $1 + 100 = 101$ ;

- A, B, C, D : $1 + 10 + 1 = 12$ ;

- A, B, E, D : $1 + 10 + 1 = 12$ ;

- A, B, E, G, D : $1 + 10 + 10 + 1 = 22$.

OSPF retient un chemin de coût minimal : **A, B, C, D** (ou, de même coût, **A, B, E, D**).

**Question 7.** Ce sont les données d’un segment TCP qui sont contenues dans un paquet IP (encapsulation : la couche réseau IP ajoute son en-tête au segment fourni par la couche transport TCP).

**Question 8.** Une file est de type « premier entré, premier sorti » : les paquets sont retransmis dans l’ordre où ils sont arrivés, chacun attend un temps limité et l’ordre des paquets d’une même communication est conservé. Avec une pile, le dernier paquet arrivé partirait le premier : les paquets les plus anciens pourraient attendre très longtemps (voire indéfiniment si le trafic est continu), ce qui provoquerait des dépassements de délai et des retransmissions.

**Question 9.**

```text
class Routeur_DROP_TAIL:
    def __init__(self, t_max):
        self.f = cree_file()
        self.t_max = t_max
        self.t = 0
```

**Question 10.**

```text
    def recoit(self, p):
        if self.t < self.t_max:
            enfile(self.f, p)
            self.t = self.t + 1
            return True
        return False
```

**Question 11.**

```text
    def recoit(self, p):
        if self.t < self.t_min:
            enfile(self.f, p)
            self.t = self.t + 1
            return True
        elif self.t_min <= self.t < self.t_max:
            if self.tirage_au_sort():
                enfile(self.f, p)
                self.t = self.t + 1
                return True
        return False
```

Le dernier `return False` traite à la fois le rejet par tirage au sort et le cas $\mathtt{t} \geq \mathtt{t\_max}$.

<span id="sb-2026-AmeriqueNord-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une clé primaire doit identifier chaque enregistrement de façon unique. Or deux immeubles situés dans deux rues différentes peuvent avoir le même numéro (par exemple le 13 rue Turing et le 13 rue la mer) : `numero_immeuble` ne garantit pas l’unicité.

**Question 2.**

```text
SELECT id_immeuble
FROM immeuble
WHERE rue_immeuble = 'la mer'
ORDER BY id_immeuble;
```

**Question 3.**

```text
SELECT id_appart
FROM appartement
WHERE id_immeuble = 16 AND etage_appart >= 5;
```

**Question 4.** L’attribut `id_immeuble` de la table `appartement` est une clé étrangère qui référence `immeuble`. Si des appartements de l’immeuble 16 sont encore enregistrés, ils feraient référence à un immeuble qui n’existe plus : la contrainte d’intégrité référentielle serait violée (un SGBD qui contrôle les clés étrangères refuse d’ailleurs cette suppression). Il faut d’abord supprimer les appartements de cet immeuble :

```text
DELETE FROM appartement WHERE id_immeuble = 16;
DELETE FROM immeuble WHERE id_immeuble = 16;
```

**Question 5.**

```text
INSERT INTO immeuble (id_immeuble, nb_etage_immeuble,
                      numero_immeuble, rue_immeuble)
VALUES (140, 6, 13, 'Turing');
```

**Question 6.**

```text
UPDATE appartement
SET prix_appart = prix_appart * 2
WHERE id_appart = 603;
```

**Question 7.** Le prix est dans `appartement`, la rue dans `immeuble` : il faut une jointure.

```text
SELECT MAX(appartement.prix_appart)
FROM appartement
JOIN immeuble ON appartement.id_immeuble = immeuble.id_immeuble
WHERE immeuble.rue_immeuble = 'la mer';
```

**Partie B**

**Question 8.** On associe chaque élément de `L2 = [3, 1, 8, 2, 5]` à chaque élément placé après lui et strictement plus grand : `[3, 8]`, `[3, 5]`, `[1, 8]`, `[1, 2]`, `[1, 5]`, `[2, 5]`.

**Question 9.** La plus longue sous-séquence strictement croissante est `[1, 2, 5]`, de longueur 3. Aucune autre paire de la question 8 ne se prolonge, et il n’y en a pas de longueur 4 : enlever un seul élément de `L2` laisse toujours une décroissance.

**Question 10.**

```text
def est_strict_croissante(seq):
    for i in range(1, len(seq)):
        if seq[i] <= seq[i - 1]:
            return False
    return True
```

**Question 11.** Cas de base : la seule sous-séquence se terminant à l’indice 0 est `[tab[0]]`, de longueur 1. On ne peut prolonger une sous-séquence se terminant en `j` par `tab[i]` que si `tab[j] < tab[i]`.

```text
def llsc_fin(tab, i):
    if i == 0:
        return 1
    max_len = 1
    for j in range(i):
        if tab[j] < tab[i]:
            max_len = max(max_len, llsc_fin(tab, j)+1)
    return max_len
```

Vérification : `llsc_rec(L1)` renvoie 5 et `llsc_rec(L2)` renvoie 3.

**Question 12.**

```text
def llsc_dyn(tab):
    n = len(tab)
    dyn = [1] * n
    for i in range(1, n):
        for j in range(i):
            if tab[j] < tab[i]:
                dyn[i] = max(dyn[i], dyn[j] + 1)
    return max(dyn)
```

On renvoie le maximum de `dyn` et non `dyn[n - 1]`, car la plus longue sous-séquence ne se termine pas forcément au dernier élément. Vérification : 5 pour `L1`, 3 pour `L2`, et les mêmes résultats que `llsc_rec` sur des listes aléatoires.

**Question 13.** Chaque valeur `dyn[i]` n’est calculée qu’une seule fois puis réutilisée, alors que la version récursive recalcule de nombreuses fois les mêmes `llsc_fin(tab, j)`. La version dynamique a un coût quadratique ($n^2$) alors que le nombre d’appels récursifs peut croître exponentiellement avec $n$. On peut aussi accepter : pas de risque de dépassement de la pile d’appels récursifs.

## Corrigé — session 2026 — Amérique du Nord, jour 2

<span id="sb-2026-AmeriqueNord-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-AmeriqueNord-J2)

<span id="sb-2026-AmeriqueNord-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

![](figures/15fa272f7931875d.svg){ .tikz loading=lazy }

**Question 2.**

- P1 : **bloqué** (l’interface est cachée, le processus attend une action de l’utilisateur) ;

- P2 : **bloqué** (il attend une ressource, l’accès à la carte WIFI) ;

- P3 : **élu** (il s’exécute : il décode la musique et l’envoie au système).

On peut aussi accepter « prêt » pour P3 : comme il partage le processeur avec d’autres processus, il alterne entre les états élu et prêt. Pour P1, on peut aussi accepter « prêt » (application en arrière-plan qui n’attend aucune ressource particulière) si la réponse est justifiée.

**Question 3.** Un interblocage survient lorsque plusieurs processus s’attendent mutuellement : chacun détient une ressource (non partageable) et attend, pour continuer, une ressource détenue par un autre processus de ce groupe, l’attente formant un cycle. Aucun ne peut alors progresser ni libérer ses ressources.

**Question 4.** Considérons P1 et P2 et l’ordre d’exécution suivant :

1.  P1 demande MIC et l’obtient ;

2.  P2 demande CAL et l’obtient ;

3.  P1 demande CAL, détenu par P2 : P1 est bloqué ;

4.  P2 demande MIC, détenu par P1 : P2 est bloqué.

P1 attend P2 qui attend P1 : c’est un interblocage. (Autre exemple : P1 détient CAM et demande GPU, tandis que P4 détient GPU et CAL et demande CAM.)

**Question 5.** Avec plusieurs processeurs (ou cœurs), plusieurs processus peuvent s’exécuter réellement en même temps (parallélisme) et non plus seulement à tour de rôle : le travail total est effectué plus rapidement et la machine reste plus réactive.

**Question 6.** Avantage : tous les composants (processeur, mémoire, circuit graphique, modem…) sont réunis sur une seule puce, ce qui réduit l’encombrement et la consommation d’énergie et accélère les échanges entre composants. Inconvénient : aucun composant ne peut être remplacé ou amélioré séparément (une panne impose de changer toute la puce) ; on peut aussi citer la difficulté à dissiper la chaleur.

**Partie B**

**Question 7.** Avec un quantum de 2 ms ; un processus arrivé pendant un quantum est déjà dans la file quand le processus interrompu y est remis en queue :

![](figures/ad71c9dcd8a90f3b.svg){ .tikz loading=lazy }

Déroulement de la file : à 2 ms, file \[P2, P1\] ; à 4 ms, \[P1, P3, P2\] ; à 6 ms, \[P3, P2, P4, P1\] ; à 8 ms, \[P2, P4, P1, P3\] ; P2 se termine à 10 ms, P1 à 14 ms, P4 à 17 ms et P3 à 18 ms.

**Question 8.**

```text
fp = creer_file_vide()
enfiler(fp, P1)
enfiler(fp, P2)
enfiler(fp, P3)
enfiler(fp, P4)
```

**Question 9.** Si le temps restant dépasse le quantum, le processus s’exécute pendant un quantum puis est remis en queue de file ; sinon il se termine.

```text
def execute_un_processus (file_d_attente, t):
    processus = defiler(file_d_attente)
    if processus['temps'] > quantum:
        processus['temps'] = processus['temps'] - quantum
        enfiler(file_d_attente, processus)
        return t + quantum
    else:
        return t + processus['temps']
```

**Question 10.**

```text
def execute_tous_processus (file_d_attente):
    t = 0
    while not est_vide(file_d_attente):
        t = execute_un_processus(file_d_attente, t)
    return t
```

Vérification : avec la file `fp` de la question 8, la fonction renvoie 18 ($6 + 4 + 5 + 3$).

<span id="sb-2026-AmeriqueNord-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Les arguments sont donnés dans l’ordre du constructeur (nom, prénom, pays, âge, points).

```text
pegula = Joueuse("Pegula", "Jessica", "USA", 29, 6101)
```

**Question 2.**

```text
    def ajouter_victoire(self, adversaire):
        self.victoire = self.victoire + 1
        adversaire.defaite = adversaire.defaite + 1
```

**Question 3.**

```text
swiatek.ajouter_victoire(paloni)
```

**Question 4.** Dans le pire des cas (liste triée dans l’ordre décroissant), le coût du tri par insertion est quadratique : de l’ordre de $n^2$.

**Question 5.** Points WTA : swiatek 7470, gauff 6063, paloni 4843, sabalenka 10541, pegula 6101.

| Étape |          Contenu de `liste_joueuses`          |
|:-----:|:---------------------------------------------:|
|   0   | `[swiatek, gauff, paloni, sabalenka, pegula]` |
|   1   | `[gauff, swiatek, paloni, sabalenka, pegula]` |
|   2   | `[gauff, paloni, swiatek, sabalenka, pegula]` |
|   3   | `[paloni, gauff, swiatek, sabalenka, pegula]` |
|   4   | `[paloni, gauff, swiatek, pegula, sabalenka]` |
|   5   | `[paloni, gauff, pegula, swiatek, sabalenka]` |

Pour `i = 3`, sabalenka est déjà à sa place (aucun échange) ; pour `i = 4`, pegula (6101) passe devant sabalenka puis swiatek et s’arrête derrière gauff (6063).

**Question 6.** On compte les sets gagnés par chaque joueuse, on en déduit la gagnante et la perdante, puis on met à jour leurs victoires et défaites.

```text
    def resultat_match(self, score):
        self.score = score
        nb_set_joueuse1 = 0
        nb_set_joueuse2 = 0
        for (jeux1, jeux2) in score:
            if jeux1 > jeux2:
                nb_set_joueuse1 = nb_set_joueuse1 + 1
            else:
                nb_set_joueuse2 = nb_set_joueuse2 + 1
        if nb_set_joueuse1 > nb_set_joueuse2:
            self.gagnante = self.joueuse1
            self.perdante = self.joueuse2
        else:
            self.gagnante = self.joueuse2
            self.perdante = self.joueuse1
        self.gagnante.ajouter_victoire(self.perdante)
```

Vérification : pour `finale_mad_24`, la gagnante est swiatek (2 sets à 1) et la perdante sabalenka.

**Partie B**

**Question 7.** Chaque match (à partir des demi-finales) oppose les deux gagnantes de deux matchs du tour précédent : chaque nœud a donc au plus deux fils (exactement deux, ou aucun pour les quarts de finale). La finale est la racine et les quarts de finale sont les feuilles : c’est bien un arbre binaire.

**Question 8.**

```text
tournoi = Arbre(F,
                Arbre(D1, Arbre(Q1, None, None), Arbre(Q2, None, None)),
                Arbre(D2, Arbre(Q3, None, None), Arbre(Q4, None, None)))
```

**Question 9.**

```text
tournoi.gauche.racine.joueuse1 = gauff
```

**Question 10.** Un programme récursif est un programme (une fonction ou une méthode) qui s’appelle lui-même ; il comporte un ou plusieurs cas de base, sans appel récursif, qui assurent sa terminaison.

**Question 11.**

```text
    def mise_a_jour(self):
        """Met à jour les matchs de l'arbre"""
        if self.racine.joueuse1 is None:
            if self.gauche is not None:
                # mise à jour si gagnante à gauche
                if self.gauche.racine.gagnante is not None:
                    self.racine.joueuse1 = self.gauche.racine.gagnante
                else:
                    self.gauche.mise_a_jour()
        if self.racine.joueuse2 is None:
            if self.droit is not None:
                # mise à jour si gagnante à droite
                if self.droit.racine.gagnante is not None:
                    self.racine.joueuse2 = self.droit.racine.gagnante
                else:
                    self.droit.mise_a_jour()
```

Si le match du sous-arbre a une gagnante, elle monte au tour suivant ; sinon on relance la mise à jour dans ce sous-arbre. Vérifié par exécution sur le tournoi de la question 8 : un appel de `tournoi.mise_a_jour()` après les quarts de finale remplit les demi-finales, un nouvel appel après les demi-finales remplit la finale.

<span id="sb-2026-AmeriqueNord-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Bases de données**

**Question 1.** Une clé primaire doit identifier chaque coureur de façon unique. Le numéro de dossard est propre à chaque coureur (il est incrémenté automatiquement à chaque inscription, donc jamais deux fois le même), alors que le nom, le prénom ou l’année peuvent être partagés par plusieurs coureurs.

**Question 2.** La requête renvoie le nom et le prénom de tous les coureurs inscrits (aux deux épreuves), classés par ordre alphabétique croissant de leur nom.

**Question 3.**

```text
SELECT nom, prenom
FROM coureur
WHERE sexe = 'F';
```

**Question 4.**

```text
SELECT COUNT(*)
FROM coureur;
```

**Question 5.** Le numéro de dossard est attribué automatiquement ; la course de 5 km a l’identifiant 1 et le temps est initialisé à 0.

```text
INSERT INTO coureur (nom, prenom, annee, sexe, id_epreuve, temps)
VALUES ('REMY', 'Patrice', 1973, 'H', 1, 0);
```

**Question 6.**

```text
DELETE FROM coureur
WHERE num_dossard = 137;
```

**Question 7.** La distance et l’horaire sont dans la table `epreuve` : il faut une jointure.

```text
SELECT epreuve.distance, epreuve.horaire
FROM coureur
JOIN epreuve ON coureur.id_epreuve = epreuve.id_epreuve
WHERE coureur.num_dossard = 256;
```

**Question 8.**

```text
SELECT coureur.num_dossard, coureur.nom, coureur.prenom, coureur.temps
FROM coureur
JOIN epreuve ON coureur.id_epreuve = epreuve.id_epreuve
WHERE coureur.sexe = 'F' AND coureur.annee < 1986 AND epreuve.distance = 10
ORDER BY coureur.temps;
```

On peut aussi, sans jointure, remplacer la condition sur la distance par `id_epreuve = 2`.

**Partie B : Programmation Python**

**Question 9.** `dict_perf_5km[2025]` est la liste `[998, 1028, 1000, 959, 1002, 980]` ; l’élément d’indice 2 vaut **1000** (meilleur temps sénior homme en 2025).

**Question 10.**

```text
dict_perf_5km[2026] = [1004, 1016, 1000, 1140, 1023, 1024]
```

**Question 11.**

```text
def scratch(dico, annee):
    temps = dico[annee]
    meilleur = temps[0]
    for t in temps:
        if t < meilleur:
            meilleur = t
    return meilleur
```

Vérification : `scratch(dict_perf_5km, 2024)` renvoie 1000.

**Question 12.** `’SH’` est l’élément d’indice 2 de `categories` : `i_cat` reçoit la valeur **2**.

**Question 13.** Avec `’SG’`, le test de la première boucle n’est jamais vrai, donc `i_cat` n’est jamais affectée ; son utilisation dans la seconde boucle provoque l’erreur « local variable `’i_cat’` referenced before assignment ».

!!! remarque "Attention"

    Depuis Python 3.11, la même erreur (`UnboundLocalError`) s’affiche sous la forme « cannot access local variable `’i_cat’` where it is not associated with a value ».

**Question 14.**

```text
    assert cat in categories, "catégorie inconnue"
```

**Question 15.** Pour la catégorie SH, on fait la moyenne des meilleurs temps de toutes les années. Avec les années 2022 à 2025 : $(900 + 1100 + 1000 + 1000) / 4 = \mathbf{1000.0}$. Après l’ajout de 2026 (question 10), on obtient $(900 + 1100 + 1000 + 1000 + 1000) / 5 = 1000.0$ : le résultat est le même, `1000.0`.

**Question 16.** On initialise chaque record à 24 h (86 400 s), valeur supérieure à tous les temps, puis on garde le plus petit temps de chaque catégorie.

```text
def records(dico):
    rec = [24 * 3600] * 6
    for annee in dico:
        for i in range(6):
            if dico[annee][i] < rec[i]:
                rec[i] = dico[annee][i]
    return rec
```

Vérification : `records(dict_perf_5km)` renvoie `[998, 1010, 900, 959, 1002, 980]` (avec ou sans l’année 2026).

## Corrigé — session 2026 — Centres étrangers (groupe 1), jour 1

<span id="sb-2026-CentresEtrangers-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-CentresEtrangers-J1)

<span id="sb-2026-CentresEtrangers-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A : Dictionnaire et tri

**Question 1.** Points de chaque épreuve :

- 100 m : $(20 - 13{,}0) \times 10 = 70$ ;

- saut en longueur : $5{,}2 \times 20 = 104$ ;

- lancer de poids : $9{,}0 \times 10 = 90$ ;

- 1500 m : $(500 - 310{,}0) \times 1 = 190$.

Score total d’Alex : $70 + 104 + 90 + 190 = 454$ points.

**Question 2.**

```text
def nb_points(epreuve, valeur):
    points = 0
    if epreuve == '100m':
        points = (20 - valeur) * 10
    elif epreuve == 'longueur':
        points = valeur * 20
    elif epreuve == 'poids':
        points = valeur * 10
    elif epreuve == '1500m':
        points = (500 - valeur) * 1
    return points
```

**Question 3.**

```text
def score(athlete):
    total = 0
    performances = athlete['performances']
    for epreuve in performances:
        valeur = performances[epreuve]
        total += nb_points(epreuve, valeur)
    athlete['score'] = total
```

Sur la liste `l_athletes`, on obtient les scores 454 (Alex), 549 (Anna) et 555 (Rayan).

**Question 4.** On cherche l’indice du plus *grand* score parmi les éléments d’indices `i` à `n - 1` :

```text
            if l[j]['score'] > l[max_index]['score']:
```

Après `classer(l_athletes)`, l’ordre est Rayan, Anna, Alex.

**Question 5.** C’est un **tri par sélection** : à chaque tour, on sélectionne le plus grand élément de la partie non triée et on l’échange avec l’élément d’indice `i`.

**Question 6.** Pour une liste de taille $n$, le tour d’indice $i$ effectue $n - 1 - i$ comparaisons, soit au total

$$(n-1) + (n-2) + \dots + 1 + 0 = \frac{n(n-1)}{2}$$

comparaisons, quel que soit l’ordre initial de la liste. Le coût est **quadratique**, en $O(n^2)$.

### Partie B : Arbre binaire de recherche

**Question 7.**

```text
alex = Athlete('Alex', 13.0, 5.2, 9.0, 310.0)
```

On obtient alors `alex.score` égal à 454 (question 1).

**Question 8.**

```text
    def calculer_score(self):
        return ((20 - self.m100) * 10 + self.longueur * 20
                + self.poids * 10 + (500 - self.m1500) * 1)
```

On peut aussi utiliser la fonction `nb_points` de la partie A :

```text
    def calculer_score(self):
        return (nb_points('100m', self.m100)
                + nb_points('longueur', self.longueur)
                + nb_points('poids', self.poids)
                + nb_points('1500m', self.m1500))
```

**Question 9.** Martin (354) est la racine. Lena (351) va à sa gauche ; Rayan (350) va à gauche de Lena ; Yanis (355) va à droite de Martin ; Ninon (351) va à gauche de Martin puis à *droite* de Lena (score égal) ; Ana (356) va à droite de Martin puis à droite de Yanis.

![](figures/0892a4b35e10c5e8.svg){ .tikz loading=lazy }

**Question 10.**

```text
    def inserer(self, athlete):
        if athlete.score < self.valeur.score:
            if self.gauche == None:
                self.gauche = Noeud(athlete)
            else:
                self.gauche.inserer(athlete)
        else:
            if self.droite == None:
                self.droite = Noeud(athlete)
            else:
                self.droite.inserer(athlete)
```

**Question 11.** La méthode `classer` effectue un **parcours en profondeur infixe inversé** : pour chaque nœud, on explore d’abord le sous-arbre *droit*, puis on ajoute le nœud lui-même, puis on explore le sous-arbre *gauche*. Dans un arbre binaire de recherche, le sous-arbre droit contient les scores plus grands (ou égaux) et le sous-arbre gauche les scores plus petits : ce parcours (droite, racine, gauche) donne donc les athlètes par score **décroissant**. Sur l’arbre de la question 9 : Ana, Yanis, Martin, Ninon, Lena, Rayan.

**Question 12.** Par exemple :

- **Dictionnaires et tri.** Avantage : structure simple, code court et facile à écrire ; on peut retrier selon un autre critère sans rien reconstruire. Inconvénient : le tri par sélection coûte $O(n^2)$ comparaisons, et il faut retrier toute la liste à chaque ajout d’un athlète.

- **Arbre binaire de recherche (objets).** Avantage : l’insertion d’un athlète ne coûte que la hauteur de l’arbre (de l’ordre de $\log_2 n$ si l’arbre est équilibré) et le classement s’obtient directement par un parcours, en $O(n)$. Inconvénient : code plus complexe (classes, récursivité) et, si les athlètes arrivent déjà triés, l’arbre dégénère en « peigne » : l’insertion devient linéaire et le coût total redevient $O(n^2)$.

<span id="sb-2026-CentresEtrangers-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Dans la première grille : (6,2) $\to$ `C`, (3,6) $\to$ `O`, (3,5) $\to$ `D`, (2,2) $\to$ `E`. Le message déchiffré est `CODE`.

**Question 2.** Avec la clé `SECURITY1024`, l’ordre d’insertion est  
`SECURITY1024ABDFGHJKLMNOPQVWXZ356789`, d’où la grille :

![](figures/1e00787586625680.svg){ .tikz .tikz-inline loading=lazy }

`B` est en ligne 3, colonne 2 ; `A` en ligne 3, colonne 1 ; `C` en ligne 1, colonne 3. Le message `BAC` est chiffré en **(3,2) (3,1) (1,3)**.

**Question 3.** Le chiffrement de Polybe est **symétrique** car la *même* clé (le mot qui sert à construire la grille) sert à chiffrer et à déchiffrer : l’expéditeur et le destinataire doivent tous les deux la connaître et la garder secrète.

**Question 4.** On ajoute à `’AXU7’` les caractères de l’alphabet qui n’y figurent pas encore, dans l’ordre :

```text
'AXU7BCDEFGHIJKLMNOPQRSTVWYZ012345689'
```

**Question 5.**

```text
def grille_vide(n):
    grille = []
    for i in range(n):
        ligne = []
        for j in range(n):
            ligne.append('')
        grille.append(ligne)
    return grille
```

On peut aussi écrire, par compréhension :

```text
def grille_vide(n):
    return [['' for j in range(n)] for i in range(n)]
```

**Question 6.**

```text
    for i in range(6):
        for j in range(6):
            grille[i][j] = ordre_insertion[indice]
```

**Question 7.** Les numéros de ligne et de colonne commencent à 1 dans le chiffrement, mais les indices commencent à 0 en Python :

```text
        resultat = resultat + grille[t[0] - 1][t[1] - 1]
```

On vérifie que `dechiffrer(’2048ALGORITHMES’, [(4,4),(3,3),(2,4)])` renvoie bien `’NSI’`.

**Question 8.**

```text
def generer_dico(cle):
    grille = generer_grille(cle)
    dico = {}
    for i in range(6):
        for j in range(6):
            dico[grille[i][j]] = (i + 1, j + 1)
    return dico
```

Avec la clé `2048ALGORITHMES`, le dictionnaire commence bien par `{’2’: (1, 1), ’0’: (1, 2), ’4’: (1, 3), ’8’: (1, 4), ’A’: (1, 5), ...}`.

**Question 9.**

```text
def chiffrer(cle, message):
    dico = generer_dico(cle)
    resultat = []
    for caractere in message:
        resultat.append(dico[caractere])
    return resultat
```

Par exemple :

```text
>>> chiffrer('2048ALGORITHMES', 'NSI')
[(4, 4), (3, 3), (2, 4)]
>>> chiffrer('SECURITY1024', 'BAC')
[(3, 2), (3, 1), (1, 3)]
```

**Question 10.**

- Dans un chiffrement **symétrique**, une seule clé, secrète et partagée par les deux interlocuteurs, sert à la fois à chiffrer et à déchiffrer. Il faut donc pouvoir se transmettre cette clé de façon sûre avant de communiquer.

- Dans un chiffrement **asymétrique**, chaque personne possède une paire de clés : une clé *publique*, que tout le monde peut connaître et qui sert à chiffrer, et une clé *privée*, gardée secrète, qui seule permet de déchiffrer ce qui a été chiffré avec la clé publique.

Ici, Bob peut envoyer sa clé publique à Alice ; Alice chiffre la clé du jour avec cette clé publique et seul Bob, avec sa clé privée, peut la déchiffrer. Les messages eux-mêmes sont ensuite chiffrés avec Polybe (symétrique, plus rapide).

<span id="sb-2026-CentresEtrangers-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A : La classe **`Demineur`**

**Question 1.**

```text
        assert 0.1 <= pourcentage_mines <= 0.3, \
               'Le pourcentage de mines doit être compris entre 10% et 30%.'
```

(On peut aussi écrire `pourcentage_mines >= 0.1 and pourcentage_mines <= 0.3`.)

**Question 2.** Les attributs de l’objet sont désignés par `self` :

```text
        self.hauteur = hauteur
        self.largeur = largeur
        self.pourcentage_mines = pourcentage_mines
```

**Question 3.** Grille de 16 lignes sur 16 colonnes, avec environ 15,6 % de mines :

```text
demineur_intermediaire = Demineur(16, 16, 0.156)
```

On a bien $16 \times 16 \times 0{,}156 = 39{,}936$, d’où 40 mines placées.

### Partie B : Création de la grille du démineur

**Question 4.** La grille a `hauteur` lignes, chacune de `largeur` cases :

```text
    def grille_demineur_vide(self):
        return [[0 for _ in range(self.largeur)] for _ in range(self.hauteur)]
```

**Question 5.**

```text
            colonne = randint(0, self.largeur - 1)
            if self.grille_demineur[ligne][colonne] == 0:
                self.grille_demineur[ligne][colonne] = -1
                compteur_mines = compteur_mines + 1
```

Si la case tirée contient déjà une mine, on ne fait rien et on tire une autre case au tour suivant.

**Question 6.** On parcourt la liste des voisines renvoyée par `voisines` et on compte celles qui contiennent `-1` :

```text
    def nombre_voisines_avec_mines(self, coordonnees_case):
        nombre = 0
        for case in self.voisines(coordonnees_case):
            ligne, colonne = case
            if self.grille_demineur[ligne][colonne] == -1:
                nombre = nombre + 1
        return nombre
```

**Question 7.** On place d’abord les mines, puis on remplit chaque case sans mine avec le nombre de ses voisines minées :

```text
    def generer_demineur(self):
        self.placer_mines()
        for ligne in range(self.hauteur):
            for colonne in range(self.largeur):
                if self.grille_demineur[ligne][colonne] != -1:
                    self.grille_demineur[ligne][colonne] = \
                        self.nombre_voisines_avec_mines((ligne, colonne))
```

!!! remarque "Attention"

    L’exemple de l’énoncé n’est pas tout à fait exact : il faut lire `Demineur(6, 6, 0.278)` (avec une majuscule), et la case (0, 2) doit contenir **3** et non 2, car ses voisines (0, 1), (1, 1) et (1, 3) sont des mines (vérifié en exécutant la méthode sur les mines de la figure 2 : c’est la seule case différente). De plus, $6 \times 6 \times 0{,}278 = 10{,}008$ ferait placer 11 mines et non 10. Enfin, l’énoncé ne dit pas où `placer_mines` est appelée : si elle est déjà appelée dans le constructeur, il faut supprimer la ligne `self.placer_mines()` ci-dessus.

### Partie C : L’interface utilisateur du jeu du démineur

**Question 8.** Si la case choisie est une mine, toutes les cases sont dévoilées (partie perdue). Sinon, on rend la case visible et, si elle contient 0 (aucune mine voisine), on dévoile récursivement ses voisines non minées. Le test « case déjà visible » arrête la récursivité (une case n’est jamais traitée deux fois).

```text
    def visibilite(self, coordonnees_case):
        ligne, colonne = coordonnees_case
        if self.grille_demineur[ligne][colonne] == -1:
            for i in range(self.hauteur):
                for j in range(self.largeur):
                    self.grille_visibilite[i][j] = True
        elif not self.grille_visibilite[ligne][colonne]:
            self.grille_visibilite[ligne][colonne] = True
            if self.grille_demineur[ligne][colonne] == 0:
                for case in self.voisines(coordonnees_case):
                    l, c = case
                    if self.grille_demineur[l][c] != -1:
                        self.visibilite(case)
```

Appliquée à la grille des données de la figure 3 avec la case (0, 3), cette méthode donne exactement la grille de visibilité « mise à jour » de la figure 4.

!!! remarque "Attention"

    La grille des données de la figure 3 est incohérente (la case (1, 3) devrait valoir 1 à cause de la mine (2, 4)). Avec une grille correcte, le choix de (0, 3) ne dévoilerait que les colonnes 1 à 5 des lignes 0 et 1. La méthode proposée convient dans les deux cas.

### Partie D : Jouer en ligne au démineur

**Question 9.** La table `Meilleur_score` a deux clés étrangères :

- `joueur`, qui fait référence à la clé primaire `id_joueur` de la table `Joueur` ;

- `niveau`, qui fait référence à la clé primaire `niveau` de la table `Demineur`.

(La clé primaire de `Meilleur_score` est le couple (`joueur`, `niveau`) : un seul meilleur score par joueur et par niveau.)

**Question 10.** Ce sont les meilleurs scores du joueur 2 (Raptor) :

```text
SELECT niveau, score FROM Meilleur_score WHERE joueur = 2;
```

On peut aussi passer par le pseudo :

```text
SELECT niveau, score FROM Meilleur_score
JOIN Joueur ON Joueur.id_joueur = Meilleur_score.joueur
WHERE pseudo = 'Raptor';
```

**Question 11.**

```text
UPDATE Joueur SET mot_de_passe = 'cGhhxDE4' WHERE pseudo = 'Kirna';
```

(ou `WHERE id_joueur = 4`).

**Question 12.** Deux joueurs ont un score au niveau expert supérieur à 1000 : Raptor (temps 366) et Kirna (temps 400). Seul Raptor a un temps strictement inférieur à 400. Résultat :

| `pseudo` |
|:--------:|
|  Raptor  |

**Question 13.** L’attribut `niveau` est la clé primaire de `Demineur` et il est référencé par la clé étrangère `niveau` de `Meilleur_score`, où la valeur `’facile’` apparaît (joueur 1). On ne peut donc ni modifier directement `’facile’` dans `Demineur` (la ligne de `Meilleur_score` ferait référence à un niveau qui n’existe plus), ni modifier d’abord `Meilleur_score` (le niveau `’débutant’` n’existe pas encore). On procède en trois étapes :

```text
INSERT INTO Demineur VALUES ('débutant', '8x8', 15.6);
UPDATE Meilleur_score SET niveau = 'débutant' WHERE niveau = 'facile';
DELETE FROM Demineur WHERE niveau = 'facile';
```

Si le SGBD ne vérifie pas les clés étrangères, les deux mises à jour suivantes suffisent :

```text
UPDATE Demineur SET niveau = 'débutant' WHERE niveau = 'facile';
UPDATE Meilleur_score SET niveau = 'débutant' WHERE niveau = 'facile';
```

## Corrigé — session 2026 — Centres étrangers (groupe 1), jour 2

<span id="sb-2026-CentresEtrangers-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-CentresEtrangers-J2)

<span id="sb-2026-CentresEtrangers-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

**Question 1.** Chaque classe est dans un module qui porte son nom en minuscules :

```text
from donnees import vehicules, energie
from chauffeur import Chauffeur
from taxi import Taxi
from client import Client
from course import Course
```

(On accepte aussi `from donnees import *`, etc.)

**Question 2.** Le nom est le premier paramètre, le prénom le deuxième ; le numéro neph est une chaîne de caractères :

```text
john = Chauffeur('Doe', 'John', '140159320012')
```

**Question 3.**

```text
taxi_john = Taxi('HG-818-AV', 'standard', 'électrique', False)
taxi_john.choix_chauffeur(john)
```

(`False` car le véhicule n’est pas adapté aux personnes à mobilité réduite ; on peut aussi écrire `energie[1]` au lieu de `’électrique’`.)

**Question 4.** Le constructeur de `Course` reçoit le taxi en deuxième paramètre ; on place au début de `__init__(self, client, taxi, depart, destination)` :

```text
        assert taxi.est_libre(), "Le taxi n'est pas libre."
```

**Question 5.** Dans le constructeur de `Course`, après l’initialisation des attributs :

```text
        self.taxi.modifier_libre(False)
```

**Question 6.** Jeanne Doe est accompagnée de ses deux enfants, donc `nb_personne` vaut 2 :

```text
jeanne = Client('Doe', 'Jeanne', '6 rue des ordinateurs, Paris, France', 2)
course_jeanne = Course(jeanne, taxi_john,
                       '6 rue des ordinateurs, Paris, France',
                       '211 avenue Jean Jaurès, Paris, France')
```

Après cette instruction, `taxi_john.est_libre()` renvoie `False`, et une deuxième course avec ce taxi déclencherait une `AssertionError`.

**Question 7.** La soustraction de deux dates donne une durée ; `total_seconds()` la convertit en secondes, qu’on divise par 60 :

```text
    def temps(self):
        duree = self.date_arrivee - self.date_depart
        return duree.total_seconds() / 60
```

Par exemple, pour un départ à 9 h 12 et une arrivée à 9 h 31 le même jour, on obtient `19.0`.

**Question 8.**

```text
def tarif(self):
    type_vehicule = self.taxi.type_vehicule
    donnees_tarifaire = vehicules[type_vehicule]
    prise_en_charge = donnees_tarifaire['prise_en_charge']
    tarif_h = donnees_tarifaire['tarif_horaire']
    prix_km = donnees_tarifaire['prix_km']
    tarif = prise_en_charge
    tarif = tarif + prix_km*self.distance()
    tarif = tarif + tarif_h*self.temps()/60
    return tarif
```

Pour la course de Jeanne Doe (9,1 km en 19 minutes, véhicule standard), on retrouve bien $3 + 1{,}10 \times 9{,}1 + 38 \times 19/60 \approx 25{,}04$ euros.

### Partie B

**Question 9.**

- **Chiffrement symétrique** : une seule clé, secrète, partagée par l’expéditeur et le destinataire, sert à la fois à chiffrer et à déchiffrer.

- **Chiffrement asymétrique** : chaque interlocuteur possède une paire de clés, une clé *publique* diffusée à tous et une clé *privée* gardée secrète. Un message chiffré avec la clé publique du destinataire ne peut être déchiffré qu’avec sa clé privée.

**Question 10.** La clé de session circule *en clair* sur le réseau : une personne qui intercepte la communication (attaque de l’homme du milieu, simple écoute du réseau) récupère la clé et peut ensuite déchiffrer tous les messages, voire en fabriquer de faux. Le chiffrement des messages ne protège plus rien.

**Question 11.** On utilise un **chiffrement hybride** :

1.  le chauffeur (son application) possède une paire de clés asymétriques et transmet sa clé *publique* à la centrale (la clé publique peut circuler en clair ; on peut la faire authentifier par un certificat) ;

2.  la centrale génère aléatoirement la clé de session symétrique ;

3.  la centrale chiffre la clé de session avec la clé publique du chauffeur et envoie le résultat ;

4.  le chauffeur déchiffre ce message avec sa clé *privée* : il est le seul à pouvoir obtenir la clé de session ;

5.  la suite des échanges est chiffrée avec la clé de session (chiffrement symétrique, rapide).

Le chiffrement asymétrique, plus lent, ne sert qu’à transmettre la petite clé de session ; c’est le principe utilisé par HTTPS (TLS).

<span id="sb-2026-CentresEtrangers-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

**Question 1.**

```text
SELECT modele FROM ordinateur WHERE etat = 'Réparation';
```

Sur l’extrait, on obtient : Commodore 64 et Apple IIe.

**Question 2.**

```text
INSERT INTO ordinateur VALUES (22, 'Thomson', 'MO5', 'Panne');
```

ou, en nommant les attributs :

```text
INSERT INTO ordinateur (id_ordi, marque, modele, etat)
VALUES (22, 'Thomson', 'MO5', 'Panne');
```

**Question 3.**

```text
UPDATE ordinateur SET etat = 'Fonctionnel' WHERE id_ordi = 9;
```

**Question 4.** Les ordinateurs Commodore fonctionnels sont l’Amiga 500 (8) et le Vic 20 (10) ; le Commodore 64 est en réparation. La requête renvoie **2**.

### Partie B

**Question 5.** (clé primaire soulignée, clé étrangère précédée de #)

- `jeu (``id_jeu``:INT, titre:TEXT, genre:TEXT, etat:TEXT, #id_plat:INT)`

- `plateforme (``id_plat``:INT, nom:TEXT, bits:INT)`

Dans `jeu`, l’attribut `#id_plat` fait référence à `id_plat` de la relation `plateforme`.

**Question 6.** Le nom de la plateforme est dans la relation `plateforme` : on fait une jointure.

```text
SELECT jeu.titre
FROM jeu
JOIN plateforme ON jeu.id_plat = plateforme.id_plat
WHERE plateforme.nom = 'Oric';
```

(Sur l’extrait donné, aucune plateforme ne s’appelle Oric : la requête ne renvoie rien, mais elle fonctionne sur la base complète.)

**Question 7.** Le jeu et l’ordinateur sont reliés par leur plateforme commune (`id_plat`) :

```text
SELECT DISTINCT jeu.titre
FROM jeu
JOIN ordinateur ON jeu.id_plat = ordinateur.id_plat
WHERE ordinateur.modele = 'Amstrad 6128';
```

`DISTINCT` évite d’obtenir plusieurs fois le même titre si Ada possède plusieurs Amstrad 6128. On accepte aussi la condition `WHERE ordinateur.marque = ’Amstrad’ AND ordinateur.modele = ’6128’`, selon la façon dont le modèle est enregistré (l’extrait contient « Commodore 64 » mais aussi « 1040 ST »).

### Partie C

**Question 8.** La commande `ping` suivie de l’adresse IP de l’ordinateur de Grace :

```text
ping 192.168.208.11
```

**Question 9.** $240 = 128 + 64 + 32 + 16$, donc $240 = (1111\,0000)_2$.

Le masque 255.255.255.240 comporte $8 + 8 + 8 + 4 = 28$ bits à 1 (notation /28). Il reste $32 - 28 = 4$ bits pour numéroter les machines, soit $2^4 = 16$ adresses. Deux sont réservées : l’adresse du réseau (192.168.208.0, car $11 \text{ ET } 240 = 0$) et l’adresse de diffusion (192.168.208.15). Il reste donc 14 adresses pour les machines, de 192.168.208.1 à 192.168.208.14.

Alan et Grace en utilisent déjà deux : on peut encore ajouter $14 - 2 =$ **12 machines**.

!!! remarque "Attention"

    L’énoncé ne précise pas s’il faut compter l’interface du routeur R8 reliée au switch (passerelle du réseau local), qui utilise aussi une adresse du réseau. Si on la compte, on peut ajouter $14 - 3 = 11$ machines. Les deux réponses sont acceptables si elles sont justifiées.

**Question 10.** Les voisins directs de R8 sont R4, R5 et R7 (1 saut). R2 est voisin de R4 et de R5 (2 sauts) ; R3 est voisin de R2 (3 sauts) ; R1 est voisin de R6, lui-même à 2 sauts (3 sauts).

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Routeur R8</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Routeur suivant</td>
<td style="text-align: center;">nombre de sauts</td>
</tr>
<tr>
<td style="text-align: center;">R1</td>
<td style="text-align: center;">R5 (ou R7)</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R2</td>
<td style="text-align: center;">R5 (ou R4)</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">R3</td>
<td style="text-align: center;">R5 (ou R4)</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">R4</td>
<td style="text-align: center;">1</td>
</tr>
</tbody>
</table>

Pour R1, R2 et R3, deux routeurs suivants donnent le même nombre minimal de sauts : l’un ou l’autre est accepté (par exemple R8 $\to$ R7 $\to$ R6 $\to$ R1 ou R8 $\to$ R5 $\to$ R6 $\to$ R1).

**Question 11.** L’ordinateur d’Ada est relié au routeur R6. Un chemin possible (3 routeurs, nombre minimal de sauts) :

$$\text{Alan} \to \text{Switch} \to \text{R8} \to \text{R7} \to \text{R6} \to \text{Ada}$$

(ou Alan $\to$ Switch $\to$ R8 $\to$ R5 $\to$ R6 $\to$ Ada).

**Question 12.** Coûts : F = 1, FE = 10, E = 100. En appliquant l’algorithme de Dijkstra depuis R8, le chemin de coût minimal vers R3 est :

$$\text{R8} \xrightarrow{\text{FE}: 10} \text{R5} \xrightarrow{\text{F}: 1} \text{R6}
\xrightarrow{\text{FE}: 10} \text{R1} \xrightarrow{\text{FE}: 10} \text{R3}
\qquad \text{coût } 10 + 1 + 10 + 10 = \textbf{31}.$$

C’est l’unique chemin de coût minimal : les autres sont plus chers, par exemple R8 $\to$ R5 $\to$ R2 $\to$ R6 $\to$ R1 $\to$ R3 (coût 32) ou R8 $\to$ R5 $\to$ R2 $\to$ R3 (coût $10 + 1 + 100 = 111$, à cause de la liaison Ethernet R2–R3).

<span id="sb-2026-CentresEtrangers-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

### Partie A

**Question 1.** John **von Neumann** (architecture de von Neumann, 1945).

**Question 2.**

- 1\) Mémoire RAM ;

- 2\) Processeur ;

- 3\) Unité de contrôle ;

- 4\) Unité arithmétique et logique (c’est elle qui contient l’accumulateur).

**Question 3.** Une mémoire *volatile* perd son contenu lorsqu’elle n’est plus alimentée en électricité : à l’extinction de l’ordinateur, les données de la RAM sont effacées (contrairement à un disque dur ou à un SSD).

**Question 4.** De la plus rapide à la plus lente : registre, mémoire cache, mémoire vive, disque dur.

**Question 5.**

```text
sub r2, r5, r4
```

**Question 6.** L’instruction place dans le registre `r1` la valeur du registre `r2` augmentée de 0 : elle **copie** le contenu de `r2` dans `r1` (`r2` n’est pas modifié).

!!! remarque "Attention"

    Telle qu’elle est écrite, l’instruction n’est pas valide dans le modèle de l’énoncé : `add` attend trois registres et `0` n’est pas un registre. On la lit comme `addi r1, r2, 0`, ce qui donne la réponse ci-dessus.

**Question 7.** On sauvegarde `r1` dans `r3`, on copie `r2` dans `r1`, puis l’ancienne valeur de `r1` (dans `r3`) dans `r2` :

```text
addi r3, r1, 0
addi r1, r2, 0
addi r2, r3, 0
```

**Question 8.** D’après le circuit, $S = (E1 \oplus E2) \oplus Re$ et $Rs = \big((E1 \oplus E2) \text{ ET } Re\big) \text{ OU } (E1 \text{ ET } E2)$ (où $\oplus$ désigne le XOR).

- ligne $(0, 0, 1)$ : $E1 \oplus E2 = 0$, donc $S = 0 \oplus 1 = 1$ et $Rs = (0 \text{ ET } 1) \text{ OU } (0 \text{ ET } 0) = 0$ : **A = 0**, **B = 1** ;

- ligne $(1, 0, 1)$ : $E1 \oplus E2 = 1$, donc $Rs = (1 \text{ ET } 1) \text{ OU } 0 = 1$ : **C = 1** ;

- ligne $(1, 1, 1)$ : $E1 \oplus E2 = 0$, donc $S = 0 \oplus 1 = 1$ : **D = 1**.

**Question 9.** Dans chaque ligne, le nombre binaire à deux chiffres $(Rs\,S)_2$ est égal à $E1 + E2 + Re$ (par exemple $1 + 1 + 1 = 3 = (11)_2$). Le circuit est un **additionneur complet** sur un bit : il additionne les bits $E1$ et $E2$ et la retenue entrante $Re$ ; $S$ est le bit de somme et $Rs$ la retenue sortante (que l’on transmet à l’additionneur du bit suivant).

### Partie B

**Question 10.** Une file correspond à **FIFO** (*First In, First Out* : premier entré, premier sorti).

**Question 11.** `[None, None, None, None, None]` (et `debut` = `fin` = 0).

**Question 12.** État de départ : `contenu` = `[4, 6, 9, None, None]`, `debut` = 0, `fin` = 3.

| Opération       |        `contenu`        | `debut` | `fin` | Élément renvoyé |
|:----------------|:-----------------------:|:-------:|:-----:|:---------------:|
| a\) retrait     | `[4, 6, 9, None, None]` |    1    |   3   |        4        |
| b\) ajout de 10 |  `[4, 6, 9, 10, None]`  |    1    |   4   |        –        |
| c\) retrait     |  `[4, 6, 9, 10, None]`  |    2    |   4   |        6        |
| d\) retrait     |  `[4, 6, 9, 10, None]`  |    3    |   4   |        9        |
| e\) ajout de 3  |   `[4, 6, 9, 10, 3]`    |    3    |   0   |        –        |
| f\) retrait     |   `[4, 6, 9, 10, 3]`    |    4    |   0   |       10        |
| g\) retrait     |   `[4, 6, 9, 10, 3]`    |    0    |   0   |        3        |

À l’étape e), `fin` passe de 4 à 5 = capacité, donc revient à 0 ; de même pour `debut` à l’étape g). À la fin, `debut` = `fin` : la file est vide.

**Question 13.** Suivi des indices : après les trois ajouts, `fin` = 3 ; le retrait fait passer `debut` à 1 ; `’n’` est écrit à l’indice 3 et `’f’` à l’indice 4 (`fin` revient à 0) ; le retrait fait passer `debut` à 2 ; `’o’` est écrit à l’indice 0 (à la place de `’n’`). On obtient :

```text
['o', 's', 'i', 'n', 'f']
```

**Question 14.** D’après l’énoncé, les indices de début et de fin ne sont égaux que lorsque la file est vide :

```text
    def est_vide(self):
        return self.debut == self.fin
```

**Question 15.**

```text
    def retirer_element(self):
        element = self.contenu[self.debut]
        self.debut = self.debut + 1
        if self.debut == self.capacite:
            self.debut = 0
        return element
```

Testée sur la suite d’opérations de la figure 4, cette méthode redonne exactement les états représentés.

## Corrigé — session 2026 — Asie, jour 1

<span id="sb-2026-Asie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Asie-J1)

<span id="sb-2026-Asie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** On insère un enregistrement dans la table `choregraphie` (attributs dans l’ordre `nomchore`, `annee`, `choregraphe`) :

```text
INSERT INTO choregraphie VALUES ('Tout autour', 2015, 9);
```

**Question 2.**

```text
SELECT COUNT(*) FROM choregraphie WHERE annee = 1983;
```

**Question 3.** Cette requête affiche, pour chaque chorégraphie, son nom (`nomchore`) et le nom du chorégraphe qui l’a créée (la jointure associe la clé étrangère `choregraphe` à l’identifiant `id` de la table `personne`).

**Question 4.** Il faut passer par la table `participe`, qui relie les personnes aux spectacles :

```text
SELECT DISTINCT personne.nom
FROM personne
JOIN participe ON personne.id = participe.idpersonne
JOIN spectacle ON spectacle.id = participe.idspectacle
WHERE spectacle.titre = 'Tout autour';
```

`DISTINCT` évite d’afficher plusieurs fois un danseur qui a dansé plusieurs chorégraphies dans ce spectacle.

**Question 5.** L’attribut `idspectacle` de la table `participe` est une clé étrangère qui référence `spectacle.id`. Supprimer directement le spectacle violerait la contrainte d’intégrité référentielle (le SGBD refuse la suppression). Il faut donc d’abord supprimer de la table `participe` toutes les lignes dont `idspectacle` est l’identifiant de ce spectacle, puis supprimer le spectacle de la table `spectacle`.

**Partie B**

**Question 6.**

```text
n = 0
for clef in dmateriel:
    n += dmateriel[clef]['nb']
```

**Question 7.**

```text
def tab_clefs_tab_volumes(dmatos):
    tab_clefs = []
    tab_volumes = []
    for clef, dico in dmatos.items():
        tab_clefs.append(clef)
        tab_volumes.append(dico['volume'])
    return tab_clefs, tab_volumes
```

**Question 8.** Il s’agit d’un algorithme glouton : à chaque étape, on fait le choix qui paraît le meilleur sur le moment (l’objet le plus volumineux qui rentre encore), sans jamais revenir sur ce choix.

**Question 9.** Par exemple le tri par insertion (ou le tri par sélection) : son coût est quadratique, en $O(n^2)$ dans le pire des cas.  
On peut aussi accepter : le tri fusion, de coût en $O(n \log n)$.

**Question 10.** On parcourt les clés de la plus volumineuse (fin de la liste triée) à la moins volumineuse :

```text
def remplissage(dmatos, vmax):
    vol = 0
    clefs_triees = clefs_triees_selon_volume(dmatos)
    i = len(clefs_triees)-1
    elements = []
    while i >= 0 and vol < vmax:
        clef = clefs_triees[i]
        if dmatos[clef]['nb'] == 0:
            i -= 1
        elif vol + dmatos[clef]['volume'] <= vmax:
            vol += dmatos[clef]['volume']
            elements.append(clef)
            dmatos[clef]['nb'] -= 1
        else:
            i -= 1
    return elements
```

Dans le dernier cas, l’élément ne rentre plus : on passe au matériel moins volumineux. Avec `remplissage(dmateriel, 160)`, on obtient bien trois chaises ($150$), un chapeau B ($157$) puis un chapeau A ($160$).

**Question 11.** Chaque appel à `remplissage` remplit une voiture et retire son chargement de `dmatos` ; on recommence tant que le chargement obtenu n’est pas vide.

```text
def nb_voitures(dmatos, vmax):
    nb = 0
    chargement = remplissage(dmatos, vmax)
    while chargement != []:
        nb = nb + 1
        chargement = remplissage(dmatos, vmax)
    return nb
```

Avec l’exemple, `nb_voitures(dmateriel, 160)` renvoie 14 (volume total $2\,046$).

<span id="sb-2026-Asie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** $somme = 1 \times 0{,}7 + 3 \times (-0{,}2) + 0{,}1 = 0{,}7 - 0{,}6 + 0{,}1 = 0{,}2$. Comme $0{,}2 \geq 0$, la sortie du perceptron vaut $1$.

**Question 2.** Méthode : par exemple `get_biais` (on peut aussi citer `set_biais`, `get_poids`, `set_poids` ou `__init__`).  
Attribut : `biais` (ou `poids`).

**Question 3.**

```text
detecteur = DetecteurSpam(2)
detecteur.set_poids([0.7, -0.2])
detecteur.set_biais(0.1)
```

**Question 4.** L’assertion vérifie que la nouvelle liste de poids contient autant de poids que le détecteur a d’entrées. Si ce n’est pas le cas, le programme s’arrête avec une erreur (`AssertionError`) au lieu d’enregistrer des poids incohérents qui fausseraient ensuite les calculs de prédiction.

**Question 5.**

```text
    def fonction_activation(self, valeur):
        if valeur >= 0:
            return 1
        else:
            return 0
```

**Question 6.**

```text
    def prediction(self, entrees):
        somme = 0
        for i in range(len(entrees)):
            somme += entrees[i] * self.poids[i]
        somme += self.biais
        sortie = self.fonction_activation(somme)
        return sortie
```

Avec l’exemple de l’énoncé : $0{,}1\times0{,}5 + 0{,}3\times(-0{,}1) + 0{,}2\times0{,}2 + 0{,}2 = 0{,}26 \geq 0$, la méthode renvoie bien 1.

**Question 7.** La boucle effectue $n$ tours, chacun en temps constant : le coût est linéaire, en $O(n)$.

**Question 8.** `echantillon[1]` vaut `[0.2, 0.1]` et `echantillon[2][1]` vaut `0.8`.

**Question 9.**

```text
    def entrainement(self, echantillon, cibles, taux=0.1):
        nb_erreurs = 0
        for i in range(len(echantillon)):
            entrees = echantillon[i]
            cible = cibles[i]
            # calcul de la prédiction
            predict = self.prediction(entrees)
            if predict != cible:
                # prédiction incorrecte
                nb_erreurs += 1
                erreur = cible - predict
                for j in range(len(self.poids)):
                    self.poids[j] += taux * erreur * entrees[j]
                self.biais += taux * erreur
        return nb_erreurs
```

**Question 10.** Chaque appel à `entrainement` réalise une époque ; on s’arrête dès qu’une époque se déroule sans erreur, ou après 1000 époques.

```text
emails = [[0, 0], [0, 1], [1, 0], [1, 1]]
spams = [0, 0, 0, 1]
detecteur = DetecteurSpam(2)
resultat = -1
epoque = 1
while epoque <= 1000 and resultat == -1:
    nb_erreurs = detecteur.entrainement(emails, spams)
    if nb_erreurs == 0:
        resultat = epoque
    epoque = epoque + 1
print(resultat)
```

Ce programme affiche 4 : les trois premières époques comportent des erreurs (2, 3 puis 3), la quatrième n’en comporte plus (poids finaux $[0{,}2 ; 0{,}1]$, biais $-0{,}2$).  
On peut aussi accepter d’afficher 3 (nombre d’époques ayant modifié les poids), si la convention est expliquée.

<span id="sb-2026-Asie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le suffixe est 24 : les 24 premiers bits, c’est-à-dire les trois premiers octets, forment la partie fixe. Toutes les machines de ce réseau ont une adresse de la forme `192.168.20.x` : la partie fixe est `192.168.20`.

**Question 2.** Avec un suffixe 30, il reste $32 - 30 = 2$ bits pour la partie machine, soit $2^2 = 4$ adresses, dont 2 réservées (adresse du réseau et adresse de diffusion). On peut donc brancher au maximum 2 machines.

**Question 3.** R2 est directement relié aux deux réseaux `172.24.0.0/30` (interface `172.24.0.2`) et `172.24.1.0/30` (interface `172.24.1.2`) ; il atteint chaque réseau local en passant par un routeur.

<table>
<thead>
<tr>
<th colspan="4" style="text-align: left;">Table de routage de R2</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Destination</td>
<td style="text-align: center;">Interface</td>
<td style="text-align: center;">Passerelle</td>
<td style="text-align: center;">Distance</td>
</tr>
<tr>
<td style="text-align: center;">172.24.0.0/30</td>
<td style="text-align: center;">172.24.0.2</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">172.24.1.0/30</td>
<td style="text-align: center;">172.24.1.2</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">192.168.20.0/24</td>
<td style="text-align: center;">172.24.0.2</td>
<td style="text-align: center;">172.24.0.1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">192.168.40.0/24</td>
<td style="text-align: center;">172.24.1.2</td>
<td style="text-align: center;">172.24.1.1</td>
<td style="text-align: center;">1</td>
</tr>
</tbody>
</table>

**Partie B**

**Question 4.** 30 bits à 1 puis 2 bits à 0 : `11111111.11111111.11111111.11111100`, soit le tuple `(255, 255, 255, 252)`.

**Question 5.** En binaire, $255 = 11111111$ : tous ses bits valent 1. Comme $1 \text{ ET } b = b$ pour tout bit $b$, chaque bit de `255 & A` est égal au bit correspondant de `A` (qui s’écrit sur 8 bits puisque $0 \leq A \leq 255$). Donc `255 & A` vaut `A`.

**Question 6.** On applique le masque octet par octet.

- Premier et deuxième octets : masque 255, donc on garde 172 et 20 pour les deux adresses.

- Troisième octet : masque $252 = 11111100$ ; $189 = 10111101$ donne $10111100 = 188$, et $191 = 10111111$ donne aussi $10111100 = 188$.

- Quatrième octet : masque 0, donc on obtient 0 pour les deux adresses.

Les deux adresses ont la même partie fixe `(172, 20, 188, 0)` : elles sont dans le même réseau.

**Question 7.**

```text
def meme_reseau(adresse1, adresse2, masque):
    for i in range(4):
        octet1 = adresse1[i] & masque[i]
        octet2 = adresse2[i] & masque[i]
        if octet1 != octet2:
            return False
    return True
```

**Partie C**

**Question 8.**

```text
    def diffuser(self):
        while not self.file.est_vide():
            paquet = self.file.defiler()
            orig, donnees = paquet
            for m in self.machines:
                if m != orig:
                    self.machines[m].enfiler(paquet)
```

**Question 9.** Les vecteurs arrivent par l’interface 1, de la passerelle `(172, 64, 0, 2)` ; chaque route reçue a pour distance $d + 1$.

- `(192, 168, 72, 0)` est un réseau inconnu : il est ajouté avec la distance $0 + 1 = 1$.

- `(172, 62, 0, 0)` : la nouvelle distance $0 + 1 = 1$ est plus courte que 2 : la route est remplacée.

- `(172, 64, 0, 0)` ($1$ contre $0$), `(172, 60, 0, 0)` ($2$ contre $1$) et `(192, 168, 47, 0)` ($2$ contre $2$) : pas d’amélioration, rien ne change.

```text
{(172, 64, 0, 0): (1, None, 0),
 (172, 60, 0, 0): (0, (172, 58, 0, 2), 1),
 (192, 168, 47, 0): (0, (172, 58, 0, 2), 2),
 (172, 62, 0, 0): (1, (172, 64, 0, 2), 1),
 (192, 168, 72, 0): (1, (172, 64, 0, 2), 1)}
```

Remarque : la table donnée dans l’énoncé est incomplète (il y manque le réseau local de l’interface 0, à distance 0) ; cela ne change rien à la réponse.

**Question 10.**

```text
    def m_a_j(self, passerelle, i_interf, vecteurs):
        a_ete_modif = False
        for adresse, d in vecteurs:
            if adresse not in self.table or d + 1 < self.table[adresse][2]:
                self.table[adresse] = (i_interf, passerelle, d+1)
                a_ete_modif = True
        if a_ete_modif:
            self.envoyer_vecteurs(i_interf)
```

**Question 11.** On ne garde que les routes qui ne passent pas par l’interface `i` :

```text
    def vecteurs(self, i):
        res = []
        for adresse in self.table:
            i_interf, passerelle, dist = self.table[adresse]
            if i_interf != i:
                 res.append((adresse, dist))
        return res
```

Remarque : avec cette règle, R1 n’envoie à R2 que `((192, 168, 20, 0), 0)` ; la liste de quatre vecteurs donnée en exemple dans l’énoncé correspond à la table complète de R1.

**Question 12.**

```text
    def envoyer_vecteurs(self, i_interf):
        for i in range(len(self.interfaces)):
            if i != i_interf:
                adresse = self.interfaces[i].adresse
                v = self.vecteurs(i)
                paquet = (adresse, v)
                self.interfaces[i].sortie.enfiler(paquet)
```

Le paquet est déposé dans `sortie`, c’est-à-dire la file du réseau auquel l’interface est branchée ; c’est ce réseau qui le diffusera aux autres machines.

**Question 13.**

```text
for routeur in routeurs:
    routeur.envoyer_vecteurs(-1)

continuer = True
while continuer:
    for reseau in reseaux:
        reseau.diffuser()
    for routeur in routeurs:
        routeur.traitement()
    continuer = False
    for reseau in reseaux:
        if not reseau.file.est_vide():
            continuer = True
```

Simulé sur le réseau de la figure 1, ce script s’arrête après trois tours de boucle et construit pour R1 la table donnée dans l’énoncé et pour R2 celle de la question 3.

## Corrigé — session 2026 — Asie, jour 2

<span id="sb-2026-Asie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Asie-J2)

<span id="sb-2026-Asie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Dans `tab = [5, 3, 8, 0, 1, 2, 7, 6, 4]`, le numéro 2 est à l’indice 5.

**Question 2.** (paragraphe non numéroté dans le sujet, qui passe de la question 1 à la question 3)  
Après ces deux instructions, `tab` vaut `[5, 3, 8, 1, 0, 2, 7, 6, 4]` : la case 1 a glissé vers la gauche à la place de la case vide.

![](figures/b4214a139e1d5bfc.svg){ .tikz .tikz-inline loading=lazy }

**Question 3.**

```text
tab == [0, 1, 2, 3, 4, 5, 6, 7, 8]
```

**Question 4.**

```text
    def est_gagnant(self):
        return self.tab == [0, 1, 2, 3, 4, 5, 6, 7, 8]
```

**Question 5.**

```text
    def indice(self, numero):
        assert type(numero) == int, 'numero doit être entier'
        assert 0 <= numero <= 8, 'numero de case non valide'
        i = 0
        while self.tab[i] != numero:
            i = i + 1
        return i
```

Le numéro figure forcément dans `tab` (assertion de la ligne 3) : la boucle s’arrête.

**Question 6.**

```text
    def jouer(self, numero):
        if self.est_possible(numero):
            i = self.indice(numero)
            j = self.indice(0)
            self.tab[j] = numero
            self.tab[i] = 0
```

**Question 7.**

```text
    def melanger(self, n):
        precedent = None
        i = 0
        while i < n:
            possibilites = self.coups_possibles()
            choix = random.choice(possibilites)
            if choix != precedent:
                self.jouer(choix)
                precedent = choix
                i = i + 1
```

**Question 8.** Après le mélange (1, 4, 5) et le coup du joueur (2), la pile contient, du bas vers le sommet : 1, 4, 5, 2. La résolution dépile et joue les coups dans l’ordre inverse :

| Étape  | Numéro joué | Pile après le coup (sommet à droite) |
|:------:|:-----------:|:------------------------------------:|
| départ |      –      |              1, 4, 5, 2              |
|   1    |      2      |               1, 4, 5                |
|   2    |      5      |                 1, 4                 |
|   3    |      4      |                  1                   |
|   4    |      1      |                 vide                 |

Les numéros joués sont 2, 5, 4, 1 ; la grille est alors revenue en position gagnante.

**Question 9.**

```text
    def resoudre(self):
        self.mode_resolution = True
        while not self.est_gagnant():
            numero = self.pile.depiler()
            self.jouer(numero)
            print(numero)
        self.mode_resolution = False
```

La dernière ligne (facultative) permet de reprendre une partie ensuite.

**Question 10.** Sans passage en mode résolution, chaque appel à `jouer` empile de nouveau le coup qui vient d’être dépilé : la pile ne diminue jamais. On dépile alors toujours le même numéro (2 dans l’exemple), qui fait passer la case de sa position à la case vide puis l’y ramène au coup suivant : la grille oscille entre deux positions non gagnantes (dès que le mélange comporte au moins deux coups, comme dans l’exemple), la condition `not self.est_gagnant()` reste vraie et la boucle `while` ne termine pas.

**Question 11.** On remplace la ligne 8 par le traitement décrit :

```text
            if not self.mode_resolution:
                if not self.pile.est_vide():
                    sommet = self.pile.depiler()
                    if sommet != numero:
                        self.pile.empiler(sommet)
                        self.pile.empiler(numero)
                else:
                    self.pile.empiler(numero)
```

Si le numéro joué est égal au sommet, les deux coups s’annulent : le sommet a été dépilé et on n’empile rien.

<span id="sb-2026-Asie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Partie A

**Question 1.** Dans la table `participation` : `id_pers` y fait référence à la clé primaire `id_pers` de la table `personne`.

**Question 2.** Plusieurs joueurs peuvent participer à une même partie : la table `participation` contient alors plusieurs lignes avec la même valeur de `id_partie`. Cet attribut ne permet donc pas d’identifier une ligne de façon unique et ne peut pas être la clé primaire (on peut prendre le couple `(id_partie, id_pers)`).

**Question 3.**

```text
INSERT INTO personne (id_pers, pseudo_pers, date_pers)
VALUES (42, 'theorie', '2022-12-14');
```

**Question 4.**

```text
SELECT participation.id_partie
FROM participation
JOIN personne ON participation.id_pers = personne.id_pers
WHERE personne.pseudo_pers = 'test';
```

**Question 5.** Il faut d’abord supprimer les participations de cette personne (qui la référencent par la clé étrangère), sinon la contrainte d’intégrité référentielle interdit la suppression ; on supprime ensuite la personne :

```text
DELETE FROM participation WHERE id_pers = 8;
DELETE FROM personne WHERE id_pers = 8;
```

Partie B

**Question 6.**

```text
def indice(lettre, ordre):
    for i in range(len(ordre)):
        if ordre[i] == lettre:
            return i
```

**Question 7.**

```text
def comparer(mot1, mot2, ordre):
    i = 0
    while i < len(mot1) and i < len(mot2):
        i1 = indice(mot1[i], ordre)
        i2 = indice(mot2[i], ordre)
        if i1 < i2:
            return True
        elif i1 > i2:
            return False
        i += 1
    return len(mot1) < len(mot2)
```

En sortie de boucle, l’un des mots est un préfixe de l’autre (les mots sont distincts) : `mot1` est avant `mot2` si et seulement s’il est le plus court.

**Question 8.**

```text
def premiere_diff(mot1, mot2):
    i = 0
    while i < len(mot1) and i < len(mot2) and mot1[i] == mot2[i]:
        i = i + 1
    return i
```

On a bien `premiere_diff("oou", "ooai")` égal à 2 et `premiere_diff("aio", "aioiee")` égal à 3.

**Question 9.** Les couples sont traités dans l’ordre de la liste ; le couple `("ao", "au")` ajoute l’arc de `o` vers `u` et le couple `("a", "ieo")` celui de `a` vers `i` :

```text
{'u': ['a', 'y'], 'y': ['i', 'a'], 'a': ['i'], 'o': ['u'], 'e': ['a']}
```

**Question 10.** C’est un parcours en profondeur (récursif) : on explore entièrement les successeurs d’un sommet avant de l’ajouter à `tri` (ordre suffixe).

**Question 11.**

```text
def trier(mots):
    adj = dico_adj(mots)
    tri = []
    deja_vus = []
    for voyelle in "aeiouy":
        if voyelle not in deja_vus:
            deja_vus.append(voyelle)
            parcours(adj, voyelle, deja_vus, tri)
    tri.reverse()
    return tri
```

Avec la liste `mots_exemple`, la fonction renvoie  
`[’o’, ’u’, ’y’, ’e’, ’a’, ’i’]`, soit l’ordre `ouyeai` : chaque lettre est ajoutée à `tri` après toutes les lettres qui doivent la suivre, donc la liste inversée respecte tous les arcs (tri topologique).

<span id="sb-2026-Asie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Partie A : Gestion des déplacements du robot

**Question 1.** La chaîne `4(AG)` équivaut à `AGAGAGAG` : le robot avance d’un pas puis tourne à gauche, quatre fois. Il parcourt un carré dans le sens inverse des aiguilles d’une montre et revient à son point de départ, orienté comme au départ.

![](figures/c7d7b8f90136d47c.svg){ .tikz loading=lazy }

**Question 2.**

```text
    return intrus == []
```

**Question 3.**

```text
def entiers_valides(chaine):
    chiffres = '0123456789'
    if chaine[len(chaine)-1] in chiffres:
        return False
    for indice in range(1,len(chaine)):
        if chaine[indice] == ')':
            if chaine[indice - 1] in chiffres:
                return False
    return True
```

**Question 4.**

```text
def parenthesage_correct(chaine):
    parenthese = 0
    for car in chaine:
        if car == '(':
            parenthese = parenthese + 1
        elif car == ')':
            parenthese = parenthese - 1
        if parenthese < 0:
            return False
    return parenthese == 0
```

**Question 5.** Au départ, `nombre` est la chaîne vide et `indice` vaut 2.

| Fin de l’itération | `nombre` | `indice` |
|:------------------:|:--------:|:--------:|
|         1          |  `’1’`   |    3     |
|         2          |  `’17’`  |    4     |
|         3          | `’179’`  |    5     |

Ensuite `chaine[5]` vaut `’A’` : la boucle s’arrête et la fonction renvoie `(179, 4)`. Les nombres sont des chaînes de caractères (concaténation), convertis par `int` seulement à la fin.

**Question 6.**

```text
        bloc = bloc + caractere
        indice = indice + 1
        caractere = chaine[indice]
```

**Question 7.**

```text
            t = lire_nombre(chaine, indice)
```

```text
            t = lire_bloc(chaine, indice)
```

```text
                lire_parcours(bloc)
```

L’appel récursif exécute le contenu du bloc, `nombre` fois. Par exemple, `2(3(AD)G)2A` produit bien `ADADADGADADADGAA`.

Partie B : Communication et routage

**Question 8.** Le robot 46 est désormais joignable en 2 sauts en passant par le robot 4 ($91 \to 4 \to 46$) au lieu de 3 sauts par le robot 22. Seule la ligne de la destination 46 change : prochain robot 4, distance 2. Les autres lignes sont inchangées (pour 57, le chemin par 22 reste le plus court, avec 2 sauts).

| destination | prochain robot | distance |
|:------------|:---------------|:---------|
| 4           | 4              | 1        |
| 46          | 4              | 2        |
| 22          | 22             | 1        |
| 57          | 22             | 2        |

**Question 9.** Le robot 91 ajoute trois lignes (la ligne de destination 91 de la table reçue le concerne lui-même et est ignorée) :

- 87 est un voisin direct : prochain robot 87, distance 1 ;

- 63 est à 1 saut de 87 : prochain robot 87, distance $1 + 1 = 2$ ;

- 36 est à 2 sauts de 87 : prochain robot 87, distance $2 + 1 = 3$.

| destination | prochain robot | distance |
|:------------|:---------------|:---------|
| 4           | 4              | 1        |
| 46          | 4              | 2        |
| 22          | 22             | 1        |
| 57          | 22             | 2        |
| 87          | 87             | 1        |
| 63          | 87             | 2        |
| 36          | 87             | 3        |

Partie C : Programmation du routage

**Question 10.**

```text
    def ajouter_voisin(self, id_robot):
        self.table_routage[id_robot] = {"prochain": id_robot, "distance": 1}
```

**Question 11.**

```text
            return self.table_routage[identifiant]["distance"]
```

**Question 12.** Les voisins directs sont les destinations situées à une distance 1 :

```text
    def voisins(self):
        res = []
        for ident in self.table_routage:
            if self.table_routage[ident]["distance"] == 1:
                res.append(ident)
        return res
```

**Question 13.** On recopie les lignes dont le prochain robot n’est pas le voisin destinataire :

```text
    def communiquer_extrait_table(self, id_voisin):
        extrait = {}
        for ident in self.table_routage:
            ligne = self.table_routage[ident]
            if ligne["prochain"] != id_voisin:
                extrait[ident] = {"prochain": ligne["prochain"],
                                  "distance": ligne["distance"]}
        return extrait
```

Pour le robot 91 de la figure 3, l’extrait envoyé au robot 4 contient les lignes 46, 22 et 57, et celui envoyé au robot 22 ne contient que la ligne 4.

## Corrigé — session 2026 — Polynésie, jour 1

<span id="sb-2026-Polynesie-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Polynesie-J1)

<span id="sb-2026-Polynesie-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Pour $n < 2$, U<sub>n</sub> $= n$ (U<sub>0</sub> $= 0$ et U<sub>1</sub> $= 1$).

```text
def suite(n):
    if n < 2:
        valeur = n
    else:
        valeur = suite(n - 1) + suite(n - 2)
    return valeur
```

**Question 2.** On traduit directement la définition récursive de $p$ :

```text
def nb_additions_suite(n):
    if n < 2:
        return 0
    else:
        return 1 + nb_additions_suite(n - 1) + nb_additions_suite(n - 2)
```

**Question 3.** On calcule les valeurs de proche en proche : $p(2) = 1 + p(1) + p(0) = 1$ ; $p(3) = 1 + 1 + 0 = 2$ ; $p(4) = 1 + 2 + 1 = 4$ ; $p(5) = 1 + 4 + 2 = 7$ ; $p(6) = 1 + 7 + 4 = 12$ ; $p(7) = 1 + 12 + 7 = 20$.

Donc $p(2) = 1$, $p(4) = 4$ et $p(7) = 20$.

**Question 4.** Chaque terme U<sub>k</sub> pour $2 \leq k \leq n$ n’est calculé (par une addition) qu’une seule fois : il est ensuite lu dans la liste `valeurs_calculees`. Il y a donc $q(n) = n - 1$ additions.

<table>
<thead>
<tr>
<th colspan="2" style="text-align: left;">complexité de <code>suite2</code></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">n</td>
<td style="text-align: center;">nombre d’additions</td>
</tr>
<tr>
<td style="text-align: center;">2</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">3</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: center;">4</td>
<td style="text-align: center;">3</td>
</tr>
<tr>
<td style="text-align: center;">5</td>
<td style="text-align: center;">4</td>
</tr>
<tr>
<td style="text-align: center;">6</td>
<td style="text-align: center;">5</td>
</tr>
<tr>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6</td>
</tr>
</tbody>
</table>

!!! remarque "Attention"

    Comme le signale l’énoncé, ces valeurs supposent un premier appel (ou un appel avec une liste neuve `suite2(n, [0, 1])`) : la liste par défaut est partagée entre les appels.

**Question 5.** La fonction `suite` recalcule de très nombreuses fois les mêmes termes (par exemple, pour U<sub>5</sub>, U<sub>3</sub> est calculé 2 fois et U<sub>2</sub> 3 fois) : le nombre d’additions $p(n)$ croît exponentiellement. La fonction `suite2` mémorise chaque terme calculé dans la liste `valeurs_calculees` et le réutilise au lieu de le recalculer : le nombre d’additions devient $n - 1$ (coût linéaire).

Ce procédé s’appelle la **mémoïsation** ; c’est une technique de **programmation dynamique** (approche descendante).

**Question 6.** On ne garde que les deux derniers termes calculés :

```text
def suite3(n):
    if n < 2:
        return n
    u_prec = 0     # terme d'indice k - 1
    u = 1          # terme d'indice k
    for k in range(2, n + 1):
        u_suiv = u + u_prec
        u_prec = u
        u = u_suiv
    return u
```

(Vérifié : `suite3(n) == suite(n)` pour $0 \leq n < 25$ ; `suite3(100)` donne 354224848179261915075.)

**Question 7.** La version itérative fait $n - 1$ additions (comme `suite2`), mais elle n’utilise pas la pile d’appels : elle n’est pas limitée par la profondeur maximale de récursion de Python (environ 1 000 appels ; `suite2(5000)` lève une `RecursionError`, vérifié), et elle n’utilise qu’une mémoire constante (deux variables) au lieu d’une liste de $n + 1$ termes et de $n$ appels empilés. Elle permet donc d’obtenir un terme quelconque, même d’indice élevé, rapidement et sans erreur.

<span id="sb-2026-Polynesie-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** `contacts_fictifs` est une **liste** (tableau) de **dictionnaires** ; chaque dictionnaire contient un seul couple clé : valeur (prénom : numéro de téléphone).

**Question 2.** Pour chaque nœud, toutes les clés de son sous-arbre gauche le précèdent dans l’ordre alphabétique et toutes celles de son sous-arbre droit le suivent :

- Olivier : à gauche Antoine, Benjamin, Emilie, Eric (avant O) ; à droite Roxanne, Sophie, Victor, Yann, Zoé (après O) ;

- Benjamin : Antoine $<$ Benjamin $<$ Emilie, Eric ; Eric : Emilie $<$ Eric ;

- Sophie : Roxanne $<$ Sophie $<$ Victor, Yann, Zoé ; Victor $<$ Yann ; Yann $<$ Zoé.

C’est donc bien un arbre binaire de recherche (son parcours infixe donne d’ailleurs les prénoms triés).

**Question 3.** La racine est `Olivier`. Les feuilles sont `Antoine`, `Emilie`, `Roxanne` et `Zoé`.

**Question 4.** Hauteur : 5 (plus longue branche Olivier – Sophie – Victor – Yann – Zoé, qui compte 5 nœuds, avec la convention de l’énoncé). Taille : 10 (nombre de nœuds).

**Question 5.** Dans la liste, rechercher un contact impose de parcourir les éléments un par un : coût proportionnel au nombre $n$ de contacts. Dans un ABR, chaque comparaison élimine un sous-arbre : la recherche (et l’insertion) a un coût proportionnel à la hauteur de l’arbre, de l’ordre de $\log_2 n$ si l’arbre est équilibré. De plus, un parcours infixe donne directement les contacts dans l’ordre alphabétique.

**Question 6.** Le sous-arbre droit du nœud `Benjamin` a pour racine `Eric`, dont le fils gauche est `Emilie` (et le fils droit est vide) :

\begin{forest}
  for tree={font=, inner sep=1pt, l sep=6mm, s sep=4mm, edge={-}},
  vide/.style={draw=none, edge={draw=none}, content={}}
  ['Eric'
    ['Emilie']
    [, vide]
  ]
\end{forest}

**Question 7.** Instruction **B** : elle place `Antoine` en fils gauche de `Benjamin`, `Eric` en fils droit, et `Emilie` en fils gauche d’`Eric`. L’instruction A inverse Eric et Emilie (Eric serait fils gauche d’Emilie, alors que Eric $>$ Emilie) ; l’instruction C met un `Noeud` à la place d’un `Contact` et des tuples à la place de nœuds.

**Question 8.** (Les méthodes `trouver_contact` et `trouver_recursive` étant réalignées sur les autres méthodes, voir la remarque de l’énoncé.)

```text
# ligne 14
            noeud.droite = self.inserer_recursive(noeud.droite, contact)
# ligne 23
        if prenom == noeud.contact.prenom:
# ligne 26
            return self.trouver_recursive(noeud.gauche, prenom)
```

**Question 9.** La méthode `trouver_contact` renvoie le numéro, ou `None` si le prénom est absent.

```text
def recherche_contact(prenom_recherche):
    print("Prénom recherché :", prenom_recherche)
    num = contact_manager.trouver_contact(prenom_recherche)
    if num is None:
        print("Contact '" + prenom_recherche + "' introuvable")
    else:
        print(prenom_recherche, ":", num)
```

(Vérifié : les deux appels de l’énoncé produisent exactement les affichages attendus.)

**Question 10.** Il faut un **parcours en profondeur dans l’ordre infixe** : on visite le sous-arbre gauche (prénoms plus petits), puis le nœud, puis le sous-arbre droit (prénoms plus grands) ; dans un ABR, on obtient ainsi les clés dans l’ordre croissant, c’est-à-dire alphabétique.

**Question 11.**

```text
        affichage_contacts_trie(noeud.gauche)
        print(noeud.contact.prenom, ":", noeud.contact.num_tel)
```

(Vérifié : avec les insertions du programme principal, on obtient exactement la liste triée attendue.)

<span id="sb-2026-Polynesie-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie 1 : Structures de données**

**Question 1.**

```text
# ligne 3
        self.base_donnees = {}
# ligne 6
        self.base_donnees[question] = reponse
```

**Question 2.**

```text
Bot1 = Chatbot()
Bot1.ajouter_question_reponse("Bonjour, comment vas-tu ?",
                              "Bonjour, je vais bien, merci.")
```

**Question 3.**

```text
print(Bot1.repondre("Bonjour, comment vas-tu ?"))
```

(Dans la console, `Bot1.repondre("Bonjour, comment vas-tu ?")` suffit ; vérifié : on obtient `Bonjour, je vais bien, merci.`)

**Partie 2 : Interaction avec la base de données**

**Question 4.** SELECT : extraire des données ; INSERT : ajouter une donnée ; UPDATE : mettre à jour une table.

**Question 5.** Une clé primaire est un attribut (ou un ensemble d’attributs) dont la valeur identifie de façon unique chaque enregistrement (ligne) de la table : deux lignes ne peuvent pas avoir la même valeur de clé primaire.

**Question 6.** L’attribut `id` : c’est un identifiant numérique attribué à chaque question-réponse, donc unique par construction. Les autres attributs ne conviennent pas : plusieurs questions peuvent partager le même mot-clé ou la même réponse, et une même question pourrait être enregistrée avec des formulations ou réponses différentes.

**Question 7.**

```text
SELECT question
FROM questions_reponses
WHERE mot_cle = 'python';
```

**Question 8.**

```text
INSERT INTO questions_reponses (id, question, reponse, mot_cle)
VALUES (15, 'Date de la bataille de Marignan ?', '1515', 'Histoire');
```

**Question 9.**

```text
UPDATE questions_reponses
SET reponse = 'Oui'
WHERE id = 12;
```

(Les trois requêtes ont été jouées dans sqlite3 sur une table d’essai.)

**Partie 3 : Représentation de la recherche avec les arbres**

**Question 10.** Un **parcours en largeur** (niveau par niveau, de gauche à droite).

**Question 11.** Parcours infixe : algo, bot, chatbot, IA, informatique, programmation, python.

**Question 12.** Parcours postfixe : algo, chatbot, bot, informatique, python, programmation, IA.

**Question 13.** Le **parcours en profondeur infixe** : dans un ABR, il donne les clés dans l’ordre croissant (ici l’ordre alphabétique sans distinction de casse, voir la remarque de l’énoncé).

**Question 14.** On complète avec `cle`, `gauche` et `droit` :

```text
    def recherche(arbre, cle):
        if arbre is None or arbre.cle == cle:
            return arbre
        if cle < arbre.cle:
             return recherche(arbre.gauche, cle)
        else:
             return recherche(arbre.droit, cle)
```

!!! remarque "Attention"

    Comme le signale l’énoncé, ce code ne s’exécute correctement que si `recherche` est écrite comme une *fonction*, en dehors de la classe `Noeud` (même corps, sans indentation dans la classe). Vérifié ainsi avec une racine `’ia’` en minuscules : les 7 mots-clés sont trouvés et `recherche(racine, ’java’)` renvoie `None`. Avec la racine `’IA’`, la recherche de `’algo’`, `’bot’` et `’chatbot’` échoue en Python (`’bot’ < ’IA’` vaut `False`).

## Corrigé — session 2026 — Polynésie, jour 2

<span id="sb-2026-Polynesie-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Polynesie-J2)

<span id="sb-2026-Polynesie-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Modèle relationnel**

**Question 1.** La clé primaire identifie de manière unique chaque enregistrement (n-uplet) de la relation : deux lignes ne peuvent pas avoir la même valeur de clé primaire (contrainte d’unicité, et la clé ne peut pas être vide).

**Question 2.** `StationId`, `DateDebut`, `DateFin` et `Polluant` : une station peut mesurer plusieurs polluants sur la même période, et un même polluant sur plusieurs périodes.

**Question 3.** Une clé étrangère est un attribut d’une relation qui fait référence à la clé primaire d’une autre relation. Elle établit le lien entre les deux relations et garantit l’intégrité référentielle : sa valeur doit exister dans la relation référencée.

**Question 4.** `Station.AASQAId`, qui fait référence à `AASQA.Id`. (Autre exemple : `Mesure.StationId`, qui fait référence à `Station.Id`.)

**Partie B : Alimentation de la base de données**

**Question 5.** La station « Annecy Rocade » a pour identifiant `FR33203`.

```text
INSERT INTO Mesure
VALUES ('FR33203', '20/06/2022 10:00', '20/06/2022 11:00', 'PM10', 'Trafic', 34);
```

(On peut aussi préciser les colonnes : `INSERT INTO Mesure (StationId, DateDebut, DateFin, Polluant, TypeInfluence, Valeur) VALUES (...)`.)

**Question 6.** La valeur `’FR41017’` de la clé étrangère `StationId` ne correspond à aucun `Id` de la table `Station` : cette station n’existe pas (encore) dans la base. La contrainte d’intégrité référentielle interdit donc l’insertion. Il faut d’abord ajouter la station `FR41017` dans la table `Station` (ou corriger l’identifiant). (Vérifié dans sqlite3 avec les clés étrangères activées : même message d’erreur.)

**Partie C : Exploitation de la base de données**

**Question 7.**

```text
SELECT Nom, Siteweb
FROM AASQA;
```

**Question 8.**

```text
SELECT COUNT(*)
FROM Station;
```

**Question 9.** Cette requête affiche le nom et le type d’implantation des stations gérées par l’AASQA « ATMO AUVERGNE-RHONE-ALPES » (sur l’extrait : Annecy Rocade, Urbaine ; Pays du Mezenc, Rurale régionale).

**Question 10.**

```text
SELECT Mesure.DateDebut, Mesure.DateFin, Mesure.Valeur
FROM Mesure
JOIN Station ON Mesure.StationId = Station.Id
WHERE Station.Nom = 'Mazagran' AND Mesure.Polluant = 'PM10';
```

**Question 11.**

```text
SELECT DISTINCT Mesure.Polluant
FROM Mesure
JOIN Station ON Mesure.StationId = Station.Id
WHERE Station.Nom = 'Mazagran';
```

**Question 12.**

```text
SELECT Station.Nom, Mesure.Valeur, Mesure.DateDebut, Mesure.DateFin
FROM AASQA
JOIN Station ON AASQA.Id = Station.AASQAId
JOIN Mesure ON Mesure.StationId = Station.Id
WHERE AASQA.Nom = 'Air Pays de la Loire' AND Mesure.Polluant = 'NO2';
```

(Toutes les requêtes ont été jouées dans sqlite3 sur une base construite d’après le schéma et les extraits de l’énoncé, complétée par une AASQA « Air Pays de la Loire » et une station « Mazagran » fictives.)

<span id="sb-2026-Polynesie-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Par exemple la position suivante, où les tuiles 1 et 2 sont échangées par rapport à la position finale :

![](figures/692d0270a967d90b.svg){ .tikz .tikz-inline loading=lazy }

Elle ne figure pas parmi les 12 positions de la figure 2 (vérifié par programme : sur les $4! = 24$ dispositions possibles, exactement 12 sont accessibles depuis la position finale ; les 12 autres, dont celle-ci, ne le sont pas).

**Question 2.** Un **graphe** (non orienté) : les sommets sont les positions et une arête relie deux positions lorsqu’on passe de l’une à l’autre en un coup. Il est non orienté car tout coup est réversible (on peut replacer la tuile). Un arbre ne convient pas car il y a des cycles (la figure 2 est un cycle de 12 positions).

**Question 3.**

```text
assert len(pos) == 9, "la position doit comporter 9 cases"
```

(Le message est facultatif.)

**Question 4.** La position finale est celle où la case d’indice `i` contient le nombre `i`.

```text
def est_finale(pos):
    for i in range(len(pos)):
        if pos[i] != i:
            return False
    return True
```

**Question 5.** `res` vaut $-1$ tant qu’aucun 0 n’a été trouvé ; si l’on trouve un second 0, on renvoie $-1$.

```text
def case_vide(pos):
    res = -1
    for i in range(9):
        if pos[i] == 0:
            if res == -1:
                res = i
            else:
                return -1
    return res
```

(Vérifié : renvoie 5 et $-1$ sur les deux exemples, $-1$ si la liste ne contient pas 0.)

**Question 6.** Les cases voisines de la case `i` dans la grille $3 \times 3$ : `i - 3` (au-dessus), `i + 3` (en dessous), `i - 1` (à gauche) et `i + 1` (à droite).

**Question 7.** La liste `visites` est une variable *locale* : elle est recréée vide à chaque appel récursif. Les positions déjà rencontrées dans les appels précédents ne sont donc pas mémorisées. Or le graphe des positions contient des cycles (on revient à la position de départ en rejouant le coup inverse) : la fonction explore indéfiniment les mêmes positions et la récursion ne se termine pas (en pratique, Python lève une `RecursionError` ; vérifié).

Solution : utiliser *une seule* structure des positions visitées, partagée par tous les appels (passée en paramètre, ou variable globale), y ajouter `pos` avant d’explorer ses voisins, et n’appeler récursivement que sur les voisins non encore visités. Il faut aussi ajouter `return False` à la fin (sinon la fonction renvoie `None` quand aucun voisin ne mène à la position finale). On peut aussi faire un parcours en largeur avec une file et un ensemble des positions déjà vues.

**Partie B**

**Question 8.** L’algorithme de **Boyer-Moore** (ou sa version simplifiée de Boyer-Moore-Horspool).

**Question 9.** `recherche(’na’, ’banana’)` renvoie `2`.

Pour `i = 0` : `texte[1] = ’a’` est égal à `motif[1]`, mais `texte[0] = ’b’` diffère de `motif[0] = ’n’` ; on avance de $m = 2$. Pour `i = 2` : `texte[3] = ’a’` et `texte[2] = ’n’` correspondent, on arrive à `j == 0` et la fonction renvoie 2. (Vérifié.)

**Question 10.** Motif `’an’` et texte `’banana’` : le motif apparaît à l’indice 1, mais `recherche(’an’, ’banana’)` renvoie $-1$ (vérifié). La fonction teste `i = 0` (`texte[1] = ’a’` $\neq$ `’n’`), puis avance toujours de $m = 2$ : `i = 2`, `i = 4`, et ne teste jamais les indices impairs. Le décalage `i = i + m` est trop grand en cas d’échec : il faudrait `i = i + 1` (ou un décalage calculé comme dans Boyer-Moore). Autre exemple : `recherche(’bc’, ’abc’)` renvoie $-1$ au lieu de 1.

<span id="sb-2026-Polynesie-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Avec /25, il reste $32 - 25 = 7$ bits pour la partie machine, soit $2^7 = 128$ adresses. On retire l’adresse du réseau (172.16.0.0) et celle de diffusion (172.16.0.127) : on peut connecter au maximum $2^7 - 2 = 126$ machines (de 172.16.0.1 à 172.16.0.126), comme l’indique la figure 1.

**Question 2.** On applique la route la plus précise (préfixe le plus long) qui contient l’adresse :

| IP destination | Prochain saut |
|:--:|:---|
| 172.16.0.10 | 10.0.0.3 (route spécifique à cette machine) |
| 172.16.0.100 | 10.0.0.7 ou 10.0.0.9 (réseau 172.16.0.0/25 : deux routes de même poids, le trafic est réparti entre elles) |
| 172.16.0.200 | 10.0.0.5 (hors de 172.16.0.0/25, qui va de .0 à .127 : route par défaut) |

(Vérifié avec le module `ipaddress` de Python.)

**Question 3.** R1 mène à Internet (route par défaut), R2 aux machines 172.16.0.10 à .40 (derrière S2), R3 et R4 au réseau 172.16.0.0/25 (derrière S1) :

| Routeur | IP de l’interface |
|:-------:|:-----------------:|
|   R1    |     10.0.0.5      |
|   R2    |     10.0.0.3      |
|   R3    |     10.0.0.7      |
|   R4    |     10.0.0.9      |

!!! remarque "Attention"

    La table ne permet pas de distinguer R3 et R4 (voir la remarque de l’énoncé) : l’affectation inverse (R3 : 10.0.0.9, R4 : 10.0.0.7) est tout aussi correcte.

**Question 4.** On ajoute les liaisons R5 – S1 (interface 172.16.0.3 de R5) et R5 – R2 (interface 10.0.0.1 de R5), en gras ci-dessous :

![](figures/7195a71b6778275f.svg){ .tikz loading=lazy }

**Question 5.** Avec RIP, on choisit le chemin qui traverse le moins de routeurs. Depuis la machine 172.16.0.10, le paquet passe par S2 puis R2 ; de R2, le chemin direct R2 – R5 traverse 2 routeurs (R2 et R5), alors que le chemin R2 – R0 – R3 (ou R4) – S1 – R5 en traverse 4. Le chemin retenu est machine – S2 – R2 – R5, de coût **2** (R5 est directement relié au réseau 192.168.0.0/24).

On peut aussi accepter un coût de 1 si l’on compte les sauts entre routeurs (R2 $\to$ R5) : le chemin choisi est le même.

**Question 6.** Ethernet : $\dfrac{10^9}{10^9} = 1$ ; fibre optique : $\dfrac{10^9}{10 \times 10^9} = 0{,}1$.

**Question 7.** On compte les liaisons machine – S2 et S2 – R2 (Ethernet, coût 1 chacune), puis on compare les chemins de R2 à R5 :

- R2 – R5 (Ethernet) : 1 ;

- R2 – R0 – R4 – S1 – R5 (4 liaisons en fibre) : $4 \times 0{,}1 = 0{,}4$ ;

- R2 – R0 – R3 – S1 – R5 : $0{,}1 + 1 + 1 + 0{,}1 = 2{,}2$.

OSPF choisit le chemin machine – S2 – R2 – R0 – R4 – S1 – R5, de coût $1 + 1 + 0{,}1 + 0{,}1 + 0{,}1 + 0{,}1 = \mathbf{2{,}4}$ (contre 3 par la liaison directe R2 – R5). (Vérifié par un calcul de plus court chemin en Python.)

On peut aussi accepter : 0,4 si l’on ne compte que les liaisons à partir de R2 ; le chemin choisi est le même (voir la remarque de l’énoncé).

**Partie B**

**Question 8.** Arbre complet (les nœuds marqués d’une adresse sont ceux dont l’attribut `saut` est renseigné) :

\begin{forest}
  for tree={circle, draw, minimum size=6mm, inner sep=0pt, font=,
            l sep=7mm, s sep=1.5mm, edge={-}},
  el/.style={edge label={node[midway, fill=white, inner sep=0.5pt,
                              font=]{#1}}},
  saut/.style={ellipse, minimum width=17mm, minimum height=6mm}
  [
    [, el=168
      [, el=16
        [, el=0
          [10.0.0.3, saut, el=100]
          [10.0.0.4, saut, el=200]
          [10.0.0.7, saut, el=10]
        ]
      ]
    ]
    [, el=203
      [, el=18
        [, el=17
          [10.0.0.5, saut, el=10]
        ]
        [, el=15
          [10.0.0.8, saut, el=30]
          [10.0.0.9, saut, el=20]
          [10.0.0.10, saut, el=10]
        ]
      ]
    ]
    [, el=0
      [, el=0
        [, el=0
          [10.0.0.6, saut, el=0]
        ]
      ]
    ]
  ]
\end{forest}

(Vérifié en construisant l’arbre en Python avec les 8 lignes de la table.)

**Question 9.**

```text
            return None
        return self.dict_adjacence[octet]
```

**Question 10.** On découpe l’adresse en octets et on descend dans l’arbre depuis la racine :

```text
        noeud = self.racine
        octets = ip_dest.split('.')
        for octet in octets:
            noeud = noeud.rechercher_enfant(octet)
            if noeud is None:
                return None
        return noeud
```

(Vérifié : pour chacune des 8 destinations, `rechercher(ip).saut` donne le bon prochain saut ; `rechercher(’168.16.0.1’)` renvoie `None`.)

**Question 11.** `mystere(ip_dest, saut)` **insère** dans l’arbre la route « `ip_dest` a pour prochain saut `saut` » : elle découpe `ip_dest` en octets, descend depuis la racine en suivant l’arête de chaque octet, crée un nouveau nœud (ajouté au dictionnaire du nœud courant) lorsque l’arête n’existe pas encore, puis enregistre `saut` dans le nœud atteint après le dernier octet. C’est la méthode qui permet de construire l’arbre ligne par ligne (les quatre premiers appels donnent la figure 1).

!!! remarque "Attention"

    Ce rôle suppose la ligne 17 corrigée en `if noeud_suivant is None :` (voir la remarque de l’énoncé) ; vérifié par exécution avec cette correction. Telle qu’elle est écrite, la méthode échoue dès le premier octet absent (`AttributeError`).

**Question 12.** On parcourt tout l’arbre en profondeur depuis la racine en mémorisant le chemin suivi (la liste des octets lus depuis la racine). À chaque nœud dont l’attribut `saut` n’est pas vide, le chemin forme une adresse de destination `ip` : on associe alors `ip` à `saut` dans un dictionnaire `inverse` (clé : le saut ; valeur : la liste des destinations, car plusieurs destinations peuvent avoir le même prochain saut). On continue ensuite avec chaque enfant, en ajoutant son octet au chemin.

```text
def inverser(arbre):
    inverse = {}
    def parcours(noeud, chemin):
        if noeud.saut != '':
            ip = '.'.join(chemin)
            if noeud.saut in inverse:
                inverse[noeud.saut].append(ip)
            else:
                inverse[noeud.saut] = [ip]
        for octet in noeud.dict_adjacence:
            parcours(noeud.dict_adjacence[octet], chemin + [octet])
    parcours(arbre.racine, [])
    return inverse
```

(Vérifié sur l’arbre de la question 8 : on obtient par exemple `’10.0.0.3’` associé à `[’168.16.0.100’]`.) On peut aussi ranger le résultat dans un nouvel arbre en appelant `mystere(noeud.saut, ip)` sur celui-ci, si chaque saut ne correspond qu’à une destination.

## Corrigé — session 2026 — Métropole, jour 1

<span id="sb-2026-Metropole-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Metropole-J1)

<span id="sb-2026-Metropole-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Configuration IP du site3**

**Question 1.** On convertit chaque octet sur 8 bits ($172 = 128+32+8+4$, $16 = 16$, $32 = 32$, $15 = 8+4+2+1$, $240 = 128+64+32+16$) :

```text
Adresse IP : 10101100.00010000.00100000.00001111
Masque     : 11111111.11111111.11110000.00000000
```

**Question 2.** Le masque comporte 20 bits à 1 (réseau `/20`) : il reste $32-20=12$ bits pour la partie machine, soit $2^{12} = 4096$ adresses. On retire l’adresse du réseau (`172.16.32.0`) et l’adresse de diffusion (`172.16.47.255`) : le réseau peut accueillir $4096-2 = 4094$ hôtes.

Première adresse utilisable : `172.16.32.1` ; dernière adresse utilisable : `172.16.47.254`.

**Question 3.** Le paramètre mal configuré est la passerelle `gateway 172.16.48.254` : cette adresse n’appartient pas au réseau `172.16.32.0/20` du site3 (elle est dans le réseau `172.16.48.0/20` du site4), l’hôte ne peut donc pas joindre son routeur pour sortir du site. D’après la convention, la passerelle est la dernière adresse disponible du sous-réseau, c’est-à-dire `172.16.47.254` (adresse qui répond d’ailleurs au test de connectivité). Correction :

```text
   gateway 172.16.47.254
```

**Question 4.** Le réseau `192.168.0.8/30` ne compte que $2^{2}=4$ adresses : `192.168.0.8` (adresse du réseau), `192.168.0.9`, `192.168.0.10` et `192.168.0.11` (diffusion). On peut attribuer `192.168.0.9` à l’interface de R2 et `192.168.0.10` à celle de R4 (ou l’inverse).

**Partie B**

**Question 5.** D’après le `traceroute`, le paquet passe par R2, puis R3, puis R4, puis R5 : le chemin de R2 à R5 est **R2 $\to$ R3 $\to$ R4 $\to$ R5**, de coût RIP **3** (trois liens).

**Question 6.** Avec RIP, le chemin choisi devrait être celui qui emprunte le moins de liens. Or il existe une liaison directe R2–R4 : le chemin R2 $\to$ R4 $\to$ R5 ne coûte que 2. Le chemin observé (coût 3) n’est donc pas le plus court : la liaison R2–R4 n’est pas utilisée.

Cause possible : la liaison R2–R4 est en panne (câble débranché ou défectueux, interface désactivée), ou bien une interface de ce lien est mal configurée (adresse hors du réseau `192.168.0.8/30`, RIP non activé sur cette interface).

**Question 7.** On souhaite **maximiser le débit** d’une liaison et **minimiser son coût** (le coût $10^8/\text{débit}$ est d’autant plus petit que le débit est grand).

**Question 8.** Coûts des liaisons :

- Ethernet ($10$ Mbit/s $=10^7$ bit/s) : $10^8/10^7 = 10$ ;

- Fast Ethernet ($100$ Mbit/s $=10^8$ bit/s) : $10^8/10^8 = 1$ ;

- Fibre optique ($4$ Gbit/s $=4\times10^9$ bit/s) : $10^8/(4\times 10^9) = 0{,}025$.

Le site4 est relié à R2 et l’accès à Internet se fait par R5. Coûts des chemins de R2 à R5 :

| Chemin | Coût |
|:---|:---|
| R2 – R4 – R5 | $10 + 0{,}025 = 10{,}025$ |
| R2 – R3 – R4 – R5 | $10 + 0{,}025 + 0{,}025 = 10{,}05$ |
| R2 – R1 – R4 – R5 | $1 + 1 + 0{,}025 = 2{,}025$ |
| **R2 – R1 – R3 – R4 – R5** | $\mathbf{1 + 0{,}025 + 0{,}025 + 0{,}025 = 1{,}075}$ |

Le paquet suit donc le chemin **site4 $\to$ R2 $\to$ R1 $\to$ R3 $\to$ R4 $\to$ R5 $\to$ Internet**, de coût $1{,}075$ entre R2 et R5 (le lien R5–Internet, commun à tous les chemins, n’est pas compté).

**Partie C**

**Question 9.** Ils doivent préférer le **chiffrement asymétrique**. Avec un chiffrement symétrique, Alice et Bob devraient partager une même clé secrète ; comme l’échange commence alors que le pirate est déjà sur le réseau, cette clé devrait transiter par le réseau et pourrait être interceptée, ce qui permettrait au pirate de tout déchiffrer. Avec un chiffrement asymétrique, chacun diffuse librement sa clé publique : un message chiffré avec la clé publique de Bob ne peut être déchiffré qu’avec la clé privée de Bob, qui ne circule jamais sur le réseau.

On peut aussi accepter : un chiffrement hybride (le chiffrement asymétrique sert à échanger une clé de session, ensuite utilisée pour un chiffrement symétrique plus rapide).

**Question 10.** Avec HTTP, les données circulent en clair : le pirate qui intercepte les paquets peut lire (et modifier) le contenu des échanges. HTTPS est le protocole HTTP encapsulé dans une couche de chiffrement TLS : les données sont chiffrées (le pirate ne voit que des données illisibles), leur intégrité est contrôlée, et le serveur est authentifié par un certificat délivré par une autorité de certification, ce qui empêche le pirate de se faire passer pour l’autre interlocuteur (attaque de l’homme du milieu).

<span id="sb-2026-Metropole-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : représentation binaire des configurations**

**Question 1.** Chacun des 9 jetons peut être indépendamment sur l’une de ses 2 faces (Recto ou Verso). Le nombre de configurations est donc $2\times2\times\cdots\times2 = 2^9 = 512$.

**Question 2.** On part de la configuration de la figure 1, `[0,0,1, 0,0,1, 1,1,0]` (lue ligne par ligne) :

- après « ligne 1 » : `[1,1,0, 0,0,1, 1,1,0]` ;

- après « ligne 2 » : `[1,1,0, 1,1,0, 1,1,0]` ;

- après « colonne 2 » : `[1,0,0, 1,0,0, 1,0,0]`.

Les jetons des colonnes 2 et 3 sont sur leur face Verso : cette séquence ne mène pas à la victoire.

**Question 3.** La configuration de la figure 1 est la liste `[0, 0, 1, 0, 0, 1, 1, 1, 0]`, soit l’écriture binaire $001001110$ :

$$0\times2^8 + 0\times2^7 + 1\times2^6 + 0\times2^5 + 0\times2^4 + 1\times2^3 + 1\times2^2 + 1\times2^1 + 0\times2^0
   = 64 + 8 + 4 + 2 = 78.$$

**Question 4.** On lit les bits de gauche à droite (méthode de Horner : à chaque bit, on multiplie par 2 le nombre déjà obtenu et on ajoute le bit).

```text
def representant(liste):
    n = 0
    for b in liste:
        n = 2 * n + b
    return n
```

`representant([0, 0, 1, 0, 0, 0, 0, 1, 1])` renvoie `67` et `representant([0, 0, 1, 0, 0, 1, 1, 1, 0])` renvoie `78`.

**Question 5.**

```text
def xor_etendu(l_x, l_y):
    resultat = []
    for i in range(len(l_x)):
        resultat.append(xor(l_x[i], l_y[i]))
    return resultat
```

`xor_etendu([1, 1], [0, 1])` renvoie bien `[1, 0]`.

**Question 6.**

```text
def configurations_suivantes(config):
    config_bin = binaire(config)
    voisins = []
    for nom in coups_possibles:
        coup = coups_possibles[nom]  # ligne facultative
        nouvelle = xor_etendu(config_bin, coup)
        voisins.append(representant(nouvelle))
    return voisins
```

`configurations_suivantes(67)` renvoie `[387, 123, 68, 359, 209, 10, 338, 23]`, comme sur la figure 3.

**Partie B : graphe des configurations**

**Question 7.** S’il existe une arête $x\to y$, c’est qu’un coup, représenté par une liste $c$, transforme $x$ en $y$ : $y = x\oplus c$. Si on rejoue le même coup depuis $y$, on obtient $y\oplus c = (x\oplus c)\oplus c = x\oplus(c\oplus c) = x\oplus 0 = x$, car $c\oplus c$ ne contient que des 0 (un bit « ou exclusif » lui-même donne 0). Autrement dit, retourner deux fois les mêmes jetons les remet dans leur état initial. Le même coup permet donc de passer de $y$ à $x$ : il existe une arête $y\to x$ (le graphe peut être vu comme non orienté).

**Question 8.** Le graphe a $2^9$ sommets.

- Matrice d’adjacence : $2^9\times2^9 = 2^{18} = 262\,144$ entiers.

- Dictionnaire : $2^9$ clés, chacune associée à une liste de 8 voisins, soit $2^9 + 8\times2^9 = 9\times2^9 = 4\,608$ entiers.

Chaque sommet n’a que 8 voisins parmi 512 : la matrice serait presque entièrement remplie de 0. Le dictionnaire (listes d’adjacence) occupe environ 57 fois moins de mémoire, d’où ce choix.

**Question 9.**

```text
def parcours_profondeur(graphe, configuration, vus):
    vus.append(configuration)
    for s in graphe[configuration]:
        if s not in vus:
            parcours_profondeur(graphe, s, vus)
```

**Question 10.** La victoire correspond à tous les jetons sur Recto, soit $111111111$ en binaire, c’est-à-dire l’entier $2^9-1 = 511$. La configuration 4 est perdante si et seulement si le parcours lancé depuis 4 n’atteint jamais 511.

```text
graphe = {}
for c in range(512):
    graphe[c] = configurations_suivantes(c)
vus = []
parcours_profondeur(graphe, 4, vus)
if 511 in vus:
    print("La configuration 4 est gagnante")
else:
    print("La configuration 4 est perdante")
```

On peut aussi écrire simplement `assert not (511 in vus)`. À l’exécution, le parcours depuis 4 visite 128 configurations, parmi lesquelles ne figure pas 511 : la configuration 4 est bien perdante.

**Question 11.** Il faut utiliser un **parcours en largeur**. Il visite les sommets par distance croissante au sommet de départ (d’abord les configurations accessibles en 1 coup, puis en 2 coups, etc.) : la première fois qu’il atteint la configuration 511, c’est par un chemin comportant le nombre minimal de coups (il suffit de mémoriser, pour chaque sommet découvert, le sommet depuis lequel on l’a atteint pour reconstituer ce chemin). Un parcours en profondeur peut trouver un chemin vers 511, mais rien ne garantit qu’il soit le plus court.

<span id="sb-2026-Metropole-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : structure arborescente des arguments**

**Question 1.** Le point de départ du débat est la **racine** de l’arbre.

**Question 2.** Un arbre de débat n’est pas (en général) un arbre binaire : dans un arbre binaire, chaque nœud a au plus deux fils, alors qu’une affirmation peut recevoir autant d’arguments qu’on le souhaite. Sur la figure 1, la racine a quatre fils (deux arguments pour et deux arguments contre).

**Question 3.**

| Attribut      | Type                                  |
|:--------------|:--------------------------------------|
| `contenu`     | chaîne de caractères (`str`)          |
| `sorte`       | chaîne de caractères (`str`)          |
| `arguments`   | liste (`list`) d’objets `Affirmation` |
| `nb_likes`    | entier (`int`)                        |
| `nb_dislikes` | entier (`int`)                        |

**Question 4.**

```text
    assert argument.sorte == ""
    self.arguments.append(argument)
    argument.sorte = "pour"
```

**Question 5.**

```text
def nb_contre(self):
    n = 0
    for arg in self.arguments:
        if arg.sorte == "contre":
            n = n + 1
    return n
```

**Question 6.** La méthode `mystere` renvoie le plus grand nombre d’arguments contre directement rattachés à une même affirmation, parmi l’affirmation `self` et toutes les affirmations de son sous-arbre (ses arguments, les arguments de ses arguments, etc.). Pour l’arbre de la figure 1, appelée sur la racine, elle renvoie 2.

**Question 7.**

```text
def evaluation(self):
    total = self.nb_likes - self.nb_dislikes
    for arg in self.arguments:
        if arg.sorte == "pour":
            total = total + arg.evaluation()
        else:
            total = total - arg.evaluation()
    return total
```

Un argument (rattaché à une affirmation) est soit pour, soit contre : le `else` traite les arguments contre. La méthode est récursive ; le cas de base est une affirmation sans argument, dont l’évaluation vaut `nb_likes - nb_dislikes`.

**Partie B : base de données des utilisateurs et de leurs contributions**

**Question 8.** Propositions **a)**, **c)** et **d)** : un SGBD gère les droits d’accès aux données, assure leur persistance (et leur cohérence, même en cas de panne) et gère les accès concurrents de plusieurs utilisateurs. L’alimentation électrique (b) relève du matériel et l’HTTPS (e) du serveur web.

**Question 9.** L’attribut `email` : chaque utilisateur a sa propre adresse électronique, deux utilisateurs ne peuvent pas avoir la même. Cet attribut identifie donc de façon unique un utilisateur (contrairement à `nom` ou `prenom`, qui peuvent être partagés par des homonymes).

**Question 10.**

```text
SELECT COUNT(*)
FROM affirmation
WHERE nb_likes >= 50;
```

**Question 11.**

```text
SELECT affirmation.contenu, affirmation.nb_likes
FROM affirmation
JOIN utilisateur ON affirmation.auteur = utilisateur.pseudo
WHERE utilisateur.prenom = 'Pierre' AND utilisateur.nom = 'Durand'
  AND affirmation.sorte = 'sujet';
```

**Question 12.** La requête renvoie, pour chaque argument contre ayant au moins deux fois plus de likes que l’affirmation qu’il attaque, le contenu de cette affirmation suivi du contenu de cet argument contre. Autrement dit, elle liste les couples (affirmation, contre-argument direct) dans lesquels le contre-argument est au moins deux fois plus apprécié que l’affirmation.

Remarque : les attributs de la jointure ont des noms erronés dans le sujet ; on lit `ON rep.aff_repondue = aff.id_aff`, conformément au schéma de la figure 2.

**Question 13.**

```text
INSERT INTO reaction
VALUES (108, 'i<3descartes', 'like');

UPDATE affirmation
SET nb_likes = nb_likes + 1
WHERE id_aff = 108;
```

**Question 14.** L’attribut `utilisateur` de la table `reaction` est une clé étrangère qui référence la clé primaire `pseudo` de la table `utilisateur`. Si l’on supprimait d’abord l’utilisateur, ses réactions feraient référence à un utilisateur qui n’existe plus : la contrainte d’intégrité référentielle serait violée et le SGBD refuse donc cette suppression. Il faut supprimer les réactions (et, de même, anonymiser les affirmations, dont l’attribut `auteur` est aussi une clé étrangère vers `utilisateur`) avant de supprimer l’utilisateur.

**Question 15.**

```text
UPDATE affirmation
SET auteur = NULL
WHERE auteur = 'i<3rgpd';

DELETE FROM reaction
WHERE utilisateur = 'i<3rgpd';

DELETE FROM utilisateur
WHERE pseudo = 'i<3rgpd';
```

## Corrigé — session 2026 — Métropole, jour 2

<span id="sb-2026-Metropole-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-Metropole-J2)

<span id="sb-2026-Metropole-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Avec `/16`, les 16 premiers bits (les deux premiers octets, `172.16`) forment la partie fixe. On complète par des bits à 0 : l’adresse du réseau du site C est `172.16.0.0`.

**Question 2.** On complète la partie fixe par des bits à 1 (deux octets égaux à 255) : l’adresse de diffusion est `172.16.255.255`.

**Question 3.** Il reste $32-16 = 16$ bits pour la partie machine, soit $2^{16} = 65\,536$ adresses, dont deux sont réservées (réseau et diffusion) : on peut connecter au plus $2^{16}-2 = 65\,534$ machines.

**Question 4.** Liaisons entre routeurs : R1–R3, R1–R4, R2–R3, R3–R4, R4–R5, R2–R5.

| Destination | Passe par            | Nombre de sauts |
|:------------|:---------------------|:----------------|
| R2          | R3                   | 2               |
| R3          | R3 (liaison directe) | 1               |
| R4          | R4 (liaison directe) | 1               |
| R5          | R4                   | 2               |

(Pour R2, le chemin par R4 et R5 compte 3 sauts ; pour R5, le chemin par R3 et R4 compte 3 sauts.)

**Question 5.** PC A01 $\to$ Switch A $\to$ R1 $\to$ R3 $\to$ R2 $\to$ Switch B $\to$ PC B01 (2 sauts entre R1 et R2, le minimum possible).

**Question 6.** Si R3 tombe en panne, les liaisons R1–R3, R2–R3 et R3–R4 disparaissent. Le seul chemin restant est R1 $\to$ R4 $\to$ R5 $\to$ R2 (3 sauts).

**Question 7.**

| Type de connexion | Débit (bit/s)  | Coût                |
|:------------------|:---------------|:--------------------|
| Ethernet          | 10<sup>7</sup> | $10^8/10^7 = 10$    |
| Fast Ethernet     | 10<sup>8</sup> | $10^8/10^8 = 1$     |
| Fibre             | 10<sup>9</sup> | $10^8/10^9 = 0{,}1$ |

**Question 8.** Coûts des chemins possibles de R1 à R4 :

- R1 – R4 (Ethernet) : $10$ ;

- R1 – R3 (fibre) puis R3 – R4 (Fast Ethernet) : $0{,}1 + 1 = 1{,}1$ ;

- R1 – R3 – R2 – R5 – R4 : $0{,}1 + 10 + 1 + 1 = 12{,}1$.

OSPF choisit le chemin de coût minimal : **R1 $\to$ R3 $\to$ R4**, de coût $1{,}1$ (alors qu’il compte un saut de plus que la liaison directe).

**Question 9.** La fonction `ajouter_route` ajoute la route à la liste sans jamais comparer la longueur de `liste_routes` à `MAX_ROUTES` (la constante n’est utilisée nulle part) : on peut appeler la fonction autant de fois qu’on veut et la liste dépasse alors 5 routes. De plus, `liste_routes` est une variable globale que n’importe quelle partie du programme peut modifier directement.

**Question 10.**

```text
class Routage:
    def __init__(self, capacite = 5):
        self.capacite = capacite
        self.routes = []

    def ajouter(self, route):
        if len(self.routes) < self.capacite:
            self.routes.append(route)
        else:
           print("Erreur : capacité maximale atteinte")
```

**Question 11.**

```text
    def afficher(self):
        for route in self.routes:
            for routeur in route:
                print(routeur)
            print("---")
```

<span id="sb-2026-Metropole-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Mélange aléatoire**

**Question 1.** `melangee[2]` est la troisième ligne de la grille, `[2, 10, 9, 4]` ; `melangee[2][1]` en est le deuxième élément : il vaut `10`.

**Question 2.** `range(16)` produit les entiers de 0 à 15. Il faut faire commencer la plage à 1 et la terminer à 16 inclus :

```text
valeurs = [k for k in range(1, 17)]
```

**Question 3.** `shuffle` modifie la liste en place et renvoie `None` : il ne faut pas réaffecter son résultat à `valeurs`. On écrit simplement :

```text
shuffle(valeurs)
```

**Question 4.**

```text
    assert len(valeurs) == n * n
```

**Question 5.** L’élément de la ligne `i` et de la colonne `j` se trouve à l’indice `i * n + j` de la liste aplatie (on saute `i` lignes complètes de `n` éléments) :

```text
            grille[i][j] = valeurs[i * n + j]
```

`en_grille([1, 2, 3, 4], 2)` renvoie alors `[[1, 2], [3, 4]]`.

**Partie B : Grille résoluble**

**Question 6.** La liste aplatie est `[1, 2, …, 13, 16, 15, 14]`. Les seules inversions sont les couples de valeurs $(16, 15)$, $(16, 14)$ et $(15, 14)$ : il y a 3 inversions. La tuile vide (16) est sur la dernière ligne, à 2 colonnes du coin inférieur droit : la distance vaut $0 + 2 = 2$. La somme $3 + 2 = 5$ est impaire : la grille **n’est pas résoluble**.

**Question 7.** Par exemple, la liste `[2, 1, 4, 3]` compte 2 inversions (les couples d’indices $(0, 1)$ et $(2, 3)$) :

```text
assert compte_inversions([2, 1, 4, 3]) == 2
```

On peut aussi accepter : `assert compte_inversions([6, 9, 7, 8]) == 2` (exemple de l’énoncé).

**Question 8.** La boucle sur `j` doit ne parcourir que les indices strictement supérieurs à `i` (condition `i < j` de la définition). Telle qu’elle est écrite, la fonction compte chaque couple de valeurs distinctes une fois, dans un sens ou dans l’autre : elle renvoie toujours 6 pour une liste de 4 valeurs distinctes (même pour `[1, 2, 3, 4]`).

```text
def compte_inversions(valeurs):
    total = 0
    for i in range(len(valeurs)):
        for j in range(i + 1, len(valeurs)):
            if valeurs[i] > valeurs[j]:
                total = total + 1
    return total
```

**Question 9.** La tuile vide en ligne `i`, colonne `j` est séparée de `n - 1 - i` lignes et de `n - 1 - j` colonnes du coin inférieur droit (indices `n - 1`) :

```text
            if grille[i][j] == num_tuile_vide:
                return (n - 1 - i) + (n - 1 - j)
```

Pour la grille de droite de la figure 1, la fonction renvoie bien 5.

**Question 10.**

```text
def est_resoluble(valeurs, n):
    grille = en_grille(valeurs, n)
    inv = compte_inversions(valeurs)
    dis = distance_tuile_vide(grille, n)
    return (inv + dis) % 2 == 0
```

Vérification : la grille de droite de la figure 1 compte 73 inversions et sa distance vaut 5 ; $73 + 5 = 78$ est pair, la fonction renvoie `True`. Pour la grille de la question 6, elle renvoie `False`.

**Partie C : Mélange réaliste**

**Question 11.** L’indice 9 correspond à la case de la ligne 2, colonne 1 (en numérotant à partir de 0), car $9 = 2\times4 + 1$. Ses cases voisines sont celle du dessus (indice $9-4 = 5$), celle de gauche (8), celle de droite (10) et celle du dessous ($9+4 = 13$). Une valeur possible : `graphe_4_4[9]` vaut `[5, 8, 10, 13]` (dans n’importe quel ordre).

**Question 12.**

```text
    for k in range(nb_dep):
        prochaine = choice(graphe[actuelle])
        valeurs[actuelle] = valeurs[prochaine]
        valeurs[prochaine] = num_tuile_vide
```

À chaque étape, on choisit au hasard une case voisine de la tuile vide, on y prend la tuile pour la placer dans la case `actuelle`, et la tuile vide prend sa place.

Remarque : la ligne 4 du sujet construit la liste des entiers de 0 à 15 au lieu de 1 à 16 (même erreur qu’à la question 2), la grille obtenue ne serait alors pas valide. On lit `valeurs = [i for i in range(1, n*n + 1)]` ; avec cette lecture, la fonction renvoie toujours une grille de taquin valide et résoluble (vérifié sur 500 mélanges aléatoires).

<span id="sb-2026-Metropole-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Une clé primaire doit identifier de façon unique chaque ligne de la table. Or deux salariés de l’entreprise peuvent avoir les mêmes nom et prénom (homonymes) : le couple (`nom`, `prenom`) ne garantit pas l’unicité. On utilise donc un identifiant numérique `id_utilisateur`.

**Question 2.** Les deux attributs de `inscription` sont des clés étrangères : `trajet` référence `id_trajet` de la table `trajet` et `passager` référence `id_utilisateur` de la table `utilisateur`. Une clé étrangère prend ses valeurs parmi celles de la clé qu’elle référence, elle a donc le même domaine : ce sont des entiers.

Remarque : le schéma ne souligne aucun attribut de `inscription` ; sa clé primaire est naturellement le couple (`trajet`, `passager`).

**Question 3.**

```text
SELECT COUNT(*)
FROM inscription
WHERE trajet = 1291;
```

Sur l’extrait donné, cette requête renvoie 3.

**Question 4.**

```text
SELECT *
FROM trajet
WHERE arrivee = 'Nancy'
  AND heure > '2026-06-19 00:00:00'
  AND heure < '2026-06-20 00:00:00'
ORDER BY heure;
```

Sur l’extrait : trajets 1292 (7 h 45) puis 1293 (8 h 00).

**Question 5.**

```text
INSERT INTO trajet
VALUES (1295, 'Nancy', 'Allain', '2026-06-19 17:45:00', 3, 25);
```

**Question 6.**

```text
UPDATE trajet
SET heure = '2026-06-19 18:40:00'
WHERE id_trajet = 1294;
```

**Question 7.** L’attribut `trajet` de la table `inscription` est une clé étrangère qui référence la clé primaire `id_trajet` de la table `trajet`. Or la table `inscription` contient la ligne (1296, 18) : le passager 18 (Basil Nguema) est inscrit sur le trajet 1296. Supprimer ce trajet (la ligne « parent ») laisserait une inscription (ligne « enfant ») faisant référence à un trajet inexistant, ce qui violerait la contrainte d’intégrité référentielle : le SGBD refuse donc la suppression. Il faut d’abord supprimer les inscriptions de ce trajet (`DELETE FROM inscription WHERE trajet = 1296;`), puis le trajet lui-même.

**Question 8.**

```text
SELECT DISTINCT utilisateur.nom, utilisateur.prenom
FROM utilisateur
JOIN inscription ON inscription.passager = utilisateur.id_utilisateur
JOIN trajet ON inscription.trajet = trajet.id_trajet
WHERE trajet.conducteur = 25;
```

`DISTINCT` évite de répéter un passager transporté plusieurs fois. Sur l’extrait (trajets 1291 et 1295) : Mizab Yasmine, Rey Maxime, Fabre Clément.

**Partie B**

**Question 9.**

```text
graphe = {
    "A": ["P1", "P2", "P3"],
    "C": ["P1", "P2"],
    "M": ["P2", "P3", "V"],
    "V": ["M"],
    "P1": ["C", "A"],
    "P2": ["C", "A", "M"],
    "P3": ["A", "M"]
}
```

**Question 10.** Une file fonctionne selon le principe « premier entré, premier sorti » (FIFO) : les éléments sont insérés à une extrémité (la queue) et extraits à l’autre (la tête), dans l’ordre où ils ont été insérés.

**Question 11.** Avec le dictionnaire de la question 9, les sommets sont insérés dans l’ordre :

$$\text{P1},\ \text{C},\ \text{A},\ \text{P2},\ \text{P3},\ \text{M},\ \text{V}.$$

(P1 au départ ; ses voisins C et A ; puis P2, voisin non atteint de C ; puis P3, voisin non atteint de A ; puis M, voisin de P2 ; enfin V, voisin de M.) D’autres ordres sont possibles selon l’ordre des voisins dans les listes, par exemple P1, A, C, P2, P3, M, V.

**Question 12.** Il s’agit d’un **parcours en largeur** (BFS) : la file fait explorer les sommets par distance croissante au sommet de départ.

**Question 13.**

```text
    dico = dico_distance(graphe, sommet)
    ex = 0
    for s in dico:
        if dico[s] > ex:
            ex = dico[s]
    return ex
```

**Question 14.** On cherche le point de rendez-vous qui minimise la plus grande distance (en nombre d’arêtes) à parcourir par l’un des quatre covoitureurs. Distances obtenues avec `dico_distance` :

| Départ |  A  |  C  |  M  |  V  | Distance maximale | Excentricité |
|:------:|:---:|:---:|:---:|:---:|:-----------------:|:------------:|
|   P1   |  1  |  1  |  3  |  4  |         4         |      4       |
|   P2   |  1  |  1  |  1  |  2  |         2         |      2       |
|   P3   |  1  |  3  |  1  |  2  |         3         |      3       |

Le meilleur point de rendez-vous est **P2** : son excentricité (2) est la plus petite, aucun des quatre n’a plus de 2 arêtes à parcourir pour le rejoindre. On peut aussi accepter la somme des distances aux quatre domiciles comme indicateur : 9 pour P1, 5 pour P2, 7 pour P3, ce qui désigne aussi P2.

## Corrigé — session 2026 — Antilles-Guyane, jour 1

<span id="sb-2026-AntillesGuyane-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-AntillesGuyane-J1)

<span id="sb-2026-AntillesGuyane-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Deux avantages d’un SGBD sur un tableur (deux parmi) :

- le SGBD garantit l’*intégrité* des données : types des attributs, unicité des clés primaires, clés étrangères (impossible d’enregistrer une commande pour un client inexistant) ;

- il évite la *redondance* : le nom d’un client ou le prix d’une pizza n’est écrit qu’une seule fois, et non recopié sur chaque ligne de commande (pas d’incohérence lors d’une modification) ;

- il gère les *accès simultanés* de plusieurs utilisateurs (transactions) ;

- il gère la *sécurité* : droits d’accès différents selon les utilisateurs ;

- il permet d’interroger efficacement de grandes quantités de données avec le langage SQL.

**Question 2.** Non : `num` est la clé primaire de la relation `pizza`, donc deux pizzas distinctes ont forcément des numéros différents (contrainte d’unicité de la clé primaire), quels que soient leur prix et leur couleur.

**Question 3.** Dans la relation `commande`, l’attribut `id_client` est une clé étrangère qui référence l’attribut `id` de la relation `client`.

On peut aussi citer : `num_pizza` de la relation `commande`, qui référence l’attribut `num` de la relation `pizza`.

**Question 4.** La requête renvoie les prix des pizzas de couleur Bianca (pizzas 2 et 4) :

| `prix` |
|:------:|
|  11.5  |
|  15.5  |

**Question 5.**

```text
SELECT couleur FROM pizza WHERE prix > 15;
```

Sur l’extrait, on obtient : Bianca.

**Question 6.**

```text
SELECT DISTINCT client.prenom
FROM client
JOIN commande ON client.id = commande.id_client
WHERE commande.livraison = 1 AND commande.paiement = 0;
```

Sur l’extrait, on obtient : Raffaele.

**Question 7.**

```text
SELECT AVG(pizza.prix)
FROM commande
JOIN pizza ON pizza.num = commande.num_pizza
JOIN client ON client.id = commande.id_client
WHERE client.nom = 'Esposito';
```

Sur l’extrait : $(11{,}5 + 12{,}5 + 11{,}5) / 3 \approx 11{,}83$.

**Question 8.**

```text
UPDATE commande SET livraison = 1 WHERE code = 42365;
```

**Question 9.** Il faut d’abord créer le client, puis la commande : la commande fait référence au client par la clé étrangère `id_client`, qui doit donc déjà exister (dans l’ordre inverse, l’insertion de la commande est refusée).

```text
INSERT INTO client VALUES (107, 'Girasole', 'Emanuele');
INSERT INTO commande VALUES (42366, 107, 2, '2025-01-03', 0, 0);
```

Au moment de la commande, la pizza n’est encore ni livrée ni payée (`livraison` et `paiement` valent 0).

**Question 10.** Des commandes (codes 42364 et 42365) font référence à la pizza numéro 1 par la clé étrangère `num_pizza`. La supprimer violerait la contrainte d’intégrité référentielle : le SGBD refuse la suppression (ou, si la contrainte n’est pas contrôlée, ces commandes feraient référence à une pizza qui n’existe plus et on perdrait leur prix). Il faudrait d’abord supprimer ou modifier les commandes concernées, ou plutôt marquer la pizza comme « retirée de la vente » sans la supprimer.

**Question 11.** Les clés primaires sont soulignées, les clés étrangères précédées de #.

`ingredient`(`id_ingredient` : entier, `nom` : texte)

`composition`(`#num_pizza` : entier, `#id_ingredient` : entier)

Dans `composition`, la clé primaire est le couple (`num_pizza`, `id_ingredient`) ; `num_pizza` référence `pizza(num)` et `id_ingredient` référence `ingredient(id_ingredient)`.

**Question 12.** Problèmes : la base devient accessible depuis n’importe où, donc exposée à des attaques (accès non autorisé, vol des données personnelles des clients, modification ou suppression des données, injection SQL, saturation du serveur) ; ces données personnelles relèvent du RGPD.

Précautions : ne pas exposer directement la base mais passer par une application web ; authentifier les clients (identifiant et mot de passe) et ne leur donner qu’un droit de lecture sur leurs propres commandes ; chiffrer les échanges (HTTPS) ; utiliser des requêtes préparées contre l’injection SQL ; protéger le serveur par un pare-feu ; faire des sauvegardes régulières.

<span id="sb-2026-AntillesGuyane-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A.**

**Question 1.** À chaque appel, on retire le dernier élément `e` de la liste et on ajoute à l’accumulateur les copies de ses sous-listes précédées de `e`.

| Appel | liste | accumulateur |
|:---|:---|:---|
| appel initial | \[9, 3, 7\] | \[\[\]\] |
| 1er sous-appel | \[9, 3\] | \[\[\], \[7\]\] |
| 2nd sous-appel | \[9\] | \[\[\], \[7\], \[3\], \[3, 7\]\] |
| dernier sous-appel | \[\] | \[\[\], \[7\], \[3\], \[3, 7\], \[9\], \[9, 7\], \[9, 3\], \[9, 3, 7\]\] |

Le dernier sous-appel renvoie cet accumulateur : les $2^3 = 8$ sous-listes de `[9, 3, 7]`.

**Question 2.**

```text
def sous_listes(liste: list, accumulateur = [[]]):
    if len(liste) ==  0:
        return accumulateur
    element = liste.pop()
    tmp = []
    for sous_liste in accumulateur:
        tmp.append([element] + sous_liste)
    return sous_listes(liste, accumulateur + tmp)
```

*Remarque.* L’instruction `liste.pop()` vide la liste passée en argument : après l’appel `lcs_force_brute(L_1, L_2)`, dont le résultat reste correct, la liste `L_1` de l’appelant est vide. On l’évite en appelant `sous_listes(liste_1[:])`.

**Question 3.** Une liste de $m$ éléments possède $2^m$ sous-listes (chaque élément est gardé ou non) : `sous_listes` en construit $2^m$, et `lcs_force_brute` appelle `est_extraite` pour chacune d’elles, chaque appel parcourant jusqu’à $n$ éléments de `liste_2`. Le coût est donc de l’ordre de $n \times 2^m$ : il est exponentiel en la longueur de `liste_1`. Chaque élément ajouté double le temps de calcul (et la mémoire occupée par les sous-listes) ; avec $m = 50$, il y aurait déjà plus de $10^{15}$ sous-listes à tester.

**Partie B.**

*Remarque.* Comme le signale le sujet par ses exemples, il faut lire $0 \leq m' \leq m$ et $0 \leq n' \leq n$ (les appels `lcs(L_1, m-1, L_2, n)` et `lcs(L_1, m, L_2, n-1)` utilisent $n' = n$ ou $m' = m$).

**Question 4.** L’appel renvoie une plus longue sous-liste commune à `[9]` et `[9]`, soit `[9]`.

**Question 5.** Si `L_1[m-1]` et `L_2[n-1]` sont égaux, une LCS des deux listes s’obtient en ajoutant cet élément commun à la fin d’une LCS des deux listes privées de leur dernier élément :

`lcs(L_1, m, L_2, n) = lcs(L_1, m-1, L_2, n-1) + [L_1[m-1]]`

Exemple : `lcs([9, 3, 7, 5, 8], 4, [9, 7, 8], 2)` vaut `[9, 7]`, d’où la LCS `[9, 7] + [8] = [9, 7, 8]`.

**Question 6.** La fonction `aux` s’appelle elle-même dans son propre corps : appel `aux(liste_x, index_x-1, liste_y, index_y-1)` lorsque les éléments sont égaux, et les deux appels qui calculent `resultat_1` et `resultat_2` sinon. Elle est donc récursive (avec un cas de base : un des indices est négatif, on renvoie `[]`).

**Question 7.** Deux risques lorsque les listes sont très grandes :

- *dépassement de la pile d’appels* : chaque appel diminue un seul des indices de 1, la profondeur de récursion peut atteindre $m + n$. Python limite cette profondeur (environ 1000 par défaut) : on obtient une erreur `RecursionError` (vérifié avec deux listes de 3000 éléments) ;

- *temps de calcul exponentiel* : lorsque les derniers éléments diffèrent, il y a deux appels récursifs qui recalculent de nombreuses fois les mêmes sous-problèmes `aux(…, i, …, j)` ; le nombre d’appels explose (déjà plus de 5 millions d’appels pour deux listes de 12 éléments sans élément commun).

**Question 8.** On utilise la *programmation dynamique* : chaque sous-problème (longueurs $i$ et $j$ des débuts de listes) n’est calculé qu’une seule fois et son résultat est mémorisé. En procédant de bas en haut (de façon itérative), on supprime aussi les appels récursifs, donc le risque de dépassement de la pile. Le coût devient de l’ordre de $m \times n$.

```text
def lcs_bottom_up(liste_x, liste_y):
    m = len(liste_x)
    n = len(liste_y)
    # t[i][j] : une LCS des i premiers éléments de liste_x
    # et des j premiers éléments de liste_y
    t = [[[] for j in range(n + 1)] for i in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if liste_x[i - 1] == liste_y[j - 1]:
                t[i][j] = t[i - 1][j - 1] + [liste_x[i - 1]]
            elif len(t[i - 1][j]) >= len(t[i][j - 1]):
                t[i][j] = t[i - 1][j]
            else:
                t[i][j] = t[i][j - 1]
    return t[m][n]
```

Par exemple, `lcs_bottom_up([9, 3, 7, 5, 8], [9, 7, 8, 3, 7, 3])` renvoie `[9, 3, 7]`, une des deux LCS de longueur 3.

On peut aussi accepter : une version récursive avec *mémoïsation* (dictionnaire indexé par le couple d’indices), qui supprime les recalculs mais garde une profondeur de récursion de l’ordre de $m + n$ (il faut alors aussi augmenter la limite de récursion avec `sys.setrecursionlimit`).

<span id="sb-2026-AntillesGuyane-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Avec RIP, on minimise le nombre de routeurs traversés :

R1 $\to$ R2 $\to$ R3 $\to$ R8

(4 routeurs ; tout autre chemin, par exemple par R4, R6 et R7, en traverse davantage).

**Question 2.** Avec OSPF, on minimise la somme des coûts. Les liaisons Bob–R1 et R5–Alice n’ont pas de coût indiqué (voir la remarque du sujet) : elles sont communes à tous les chemins, on compare donc les chemins de R1 à R5.

R1 $\to$ R2 $\to$ R3 $\to$ R7 $\to$ R6 $\to$ R4 $\to$ R5

Comparaison : R1-R2-R4-R5 coûte $1 + 10 + 1 = 12$ ; R1-R2-R3-R6-R4-R5 coûte $1 + 1 + 1 + 0{,}01 + 1 = 4{,}01$ ; le chemin retenu coûte moins (question 3).

**Question 3.** Coût $= 1 + 1 + 0{,}1 + 0{,}1 + 0{,}01 + 1 = 3{,}21$ (liaisons R1-R2, R2-R3, R3-R7, R7-R6, R6-R4, R4-R5).

**Question 4.** Les routeurs voisins de R3 (R2, R6, R7, R8) constatent qu’il ne répond plus ; les tables de routage sont recalculées (RIP : échanges périodiques entre voisins ; OSPF : diffusion du changement d’état des liens) et les paquets empruntent d’autres chemins. Bob peut toujours communiquer :

- vers Alice : R1 $\to$ R2 $\to$ R4 $\to$ R5, seul chemin restant (c’était déjà le chemin RIP ; avec OSPF, le coût passe de 3,21 à 12) ;

- vers le serveur DNS : R1 $\to$ R2 $\to$ R4 $\to$ R6 $\to$ R7 $\to$ R8, seul chemin restant (coût 11,12).

La communication est donc maintenue (le réseau est redondant), mais elle passe par la liaison R2-R4 de coût 10, c’est-à-dire de faible débit : elle est plus lente. Pendant le recalcul des tables, quelques paquets peuvent être perdus.

**Question 5.** Le protocole HTTPS (HTTP sécurisé par TLS).

**Question 6.** La clé symétrique sert à la fois à chiffrer et à déchiffrer : Bob chiffre avec elle les données qu’il envoie et Alice les déchiffre avec la même clé (et inversement). Un tiers qui intercepte les messages sans posséder cette clé ne peut pas les lire. Le chiffrement symétrique, rapide, est utilisé pour toute la suite de la communication.

**Question 7.** Alice envoie sa clé publique à Bob (elle peut être connue de tous) et garde sa clé privée secrète. Bob chiffre la clé symétrique avec la clé publique d’Alice et envoie le résultat. Seule la clé privée d’Alice permet de déchiffrer ce message : Alice récupère la clé symétrique, et un tiers qui intercepte le message ne peut pas la retrouver.

**Question 8.** *Seule Alice accède à la clé symétrique* : l’ensemble (clé symétrique, signature) est chiffré avec la clé publique d’Alice, et seule la clé privée d’Alice, qu’elle est la seule à posséder, permet de le déchiffrer.

*Authenticité* : Alice déchiffre la signature avec la clé publique de Bob et obtient le condensé ; elle calcule elle-même le condensé de la clé symétrique reçue et compare. S’ils sont égaux, la signature a été produite avec la clé privée de Bob, que lui seul possède : l’envoi vient bien de Bob, et la clé symétrique n’a pas été modifiée en route.

*Remarque.* Cette certitude suppose que la clé publique reçue est bien celle de Bob : elle lui est envoyée sans certificat, et un attaquant placé entre eux pourrait lui substituer la sienne. En pratique, l’authenticité d’une clé publique est garantie par un certificat signé par une autorité de certification. Une réponse qui relève cette limite est à accepter.

**Partie B**

**Question 9.**

```text
def somme(tab):
    s = 0
    for x in tab:
        s = s + x
    return s
```

**Question 10.**

```text
def permuter(tab, i, j):
    tmp = tab[i]
    tab[i] = tab[j]
    tab[j] = tmp
```

**Question 11.** On échange le premier et le dernier élément, puis le deuxième et l’avant-dernier, etc.

```text
def inverser(tab):
  for i in range(len(tab) // 2):
    permuter(tab, i, len(tab) - 1 - i)
```

**Question 12.**

```text
from random import randint
def generer_sac():
  '''
  renvoie un sac (8 entiers)
  : return (list) un sac
  '''
  sac = [randint(1, 5)]
  for i in range(7):
    s = somme(sac)
    nouvel_entier = randint(s + 1, 2 * s)
    sac.append(nouvel_entier)
  inverser(sac)
  return sac
```

(Les fonctions `somme` et `inverser` sont dans le même module `outils`.)

**Partie C**

**Question 13.**

```text
import outils
class Cle_symetrique():
  def __init__(self):
    self.sac = outils.generer_sac()
```

**Question 14.**

```text
def chiffrer(self, octet):
  '''
  renvoie le chiffrement de octet
  : paramètre octet (list) un tableau de huit 0 ou 1
  : return (int)
  '''
  tab_produits = []
  for i in range(len(octet)):
    produit = octet[i] * self.sac[i]
    tab_produits.append(produit)
  s = outils.somme(tab_produits)
  return s
```

**Question 15.** Avec le sac `[568, 205, 71, 32, 10, 6, 2, 1]` :

| `i` | entier à déchiffrer | `sac[i]` |  comparaison   |             bit             |
|:---:|:-------------------:|:--------:|:--------------:|:---------------------------:|
|  0  |         688         |   568    | $688 \geq 568$ | 1 (reste $688 - 568 = 120$) |
|  1  |         120         |   205    |  $120 < 205$   |              0              |
|  2  |         120         |    71    | $120 \geq 71$  |        1 (reste 49)         |
|  3  |         49          |    32    |  $49 \geq 32$  |        1 (reste 17)         |
|  4  |         17          |    10    |  $17 \geq 10$  |         1 (reste 7)         |
|  5  |          7          |    6     |   $7 \geq 6$   |         1 (reste 1)         |
|  6  |          1          |    2     |    $1 < 2$     |              0              |
|  7  |          1          |    1     |   $1 \geq 1$   |         1 (reste 0)         |

On obtient bien `[1, 0, 1, 1, 1, 1, 0, 1]`.

**Question 16.**

```text
def dechiffrer(self, entier):
  '''
  renvoie l'octet dont le chiffrement est entier
  : paramètre entier (int)
  : return (list) un tableau de huit 0 ou 1
  '''
  octet = []
  for i in range(8):
    if entier >= self.sac[i]:
      octet.append(1)
      entier = entier - self.sac[i]
    else:
      octet.append(0)
  return octet
```

Vérification : avec le sac de l’exemple, `dechiffrer(688)` renvoie `[1, 0, 1, 1, 1, 1, 0, 1]` ; pour des sacs tirés au hasard, `dechiffrer` retrouve chacun des 256 octets à partir de son chiffrement (chaque élément du sac est plus grand que la somme des suivants).

## Corrigé — session 2026 — Antilles-Guyane, jour 2

<span id="sb-2026-AntillesGuyane-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-AntillesGuyane-J2)

<span id="sb-2026-AntillesGuyane-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** La relation `reservation` a deux clés étrangères :

- `id_client`, qui référence la clé primaire `id_client` de la relation `client` (le client qui a réservé) ;

- `id_salle`, qui référence la clé primaire `id_salle` de la relation `salle` (la salle réservée).

Leurs valeurs doivent correspondre à un client et à une salle existants.

**Question 2.** Les salles de plus de 5 places sont Ravel, RA et RB ; triées par tarif croissant (300, 350, 2300), on obtient :

| `intitule` |
|:----------:|
|     RB     |
|     RA     |
|   Ravel    |

**Question 3.**

```text
SELECT DISTINCT id_salle FROM reservation
WHERE date > '2023-12-31';
```

Sur l’extrait, on obtient 3 et 4. On accepte aussi `date >= ’2024-01-01’`.

**Question 4.** Le client doit être inséré avant la réservation qui le référence (clé étrangère) :

```text
INSERT INTO client VALUES (3, 'EN', '0144624055');
INSERT INTO reservation VALUES (5, 3, 4, '2024-06-12', 1);
```

**Question 5.**

```text
UPDATE salle SET nb_places = 95 WHERE intitule = 'Ravel';
```

*Remarque.* Dans la table, l’intitulé est écrit `Ravel` : avec `WHERE intitule = ’RAVEL’` (casse de l’énoncé), aucune ligne ne serait modifiée, les comparaisons de chaînes étant sensibles à la casse. Le plus sûr est d’utiliser la clé primaire : `WHERE id_salle = 2`.

**Question 6.**

```text
SELECT SUM(duree) FROM reservation WHERE id_salle = 6;
```

**Question 7.**

```text
SELECT DISTINCT client.societe
FROM client
JOIN reservation ON client.id_client = reservation.id_client
JOIN salle ON salle.id_salle = reservation.id_salle
WHERE salle.type = 'Réunion';
```

Sur l’extrait, on obtient : FleursJ.

**Partie B**

**Question 8.** Attribut : par exemple `intitule` (ou `type_salle`, `nb_places`, `tarif`, `dispo`, `occupant`). Méthode : `reserver` (le constructeur `__init__` est aussi une méthode).

**Question 9.**

```text
    def liberer(self):
        self.dispo = True
        self.occupant = ""
```

**Question 10.**

```text
def salles_dispos(liste_salles):
    res = []
    for salle in liste_salles:
        if salle.dispo:
             res.append(salle.intitule)
    return res
```

Avec la liste de l’énoncé (B1 et RAVEL réservées), `salles_dispos(liste_salles)` renvoie `[’RA’, ’B2’, ’RB’]`.

**Question 11.** La méthode `reserver` renvoie le tarif de la salle lorsqu’elle était disponible, ce qui est le cas ici.

```text
    def ajouter_reservation(self, salle):
        if salle.dispo:
            self.liste_salles.append(salle)
            self.prix_total = self.prix_total + salle.reserver(self.client)
            return True
        return False
```

<span id="sb-2026-AntillesGuyane-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Le sous-réseau qui relie R1 et R2 est 192.168.1.0/24 : les 24 premiers bits (les trois premiers octets) de l’adresse de chaque machine de ce sous-réseau sont ceux de 192.168.1. L’adresse 192.168.2.3 commence par 192.168.2 : elle appartient au sous-réseau 192.168.2.0/24, pas à 192.168.1.0/24. R2 doit avoir dans ce sous-réseau une adresse de la forme 192.168.1.x (c’est 192.168.1.4).

**Question 2.** Pour chaque destination, la passerelle est l’adresse du routeur voisin (R3 : 10.1.6.1, R5 : 10.2.6.2, R6 : 192.168.2.1) dans le sous-réseau commun avec R4.

<table>
<thead>
<tr>
<th colspan="3" style="text-align: left;">Table de routage de R4</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">destination</td>
<td style="text-align: center;">passerelle</td>
<td style="text-align: center;">distance</td>
</tr>
<tr>
<td style="text-align: center;">10.1.6.0/24</td>
<td style="text-align: center;">connecté</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">10.2.6.0/24</td>
<td style="text-align: center;">connecté</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">192.168.2.0/24</td>
<td style="text-align: center;">connecté</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: center;">10.1.1.0/24</td>
<td style="text-align: center;">10.1.6.1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">192.168.4.0/24</td>
<td style="text-align: center;">192.168.2.1</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">10.2.7.0/24</td>
<td style="text-align: center;">10.2.6.2</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: center;">192.168.1.0/24</td>
<td style="text-align: center;">10.1.6.1</td>
<td style="text-align: center;">2</td>
</tr>
</tbody>
</table>

Il y a deux ex æquo, également acceptés : 10.2.7.0/24 est aussi à distance 1 par R6 (passerelle 192.168.2.1) ; 192.168.1.0/24 est aussi à distance 2 par R6 puis R2 (passerelle 192.168.2.1).

**Question 3.** Le coût est inversement proportionnel au débit : coût $\times$ débit est constant. Pour R3-R4 : $1 \times 10$ Gbit/s $= 10$. Pour R1-R2, de coût 20 :

$$\text{débit} = \frac{10}{20} = 0{,}5~\text{Gbit/s} = 500~\text{Mbit/s}.$$

**Question 4.** R1 $\to$ R2 $\to$ R6 $\to$ R5 (2 routeurs intermédiaires ; les autres chemins, par R3 et R4 ou par R6 et R4, en traversent 3).

**Question 5.** Sans la liaison R2-R6 : R1 $\to$ R2 $\to$ R3 $\to$ R4 $\to$ R5.

**Question 6.** On calcule le coût de chaque chemin de R1 à R5 :

- R1-R2-R6-R5 : $20 + 100 + 200 = 320$ ;

- R1-R2-R6-R4-R5 : $20 + 100 + 50 + 20 = 190$ ;

- R1-R2-R3-R4-R5 : $20 + 50 + 1 + 20 = 91$ ;

- R1-R2-R3-R4-R6-R5 : $20 + 50 + 1 + 50 + 200 = 321$.

Selon OSPF, le chemin est R1 $\to$ R2 $\to$ R3 $\to$ R4 $\to$ R5 (coût 91). Il traverse un routeur de plus que le chemin RIP R1-R2-R6-R5, mais il est beaucoup moins coûteux (91 contre 320) : il utilise des liaisons de meilleur débit.

**Question 7.** Deux routeurs sont reliés lorsqu’ils ont chacun une adresse dans un même sous-réseau /24 (mêmes trois premiers octets). Aux sept liaisons de départ s’ajoutent : R1-R7 (114.156.4.0), R1-R8 (178.115.8.0), R3-R7 (192.162.2.0), R5-R7 (12.14.8.0) et R6-R8 (10.7.2.0).

![](figures/151dd43bb23429cf.svg){ .tikz loading=lazy }

(Les sommets sont les routeurs, les arêtes les liaisons, étiquetées par l’adresse du sous-réseau /24 ; les coûts des nouvelles liaisons ne sont pas connus.)

**Partie B**

**Question 8.** L’itinéraire A, qui minimise le temps de parcours (somme des durées des tronçons, comme une somme de coûts), correspond au protocole OSPF. L’itinéraire B, qui minimise le nombre de villes traversées (comme le nombre de routeurs, ou de sauts), correspond au protocole RIP.

**Question 9.** V3, V2, V4, V1, V6, V5.

(Depuis V3, on visite ses voisins V2 et V4 ; puis les voisins non encore découverts de V2 : V1 et V6 ; puis ceux de V4 : V5.)

**Question 10.** Contenu de `precedent` au début de chaque tour de la boucle `while` (comme dans les lignes données) :

| Tour | Contenu de `precedent` |
|:---|:---|
| Tour n°1 | `{’V1’: None}` |
| Tour n°2 | `{’V1’: None, ’V2’: ’V1’}` |
| Tour n°3 | `{’V1’: None, ’V2’: ’V1’, ’V3’: ’V2’, ’V6’: ’V2’}` |
| Tour n°4 | `{’V1’: None, ’V2’: ’V1’, ’V3’: ’V2’, ’V6’: ’V2’, ’V4’: ’V3’}` |
| Après le tour n°4 | `{’V1’: None, ’V2’: ’V1’, ’V3’: ’V2’, ’V6’: ’V2’,` |
| (sortie de boucle) | `’V4’: ’V6’, ’V5’: ’V6’}` |

Au tour n°4, on traite V6 : ses voisins non visités V4 et V5 sont ajoutés (`precedent[’V4’]` est réécrit à `’V6’`) ; comme V5 est l’arrivée, `a_visiter` est vidée et la boucle s’arrête.

*Remarque.* La ligne « Tour n°3 » de l’énoncé est inexacte : au tour n°2, on traite V2 et *tous* ses voisins non visités, V3 et V6, sont ajoutés ; le contenu exact au début du tour n°3 contient donc aussi `’V6’: ’V2’` (trace vérifiée par exécution).

**Question 11.** On remonte les prédécesseurs depuis V5 : V5 $\leftarrow$ V6 $\leftarrow$ V2 $\leftarrow$ V1, puis on inverse la liste. La fonction renvoie `[’V1’, ’V2’, ’V6’, ’V5’]`.

<span id="sb-2026-AntillesGuyane-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.**

```text
effectif = {1: 3, 2: 4, 4: 1}
```

**Question 2.** `effectif[10] * prix[10]`

**Question 3.** `5 in effectif`

(Une longueur absente du stock n’est pas une clé du dictionnaire.)

**Question 4.**

```text
def valeur_stock(effectif):
  valeur_totale = 0
  for longueur in effectif :
    valeur_totale = valeur_totale + effectif[longueur] * prix[longueur]
  return valeur_totale
```

Par exemple, pour le stock de la question 1 : $3 \times 1 + 4 \times 5 + 1 \times 9 = 32$.

**Question 5.**

```text
def mise_a_jour(effectif, autre_effectif):
    for longueur in autre_effectif:
        if longueur in effectif:
            effectif[longueur] = effectif[longueur] + autre_effectif[longueur]
        else:
            effectif[longueur] = autre_effectif[longueur]
```

**Question 6.**

```text
def vendre(effectif, longueur):
    effectif[longueur] = effectif[longueur] - 1
    if effectif[longueur] == 0:
        del effectif[longueur]
```

(Les deux fonctions modifient le dictionnaire en place et ne renvoient rien ; les exemples de l’énoncé ont été vérifiés.)

**Partie B**

**Question 7.** Une planche de 4 m peut être vendue :

- entière : 9 € ;

- en 3 m + 1 m : $8 + 1 = 9$ € ;

- en 2 m + 2 m : $5 + 5 = 10$ € ;

- en 2 m + 1 m + 1 m : $5 + 1 + 1 = 7$ € ;

- en quatre planches de 1 m : $1 + 1 + 1 + 1 = 4$ €.

La valeur maximale d’une planche de 4 m est donc 10 €, en la coupant en deux planches de 2 m.

**Question 8.** Le cas d’arrêt est $n \leq 3$ : pour ces longueurs, les remarques de l’énoncé montrent qu’il vaut mieux ne pas découper la planche, donc `valmax(n) = prix[n]` sans appel récursif. Comme chaque appel récursif porte sur une longueur strictement plus petite, on finit toujours par atteindre ce cas.

**Question 9.**

```text
valmax(1) = prix[1] = 1
valmax(2) = prix[2] = 5
valmax(3) = prix[3] = 8
valmax(4) = max(prix[4], prix[3] + valmax(1), prix[2] + valmax(2),
                prix[1] + valmax(3))
          = max(9, 8 + 1, 5 + 5, 1 + 8) = 10
```

**Question 10.** Pour une planche de longueur $n \geq 4$, ou bien on la vend entière (`prix[n]`), ou bien on la découpe. Dans ce cas, on considère un des morceaux, de longueur $n - k$ avec $1 \leq k \leq n - 1$, vendu tel quel (`prix[n-k]`) ; le reste est une planche de longueur $k$, que l’on a intérêt à découper au mieux : elle rapporte au plus `valmax(k)`, et cette valeur est atteinte. La meilleure découpe rapporte donc le maximum de `prix[n]` et des valeurs `prix[n-k] + valmax(k)` pour $k$ allant de 1 à $n-1$, ce qui est la formule donnée.

**Question 11.**

```text
def valmax(n):
  if n <= 3 :
    return prix[n]
  else:
    maximum = prix[n]
    for longueur in range(1, n):
      maximum = max(maximum, prix[n - longueur] + valmax(longueur))
    return maximum
```

Valeurs obtenues pour $n = 1$ à $10$ : 1, 5, 8, 10, 13, 17, 18, 22, 25, 30 (vérifiées par une recherche exhaustive de toutes les découpes).

**Question 12.** L’appel `valmax(7)` appelle `valmax(longueur)` pour `longueur` allant de 1 à 6, donc une première fois `valmax(5)` directement. Il appelle aussi `valmax(6)`, qui appelle à son tour `valmax(1)` à `valmax(5)` : c’est le second appel de `valmax(5)`. Les appels `valmax(1)` à `valmax(4)` n’appellent jamais `valmax(5)`. Il y a donc exactement deux appels de `valmax(5)`, qui font deux fois le même calcul.

**Partie C**

**Question 13.**

```text
def valmax_dynamique(n):
  if memo[n] != -1 :
    maximum = memo[n]
  else:
    maximum = prix[n]
    for longueur in range(1, n):
      maximum = max(maximum, prix[n - longueur] + valmax_dynamique(longueur))
    memo[n] = maximum
  return maximum
```

**Question 14.** Après l’exécution de `valmax_dynamique(5)`, les valeurs `memo[1]` à `memo[5]` sont connues (`memo[4]` et `memo[5]` ont été calculées et mémorisées). L’appel `valmax_dynamique(6)` exécute la boucle pour `longueur` allant de 1 à 5 : il fait 5 appels récursifs, `valmax_dynamique(1)` à `valmax_dynamique(5)`, qui renvoient chacun directement la valeur mémorisée sans nouvel appel. Il y a donc 5 appels récursifs (6 appels en comptant l’appel initial).

**Question 15.** Le programme aurait fonctionné de la même façon et donné les mêmes résultats : pour $n \leq 3$, la valeur n’étant pas mémorisée, on la calcule par la boucle, et la formule générale donne encore `prix[n]` (par exemple `valmax_dynamique(1)` renvoie `prix[1]` car la boucle `range(1, 1)` est vide, et `valmax_dynamique(2)` renvoie le maximum de `prix[2]` et de `prix[1] + valmax_dynamique(1)`, soit $\max(5, 1 + 1) = 5$). La seule différence est que les valeurs pour 1, 2 et 3 seraient calculées (une seule fois chacune, puis mémorisées) au lieu d’être déjà fournies : quelques appels en plus (vérifié : 46 appels au lieu de 43 pour `valmax_dynamique(10)`). La case `memo[0]` n’est jamais utilisée.

**Question 16.** On utilise `valmax_dynamique` pour chaque longueur présente dans le stock (la variable `memo` étant initialisée, chaque valeur n’est calculée qu’une fois) :

```text
def valeur_max_stock(effectif):
    total = 0
    for longueur in effectif:
        total = total + effectif[longueur] * valmax_dynamique(longueur)
    return total
```

Par exemple, pour `effectif = {1: 3, 2: 4, 4: 1, 10: 2}`, on obtient $3 \times 1 + 4 \times 5 + 1 \times 10 + 2 \times 30 = 93$.

## Corrigé — session 2026 — Métropole (remplacement), jour 1

<span id="sb-2026-MetropoleRemplacement-J1-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-MetropoleRemplacement-J1)

<span id="sb-2026-MetropoleRemplacement-J1-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Partie A - **Gestion des termes et opérateurs de l’expression**

**Question 1.**

```text
    return len(s) == 1 and (s[0] == '+' or s[0] == '-' or s[0] == '*' or s[0] == '/')
```

**Question 2.** Par exemple `s_faux = ’abc’` : ce n’est pas un des quatre opérateurs (longueur 3) et `est_nombre(’abc’)` renvoie `False` car `’a’` n’est pas un chiffre. On peut aussi accepter `’4+’`, `’--’`, etc.

!!! remarque "Attention"

    La chaîne vide `’’` est à éviter : `est_nombre(’’)` lève une erreur `IndexError` (accès à `s[0]`) au lieu de renvoyer `False` (précondition « `s` non vide » absente de l’énoncé).

**Question 3.** On parcourt les caractères à partir de l’indice `deb` ; dès qu’un caractère n’est pas un chiffre, on renvoie `False`.

```text
def est_nombre_positif(s, deb):
    for i in range(deb, len(s)):
        if not est_chiffre(s[i]):
            return False
    return True
```

**Question 4.** Lignes 5, 9 et 10 complétées :

```text
def separe_elements(expression):
    sortie = []
    chaine = ''
    for c in expression:
        if c != ' ':
            chaine = chaine + c
        else:
            sortie.append(chaine)
            chaine = ''
    sortie.append(chaine)
    return sortie
```

La ligne 10 ajoute le dernier élément, qui n’est suivi d’aucun espace.

**Question 5.** On parcourt la liste de la fin vers le début, pour que le premier élément soit empilé en dernier et se trouve donc au sommet.

```text
def conversion_pile(liste):
    p = Pile()
    for i in range(len(liste) - 1, -1, -1):
        elt = liste[i]
        if not (est_nombre(elt) or est_operateur(elt)):
            return None
        p.empile(elt)
    return p
```

Partie B - **Évaluation d’une expression en notation polonaise inverse**

**Question 6.** États successifs de la pile de calcul (sommet en haut) pour `3 11 2 * -` : on empile 3, puis 11, puis 2 ; l’opérateur `*` remplace 11 et 2 par $11\times 2 = 22$ ; l’opérateur `-` remplace 3 et 22 par $3-22=-19$.

![](figures/e072b1f19efb6511.svg){ .tikz loading=lazy }

(sous chaque pile : l’élément de l’expression qui vient d’être traité)

Le résultat est $-19$.

**Question 7.** `p_calcul.depile()` (ou `p_calcul.examine()`) : le résultat est le seul élément de la pile de calcul.

**Question 8.** Le sommet de la pile de calcul est le second terme de l’opération (dans la figure 1, 11 est au-dessus de 3 et on calcule $3-11$) : on dépile donc `terme2` en premier.

```text
def traite_operateur(p_entree, p_calcul):
    operateur = p_entree.depile()
    terme2 = p_calcul.depile()
    terme1 = p_calcul.depile()
    res = calcule(terme1, operateur, terme2)
    p_calcul.empile(res)
```

**Question 9.**

```text
def evaluation(expression):
    p_entree = conversion_pile(separe_elements(expression))
    p_calcul = Pile()
    while not p_entree.est_vide():
        if est_operateur(p_entree.examine()):
            traite_operateur(p_entree, p_calcul)
        else:
            traite_nombre(p_entree, p_calcul)
    return p_calcul.depile()
```

Par exemple `evaluation(’3 11 - 2 *’)` renvoie `’-16’` et `evaluation(’3 11 2 * -’)` renvoie `’-19’`.

<span id="sb-2026-MetropoleRemplacement-J1-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Question 1.** Le code de `B` est $66 = 64 + 2$, soit en hexadécimal `42` : le code binaire sur 8 bits est `0100 0010` ($4 =$ `0100`, $2 =$ `0010`).

**Question 2.** D’après la figure 1 : `o` = `00`, `B` = `01`, `n` = `100`, `j` = `101`, `u` = `110`, `r` = `111`. Donc `Bonjour` se code

`01 00 100 101 00 110 111`, c’est-à-dire `010010010100110111`,

soit 18 bits au lieu de 56.

**Question 3.** Dans `Perrine`, `e` et `r` apparaissent deux fois, les autres lettres une fois ; à égalité, on garde l’ordre d’apparition (`P`, `e`, `r`, `i`, `n`).

| Caractère            | `e` | `r` | `P` | `i` | `n` | Total (poids) |
|:---------------------|:---:|:---:|:---:|:---:|:---:|:-------------:|
| Nombre d’occurrences |  2  |  2  |  1  |  1  |  1  |       7       |

Arbre de codage obtenu avec la fonction `couper` (poids 7, on coupe dès que la partie gauche atteint $7 // 2 = 3$, d’où `e, r` (4) \| `P, i, n` (3), etc.) :

![](figures/64b2518b8b236aee.svg){ .tikz loading=lazy }

Codes : `e` = `00`, `r` = `01`, `P` = `10`, `i` = `110`, `n` = `111` (`Perrine` se code alors sur 16 bits).

!!! remarque "Attention"

    La règle de découpage écrite à l’étape 3 est ambiguë. On a suivi ici la fonction `couper` donnée plus loin, qui reproduit la figure 1. Si l’on n’ajoute un caractère à gauche que lorsque, après ajout, la partie gauche ne dépasse pas le reste, on obtient un autre arbre, également accepté : `e` \| `r, P, i, n`, puis `r` \| `P, i, n`, puis `P` \| `i, n`, d’où les codes `e` = `0`, `r` = `10`, `P` = `110`, `i` = `1110`, `n` = `1111`.

**Question 4.**

```text
def calculer_nb_occ(texte):
    dico_occ = {}
    for c in texte:
        if c in dico_occ.keys():
            dico_occ[c] = dico_occ[c] + 1
        else:
            dico_occ[c] = 1
    return dico_occ
```

**Question 5.** Le poids du tableau est $4+2+2+1+1+1+1 = 12$, donc `demi_poids` vaut 6.

- Au départ `s = 0` et `i = 0` ; $0 < 6$ donc `s = 4`, `i = 1` ;

- $4 < 6$ donc `s = 4 + 2 = 6`, `i = 2` ;

- $6 < 6$ est faux : la boucle s’arrête.

La fonction renvoie `2` : le tableau est coupé en `n, a` (poids 6) et `o, S, h, -, F` (poids 6).

**Question 6.** La fonction `creer_arbre` est récursive car elle s’appelle elle-même (lignes 14 et 15) sur les deux sous-tableaux `tab_gauche` et `tab_droit`, plus petits que `tab_trie` ; le cas de base est un tableau d’un seul caractère.

**Question 7.**

```text
        caractere = tab_trie[0][0]
```

(`tab_trie[0]` est le seul couple du tableau, sa composante 0 est le caractère.)

**Question 8.**

```text
    tab_gauche = [tab_trie[k] for k in range(i)]
    tab_droit = [tab_trie[k] for k in range(i, len(tab_trie))]
```

On peut aussi accepter les tranches `tab_trie[:i]` et `tab_trie[i:]`.

**Question 9.**

```text
def decoder_avec_arbre(texte_code, racine):
    resultat = ''
    noeud_courant = racine
    for bit in texte_code:
        if bit == '0':
            noeud_courant = noeud_courant.gauche
        else:
            noeud_courant = noeud_courant.droit

        if noeud_courant.est_feuille():
            resultat = resultat + noeud_courant.valeur
            noeud_courant = racine
    return resultat
```

Avec l’arbre `arbre_ex`, `decoder_avec_arbre(’10111001000010000111011110100100’, arbre_ex)` renvoie bien `’Shannon-Fano’`.

<span id="sb-2026-MetropoleRemplacement-J1-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

Partie A

**Question 1.**

```text
class CompteBancaire:
    def __init__(self, nom, numero, solde_initial):
        self.nom = nom
        self.numero = numero
        self.solde = solde_initial
```

**Question 2.**

```text
compte_cara = CompteBancaire('Cara', 15083, 670.0)
```

**Question 3.**

```text
    def crediter(self, montant):
        self.solde = self.solde + montant
```

**Question 4.**

```text
compte_cara.crediter(100)
```

**Question 5.** Le virement n’est effectué que si le solde du compte courant est suffisant.

```text
    def effectuer_virement(self, compte_destinataire, somme_a_virer):
        if self.get_solde() >= somme_a_virer:
            self.debiter(somme_a_virer)
            compte_destinataire.crediter(somme_a_virer)
            return True
        else:
            return False
```

**Question 6.**

```text
def appliquer_frais_de_gestion(comptes, cout):
    for compte in comptes:
        compte.debiter(cout)
```

**Question 7.** (On lit « dont le *solde* est strictement négatif ».)

```text
def comptes_dans_le_rouge(comptes):
    resultat = []
    for compte in comptes:
        if compte.get_solde() < 0:
            resultat.append(compte)
    return resultat
```

**Question 8.** On cherche, parmi les comptes d’indices `i` à la fin, celui de plus grand solde, puis on l’échange avec le compte d’indice `i`.

```text
def trier_comptes(comptes):
    for i in range(len(comptes) - 1):
        jmax = i
        for j in range(i + 1, len(comptes)):
            if comptes[j].get_solde() > comptes[jmax].get_solde():
                 jmax = j
        # échange des cases
        comptes[i], comptes[jmax] = comptes[jmax], comptes[i]
```

**Question 9.** C’est le tri par sélection (ici, sélection du maximum pour un ordre décroissant).

**Question 10.** Le tri fusion, de coût en $O(n\log n)$ (contre $O(n^2)$ pour le tri par sélection). Il met en œuvre le paradigme « diviser pour régner » : on coupe la liste en deux moitiés, on trie chaque moitié récursivement, puis on fusionne les deux moitiés triées.

Partie B

**Question 11.**

```text
UPDATE client
SET email = 'alain.magot@client.gagnant'
WHERE id = 3512;
```

**Question 12.** Lecture la plus naturelle (virements émis depuis le compte `123456`) :

```text
SELECT SUM(montant)
FROM virement
WHERE emetteur = 123456;
```

!!! remarque "Attention"

    L’énoncé est ambigu : un client pouvant détenir plusieurs comptes, on accepte aussi la lecture « virements émis depuis *tous* les comptes du détenteur du compte `123456` », qui demande une double jointure (requête ci-dessous).

```text
SELECT SUM(virement.montant)
FROM virement
JOIN compte AS c1 ON virement.emetteur = c1.numero
JOIN compte AS c2 ON c1.detenteur = c2.detenteur
WHERE c2.numero = 123456;
```

**Question 13.**

```text
SELECT compte.numero
FROM compte
JOIN client ON compte.detenteur = client.id
WHERE client.nom = 'Richard Oise';
```

**Question 14.**

```text
INSERT INTO virement (ordre, emetteur, beneficiaire, montant)
VALUES (1122, 304050, 908070, 281.65);
```

**Question 15.** La requête échoue à cause des contraintes de référence (clés étrangères) : le client `3512` détient au moins un compte, dont l’attribut `detenteur` vaut `3512`. Supprimer le client laisserait ces comptes faire référence à un client qui n’existe plus, ce que le SGBD refuse. De même, les virements émis ou reçus par ces comptes font référence à leurs numéros.

Pour y remédier, il faut supprimer dans l’ordre inverse des références : d’abord les virements dont l’émetteur ou le bénéficiaire est un compte du client, puis les comptes du client (par exemple `DELETE FROM compte WHERE detenteur = 3512;`), et enfin le client lui-même. On peut aussi accepter : transférer les comptes à un autre détenteur (`UPDATE`) avant de supprimer le client, si l’on souhaite conserver l’historique des virements.

## Corrigé — session 2026 — Métropole (remplacement), jour 2

<span id="sb-2026-MetropoleRemplacement-J2-corr" class="ancre"></span> [$\uparrow$ sujet](sujets-de-bac-2023-2026.md#sb-2026-MetropoleRemplacement-J2)

<span id="sb-2026-MetropoleRemplacement-J2-c1" class="ancre"></span>

### Corrigé de l’exercice 1 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A : Base de données**

**Question 1.** Clé primaire de `salle` : `id_salle`. Clé étrangère : `id_etage`, qui fait référence à la clé primaire `id_etage` de la relation `etage`.

**Question 2.**

- Contrainte de domaine : `capacite` est un entier positif (et `nom_salle` une chaîne de caractères).

- Contrainte de relation (d’entité) : `id_salle` est une clé primaire, donc deux salles ne peuvent pas avoir le même `id_salle` (et il ne peut pas être vide).

- Contrainte de référence : la valeur de `id_etage` d’une salle doit exister comme `id_etage` dans la relation `etage`.

**Question 3.**

```text
SELECT adresse_rue
FROM batiment
WHERE ville = 'Paris';
```

**Question 4.**

```text
SELECT nom_salle, numero_etage, nom
FROM salle
JOIN etage ON salle.id_etage = etage.id_etage
JOIN batiment ON etage.id_batiment = batiment.id_batiment
WHERE ville = 'Paris';
```

**Question 5.**

```text
SELECT batiment.nom
FROM batiment
JOIN plan_evacuation ON plan_evacuation.id_batiment = batiment.id_batiment
WHERE plan_evacuation.nom_plan = 'Plan général bâtiment A';
```

(Sur l’extrait de données, on obtient `Bâtiment A`.)

**Question 6.** Il faut passer par la relation `posseder`, qui associe les salles aux issues.

```text
SELECT nom_salle, localisation
FROM salle
JOIN posseder ON salle.id_salle = posseder.id_salle
JOIN issue_de_secours ON posseder.id_issue = issue_de_secours.id_issue;
```

**Question 7.**

```text
SELECT localisation
FROM issue_de_secours
WHERE id_etage = 2 AND est_accessible = TRUE;
```

Sur l’extrait de données, cette requête ne renvoie aucune ligne : la seule issue de l’étage 2 (`Est`) n’est pas accessible.

**Partie B : Graphes et parcours d’évacuation**

**Question 8.** Le graphe est non orienté (chaque voisin apparaît dans les deux listes) :

![](figures/ef1a045c4b18d9bb.svg){ .tikz loading=lazy }

(F, la sortie, est entourée deux fois.)

**Question 9.** Plus courts chemins vers la sortie `F` :

| Salle | Plus court chemin | Distance |
|:-----:|:-----------------:|:--------:|
|   A   |   A – B – D – F   |    3     |
|   B   |     B – D – F     |    2     |
|   C   |   C – E – D – F   |    3     |
|   D   |       D – F       |    1     |
|   E   |     E – D – F     |    2     |
|   G   |   G – E – D – F   |    3     |

(Ces chemins sont les seuls de longueur minimale ; par exemple A – C – E – D – F est de longueur 4.)

**Question 10.** Il s’agit d’un parcours en largeur à partir de la sortie :

```text
    file.enfiler(sortie)
```

```text
                distances[v] = distances[s] + 1
                file.enfiler(v)
```

Avec ces lignes, `calculer_distances(batiment, ’F’)` renvoie bien `{’F’: 0, ’D’: 1, ’B’: 2, ’E’: 2, ’A’: 3, ’C’: 3, ’G’: 3}`.

<span id="sb-2026-MetropoleRemplacement-J2-c2" class="ancre"></span>

### Corrigé de l’exercice 2 (6 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** On applique XOR bit à bit (le résultat vaut 1 quand les deux bits sont différents) :

```text
              T : 0 1 0 1 0 1 0 0
              N : 0 1 0 0 1 1 1 0
message chiffré : 0 0 0 1 1 0 1 0
```

Le caractère chiffré a pour représentation binaire `00011010`.

**Question 2.**

|  A   |  B   | A XOR B | (A XOR B) XOR B |
|:----:|:----:|:-------:|:---------------:|
| `0`  | `0`  |   `0`   |       `0`       |
| `0`  | `1`  |   `1`   |       `0`       |
| `1`  | `0`  |   `1`   |       `1`       |
| `1`  | `1`  |   `0`   |       `1`       |

**Question 3.** La dernière colonne est égale à la colonne A : pour tous bits A et B, (A XOR B) XOR B = A. Bit à bit, si l’on chiffre un caractère avec la clé puis qu’on applique de nouveau XOR avec la *même* clé, on retrouve le caractère de départ. La même clé sert donc à chiffrer et à déchiffrer : le chiffrement est symétrique.

**Partie B**

**Question 4.** Dans la grille construite avec `SECRET` : `N` est en ligne 4, colonne 1 ; `S` en ligne 1, colonne 1 ; `I` en ligne 3, colonne 2. Le mot `NSI` est chiffré par `411132`.

**Question 5.** On découpe `222113` en `22 | 21 | 13` : ligne 2 colonne 2 donne `B`, ligne 2 colonne 1 donne `A`, ligne 1 colonne 3 donne `C`. Le message en clair est `BAC`.

**Question 6.**

```text
grille = Grille("SECRET")
message_chiffre = grille.chiffrer("NSI")
```

**Question 7.**

```text
            if c not in self.lettres:
                self.lettres.append(c)
```

**Question 8.** La colonne est donnée par le reste de la division de `i` par 5.

```text
    def generer_dicos(self):
        for i in range(len(self.lettres)):
            ligne = i//5 + 1
            col = i % 5 + 1
            lettre = self.lettres[i]
            coord = str(ligne) + str(col)
            self.l_vers_c[lettre] = coord
            self.c_vers_l[coord] = lettre
```

**Question 9.** Les caractères qui ne sont pas des clés de `l_vers_c` (comme l’espace) sont ignorés.

```text
    def chiffrer(self, message_clair):
        message_chiffre = ""
        for c in message_clair:
            if c in self.l_vers_c:
                message_chiffre += self.l_vers_c[c]
        return message_chiffre
```

On vérifie que `grille.chiffrer("UN EXEMPLE")` renvoie `’454112531235433412’`.

**Question 10.**

```text
def dechiffrer(self, message_chiffre):
    message_clair = ""
    for i in range(0, len(message_chiffre), 2):
        coord = message_chiffre[i] + message_chiffre[i + 1]
        if coord in self.c_vers_l:
            message_clair += self.c_vers_l[coord]
        else:
            message_clair += "?"
    return message_clair
```

!!! remarque "Attention"

    L’énoncé ne précise pas ce qu’il faut faire d’un couple de chiffres qui n’est pas une coordonnée de la grille (cas qui ne se produit pas avec un message produit par `chiffrer`). On a choisi d’écrire `"?"` ; toute réponse cohérente convient (par exemple `""` pour ignorer le couple).

Par exemple `grille.dechiffrer("222113")` renvoie `’BAC’`.

<span id="sb-2026-MetropoleRemplacement-J2-c3" class="ancre"></span>

### Corrigé de l’exercice 3 (8 points)

*Corrigé proposé ; code et requêtes vérifiés par exécution.*

**Partie A**

**Question 1.** Ligne par ligne : noir, blanc, puis gris, noir.

```text
carre_bis = [(0, 0, 0), (255, 255, 255), (128, 128, 128), (0, 0, 0)]
```

**Question 2.** La case grise est le pixel d’indice 2, et la composante rouge est la composante d’indice 0 du triplet :

```text
>>> carre_bis[2][0]
128
```

**Question 3.** (Lignes 4 et 7, la ligne 6 étant déjà complète.)

```text
from PIL import Image
def convertir(fichier_image):
    # ouverture de l'image
    image = Image.open(fichier_image)
    # création liste des codes RGB
    l_pixels = list(image.getdata())
    return l_pixels
```

**Question 4.** $\dfrac{0 + 255 + 128 + 0}{4} = \dfrac{383}{4} = 95{,}75$.

**Question 5.**

```text
def moyenne_rouge(fichier_image):
    pixels = convertir(fichier_image)
    somme = 0
    for pixel in pixels:
        somme = somme + pixel[0]
    return somme / len(pixels)
```

On vérifie que `moyenne_rouge("carre_2x2.png")` renvoie `159.5`.

**Question 6.**

```text
    return (moyenne_rouge(fichier_image), moyenne_vert(fichier_image), moyenne_bleu(fichier_image))
```

**Question 7.** Depuis `NSI`, il faut remonter de deux niveaux (`NSI` $\to$ `Lycee` $\to$ `paul`) puis descendre dans `Images` :

```text
>>> moyenne_RGB("../../Images/mer.jpg")
```

On peut aussi accepter le chemin absolu `"/home/paul/Images/mer.jpg"`.

**Question 8.** Depuis le dossier `paul` :

```text
mv Images/mer.jpg Lycee/NSI/
```

**Partie B**

**Question 9.** La valeur associée à `’image1.jpg’` est une liste `[catégorie, moyennes RGB]` : les moyennes sont à l’indice 1.

```text
>>> jeu_entrainement['image1.jpg'][1]
```

**Question 10.**

```text
from math import sqrt

def distance(t1, t2):
    return sqrt((t2[0] - t1[0])**2 + (t2[1] - t1[1])**2 + (t2[2] - t1[2])**2)
```

**Question 11.**

```text
>>> distance(jeu_entrainement['image1.jpg'][1], jeu_entrainement['image2.jpg'][1])
```

**Question 12.**

```text
def creation_liste_distance(jeu_entrainement, nouvelle_photo):
    l_RGB = moyenne_RGB(nouvelle_photo)
    l_distance = []
    for nom_fichier in jeu_entrainement :
        d = distance(l_RGB, jeu_entrainement[nom_fichier][1])
        l_distance.append((d, nom_fichier))
    return l_distance
```

**Question 13.** On trie la liste des distances par ordre croissant, puis on garde ses `k` premiers éléments (on suppose que le jeu d’entraînement contient au moins `k` photos).

```text
def kppv(k, jeu_entrainement, nouvelle_photo):
    l_distance = creation_liste_distance(jeu_entrainement, nouvelle_photo)
    l_distance.sort()
    l_kppv = []
    for i in range(k):
        l_kppv.append(l_distance[i])
    return l_kppv
```

!!! remarque "Attention"

    L’exemple de l’énoncé fait apparaître `image9.jpg`, absente de la liste `l_distance` donnée pour `clementine.jpg` : cette liste n’est donc qu’un extrait. Avec les seules images 1 à 6, les trois plus proches voisins seraient `(26.87, ’image5.jpg’)`, `(27.166, ’image2.jpg’)` et `(30.43, ’image3.jpg’)`.

**Question 14.** On cherche d’abord la plus grande valeur, puis on relève toutes les clés qui l’atteignent (les valeurs étant des entiers naturels, $-1$ est plus petit que toutes).

```text
def maximum_dico(d):
    maxi = -1
    for cle in d:
        if d[cle] > maxi:
            maxi = d[cle]
    resultat = []
    for cle in d:
        if d[cle] == maxi:
            resultat.append(cle)
    return resultat
```

**Question 15.** Chaque élément de `l_kppv` est un couple `(distance, nom_fichier)`.

```text
def predire(jeu_entrainement, l_kppv):
    prediction = {'pomme_verte' : 0, 'cerise' : 0, 'orange' : 0}
    for couple in l_kppv :
        nom_fichier = couple[1]
        fruit = jeu_entrainement[nom_fichier][0]
        prediction[fruit] += 1
    return maximum_dico(prediction)
```

**Question 16.** (On lit l’appel avec `"mystere.jpg"` et le résultat `[’pomme_verte’]`.) La photo représente des cerises, mais l’algorithme prédit une pomme verte. En effet, il ne compare que la couleur *moyenne* de toute la photo : les feuilles et le fond vert occupent une grande partie de l’image, si bien que la couleur moyenne est proche de celle des photos de pommes vertes, et les trois plus proches voisins sont majoritairement des pommes vertes.

Pistes d’amélioration (une suffit) : recadrer la photo sur le fruit ou ne prendre en compte que les pixels du fruit (en retirant le fond) ; utiliser d’autres caractéristiques que la seule moyenne RGB (répartition des couleurs, forme, taille) ; enrichir le jeu d’entraînement avec des photos de cerises avec feuillage ; tester plusieurs valeurs de `k`.
