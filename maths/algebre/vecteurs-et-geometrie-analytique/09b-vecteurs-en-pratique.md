---
description: Les vecteurs en pratique — norme, direction et sens, opérations et constructions, relation de Chasles en chaîne, équations vectorielles, familles libres, changement de base, milieu, partage d'un segment et vecteur unitaire.
icon: arrow-right-arrow-left
cover: https://placehold.co/1600x500/0f172a/38bdf8?text=Vecteurs+en+pratique
coverY: 0
---

# 9 bis. Vecteurs en pratique : opérations, Chasles et bases

<mark style="color:blue;">**Les outils de la série 5 : décrire un vecteur, enchaîner des déplacements, résoudre une équation vectorielle et changer de base sans changer de vecteur.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Un vecteur a **trois** informations : une **direction** (la droite qui le porte), un **sens** (le côté de la flèche) et une **norme** (sa longueur).
* **Chasles** : les points intermédiaires s'enchaînent, $$\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$$. Une soustraction se transforme en addition : $$-\overrightarrow{AC} = \overrightarrow{CA}$$.
* Deux vecteurs du plan forment une **base** s'ils ne sont **pas colinéaires**. Test rapide : $$a_1b_2 - a_2b_1 \neq 0$$.
* Les coordonnées d'un vecteur **dépendent de la base** : changer de base change la colonne, pas la flèche.
* Une égalité vectorielle se traduit en **une équation par coordonnée**.

