---
description: Corrigés de la série 5 sur les vecteurs — direction, sens et norme, opérations, Chasles, équations vectorielles, bases, changement de base, milieu, partage, vecteur unitaire, projectile et drone.
icon: arrow-right-arrow-left
cover: https://placehold.co/1600x500/0f172a/38bdf8?text=Vecteurs+en+pratique
coverY: 0
---

# 9 bis. Vecteurs en pratique : opérations, Chasles et bases

<mark style="color:blue;">**Les exercices de la série 5, corrigés pas à pas. Chaque section commence par un rappel de deux lignes, puis on calcule.**</mark>

&#x20;

{% hint style="info" %}
**Avant de commencer**

La théorie complète est dans [9. Vecteurs, combinaisons linéaires et bases](09-vecteurs-et-bases.md). Ici, on l'applique.

* $$\overrightarrow{AB} = B - A$$ (arrivée moins départ).
* Chasles : $$\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$$.
* Une égalité de vecteurs = **une équation par ligne**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Direction, sens, norme

&#x20;

**Rappel.** Un vecteur a une **direction** (la droite qui le porte), un **sens** (où pointe la flèche) et une **norme** (sa longueur). Un nombre seul (une masse, une température) n'a ni direction ni sens.

{% hint style="warning" %}
**Direction n'est pas sens.** Une route nord-sud a **une** direction, mais **deux** sens de circulation.
{% endhint %}

&#x20;

### Exercice 1 de la série 5 : deux voitures à 80 km/h

Deux voitures roulent à $$80$$ km/h sur la même route droite, l'une vers l'est, l'autre vers l'ouest.

* **Même norme** : $$\lVert\vec{a}\rVert = \lVert\vec{b}\rVert = 80$$ km/h.
* **Même direction** : celle de la route.
* **Sens opposés**.

Les vecteurs vitesse ne sont donc **pas égaux** :

$$\large \vec{b} = -\vec{a}$$

&#x20;

### Les cas à connaître

* **Vecteurs égaux** : même direction, même sens, même norme. L'endroit où on les dessine ne compte pas.
* **Opposé** $$-\vec{u}$$ : même direction, même norme, sens contraire. $$\overrightarrow{BA} = -\overrightarrow{AB}$$.
* **Vecteur nul** $$\vec{0} = \overrightarrow{AA}$$ : longueur $$0$$, ni direction ni sens.
* **Colinéaires** : $$\vec{v} = \lambda\,\vec{u}$$. Même sens si $$\lambda > 0$$, sens opposés si $$\lambda < 0$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les trois opérations (exercice 2)

&#x20;

<figure><img src="../../../.gitbook/assets/alg09b-operations.png" alt="Addition, soustraction et multiplication par un scalaire" width="780"><figcaption><p>À gauche, la règle du parallélogramme. Au centre, u − v va du bout de v au bout de u. À droite, multiplier par λ étire et, si λ &lt; 0, retourne.</p></figcaption></figure>

&#x20;

* **Addition** : on met les flèches bout à bout (ou on complète le parallélogramme).
* **Soustraction** : $$\vec{u} - \vec{v}$$ va **du bout de $$\vec{v}$$ au bout de $$\vec{u}$$**.
* **Multiplication par $$\lambda$$** : la longueur est multipliée par $$|\lambda|$$.

&#x20;

Question d) de l'exercice 2 : l'effet de $$\lambda$$.

| $$\lambda$$ | Sens | Longueur | Exemple |
| ----------- | ---- | -------- | ------- |
| $$\lambda > 1$$ | même sens | plus long | $$2\,\vec{a}$$ |
| $$0 < \lambda < 1$$ | même sens | plus court | $$\frac{1}{2}\,\vec{a}$$ |
| $$\lambda = -1$$ | retourné | même longueur | $$-\vec{b}$$ |
| $$-1 < \lambda < 0$$ | retourné | plus court | $$-\frac{1}{2}\,\vec{a}$$ |
| $$\lambda = 0$$ | aucun | $$0$$ | $$0\,\vec{a} = \vec{0}$$ |

&#x20;

{% hint style="info" %}
**Inégalité triangulaire** : un côté d'un triangle n'est jamais plus long que les deux autres réunis.

$$\lVert\vec{u} + \vec{v}\rVert \leq \lVert\vec{u}\rVert + \lVert\vec{v}\rVert$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Chasles en chaîne (exercice 3)

&#x20;

{% hint style="success" %}
**Méthode**

1. Retourner chaque vecteur précédé d'un moins : $$-\overrightarrow{XY} = \overrightarrow{YX}$$.
2. Réordonner pour que les lettres s'emboîtent.
3. Contracter. Une boucle qui revient au départ vaut $$\vec{0}$$.
{% endhint %}

