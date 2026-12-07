---
description: Corrigés de la série 6 sur le produit scalaire — angles, développements, perpendicularité avec paramètre, décomposition parallèle-perpendiculaire, travail d'une force, similarité cosinus et traversée d'une rivière.
icon: arrows-to-dot
cover: https://placehold.co/1600x500/0f172a/34d399?text=Produit+scalaire+en+pratique
coverY: 0
---

# 10 bis. Produit scalaire en pratique : angles, orthogonalité et décompositions

<mark style="color:blue;">**Les exercices de la série 6, corrigés pas à pas. Chaque section commence par un rappel court, puis on calcule.**</mark>

&#x20;

{% hint style="info" %}
**Avant de commencer**

La théorie complète est dans [10. Produit scalaire et projection orthogonale](10-produit-scalaire-et-projection.md).

* $$\vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + u_3v_3 = \lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\cos\theta$$.
* Signe : $$> 0$$ aigu, $$= 0$$ droit, $$< 0$$ obtus.
* $$\vec{u} \cdot \vec{u} = \lVert\vec{u}\rVert^2$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Nature et mesure d'un angle

&#x20;

**Rappel.** On regarde d'abord le **signe** (nature de l'angle), puis on calcule :

$$\Large \cos\theta = \frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}$$

{% hint style="info" %}
**Pourquoi la formule en coordonnées marche.** Dans la base habituelle, les vecteurs de base sont perpendiculaires ($$\vec{e}_1 \cdot \vec{e}_2 = 0$$) et de longueur $$1$$ ($$\vec{e}_1 \cdot \vec{e}_1 = 1$$). En développant, il ne reste que $$u_1v_1 + u_2v_2 + u_3v_3$$.
{% endhint %}

&#x20;

### Exercice 1 de la série 6

$$\large \vec{a} = (2, -1, 3) \qquad \vec{b} = (-1, 4, 2) \qquad \vec{c} = (0, 5, -2)$$

&#x20;

**a) et b) Les trois produits scalaires**

$$\large \vec{a} \cdot \vec{b} = -2 - 4 + 6 = 0$$

Angle **droit**.

$$\large \vec{a} \cdot \vec{c} = 0 - 5 - 6 = -11$$

Angle **obtus**.

$$\large \vec{b} \cdot \vec{c} = 0 + 20 - 4 = 16$$

Angle **aigu**.

&#x20;

**c) Norme de $$\vec{a}$$**

$$\large \lVert\vec{a}\rVert = \sqrt{4 + 1 + 9}$$

$$\large \lVert\vec{a}\rVert = \sqrt{14}$$

Contrôle :

$$\large \vec{a} \cdot \vec{a} = 14 = \lVert\vec{a}\rVert^2 \ \checkmark$$

&#x20;

### Exercice 3 de la série 6 : la diagonale d'un cube

Dans un cube de côté $$1$$, une arête et la grande diagonale partent du même sommet :

$$\large \vec{a} = (1, 0, 0) \qquad \vec{b} = (1, 1, 1)$$

&#x20;

**a) à c) L'angle**

$$\large \vec{a} \cdot \vec{b} = 1$$

$$\large \lVert\vec{a}\rVert = 1 \qquad \lVert\vec{b}\rVert = \sqrt{3}$$

$$\large \cos\theta = \frac{1}{\sqrt{3}}$$

$$\large \theta \approx 54{,}7°$$

&#x20;

**d) Avec les autres arêtes**

Avec $$(0, 1, 0)$$ ou $$(0, 0, 1)$$, on trouve encore un produit scalaire de $$1$$ et les mêmes normes. La diagonale fait **le même angle** avec les trois arêtes.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Développer sans coordonnées (exercice 2)

&#x20;

**Rappel.** On développe comme $$(a + b)^2$$ :

$$\Large \lVert\vec{a} + \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 + 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\Large (\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = \lVert\vec{a}\rVert^2 - \lVert\vec{b}\rVert^2$$

C'est la **loi des cosinus** du [chapitre 1](../trigonometrie/01-angles-et-triangles.md), écrite avec des vecteurs.

&#x20;

### Exercice 2 de la série 6

On sait seulement :

$$\large \lVert\vec{a}\rVert = 4 \qquad \lVert\vec{b}\rVert = 5 \qquad \vec{a} \cdot \vec{b} = 3$$

&#x20;

**a) Les normes**