Prérequis : [9. Vecteurs, combinaisons linéaires et bases](09-vecteurs-et-bases.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Qu'est-ce qu'un vecteur, exactement ?

&#x20;

Une **grandeur scalaire** se décrit par un seul nombre et une unité : une masse de $$5$$ kg, une durée de $$15$$ s, une température de $$-4$$ °C. Le signe de $$-4$$ °C n'indique aucune direction.

Une **grandeur vectorielle** a besoin de plus : un déplacement, une vitesse, une force. On la représente par une flèche, qui porte trois informations.

&#x20;

| Information | Ce qu'elle dit | Sur la flèche |
| ----------- | -------------- | ------------- |
| **Direction** | l'orientation générale (une droite et toutes ses parallèles) | la droite qui porte la flèche |
| **Sens** | de quel côté on va sur cette direction (2 possibilités) | la pointe |
| **Norme** | la longueur ou l'intensité, toujours $$\geq 0$$ | la longueur |

&#x20;

{% hint style="warning" %}
**Direction ≠ sens.** Une route nord-sud a **une** direction, mais on peut la parcourir dans **deux** sens. Deux vecteurs portés par des droites parallèles ont la même direction, même s'ils pointent l'un vers l'autre.
{% endhint %}

&#x20;

### Exercice 1 de la série 5 : deux voitures à 80 km/h

&#x20;

Deux voitures roulent à $$80$$ km/h sur la même route droite, l'une vers l'est, l'autre vers l'ouest. Leurs vecteurs vitesse $$\vec{a}$$ et $$\vec{b}$$ ont :

* la **même norme** : $$\lVert\vec{a}\rVert = \lVert\vec{b}\rVert = 80$$ km/h ;
* la **même direction** : celle de la route ;
* des **sens opposés**.

Ils **ne sont donc pas égaux** :

$$\large \vec{b} = -\vec{a}$$

Le compteur (un scalaire) ne suffit pas à décrire le mouvement.

&#x20;

### Les cas particuliers à connaître

&#x20;

* **Vecteurs égaux** : même direction, même sens, même norme. Leur position sur la feuille ne compte pas : on parle de **vecteur libre**.
* **Vecteur opposé** $$-\vec{u}$$ : même direction, même norme, sens contraire. Pour deux points, $$\overrightarrow{BA} = -\overrightarrow{AB}$$.
* **Vecteur nul** $$\vec{0} = \overrightarrow{AA}$$ : norme $$0$$, **pas** de direction ni de sens.
* **Vecteurs colinéaires** : l'un est un multiple de l'autre, $$\vec{v} = \lambda\vec{u}$$. Si $$\lambda > 0$$, même sens ; si $$\lambda < 0$$, sens opposés.
* **Vecteur lié** : quand le **point d'application** compte. Une même force poussée près des charnières ou près de la poignée d'une porte ne la fait pas tourner pareil (voir le moment d'une force en [11 bis](11b-produit-vectoriel-en-pratique.md)).

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les trois opérations, dessinées

&#x20;

<figure><img src="../../../.gitbook/assets/alg09b-operations.png" alt="Addition, soustraction et multiplication par un scalaire" width="780"><figcaption><p>À gauche, la règle du parallélogramme. Au centre, u − v va de l'extrémité de v à celle de u. À droite, multiplier par λ étire et, si λ &lt; 0, retourne.</p></figcaption></figure>

&#x20;

### L'addition

Deux constructions équivalentes :

* **règle du parallélogramme** : on place $$\vec{u}$$ et $$\vec{v}$$ à la même origine et on complète le parallélogramme. La diagonale issue de l'origine est $$\vec{u} + \vec{v}$$ ;
* **règle du triangle** : on place l'origine de $$\vec{v}$$ au bout de $$\vec{u}$$. La flèche du départ à l'arrivée est $$\vec{u} + \vec{v}$$.

&#x20;

### La soustraction

Soustraire, c'est ajouter l'opposé :

$$\Large \vec{u} - \vec{v} = \vec{u} + (-\vec{v})$$

Si les deux vecteurs partent du même point, $$\vec{u} = \overrightarrow{OU}$$ et $$\vec{v} = \overrightarrow{OV}$$, alors :

$$\Large \vec{u} - \vec{v} = \overrightarrow{VU}$$

C'est la flèche qui va **du bout de $$\vec{v}$$ au bout de $$\vec{u}$$** (« arrivée moins départ »).

&#x20;

### La multiplication par un scalaire $$\lambda$$

$$\lambda\vec{u}$$ a la même direction que $$\vec{u}$$ et une norme multipliée par $$|\lambda|$$ :

$$\Large \lVert\lambda\vec{u}\rVert = |\lambda|\,\lVert\vec{u}\rVert$$

| $$\lambda$$ | Sens de $$\lambda\vec{u}$$ | Norme | Exemple |
| ----------- | -------------------------- | ----- | ------- |
| $$\lambda > 1$$ | même sens | plus long | $$2\vec{a}$$ |
| $$0 < \lambda < 1$$ | même sens | plus court | $$\frac{1}{2}\vec{a}$$ |
| $$\lambda = -1$$ | sens opposé | même longueur | $$-\vec{b}$$ |
| $$-1 < \lambda < 0$$ | sens opposé | plus court | $$-\frac{1}{2}\vec{a}$$ |
| $$\lambda = 0$$ | aucun | $$0$$ | $$0\,\vec{a} = \vec{0}$$ |

C'est exactement la question d) de l'exercice 2 de la série 5.

&#x20;

{% hint style="info" %}
**Les règles de calcul** sont celles des nombres : on peut changer l'ordre d'une somme, regrouper, développer $$\lambda(\vec{u} + \vec{v}) = \lambda\vec{u} + \lambda\vec{v}$$.

La norme vérifie l'**inégalité triangulaire** : un côté d'un triangle n'est jamais plus long que les deux autres réunis.

$$\lVert\vec{u} + \vec{v}\rVert \leq \lVert\vec{u}\rVert + \lVert\vec{v}\rVert$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Chasles en chaîne

&#x20;

Aller de $$A$$ à $$B$$, puis de $$B$$ à $$C$$, revient à aller directement de $$A$$ à $$C$$. Avec plus d'étapes :

$$\Large \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$$

Les lettres du milieu « s'emboîtent » : l'arrivée d'une flèche est le départ de la suivante.

&#x20;

{% hint style="success" %}
**Méthode pour simplifier une expression**

1. **Supprimer les signes moins** : $$-\overrightarrow{XY} = \overrightarrow{YX}$$ (on retourne la flèche).
2. **Réordonner** les termes pour que les lettres s'emboîtent.
3. **Contracter** avec Chasles. Une boucle qui revient au point de départ vaut $$\vec{0}$$.
{% endhint %}

&#x20;

### Exercice 3 de la série 5

&#x20;

**a) Déjà emboîté**

$$\large \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$$

&#x20;

**b) Deux soustractions**

