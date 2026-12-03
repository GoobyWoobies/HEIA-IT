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
* Deux vecteurs du plan forment une **base** s'ils ne sont **pas colinéaires** : test rapide $$a_1b_2 - a_2b_1 \neq 0$$.
* Les coordonnées d'un vecteur **dépendent de la base** : changer de base change la colonne, pas la flèche.
* Toute égalité vectorielle se traduit en **une équation par coordonnée**.

Prérequis : [9. Vecteurs, combinaisons linéaires et bases](09-vecteurs-et-bases.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Qu'est-ce qu'un vecteur, exactement ?

&#x20;

Une **grandeur scalaire** se décrit par un seul nombre et une unité : une masse de 5 kg, une durée de 15 s, une température de −4 °C. Le signe de −4 °C n'indique aucune direction.

Une **grandeur vectorielle** a besoin de plus : un déplacement, une vitesse, une force. On la représente par une flèche, qui porte trois informations.

&#x20;

| Information | Ce qu'elle dit | Sur la flèche |
| ----------- | -------------- | ------------- |
| **Direction** | l'orientation générale (une droite et toutes ses parallèles) | la droite qui porte la flèche |
| **Sens** | de quel côté on va sur cette direction (2 possibilités) | la pointe |
| **Norme** | la longueur ou l'intensité, toujours ≥ 0 | la longueur |

&#x20;

{% hint style="warning" %}
**Direction ≠ sens.** Une route nord-sud a **une** direction, mais on peut la parcourir dans **deux** sens. Deux vecteurs portés par des droites parallèles ont la même direction, même s'ils pointent l'un vers l'autre.
{% endhint %}

&#x20;

### Exercice 1 de la série 5 : deux voitures à 80 km/h

&#x20;

Deux voitures roulent à 80 km/h sur la même route droite, l'une vers l'est, l'autre vers l'ouest. Leurs vecteurs vitesse $$\vec{a}$$ et $$\vec{b}$$ ont :

* la **même norme** : $$\lVert\vec{a}\rVert = \lVert\vec{b}\rVert = 80$$ km/h ;
* la **même direction** : celle de la route ;
* des **sens opposés**.

Ils **ne sont donc pas égaux** : $$\vec{b} = -\vec{a}$$. Le compteur (un scalaire) ne suffit pas à décrire le mouvement.

&#x20;

### Les cas particuliers à connaître

&#x20;

* **Vecteurs égaux** : même direction, même sens, même norme. Leur position sur la feuille ne compte pas : on parle de **vecteur libre**.
* **Vecteur opposé** $$-\vec{u}$$ : même direction, même norme, sens contraire. Pour deux points, $$\overrightarrow{BA} = -\overrightarrow{AB}$$.
* **Vecteur nul** $$\vec{0} = \overrightarrow{AA}$$ : norme 0, **pas** de direction ni de sens.
* **Vecteurs colinéaires** : l'un est un multiple de l'autre, $$\vec{v} = \lambda\vec{u}$$. Si λ > 0, même sens ; si λ < 0, sens opposés.
* **Vecteur lié** : quand le **point d'application** compte. Une même force poussée près des charnières ou près de la poignée d'une porte ne la fait pas tourner pareil. En physique, on se demande toujours si le vecteur est libre ou lié (voir le moment d'une force en [11 bis](11b-produit-vectoriel-en-pratique.md)).

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les trois opérations, dessinées

&#x20;

<figure><img src="../../../.gitbook/assets/alg09b-operations.png" alt="Addition, soustraction et multiplication par un scalaire" width="780"><figcaption><p>À gauche, la règle du parallélogramme. Au centre, u − v va de l'extrémité de v à celle de u. À droite, multiplier par λ étire et, si λ &lt; 0, retourne.</p></figcaption></figure>

&#x20;

**Addition.** Deux constructions équivalentes :

* **règle du parallélogramme** : on place $$\vec{u}$$ et $$\vec{v}$$ à la même origine, on complète le parallélogramme ; la diagonale issue de l'origine est $$\vec{u} + \vec{v}$$ ;
* **règle du triangle** : on place l'origine de $$\vec{v}$$ au bout de $$\vec{u}$$ ; la flèche du départ à l'arrivée est $$\vec{u} + \vec{v}$$.

&#x20;

**Soustraction.** Soustraire, c'est ajouter l'opposé : $$\vec{u} - \vec{v} = \vec{u} + (-\vec{v})$$. Si les deux vecteurs partent du même point O, $$\vec{u} = \overrightarrow{OU}$$ et $$\vec{v} = \overrightarrow{OV}$$, alors

$$\Large \vec{u} - \vec{v} = \overrightarrow{VU}$$

c'est la flèche qui va **du bout de $$\vec{v}$$ au bout de $$\vec{u}$$** (encore « arrivée moins départ »).

&#x20;

**Multiplication par un scalaire λ.** $$\lambda\vec{u}$$ a la même direction que $$\vec{u}$$, une norme multipliée par $$|\lambda|$$, et :

| λ | Sens de λu | Norme | Exemple |
| - | ---------- | ----- | ------- |
| λ > 1 | même sens | plus long | $$2\vec{a}$$ : deux fois plus long |
| 0 < λ < 1 | même sens | plus court | $$\frac{1}{2}\vec{a}$$ |
| λ = −1 | sens opposé | même longueur | $$-\vec{b}$$ |
| −1 < λ < 0 | sens opposé | plus court | $$-\frac{1}{2}\vec{a}$$ : moitié, retourné |
| λ = 0 | (aucun) | 0 | $$0\vec{a} = \vec{0}$$ |

C'est exactement la question d) de l'exercice 2 de la série 5.

&#x20;

**Les règles de calcul** sont celles des nombres : on peut changer l'ordre d'une somme, regrouper, développer $$\lambda(\vec{u} + \vec{v}) = \lambda\vec{u} + \lambda\vec{v}$$. La norme vérifie l'**inégalité triangulaire** $$\lVert\vec{u} + \vec{v}\rVert \leq \lVert\vec{u}\rVert + \lVert\vec{v}\rVert$$ : un côté d'un triangle n'est jamais plus long que les deux autres réunis.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Chasles en chaîne

&#x20;

La relation de Chasles dit qu'aller de A à B, puis de B à C, revient à aller directement de A à C. Avec plus d'étapes :

$$\Large \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$$

Les lettres du milieu « s'emboîtent » : l'arrivée d'une flèche est le départ de la suivante.

&#x20;

{% hint style="success" %}
**Méthode pour simplifier une expression**

1. **Supprimer les signes moins** : $$-\overrightarrow{XY} = \overrightarrow{YX}$$ (on retourne la flèche).
2. **Réordonner** les termes (l'addition est commutative) pour que les lettres s'emboîtent.
3. **Contracter** avec Chasles. Une boucle qui revient au point de départ vaut $$\vec{0}$$.
{% endhint %}

&#x20;

### Exercice 3 de la série 5

&#x20;

**a)** Déjà emboîté : $$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \color{#2F9E44}\overrightarrow{AD}$$.

&#x20;

**b)** On retourne les deux vecteurs précédés d'un moins :

$$\large \overrightarrow{AB} - \overrightarrow{AC} + \overrightarrow{DB} - \overrightarrow{DC} = \overrightarrow{AB} + \overrightarrow{CA} + \overrightarrow{DB} + \overrightarrow{CD}$$

On réordonne pour emboîter :

$$\large = (\overrightarrow{CA} + \overrightarrow{AB}) + (\overrightarrow{CD} + \overrightarrow{DB}) = \overrightarrow{CB} + \overrightarrow{CB} = \color{#2F9E44}2\overrightarrow{CB}$$

&#x20;

**c)** $$\overrightarrow{AC} + \overrightarrow{CE} - \overrightarrow{AD} = \overrightarrow{AE} + \overrightarrow{DA} = \overrightarrow{DA} + \overrightarrow{AE} = \color{#2F9E44}\overrightarrow{DE}$$.

&#x20;

**d)** On retourne $$-\overrightarrow{DE}$$ en $$\overrightarrow{ED}$$, puis on cherche une chaîne qui utilise les cinq vecteurs :

$$\large \overrightarrow{AE} + \overrightarrow{CA} + \overrightarrow{BC} + \overrightarrow{DB} + \overrightarrow{ED} = \overrightarrow{BC} + \overrightarrow{CA} + \overrightarrow{AE} + \overrightarrow{ED} + \overrightarrow{DB} = \overrightarrow{BB} = \color{#2F9E44}\vec{0}$$

Le trajet B → C → A → E → D → B revient à son point de départ : le déplacement total est nul.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Résoudre une équation vectorielle

&#x20;

On manipule une équation vectorielle **comme une équation ordinaire**, avec deux règles : on n'additionne que des vecteurs entre eux, et on ne multiplie un vecteur que par un nombre.

Exemple du cours : résoudre $$2\vec{u} + 3\vec{v} = \vec{w}$$ par rapport à $$\vec{u}$$.

$$\large 2\vec{u} = \vec{w} - 3\vec{v} \iff \vec{u} = \frac{1}{2}\vec{w} - \frac{3}{2}\vec{v}$$

&#x20;

{% hint style="success" %}
**Méthode avec des points** : choisir **un point de référence** (souvent le premier, A) et exprimer chaque vecteur à partir de lui avec Chasles. Par exemple $$\overrightarrow{BM} = \overrightarrow{BA} + \overrightarrow{AM} = \overrightarrow{AM} - \overrightarrow{AB}$$.
{% endhint %}

&#x20;

### Exercice 4 de la série 5

&#x20;

*Trois points vérifient $$2\overrightarrow{MA} + 3\overrightarrow{BM} = \overrightarrow{AB}$$. Où est M ?*

&#x20;

**a)** On exprime tout à partir de A, avec l'inconnue $$\overrightarrow{AM}$$ :

$$\large \overrightarrow{MA} = -\overrightarrow{AM} \qquad \overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB}$$

On remplace et on développe :

$$\large -2\overrightarrow{AM} + 3\overrightarrow{AM} - 3\overrightarrow{AB} = \overrightarrow{AB} \iff \overrightarrow{AM} = \color{#2F9E44}4\overrightarrow{AB}$$

&#x20;

**b)** $$\overrightarrow{AM}$$ est un multiple **positif** de $$\overrightarrow{AB}$$ : M est sur la droite (AB), du côté de B, **quatre fois plus loin** que B. Il dépasse B de trois longueurs AB.

&#x20;

**c)** $$\overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB} = 3\overrightarrow{AB}$$. Les vecteurs $$\overrightarrow{AM} = 4\overrightarrow{AB}$$ et $$\overrightarrow{BM} = 3\overrightarrow{AB}$$ sont **colinéaires** (tous deux sur la droite (AB)) : ils ne peuvent **pas** former une base du plan, qui demande deux directions différentes.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Familles libres et bases : le test pratique