&#x20;

**a) Déjà emboîté**

$$\large \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD}$$

$$\large = \overrightarrow{AD}$$

&#x20;

**b) Deux soustractions**

$$\large \overrightarrow{AB} - \overrightarrow{AC} + \overrightarrow{DB} - \overrightarrow{DC}$$

On retourne les deux vecteurs avec un moins :

$$\large = \overrightarrow{AB} + \overrightarrow{CA} + \overrightarrow{DB} + \overrightarrow{CD}$$

On réordonne :

$$\large = (\overrightarrow{CA} + \overrightarrow{AB}) + (\overrightarrow{CD} + \overrightarrow{DB})$$

On contracte :

$$\large = \overrightarrow{CB} + \overrightarrow{CB}$$

$$\large = 2\,\overrightarrow{CB}$$

&#x20;

**c) Une soustraction**

$$\large \overrightarrow{AC} + \overrightarrow{CE} - \overrightarrow{AD}$$

Les deux premiers s'emboîtent, on retourne le troisième :

$$\large = \overrightarrow{AE} + \overrightarrow{DA}$$

On réordonne :

$$\large = \overrightarrow{DA} + \overrightarrow{AE}$$

$$\large = \overrightarrow{DE}$$

&#x20;

**d) Une boucle**

Après avoir retourné $$-\overrightarrow{DE}$$ en $$\overrightarrow{ED}$$ :

$$\large \overrightarrow{AE} + \overrightarrow{CA} + \overrightarrow{BC} + \overrightarrow{DB} + \overrightarrow{ED}$$

On cherche une chaîne qui utilise les cinq vecteurs :

$$\large = \overrightarrow{BC} + \overrightarrow{CA} + \overrightarrow{AE} + \overrightarrow{ED} + \overrightarrow{DB}$$

$$\large = \overrightarrow{BB}$$

$$\large = \vec{0}$$

Le trajet $$B \to C \to A \to E \to D \to B$$ revient au départ.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Équation vectorielle (exercice 4)

&#x20;

**Rappel.** On résout comme une équation normale. Avec des points, on exprime **tout depuis un même point** (ici $$A$$) :

$$\large \overrightarrow{BM} = \overrightarrow{BA} + \overrightarrow{AM} = \overrightarrow{AM} - \overrightarrow{AB}$$

&#x20;

**Énoncé.** Où est $$M$$ si :

$$\large 2\,\overrightarrow{MA} + 3\,\overrightarrow{BM} = \overrightarrow{AB}$$

&#x20;

**a) Exprimer $$\overrightarrow{AM}$$**

On remplace $$\overrightarrow{MA} = -\overrightarrow{AM}$$ et $$\overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB}$$ :

$$\large -2\,\overrightarrow{AM} + 3\,(\overrightarrow{AM} - \overrightarrow{AB}) = \overrightarrow{AB}$$

On développe :

$$\large -2\,\overrightarrow{AM} + 3\,\overrightarrow{AM} - 3\,\overrightarrow{AB} = \overrightarrow{AB}$$

On regroupe :

$$\large \overrightarrow{AM} = 4\,\overrightarrow{AB}$$

&#x20;

**b) Position de $$M$$**

$$M$$ est sur la droite $$(AB)$$, du côté de $$B$$, **quatre fois plus loin** que $$B$$.

&#x20;

**c) $$\overrightarrow{AM}$$ et $$\overrightarrow{BM}$$ forment-ils une base ?**

$$\large \overrightarrow{BM} = \overrightarrow{AM} - \overrightarrow{AB}$$

$$\large \overrightarrow{BM} = 3\,\overrightarrow{AB}$$

Les deux sont des multiples de $$\overrightarrow{AB}$$ : ils sont **colinéaires**. Ce n'est **pas** une base du plan.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Bases et décomposition (exercices 5 et 6)

&#x20;

**Rappel.**

| Espace | Une base | Test |
| ------ | -------- | ---- |
| $$\mathbb{R}^2$$ | $$2$$ vecteurs non colinéaires | $$a_1b_2 - a_2b_1 \neq 0$$ |
| $$\mathbb{R}^3$$ | $$3$$ vecteurs non coplanaires | seule la recette nulle donne $$\vec{0}$$ |

Les **coordonnées** dans la base sont les nombres de la recette. On les trouve avec un système.

&#x20;

### Exercice 5 de la série 5 : une base de $$\mathbb{R}^2$$