On retourne les deux vecteurs précédés d'un moins :

$$\large \overrightarrow{AB} - \overrightarrow{AC} + \overrightarrow{DB} - \overrightarrow{DC} = \overrightarrow{AB} + \overrightarrow{CA} + \overrightarrow{DB} + \overrightarrow{CD}$$

On réordonne pour emboîter :

$$\large = (\overrightarrow{CA} + \overrightarrow{AB}) + (\overrightarrow{CD} + \overrightarrow{DB}) = \overrightarrow{CB} + \overrightarrow{CB} = 2\,\overrightarrow{CB}$$

&#x20;

**c) Une soustraction**

$$\large \overrightarrow{AC} + \overrightarrow{CE} - \overrightarrow{AD} = \overrightarrow{AE} + \overrightarrow{DA} = \overrightarrow{DA} + \overrightarrow{AE} = \overrightarrow{DE}$$

&#x20;

**d) Une boucle**

On retourne $$-\overrightarrow{DE}$$ en $$\overrightarrow{ED}$$, puis on cherche une chaîne qui utilise les cinq vecteurs :

$$\large \overrightarrow{AE} + \overrightarrow{CA} + \overrightarrow{BC} + \overrightarrow{DB} + \overrightarrow{ED}$$

$$\large = \overrightarrow{BC} + \overrightarrow{CA} + \overrightarrow{AE} + \overrightarrow{ED} + \overrightarrow{DB} = \overrightarrow{BB} = \vec{0}$$

Le trajet $$B \to C \to A \to E \to D \to B$$ revient à son point de départ : le déplacement total est nul.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Résoudre une équation vectorielle

&#x20;

On manipule une équation vectorielle **comme une équation ordinaire**, avec deux règles :

* on n'additionne que des vecteurs entre eux ;
* on ne multiplie un vecteur que par un nombre.

&#x20;

Exemple du cours : résoudre $$2\vec{u} + 3\vec{v} = \vec{w}$$ par rapport à $$\vec{u}$$.

$$\large 2\vec{u} = \vec{w} - 3\vec{v} \iff \vec{u} = \frac{1}{2}\vec{w} - \frac{3}{2}\vec{v}$$

&#x20;

{% hint style="success" %}
**Méthode avec des points** : choisir **un point de référence** (souvent le premier, $$A$$) et exprimer chaque vecteur à partir de lui avec Chasles. Par exemple :

$$\overrightarrow{BM} = \overrightarrow{BA} + \overrightarrow{AM} = \overrightarrow{AM} - \overrightarrow{AB}$$
{% endhint %}

&#x20;

### Exercice 4 de la série 5

&#x20;

*Trois points vérifient l'égalité suivante. Où est $$M$$ ?*

$$\large 2\,\overrightarrow{MA} + 3\,\overrightarrow{BM} = \overrightarrow{AB}$$

&#x20;

**a) Exprimer $$\overrightarrow{AM}$$**

On exprime tout à partir de $$A$$ :

$$\large \overrightarrow{MA} = -\overrightarrow{AM} \qquad \overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB}$$

On remplace et on développe :

$$\large -2\,\overrightarrow{AM} + 3\,\overrightarrow{AM} - 3\,\overrightarrow{AB} = \overrightarrow{AB}$$

$$\large \overrightarrow{AM} = 4\,\overrightarrow{AB}$$

&#x20;

**b) Position de $$M$$**

$$\overrightarrow{AM}$$ est un multiple **positif** de $$\overrightarrow{AB}$$ : $$M$$ est sur la droite $$(AB)$$, du côté de $$B$$, **quatre fois plus loin** que $$B$$. Il dépasse $$B$$ de trois longueurs $$AB$$.

&#x20;

**c) Une base ?**

$$\large \overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB} = 3\,\overrightarrow{AB}$$