$$\large \lVert\vec{a} + \vec{b}\rVert^2 = 16 + 2 \cdot 3 + 25$$

$$\large \lVert\vec{a} + \vec{b}\rVert^2 = 47$$

$$\large \lVert\vec{a} + \vec{b}\rVert = \sqrt{47}$$

&#x20;

Pour $$2\,\vec{a} - \vec{b}$$, on garde le $$2$$ partout :

$$\large \lVert 2\,\vec{a} - \vec{b}\rVert^2 = 4\,\lVert\vec{a}\rVert^2 - 4\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\large \lVert 2\,\vec{a} - \vec{b}\rVert^2 = 64 - 12 + 25$$

$$\large \lVert 2\,\vec{a} - \vec{b}\rVert^2 = 77$$

$$\large \lVert 2\,\vec{a} - \vec{b}\rVert = \sqrt{77}$$

&#x20;

**b) Le produit**

$$\large (\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = 16 - 25$$

$$\large (\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = -9$$

&#x20;

**c) L'angle**

$$\large \cos\theta = \frac{3}{4 \cdot 5} = 0{,}15$$

$$\large \theta \approx 81{,}4°$$

&#x20;

**d) Cauchy-Schwarz**

Le produit scalaire ne dépasse jamais le produit des normes :

$$\large |\vec{a} \cdot \vec{b}| \leq \lVert\vec{a}\rVert\,\lVert\vec{b}\rVert$$

$$\large 3 \leq 20 \ \checkmark$$

C'est pour cela qu'un cosinus est toujours entre $$-1$$ et $$1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Perpendicularité : une équation (exercices 4 et 5)

&#x20;

**Rappel.**

$$\Large \vec{u} \perp \vec{v} \iff \vec{u} \cdot \vec{v} = 0$$

{% hint style="success" %}
**Fabriquer un vecteur perpendiculaire**

* Plan : $$(a, b) \perp (-b, a)$$.
* Espace : une coordonnée à $$0$$, puis la même astuce. Pour $$(1, -2, 3)$$ : $$(2, 1, 0)$$ ou $$(-3, 0, 1)$$.
{% endhint %}

&#x20;

### Exercice 4 de la série 6 : choisir un paramètre

$$\large \vec{a} = (1, 1, 2) \qquad \vec{b} = (1, 0, -1) \qquad \vec{c} = (3, -1, 0)$$

&#x20;

**a) Rendre $$\vec{u} = \vec{a} + \alpha\,\vec{b}$$ perpendiculaire à $$\vec{c}$$**

On écrit $$\vec{u}$$ :

$$\large \vec{u} = (1 + \alpha,\ 1,\ 2 - \alpha)$$

On impose le produit scalaire nul :

$$\large 3\,(1 + \alpha) - 1 + 0 = 0$$

$$\large 2 + 3\alpha = 0$$

$$\large \alpha = -\frac{2}{3}$$

&#x20;

**b) Contrôle**

$$\large \vec{u} = \left(\frac{1}{3},\ 1,\ \frac{8}{3}\right)$$

$$\large \vec{u} \cdot \vec{c} = 1 - 1 + 0 = 0 \ \checkmark$$

&#x20;

**c) Imposer $$\lVert\vec{a} + \beta\,\vec{b}\rVert = 4$$**

On élève au carré pour enlever la racine :

$$\large (1 + \beta)^2 + 1 + (2 - \beta)^2 = 16$$

On développe :

$$\large 2\beta^2 - 2\beta + 6 = 16$$

$$\large \beta^2 - \beta - 5 = 0$$

Formule du second degré :

$$\large \beta = \frac{1 \pm \sqrt{21}}{2}$$

$$\large \beta \approx 2{,}79 \quad \text{ou} \quad \beta \approx -1{,}79$$

&#x20;

### Exercice 5 de la série 6 : une perpendicularité cachée dans un carré

*Carré $$ABCD$$ de côté $$2$$. $$I$$ est le milieu de $$[AB]$$, $$J$$ celui de $$[AD]$$, $$K$$ celui de $$[ID]$$. Que dire de $$(AK)$$ et $$(BJ)$$ ?*