$$\large \vec{a} = (1, 2) \qquad \vec{b} = (2, -1) \qquad \vec{c} = (5, 0)$$

&#x20;

**a) Une base ?**

$$\large 1 \cdot (-1) - 2 \cdot 2 = -5$$

$$\large -5 \neq 0$$

Oui, c'est une base.

&#x20;

**b) Trouver $$\alpha$$ et $$\beta$$** avec $$\vec{c} = \alpha\,\vec{a} + \beta\,\vec{b}$$

$$\large \begin{cases} \alpha + 2\beta = 5 \\ 2\alpha - \beta = 0 \end{cases}$$

La deuxième ligne donne :

$$\large \beta = 2\alpha$$

Dans la première :

$$\large \alpha + 4\alpha = 5$$

$$\large \alpha = 1 \qquad \beta = 2$$

&#x20;

**c) Coordonnées**

$$\large [\vec{c}]_{\mathcal{B}} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$

&#x20;

**d) Contrôle**

$$\large 1 \cdot (1, 2) + 2 \cdot (2, -1)$$

$$\large = (1 + 4,\ 2 - 2) = (5, 0) \ \checkmark$$

&#x20;

### Exercice 6 de la série 5 : une base de $$\mathbb{R}^3$$

$$\large \vec{a} = (1, 0, 1) \qquad \vec{b} = (0, 1, 1) \qquad \vec{c} = (1, 1, 0)$$

&#x20;

**a) Seule la recette nulle donne $$\vec{0}$$ ?**

$$\large \begin{cases} \alpha + \gamma = 0 \\ \beta + \gamma = 0 \\ \alpha + \beta = 0 \end{cases}$$

Les deux premières lignes donnent :

$$\large \alpha = -\gamma \qquad \beta = -\gamma$$

Dans la troisième :

$$\large -2\gamma = 0$$

$$\large \gamma = 0 \qquad \alpha = 0 \qquad \beta = 0$$

Oui : les trois vecteurs sont indépendants.

&#x20;

**b) Une base ?** Trois vecteurs indépendants dans $$\mathbb{R}^3$$ : oui, automatiquement.

&#x20;

**c) Décomposer $$\vec{u} = (3, 1, 2)$$**

$$\large \begin{cases} \alpha + \gamma = 3 \\ \beta + \gamma = 1 \\ \alpha + \beta = 2 \end{cases}$$

**Astuce** : on additionne les trois lignes.

$$\large 2\,(\alpha + \beta + \gamma) = 6$$

$$\large \alpha + \beta + \gamma = 3$$

On retire chaque ligne de ce total :

$$\large \beta = 3 - 3 = 0$$

$$\large \alpha = 3 - 1 = 2$$

$$\large \gamma = 3 - 2 = 1$$

&#x20;

$$\Large [\vec{u}]_{\mathcal{B}} = \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}$$

Contrôle :

$$\large 2\,(1, 0, 1) + (1, 1, 0) = (3, 1, 2) \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Changer de base (exercice 7)

&#x20;

**Rappel.** Changer de base, c'est changer de règle graduée : **la flèche reste la même**, seuls les nombres qui la décrivent changent.

<figure><img src="../../../.gitbook/assets/alg09b-changement-base.png" alt="Un même vecteur dans deux bases" width="720"><figcaption><p>Le même vecteur u : (7 ; 0) sur la grille carrée, (1 ; 2) sur la grille oblique de la base (a, b).</p></figcaption></figure>

&#x20;

$$\large [\vec{a}]_E = (1, -2) \qquad [\vec{b}]_E = (3, 1) \qquad [\vec{u}]_E = (7, 0)$$

&#x20;

**a) Une base ?**

$$\large 1 \cdot 1 - (-2) \cdot 3 = 7$$

$$\large 7 \neq 0$$

Oui.

&#x20;

**b) Trouver $$\alpha$$ et $$\beta$$**

$$\large \begin{cases} \alpha + 3\beta = 7 \\ -2\alpha + \beta = 0 \end{cases}$$

La deuxième ligne donne :

$$\large \beta = 2\alpha$$

Dans la première :

$$\large 7\alpha = 7$$

$$\large \alpha = 1 \qquad \beta = 2$$

&#x20;

**c) Coordonnées dans $$\mathcal{B}$$**

$$\large [\vec{u}]_{\mathcal{B}} = (1, 2)$$

&#x20;

**d) Pourquoi deux réponses différentes ?**

$$\large [\vec{u}]_E = (7, 0) \qquad [\vec{u}]_{\mathcal{B}} = (1, 2)$$