&#x20;

Rappel du [chapitre 9](09-vecteurs-et-bases.md) : une famille est **libre** (linéairement indépendante) si la seule combinaison nulle est celle où tous les coefficients valent 0. Une **base** est une famille libre qui permet d'atteindre tous les vecteurs.

&#x20;

| Espace | Une base contient | Condition |
| ------ | ----------------- | --------- |
| ℝ² | 2 vecteurs | non colinéaires |
| ℝ³ | 3 vecteurs | non coplanaires |

&#x20;

{% hint style="success" %}
**Test rapide dans le plan** : $$\vec{a} = (a_1, a_2)$$ et $$\vec{b} = (b_1, b_2)$$ sont colinéaires si et seulement si

$$\Large a_1b_2 - a_2b_1 = 0$$

C'est le **déterminant** des deux vecteurs (« produit en croix »). S'il est non nul, $$(\vec{a}, \vec{b})$$ est une base de ℝ². On reverra ce nombre dans [11 bis](11b-produit-vectoriel-en-pratique.md) : son signe donne aussi le sens de rotation.
{% endhint %}

&#x20;

### Exercice 5 de la série 5 : décomposer dans une base de ℝ²

&#x20;

$$\vec{a} = (1, 2)$$, $$\vec{b} = (2, -1)$$, $$\vec{c} = (5, 0)$$.