Les vecteurs $$\overrightarrow{AM} = 4\,\overrightarrow{AB}$$ et $$\overrightarrow{BM} = 3\,\overrightarrow{AB}$$ sont **colinéaires**. Ils ne peuvent **pas** former une base du plan, qui demande deux directions différentes.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Familles libres et bases : le test pratique

&#x20;

Rappel du [chapitre 9](09-vecteurs-et-bases.md) : une famille est **libre** (linéairement indépendante) si la seule combinaison nulle est celle où tous les coefficients valent $$0$$. Une **base** est une famille libre qui permet d'atteindre tous les vecteurs.

| Espace | Une base contient | Condition |
| ------ | ----------------- | --------- |
| $$\mathbb{R}^2$$ | $$2$$ vecteurs | non colinéaires |
| $$\mathbb{R}^3$$ | $$3$$ vecteurs | non coplanaires |

&#x20;

{% hint style="success" %}
**Test rapide dans le plan** : $$\vec{a} = (a_1, a_2)$$ et $$\vec{b} = (b_1, b_2)$$ sont colinéaires si et seulement si

$$a_1b_2 - a_2b_1 = 0$$

C'est le **déterminant** des deux vecteurs (« produit en croix »). S'il est non nul, $$(\vec{a}, \vec{b})$$ est une base de $$\mathbb{R}^2$$. On reverra ce nombre en [11 bis](11b-produit-vectoriel-en-pratique.md) : son signe donne aussi le sens de rotation.
{% endhint %}

&#x20;

### Exercice 5 de la série 5 : décomposer dans une base de $$\mathbb{R}^2$$

&#x20;

$$\large \vec{a} = (1, 2) \qquad \vec{b} = (2, -1) \qquad \vec{c} = (5, 0)$$

&#x20;

**a) Une base ?**

$$\large 1 \cdot (-1) - 2 \cdot 2 = -5 \neq 0$$

$$\vec{a}$$ et $$\vec{b}$$ ne sont pas colinéaires : ils forment une base.

&#x20;

**b) Chercher $$\alpha$$ et $$\beta$$** tels que $$\vec{c} = \alpha\vec{a} + \beta\vec{b}$$. Une égalité de vecteurs donne une équation par coordonnée :

$$\large \begin{pmatrix} 5 \\ 0 \end{pmatrix} = \alpha\begin{pmatrix} 1 \\ 2 \end{pmatrix} + \beta\begin{pmatrix} 2 \\ -1 \end{pmatrix} \iff \begin{cases} \alpha + 2\beta = 5 \\ 2\alpha - \beta = 0 \end{cases}$$

La seconde équation donne $$\beta = 2\alpha$$. Dans la première :

$$\large \alpha + 4\alpha = 5 \iff \alpha = 1 \qquad \beta = 2$$

&#x20;

**c) Les coordonnées dans la base**

$$\large [\vec{c}]_{\mathcal{B}} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$

&#x20;

**d) Contrôle**

$$\large 1 \cdot (1, 2) + 2 \cdot (2, -1) = (1 + 4,\ 2 - 2) = (5, 0) \ \checkmark$$

&#x20;

### Exercice 6 de la série 5 : une base de $$\mathbb{R}^3$$

&#x20;

$$\large \vec{a} = (1, 0, 1) \qquad \vec{b} = (0, 1, 1) \qquad \vec{c} = (1, 1, 0)$$

&#x20;

**a) Seule la solution nulle ?**

$$\large \alpha\vec{a} + \beta\vec{b} + \gamma\vec{c} = \vec{0} \iff \begin{cases} \alpha + \gamma = 0 \\ \beta + \gamma = 0 \\ \alpha + \beta = 0 \end{cases}$$

Les deux premières équations donnent $$\alpha = -\gamma$$ et $$\beta = -\gamma$$. La troisième devient :

$$\large -2\gamma = 0 \iff \gamma = 0 \qquad \text{puis} \qquad \alpha = \beta = 0$$

&#x20;

**b)** Trois vecteurs libres dans $$\mathbb{R}^3$$ (dimension $$3$$) forment automatiquement une base.

&#x20;

**c) Décomposer $$\vec{u} = (3, 1, 2)$$**

$$\large \begin{cases} \alpha + \gamma = 3 \\ \beta + \gamma = 1 \\ \alpha + \beta = 2 \end{cases}$$