&#x20;

**a) On place un repère**

$$\large A(0, 0) \qquad B(2, 0) \qquad D(0, 2)$$

&#x20;

**b) Les milieux**

$$\large I(1, 0) \qquad J(0, 1)$$

$$\large K = \frac{I + D}{2} = \left(\frac{1}{2},\ 1\right)$$

&#x20;

**c) Le produit scalaire**

$$\large \overrightarrow{AK} = \left(\frac{1}{2},\ 1\right)$$

$$\large \overrightarrow{BJ} = (0 - 2,\ 1 - 0) = (-2, 1)$$

$$\large \overrightarrow{AK} \cdot \overrightarrow{BJ} = -1 + 1 = 0$$

Les droites $$(AK)$$ et $$(BJ)$$ sont **perpendiculaires**. Le repère transforme une question de géométrie en un petit calcul.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Couper un vecteur en deux (exercices 6 et 7)

&#x20;

**Rappel.** On coupe $$\vec{u}$$ en une partie **le long de** $$\vec{a}$$ (l'ombre) et un **reste** perpendiculaire :

$$\Large \vec{u}_{\parallel} = \frac{\vec{u} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}\,\vec{a} \qquad \vec{u}_{\perp} = \vec{u} - \vec{u}_{\parallel}$$

<figure><img src="../../../.gitbook/assets/alg10b-decomposition.png" alt="Décomposition parallèle-orthogonale" width="480"><figcaption><p>u = (4 ; 3) coupé le long de a = (2 ; 1).</p></figcaption></figure>

{% hint style="success" %}
**Deux contrôles**

1. $$\vec{u}_{\perp} \cdot \vec{a} = 0$$.
2. Pythagore : $$\lVert\vec{u}_{\parallel}\rVert^2 + \lVert\vec{u}_{\perp}\rVert^2 = \lVert\vec{u}\rVert^2$$.
{% endhint %}

&#x20;

### Exercice 7 de la série 6 (dans le plan)

$$\large \vec{a} = (2, 1) \qquad \vec{u} = (4, 3)$$

&#x20;

**a) L'ombre**

$$\large \vec{u} \cdot \vec{a} = 8 + 3 = 11$$

$$\large \vec{a} \cdot \vec{a} = 4 + 1 = 5$$

$$\large \vec{u}_{\parallel} = \frac{11}{5}\,(2, 1)$$

$$\large \vec{u}_{\parallel} = \left(\frac{22}{5},\ \frac{11}{5}\right)$$

&#x20;

**b) Le reste**

$$\large \vec{u}_{\perp} = (4, 3) - \left(\frac{22}{5},\ \frac{11}{5}\right)$$

$$\large \vec{u}_{\perp} = \left(-\frac{2}{5},\ \frac{4}{5}\right)$$

&#x20;

**d) Les contrôles**

$$\large \vec{u}_{\perp} \cdot \vec{a} = -\frac{4}{5} + \frac{4}{5} = 0 \ \checkmark$$

$$\large \lVert\vec{u}_{\parallel}\rVert^2 + \lVert\vec{u}_{\perp}\rVert^2 = \frac{121}{5} + \frac{4}{5}$$

$$\large = 25 = \lVert\vec{u}\rVert^2 \ \checkmark$$

&#x20;

### Exercice 6 de la série 6 (dans l'espace)

$$\large \vec{a} = (1, 1, 1) \qquad \vec{u} = (1, 1, 0)$$

&#x20;

**a) L'ombre**

$$\large \vec{u} \cdot \vec{a} = 2 \qquad \vec{a} \cdot \vec{a} = 3$$

$$\large \vec{u}_{\parallel} = \frac{2}{3}\,(1, 1, 1)$$

&#x20;

**b) Le reste**

$$\large \vec{u}_{\perp} = (1, 1, 0) - \left(\frac{2}{3},\ \frac{2}{3},\ \frac{2}{3}\right)$$

$$\large \vec{u}_{\perp} = \left(\frac{1}{3},\ \frac{1}{3},\ -\frac{2}{3}\right)$$

&#x20;