C'est la **même flèche** : « $$7$$ fois $$\vec{e}_1$$ » ou « $$1$$ fois $$\vec{a}$$ plus $$2$$ fois $$\vec{b}$$ » mènent au même point.

&#x20;

{% hint style="warning" %}
La formule de longueur $$\sqrt{x^2 + y^2}$$ ne marche **que** dans la base habituelle (orthonormée). Pour une norme, on utilise donc toujours les coordonnées dans $$E$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Points, milieu, partage (exercice 8)

&#x20;

**Rappel.**

| On cherche | Formule |
| ---------- | ------- |
| Vecteur $$\overrightarrow{AB}$$ | $$B - A$$ |
| Distance $$AB$$ | $$\lVert\overrightarrow{AB}\rVert$$ |
| Milieu de $$[AB]$$ | $$\dfrac{A + B}{2}$$ |
| Point $$P$$ avec $$\overrightarrow{AP} = k\,\overrightarrow{AB}$$ | $$P = A + k\,\overrightarrow{AB}$$ |
| Vecteur unitaire | $$\dfrac{\vec{u}}{\lVert\vec{u}\rVert}$$ |

&#x20;

$$\large A(2, 1, 3) \qquad B(-1, 5, 5)$$

&#x20;

**a) Le vecteur**

$$\large \overrightarrow{AB} = (-1 - 2,\ 5 - 1,\ 5 - 3)$$

$$\large \overrightarrow{AB} = (-3, 4, 2)$$

&#x20;

**b) La distance**

$$\large AB = \sqrt{9 + 16 + 4}$$

$$\large AB = \sqrt{29}$$

&#x20;

**c) Le milieu**

$$\large M = \left(\frac{2 - 1}{2},\ \frac{1 + 5}{2},\ \frac{3 + 5}{2}\right)$$

$$\large M = \left(\frac{1}{2},\ 3,\ 4\right)$$

&#x20;

**d) Le point au tiers, en partant de $$A$$**

$$\large P = A + \frac{1}{3}\,\overrightarrow{AB}$$

$$\large P = \left(2 - 1,\ 1 + \frac{4}{3},\ 3 + \frac{2}{3}\right)$$

$$\large P = \left(1,\ \frac{7}{3},\ \frac{11}{3}\right)$$

&#x20;

**e) Le vecteur unitaire**

$$\large \hat{u} = \frac{1}{\sqrt{29}}\,(-3, 4, 2)$$

Contrôle :

$$\large \lVert\hat{u}\rVert = \frac{\sqrt{29}}{\sqrt{29}} = 1 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications : projectile et drone

&#x20;

### Exercice 9 : la vitesse d'un projectile

La vitesse est la somme d'une partie horizontale et d'une partie verticale (en m/s) :

$$\large \vec{a} = (6, 0) \qquad \vec{b} = (0, 8)$$

&#x20;

**c) et d) Le vecteur vitesse**

$$\large \vec{c} = \vec{a} + \vec{b} = (6, 8)$$

$$\large \lVert\vec{c}\rVert = \sqrt{36 + 64}$$

$$\large \lVert\vec{c}\rVert = 10 \text{ m/s}$$

Les deux parties sont perpendiculaires : c'est directement Pythagore.

&#x20;

**e) Comparer avec $$\vec{u} = (3, 4)$$**

$$\large \vec{u} = \frac{1}{2}\,\vec{c}$$

Même direction, même sens (le nombre est positif), longueur moitié : $$5$$ m/s.

&#x20;

### Exercice 10 : navigation d'un drone

Le drone a deux commandes, utilisables plusieurs fois et dans les deux sens. Il part de $$O$$ et veut atteindre $$P(7, 1)$$.

$$\large \vec{a} = (2, 1) \qquad \vec{b} = (-1, 2)$$

&#x20;

**a) Une base ?**

$$\large 2 \cdot 2 - 1 \cdot (-1) = 5$$

$$\large 5 \neq 0$$

Oui.

&#x20;

**b) Les coefficients**

$$\large \begin{cases} 2\alpha - \beta = 7 \\ \alpha + 2\beta = 1 \end{cases}$$

La première ligne donne :

$$\large \beta = 2\alpha - 7$$

Dans la deuxième :

$$\large \alpha + 4\alpha - 14 = 1$$

$$\large \alpha = 3 \qquad \beta = -1$$

&#x20;

**c) Ce que disent les signes**

* $$\alpha = 3$$ : utiliser **3 fois** la commande $$\vec{a}$$ ;
* $$\beta = -1$$ : utiliser **une fois** la commande $$\vec{b}$$ **à l'envers**.

&#x20;

**d) Coordonnées dans la base**