**Astuce** : en additionnant les trois lignes,

$$\large 2(\alpha + \beta + \gamma) = 6 \iff \alpha + \beta + \gamma = 3$$

On retranche chaque ligne de ce total :

$$\large \beta = 3 - 3 = 0 \qquad \alpha = 3 - 1 = 2 \qquad \gamma = 3 - 2 = 1$$

$$\large \vec{u} = 2\vec{a} + \vec{c} \qquad [\vec{u}]_{\mathcal{B}} = \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}$$

Contrôle :

$$\large 2\,(1, 0, 1) + (1, 1, 0) = (3, 1, 2) \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Changer de base sans changer de vecteur

&#x20;

Les coordonnées d'un vecteur sont des **coefficients** : « combien de fois chaque vecteur de base ». Changer de base, c'est changer de règle graduée : la flèche reste la même, mais on la mesure avec d'autres unités.

&#x20;

<figure><img src="../../../.gitbook/assets/alg09b-changement-base.png" alt="Un même vecteur dans deux bases" width="720"><figcaption><p>Le même vecteur u : (7 ; 0) sur la grille carrée de la base canonique, (1 ; 2) sur la grille oblique de la base (a, b).</p></figcaption></figure>

&#x20;

### Exercice 7 de la série 5

&#x20;

$$\large [\vec{a}]_E = (1, -2) \qquad [\vec{b}]_E = (3, 1) \qquad [\vec{u}]_E = (7, 0)$$

&#x20;

**a) Une base ?**

$$\large 1 \cdot 1 - (-2) \cdot 3 = 7 \neq 0$$

&#x20;

**b) Chercher $$\alpha$$ et $$\beta$$**

$$\large \begin{cases} \alpha + 3\beta = 7 \\ -2\alpha + \beta = 0 \end{cases}$$

La seconde donne $$\beta = 2\alpha$$, donc :

$$\large 7\alpha = 7 \iff \alpha = 1 \qquad \beta = 2$$

&#x20;

**c) Les coordonnées dans $$\mathcal{B}$$**

$$\large [\vec{u}]_{\mathcal{B}} = (1, 2)$$

&#x20;

**d) Pourquoi deux colonnes différentes ?**

$$\large [\vec{u}]_E = (7, 0) \qquad [\vec{u}]_{\mathcal{B}} = (1, 2)$$

Elles décrivent **la même flèche** : « $$7$$ fois $$\vec{e}_1$$ » ou « une fois $$\vec{a}$$ plus deux fois $$\vec{b}$$ » mènent au même point.

&#x20;

{% hint style="warning" %}
Dans sa propre base, chaque vecteur de base a pour coordonnées $$(1, 0)$$ ou $$(0, 1)$$. Cela **ne veut pas dire** qu'il est de longueur $$1$$, ni que les vecteurs de base sont perpendiculaires.

La formule $$\sqrt{x^2 + y^2}$$ ne marche que dans une base **orthonormée**. On calcule donc les normes avec les coordonnées dans la base canonique.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Points, milieu, partage et vecteur unitaire

&#x20;

Dans un repère orthonormé, le **rayon-vecteur** $$\overrightarrow{OA}$$ a les mêmes coordonnées que le point $$A$$. On en tire toutes les formules utiles.

| Objet | Formule |
| ----- | ------- |
| Vecteur $$\overrightarrow{AB}$$ | $$B - A$$, coordonnée par coordonnée |
| Distance $$AB$$ | $$\lVert\overrightarrow{AB}\rVert = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$$ |
| Milieu $$M$$ de $$[AB]$$ | $$M = \frac{A + B}{2}$$ |
| Point $$P$$ tel que $$\overrightarrow{AP} = k\,\overrightarrow{AB}$$ | $$P = A + k\,\overrightarrow{AB}$$ |
| Vecteur unitaire de même sens que $$\vec{u} \neq \vec{0}$$ | $$\hat{u} = \frac{1}{\lVert\vec{u}\rVert}\,\vec{u}$$ |

&#x20;

### Exercice 8 de la série 5