**c) et d) Les contrôles**

$$\large \vec{u}_{\perp} \cdot \vec{a} = \frac{1 + 1 - 2}{3} = 0 \ \checkmark$$

$$\large \lVert\vec{u}_{\parallel}\rVert^2 + \lVert\vec{u}_{\perp}\rVert^2 = \frac{4}{3} + \frac{2}{3}$$

$$\large = 2 = \lVert\vec{u}\rVert^2 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Applications

&#x20;

### Exercice 8 : le travail d'une force

Une force déplace une caisse. Le travail vaut $$W = \vec{F} \cdot \vec{u}$$.

$$\large \vec{F} = (120, 50) \text{ N} \qquad \vec{u} = (8, 0) \text{ m}$$

<figure><img src="../../../.gitbook/assets/alg10b-travail.png" alt="Décomposition d'une force" width="460"><figcaption><p>Seule la partie de F parallèle au déplacement travaille.</p></figcaption></figure>

&#x20;

**a) Le travail**

$$\large W = 120 \cdot 8 + 50 \cdot 0$$

$$\large W = 960 \text{ J}$$

&#x20;

**b) Les deux parties de la force** (le déplacement est horizontal)

$$\large \vec{F}_{\parallel} = (120, 0) \text{ N} \qquad \vec{F}_{\perp} = (0, 50) \text{ N}$$

&#x20;

**c) L'angle**

$$\large \lVert\vec{F}\rVert = \sqrt{14\,400 + 2\,500} = 130$$

$$\large \cos\theta = \frac{960}{130 \cdot 8} = \frac{12}{13}$$

$$\large \theta \approx 22{,}6°$$

&#x20;

**d) La partie perpendiculaire ne travaille pas**

$$\large \vec{F}_{\perp} \cdot \vec{u} = 0 \cdot 8 + 50 \cdot 0 = 0$$

Elle tire la caisse vers le haut, mais ne la fait pas avancer.

&#x20;

### Exercice 9 : comparer des mots (similarité cosinus)

Un modèle de langage associe un vecteur à chaque mot. Des mots de sens proche pointent dans des directions proches. On compare avec le cosinus :

$$\Large s(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}$$

$$\large \text{chat} = (2, 1, 0) \qquad \text{chien} = (1, 2, 0) \qquad \text{vélo} = (0, 0, 2)$$

&#x20;

**a) Les normes**

$$\large \sqrt{5} \qquad \sqrt{5} \qquad 2$$

&#x20;

**b) Les similarités**

$$\large s(\text{chat}, \text{chien}) = \frac{2 + 2 + 0}{\sqrt{5}\,\sqrt{5}}$$

$$\large s(\text{chat}, \text{chien}) = \frac{4}{5} = 0{,}8$$

$$\large s(\text{chat}, \text{vélo}) = \frac{0}{2\sqrt{5}} = 0$$

&#x20;

**c) Conclusion** : **chien** est le plus proche de chat. On compare des **directions**, pas des longueurs.

&#x20;

### Exercice 10 : traverser une rivière

La rivière fait $$120$$ m de large. Le bateau avance vers l'autre rive, le courant le pousse sur le côté :

$$\large \vec{v}_b = (0, 3) \text{ m/s} \qquad \vec{v}_c = (1, 0) \text{ m/s}$$

<figure><img src="../../../.gitbook/assets/alg10b-bateau.png" alt="Traversée d'une rivière" width="380"><figcaption><p>La vitesse réelle est la somme : le bateau dérive vers la droite.</p></figcaption></figure>

&#x20;

**a) La vitesse réelle**

$$\large \vec{v} = \vec{v}_b + \vec{v}_c = (1, 3)$$

$$\large \lVert\vec{v}\rVert = \sqrt{10} \approx 3{,}16 \text{ m/s}$$

&#x20;

**b) Le temps de traversée**

Le courant est horizontal : il ne change pas la vitesse vers l'autre rive.

$$\large t = \frac{120}{3} = 40 \text{ s}$$

&#x20;

**c) La dérive**

$$\large 40 \cdot 1 = 40 \text{ m}$$

Le bateau arrive en $$C(40, 120)$$.

&#x20;

**d) L'angle de déviation**