**a)** $$1 \cdot (-1) - 2 \cdot 2 = -5 \neq 0$$ : $$\vec{a}$$ et $$\vec{b}$$ ne sont pas colinéaires, ils forment une base.

**b)** On cherche α, β tels que $$\vec{c} = \alpha\vec{a} + \beta\vec{b}$$. Une égalité de vecteurs = une équation par coordonnée :

$$\large \begin{pmatrix} 5 \\ 0 \end{pmatrix} = \alpha\begin{pmatrix} 1 \\ 2 \end{pmatrix} + \beta\begin{pmatrix} 2 \\ -1 \end{pmatrix} \iff \begin{cases} \alpha + 2\beta = 5 \\ 2\alpha - \beta = 0 \end{cases}$$

La seconde donne $$\beta = 2\alpha$$, puis $$\alpha + 4\alpha = 5$$ : $$\alpha = 1$$, $$\beta = 2$$.

**c)** $$[\vec{c}]_{\mathcal{B}} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$.

**d) Contrôle** : $$1 \cdot (1, 2) + 2 \cdot (2, -1) = (1 + 4, 2 - 2) = (5, 0)$$.

&#x20;

### Exercice 6 de la série 5 : une base de ℝ³

&#x20;

$$\vec{a} = (1, 0, 1)$$, $$\vec{b} = (0, 1, 1)$$, $$\vec{c} = (1, 1, 0)$$.