&#x20;

$$\large A(2, 1, 3) \qquad B(-1, 5, 5)$$

&#x20;

**a) Le vecteur**

$$\large \overrightarrow{AB} = (-1 - 2,\ 5 - 1,\ 5 - 3) = (-3, 4, 2)$$

&#x20;

**b) La distance**

$$\large AB = \sqrt{9 + 16 + 4} = \sqrt{29}$$

&#x20;

**c) Le milieu**

$$\large M = \left(\frac{2 - 1}{2},\ \frac{1 + 5}{2},\ \frac{3 + 5}{2}\right) = \left(\frac{1}{2},\ 3,\ 4\right)$$

&#x20;

**d) Le point au tiers** en partant de $$A$$

$$\large P = A + \frac{1}{3}\,\overrightarrow{AB} = \left(2 - 1,\ 1 + \frac{4}{3},\ 3 + \frac{2}{3}\right) = \left(1,\ \frac{7}{3},\ \frac{11}{3}\right)$$

&#x20;

**e) Le vecteur unitaire**

$$\large \hat{u} = \frac{1}{\sqrt{29}}\,(-3, 4, 2) \qquad \lVert\hat{u}\rVert = \frac{\sqrt{29}}{\sqrt{29}} = 1 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications : projectile et drone

&#x20;

### Exercice 9 : la vitesse d'un projectile

&#x20;

La vitesse réelle est la somme d'une composante horizontale et d'une composante verticale (en m/s) :

$$\large \vec{a} = (6, 0) \qquad \vec{b} = (0, 8)$$

&#x20;

**c) et d) Le vecteur vitesse**

$$\large \vec{c} = \vec{a} + \vec{b} = (6, 8) \qquad \lVert\vec{c}\rVert = \sqrt{36 + 64} = 10 \text{ m/s}$$

Le parallélogramme est ici un **rectangle** : Pythagore s'applique directement.

&#x20;

**e) Comparer avec $$\vec{u} = (3, 4)$$**

$$\large \vec{u} = \frac{1}{2}\,\vec{c}$$

**Même direction**, **même sens** (coefficient positif), **norme moitié** ($$5$$ m/s).

&#x20;

### Exercice 10 : navigation d'un drone

&#x20;

Le drone dispose de deux commandes, utilisables plusieurs fois et dans les deux sens. Il part de $$O$$ et veut atteindre $$P(7, 1)$$.

$$\large \vec{a} = (2, 1) \qquad \vec{b} = (-1, 2)$$

&#x20;

**a) Une base ?**

$$\large 2 \cdot 2 - 1 \cdot (-1) = 5 \neq 0$$

&#x20;

**b) Les coefficients**

$$\large \overrightarrow{OP} = \alpha\vec{a} + \beta\vec{b} \iff \begin{cases} 2\alpha - \beta = 7 \\ \alpha + 2\beta = 1 \end{cases}$$

La première donne $$\beta = 2\alpha - 7$$. Dans la seconde :

$$\large \alpha + 4\alpha - 14 = 1 \iff \alpha = 3 \qquad \beta = -1$$

&#x20;

**c) Interprétation des signes**

* $$\alpha = 3$$ : appliquer **3 fois** la commande $$\vec{a}$$ dans son sens ;
* $$\beta = -1$$ : appliquer **une fois** la commande $$\vec{b}$$ **à l'envers** (le signe moins retourne la flèche).

&#x20;

**d) Coordonnées dans la base**

$$\large [\overrightarrow{OP}]_{\mathcal{B}} = (3, -1)$$

&#x20;

**e) La distance directe**

$$\large OP = \sqrt{49 + 1} = \sqrt{50} = 5\sqrt{2} \approx 7{,}07$$

&#x20;

**f) Le point $$Q(1, 7)$$**

Si $$Q$$ avait les mêmes coefficients $$(3, -1)$$, on aurait :

$$\large \overrightarrow{OQ} = 3\vec{a} - \vec{b} = \overrightarrow{OP}$$

donc $$Q = P$$. Or $$Q \neq P$$ : les coefficients sont **différents**. Échanger les coordonnées canoniques n'échange pas les coordonnées dans une autre base.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Chasles