$$\large \vec{v} \cdot \vec{v}_b = 0 + 9 = 9$$

$$\large \cos\theta = \frac{9}{\sqrt{10} \cdot 3} = \frac{3}{\sqrt{10}}$$

$$\large \theta \approx 18{,}4°$$

&#x20;

**e) Compenser le courant**

On veut que la vitesse réelle soit $$(0, 3)$$ :

$$\large \vec{v}_b' + (1, 0) = (0, 3)$$

$$\large \vec{v}_b' = (-1, 3)$$

Il faut **viser vers la gauche**, contre le courant.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Exercices d'entraînement

&#x20;

### Exercice 1 — Développer sans coordonnées

$$\lVert\vec{u}\rVert = 3$$, $$\lVert\vec{v}\rVert = 2$$ et l'angle entre eux vaut $$60°$$. Calculer $$\lVert\vec{u} - 2\,\vec{v}\rVert$$.

<details>

<summary>Indice</summary>

D'abord $$\vec{u} \cdot \vec{v} = 3 \cdot 2 \cdot \cos 60°$$, puis développer le carré.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Le produit scalaire**

$$\large \vec{u} \cdot \vec{v} = 6 \cdot \frac{1}{2} = 3$$

&#x20;

**Étape 2 — Développer**

$$\large \lVert\vec{u} - 2\,\vec{v}\rVert^2 = \lVert\vec{u}\rVert^2 - 4\,\vec{u} \cdot \vec{v} + 4\,\lVert\vec{v}\rVert^2$$

$$\large = 9 - 12 + 16$$

$$\large = 13$$

&#x20;

$$\large \lVert\vec{u} - 2\,\vec{v}\rVert = \sqrt{13}$$

</details>

&#x20;

### Exercice 2 — Paramètre et décomposition

$$\large \vec{a} = (2, -1, 2) \qquad \vec{u} = (k, 4, 1)$$

* a) Pour quelle valeur de $$k$$ a-t-on $$\vec{u} \perp \vec{a}$$ ?
* b) Pour $$k = 5$$, couper $$\vec{u}$$ en une partie le long de $$\vec{a}$$ et un reste perpendiculaire.

<details>

<summary>Indice</summary>

a) $$\vec{u} \cdot \vec{a} = 2k - 4 + 2$$. b) $$\vec{a} \cdot \vec{a} = 9$$.

</details>

<details>

<summary>Solution</summary>

**a) Perpendiculaire**

$$\large 2k - 4 + 2 = 0$$

$$\large k = 1$$

&#x20;

**b) Décomposition** avec $$\vec{u} = (5, 4, 1)$$

$$\large \vec{u} \cdot \vec{a} = 10 - 4 + 2 = 8$$

$$\large \vec{u}_{\parallel} = \frac{8}{9}\,(2, -1, 2) = \left(\frac{16}{9},\ -\frac{8}{9},\ \frac{16}{9}\right)$$

$$\large \vec{u}_{\perp} = (5, 4, 1) - \left(\frac{16}{9},\ -\frac{8}{9},\ \frac{16}{9}\right)$$

$$\large \vec{u}_{\perp} = \left(\frac{29}{9},\ \frac{44}{9},\ -\frac{7}{9}\right)$$

Contrôle :

$$\large \vec{u}_{\perp} \cdot \vec{a} = \frac{58 - 44 - 14}{9} = 0 \ \checkmark$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · À retenir

&#x20;

{% hint style="success" %}
* Le signe de $$\vec{u} \cdot \vec{v}$$ donne la nature de l'angle avant tout calcul.
* Sans coordonnées, on développe comme $$(a + b)^2$$.
* Perpendiculaire $$\iff$$ produit scalaire nul : c'est une équation, on peut trouver un paramètre.
* Couper un vecteur : $$\vec{u}_{\parallel} = \frac{\vec{u} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}\,\vec{a}$$, puis le reste. Contrôler avec $$\vec{u}_{\perp} \cdot \vec{a} = 0$$ et Pythagore.
{% endhint %}

&#x20;

**Suite** → [11. Produit vectoriel et produit mixte](11-produit-vectoriel-et-mixte.md), puis [11 bis](11b-produit-vectoriel-en-pratique.md).