**a)** $$\alpha\vec{a} + \beta\vec{b} + \gamma\vec{c} = \vec{0}$$ donne le système

$$\large \begin{cases} \alpha + \gamma = 0 \\ \beta + \gamma = 0 \\ \alpha + \beta = 0 \end{cases}$$

Les deux premières donnent $$\alpha = -\gamma$$ et $$\beta = -\gamma$$ ; la troisième devient $$-2\gamma = 0$$. Donc $$\gamma = 0$$, puis $$\alpha = \beta = 0$$ : **seule la solution nulle**.

**b)** Trois vecteurs libres dans ℝ³ (dimension 3) forment automatiquement une base.

**c)** $$\vec{u} = (3, 1, 2) = \alpha\vec{a} + \beta\vec{b} + \gamma\vec{c}$$ :

$$\large \begin{cases} \alpha + \gamma = 3 \\ \beta + \gamma = 1 \\ \alpha + \beta = 2 \end{cases}$$

**Astuce** : en additionnant les trois lignes, $$2(\alpha + \beta + \gamma) = 6$$, donc $$\alpha + \beta + \gamma = 3$$. On retranche chaque ligne de ce total : $$\beta = 3 - 3 = 0$$, $$\alpha = 3 - 1 = 2$$, $$\gamma = 3 - 2 = 1$$.

$$\large \vec{u} = 2\vec{a} + \vec{c} \qquad [\vec{u}]_{\mathcal{B}} = \color{#2F9E44}\begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}$$

Contrôle : $$2(1, 0, 1) + (1, 1, 0) = (3, 1, 2)$$.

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

$$[\vec{a}]_E = (1, -2)$$, $$[\vec{b}]_E = (3, 1)$$, $$[\vec{u}]_E = (7, 0)$$.

**a)** $$1 \cdot 1 - (-2) \cdot 3 = 7 \neq 0$$ : base.

**b)** $$\alpha + 3\beta = 7$$ et $$-2\alpha + \beta = 0$$. La seconde donne $$\beta = 2\alpha$$, donc $$7\alpha = 7$$ : $$\alpha = 1$$, $$\beta = 2$$.

**c)** $$[\vec{u}]_{\mathcal{B}} = (1, 2)$$.

**d)** $$[\vec{u}]_E = (7, 0)$$ et $$[\vec{u}]_{\mathcal{B}} = (1, 2)$$ décrivent **la même flèche** : « 7 fois $$\vec{e}_1$$ » ou « une fois $$\vec{a}$$ plus deux fois $$\vec{b}$$ » mènent au même point.

{% hint style="warning" %}
Dans sa propre base, chaque vecteur de base a pour coordonnées (1 ; 0) ou (0 ; 1). Cela **ne veut pas dire** qu'il est de longueur 1 ni que les vecteurs de base sont perpendiculaires. Les formules de norme $$\sqrt{x^2 + y^2}$$ ne marchent que dans une base **orthonormée** : on calcule donc les normes avec les coordonnées dans la base canonique.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Points, milieu, partage et vecteur unitaire