$$\large [\overrightarrow{OP}]_{\mathcal{B}} = (3, -1)$$

&#x20;

**e) La distance directe**

$$\large OP = \sqrt{49 + 1}$$

$$\large OP = 5\sqrt{2} \approx 7{,}07$$

&#x20;

**f) Et pour $$Q(1, 7)$$ ?**

On refait le système :

$$\large \begin{cases} 2\alpha - \beta = 1 \\ \alpha + 2\beta = 7 \end{cases}$$

$$\large \beta = 2\alpha - 1$$

$$\large \alpha + 4\alpha - 2 = 7$$

$$\large \alpha = \frac{9}{5} \qquad \beta = \frac{13}{5}$$

Échanger les coordonnées habituelles ($$(7, 1)$$ devient $$(1, 7)$$) **n'échange pas** les coordonnées dans une autre base.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices d'entraînement

&#x20;

### Exercice 1 — Chasles

Simplifier :

$$\large \overrightarrow{MN} - \overrightarrow{PN} + \overrightarrow{PQ} - \overrightarrow{MQ}$$

<details>

<summary>Indice</summary>

Retourne les deux vecteurs précédés d'un moins, puis cherche la chaîne.

</details>

<details>

<summary>Solution</summary>

On retourne :

$$\large -\overrightarrow{PN} = \overrightarrow{NP} \qquad -\overrightarrow{MQ} = \overrightarrow{QM}$$

&#x20;

On emboîte :

$$\large \overrightarrow{MN} + \overrightarrow{NP} + \overrightarrow{PQ} + \overrightarrow{QM}$$

$$\large = \overrightarrow{MM}$$

$$\large = \vec{0}$$

Le trajet $$M \to N \to P \to Q \to M$$ est une boucle.

</details>

&#x20;

### Exercice 2 — Base et coordonnées

$$\large \vec{a} = (2, -1) \qquad \vec{b} = (1, 3) \qquad \vec{u} = (4, 5)$$

* a) Montrer que $$(\vec{a}, \vec{b})$$ est une base.
* b) Donner $$[\vec{u}]_{\mathcal{B}}$$.

<details>

<summary>Indice</summary>

Le test $$a_1b_2 - a_2b_1$$, puis un système à deux inconnues.

</details>

<details>

<summary>Solution</summary>

**a) Base**

$$\large 2 \cdot 3 - (-1) \cdot 1 = 7$$

$$\large 7 \neq 0$$

&#x20;

**b) Coordonnées**

$$\large \begin{cases} 2\alpha + \beta = 4 \\ -\alpha + 3\beta = 5 \end{cases}$$

$$\large \beta = 4 - 2\alpha$$

$$\large -\alpha + 12 - 6\alpha = 5$$

$$\large \alpha = 1 \qquad \beta = 2$$

$$\large [\vec{u}]_{\mathcal{B}} = (1, 2)$$

Contrôle :

$$\large (2, -1) + 2\,(1, 3) = (4, 5) \ \checkmark$$

</details>

&#x20;

### Exercice 3 — Partage d'un segment

$$\large A(-1, 2, 0) \qquad B(5, -1, 3)$$

Trouver le point $$P$$ de $$[AB]$$ tel que $$AP : PB = 2 : 1$$.

<details>

<summary>Indice</summary>

On coupe $$[AB]$$ en $$2 + 1 = 3$$ parts, et $$P$$ est à $$2$$ parts de $$A$$.

</details>

<details>

<summary>Solution</summary>

$$\large \overrightarrow{AB} = (6, -3, 3)$$

$$\large \overrightarrow{AP} = \frac{2}{3}\,\overrightarrow{AB} = (4, -2, 2)$$

$$\large P = (-1 + 4,\ 2 - 2,\ 0 + 2)$$

$$\large P = (3, 0, 2)$$

Contrôle :

$$\large \overrightarrow{PB} = (2, -1, 1) = \frac{1}{2}\,\overrightarrow{AP} \ \checkmark$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* Même longueur ne veut pas dire même vecteur : il faut aussi la même direction et le même sens.
* Chasles : retourner les « moins », réordonner, emboîter. Une boucle vaut $$\vec{0}$$.
* Équation avec des points : tout écrire depuis un même point.
* Base de $$\mathbb{R}^2$$ : $$a_1b_2 - a_2b_1 \neq 0$$. Coordonnées : un système, une ligne à la fois.
* Les coordonnées changent avec la base, la flèche non.
{% endhint %}

&#x20;

**Suite** → [10. Produit scalaire et projection orthogonale](10-produit-scalaire-et-projection.md), puis [10 bis](10b-produit-scalaire-en-pratique.md).