Simplifier :

$$\large \overrightarrow{MN} - \overrightarrow{PN} + \overrightarrow{PQ} - \overrightarrow{MQ}$$

<details>

<summary>Cliquez pour voir l'indice</summary>

Retourner les deux vecteurs précédés d'un moins, puis chercher la chaîne.

</details>

<details>

<summary>Solution détaillée</summary>

$$-\overrightarrow{PN} = \overrightarrow{NP} \qquad -\overrightarrow{MQ} = \overrightarrow{QM}$$

&#x20;

$$\overrightarrow{MN} + \overrightarrow{NP} + \overrightarrow{PQ} + \overrightarrow{QM} = \overrightarrow{MM} = \vec{0}$$

&#x20;

Le trajet $$M \to N \to P \to Q \to M$$ est une boucle.

</details>

&#x20;

### Exercice 2 — Base et coordonnées

$$\large \vec{a} = (2, -1) \qquad \vec{b} = (1, 3) \qquad \vec{u} = (4, 5)$$

a) Montrer que $$(\vec{a}, \vec{b})$$ est une base. b) Donner $$[\vec{u}]_{\mathcal{B}}$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

Déterminant $$a_1b_2 - a_2b_1$$, puis un système $$2 \times 2$$.

</details>

<details>

<summary>Solution détaillée</summary>

**a)**

$$2 \cdot 3 - (-1) \cdot 1 = 7 \neq 0$$

&#x20;

**b)**

$$\begin{cases} 2\alpha + \beta = 4 \\ -\alpha + 3\beta = 5 \end{cases}$$

La première donne $$\beta = 4 - 2\alpha$$, puis :

$$-\alpha + 12 - 6\alpha = 5 \iff \alpha = 1 \qquad \beta = 2$$

$$[\vec{u}]_{\mathcal{B}} = (1, 2)$$

&#x20;

Contrôle : $$(2, -1) + 2\,(1, 3) = (4, 5)$$.

</details>

&#x20;

### Exercice 3 — Partage d'un segment

$$\large A(-1, 2, 0) \qquad B(5, -1, 3)$$

Trouver le point $$P$$ de $$[AB]$$ tel que $$AP : PB = 2 : 1$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

Le segment est coupé en $$2 + 1 = 3$$ parts, et $$P$$ est à $$2$$ parts de $$A$$ : $$\overrightarrow{AP} = \frac{2}{3}\,\overrightarrow{AB}$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AB} = (6, -3, 3) \qquad \overrightarrow{AP} = \frac{2}{3}\,\overrightarrow{AB} = (4, -2, 2)$$

&#x20;

$$P = (-1 + 4,\ 2 - 2,\ 0 + 2) = (3, 0, 2)$$

&#x20;

Contrôle : $$\overrightarrow{PB} = (2, -1, 1)$$ est bien la moitié de $$\overrightarrow{AP}$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* Vecteur = direction + sens + norme. Même norme ne veut pas dire même vecteur.
* $$\vec{u} - \vec{v}$$ va du bout de $$\vec{v}$$ au bout de $$\vec{u}$$. $$\lambda\vec{u}$$ étire par $$|\lambda|$$ et retourne si $$\lambda < 0$$.
* Chasles : retourner les « moins », réordonner, emboîter. Une boucle vaut $$\vec{0}$$.
* Équation avec des points : tout exprimer depuis un même point de référence.
* Base de $$\mathbb{R}^2 \iff a_1b_2 - a_2b_1 \neq 0$$. Base de $$\mathbb{R}^3 \iff$$ le système homogène n'a que la solution nulle.
* Coordonnées = coefficients de la décomposition. Elles changent avec la base, le vecteur non.
* Milieu $$\frac{A + B}{2}$$, partage $$A + k\,\overrightarrow{AB}$$, unitaire $$\frac{\vec{u}}{\lVert\vec{u}\rVert}$$.
{% endhint %}

&#x20;

**Suite** → [10. Produit scalaire et projection orthogonale](10-produit-scalaire-et-projection.md), puis [10 bis](10b-produit-scalaire-en-pratique.md).