&#x20;

Dans un repère orthonormé, le **rayon-vecteur** $$\overrightarrow{OA}$$ a les mêmes coordonnées que le point A. On en tire toutes les formules utiles :

| Objet | Formule |
| ----- | ------- |
| Vecteur $$\overrightarrow{AB}$$ | $$B - A$$, coordonnée par coordonnée |
| Distance AB | $$\lVert\overrightarrow{AB}\rVert = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$$ |
| Milieu M de [AB] | $$M = \frac{A + B}{2}$$ |
| Point P tel que $$\overrightarrow{AP} = k\overrightarrow{AB}$$ | $$P = A + k\overrightarrow{AB}$$ |
| Vecteur unitaire de même sens que $$\vec{u}$$ | $$\hat{u} = \frac{1}{\lVert\vec{u}\rVert}\vec{u}$$ (impossible si $$\vec{u} = \vec{0}$$) |

&#x20;

### Exercice 8 de la série 5

&#x20;

A(2, 1, 3) et B(−1, 5, 5).

**a)** $$\overrightarrow{AB} = (-1 - 2, 5 - 1, 5 - 3) = \color{#2F9E44}(-3, 4, 2)$$.

**b)** $$AB = \sqrt{9 + 16 + 4} = \color{#2F9E44}\sqrt{29}$$.

**c)** $$M = \left(\frac{2 - 1}{2}, \frac{1 + 5}{2}, \frac{3 + 5}{2}\right) = \color{#2F9E44}\left(\frac{1}{2}, 3, 4\right)$$.

**d)** Le point au tiers en partant de A : $$P = A + \frac{1}{3}\overrightarrow{AB} = \left(2 - 1, 1 + \frac{4}{3}, 3 + \frac{2}{3}\right) = \color{#2F9E44}\left(1, \frac{7}{3}, \frac{11}{3}\right)$$.

**e)** $$\hat{u} = \frac{1}{\sqrt{29}}(-3, 4, 2)$$. Sa norme vaut bien $$\frac{\sqrt{29}}{\sqrt{29}} = 1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications : projectile et drone

&#x20;

### Exercice 9 : la vitesse d'un projectile

&#x20;

La vitesse réelle est la somme d'une composante horizontale $$\vec{a} = (6, 0)$$ et d'une verticale $$\vec{b} = (0, 8)$$ (en m/s) :

$$\large \vec{c} = \vec{a} + \vec{b} = (6, 8) \qquad \lVert\vec{c}\rVert = \sqrt{36 + 64} = \color{#2F9E44}10 \text{ m/s}$$

Le parallélogramme est ici un **rectangle** : Pythagore s'applique directement.

**e)** $$\vec{u} = (3, 4) = \frac{1}{2}\vec{c}$$ : **même direction**, **même sens** (coefficient positif), **norme moitié** (5 m/s).

&#x20;

### Exercice 10 : navigation d'un drone

&#x20;

Le drone dispose de deux commandes $$\vec{a} = (2, 1)$$ et $$\vec{b} = (-1, 2)$$, utilisables plusieurs fois et dans les deux sens. Il part de O et veut atteindre P(7, 1).

**a)** $$2 \cdot 2 - 1 \cdot (-1) = 5 \neq 0$$ : base de ℝ².

**b)** $$\overrightarrow{OP} = \alpha\vec{a} + \beta\vec{b}$$ :

$$\large \begin{cases} 2\alpha - \beta = 7 \\ \alpha + 2\beta = 1 \end{cases}$$

La première donne $$\beta = 2\alpha - 7$$ ; dans la seconde, $$\alpha + 4\alpha - 14 = 1$$, donc $$\alpha = 3$$ et $$\beta = -1$$.

**c)** **Interprétation des signes** : appliquer **3 fois** la commande $$\vec{a}$$ dans son sens, et **une fois** la commande $$\vec{b}$$ **à l'envers** (le signe moins retourne la flèche).

**d)** $$[\overrightarrow{OP}]_{\mathcal{B}} = (3, -1)$$.

**e)** $$OP = \sqrt{49 + 1} = \sqrt{50} = 5\sqrt{2} \approx 7{,}07$$.

**f)** Si Q(1, 7) avait les mêmes coefficients (3, −1), on aurait $$\overrightarrow{OQ} = 3\vec{a} - \vec{b} = \overrightarrow{OP}$$, donc Q = P. Or Q ≠ P : les coefficients sont **différents**. Échanger les coordonnées canoniques n'échange pas les coordonnées dans une autre base.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Chasles

Simplifier $$\overrightarrow{MN} - \overrightarrow{PN} + \overrightarrow{PQ} - \overrightarrow{MQ}$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

Retourner les deux vecteurs précédés d'un moins, puis chercher la chaîne.

</details>

<details>

<summary>Solution détaillée</summary>

$$-\overrightarrow{PN} = \overrightarrow{NP}$$ et $$-\overrightarrow{MQ} = \overrightarrow{QM}$$. Donc

$$\overrightarrow{MN} + \overrightarrow{NP} + \overrightarrow{PQ} + \overrightarrow{QM} = \overrightarrow{MM} = \vec{0}$$

Le trajet M → N → P → Q → M est une boucle.

</details>

&#x20;

### Exercice 2 — Base et coordonnées

On donne $$\vec{a} = (2, -1)$$, $$\vec{b} = (1, 3)$$ et $$\vec{u} = (4, 5)$$.

a) Montrer que $$(\vec{a}, \vec{b})$$ est une base. b) Donner $$[\vec{u}]_{\mathcal{B}}$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

Déterminant $$a_1b_2 - a_2b_1$$, puis un système 2 × 2.

</details>

<details>

<summary>Solution détaillée</summary>

<mark style="color:orange;">a)</mark> $$2 \cdot 3 - (-1) \cdot 1 = 7 \neq 0$$ : base.

<mark style="color:orange;">b)</mark> $$2\alpha + \beta = 4$$ et $$-\alpha + 3\beta = 5$$. La première donne $$\beta = 4 - 2\alpha$$, puis $$-\alpha + 12 - 6\alpha = 5$$, donc $$\alpha = 1$$ et $$\beta = 2$$. Ainsi $$[\vec{u}]_{\mathcal{B}} = (1, 2)$$. Contrôle : $$(2, -1) + 2(1, 3) = (4, 5)$$.

</details>

&#x20;

### Exercice 3 — Partage d'un segment

A(−1, 2, 0) et B(5, −1, 3). Trouver le point P de [AB] tel que AP : PB = 2 : 1.

<details>

<summary>Cliquez pour voir l'indice</summary>

Le segment est coupé en 2 + 1 = 3 parts, et P est à 2 parts de A : $$\overrightarrow{AP} = \frac{2}{3}\overrightarrow{AB}$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AB} = (6, -3, 3)$$, donc $$\overrightarrow{AP} = (4, -2, 2)$$ et $$P = (-1 + 4, 2 - 2, 0 + 2) = (3, 0, 2)$$.

Contrôle : $$\overrightarrow{PB} = (2, -1, 1)$$, la moitié de $$\overrightarrow{AP}$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* Vecteur = direction + sens + norme. Même norme ne veut pas dire même vecteur.
* $$\vec{u} - \vec{v}$$ va du bout de $$\vec{v}$$ au bout de $$\vec{u}$$ ; $$\lambda\vec{u}$$ étire par $$|\lambda|$$ et retourne si λ < 0.
* Chasles : retourner les « moins », réordonner, emboîter. Une boucle vaut $$\vec{0}$$.
* Équation avec des points : tout exprimer depuis un même point de référence.
* Base de ℝ² ⟺ $$a_1b_2 - a_2b_1 \neq 0$$. Base de ℝ³ ⟺ le système homogène n'a que la solution nulle.
* Coordonnées = coefficients de la décomposition. Elles changent avec la base, le vecteur non.
* Milieu $$\frac{A + B}{2}$$, partage $$A + k\overrightarrow{AB}$$, unitaire $$\frac{\vec{u}}{\lVert\vec{u}\rVert}$$.
{% endhint %}

&#x20;

**Suite** → [10. Produit scalaire et projection orthogonale](10-produit-scalaire-et-projection.md), puis [10 bis](10b-produit-scalaire-en-pratique.md).
