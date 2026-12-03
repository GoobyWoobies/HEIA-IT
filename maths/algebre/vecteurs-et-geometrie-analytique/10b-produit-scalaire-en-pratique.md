---
description: Le produit scalaire en pratique — pourquoi les deux définitions coïncident, développer des normes, Cauchy-Schwarz, nature et mesure d'un angle, trouver un vecteur orthogonal, décomposition parallèle-orthogonale, travail d'une force, similarité cosinus et traversée d'une rivière.
icon: arrows-to-dot
cover: https://placehold.co/1600x500/0f172a/34d399?text=Produit+scalaire+en+pratique
coverY: 0
---

# 10 bis. Produit scalaire en pratique : angles, orthogonalité et décompositions

<mark style="color:blue;">**Les outils de la série 6 : calculer avec le produit scalaire comme avec une identité remarquable, reconnaître un angle, construire une perpendiculaire et séparer un vecteur en deux morceaux utiles.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Le produit scalaire est un **nombre** : $$\vec{u} \cdot \vec{v} = \lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\cos\theta = u_1v_1 + u_2v_2 + u_3v_3$$.
* Il se **développe** comme un produit de nombres : $$\lVert\vec{a} + \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 + 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$.
* Son **signe** donne la nature de l'angle : > 0 aigu, = 0 droit, < 0 obtus.
* **Perpendiculaire** ⟺ produit scalaire nul : c'est une **équation**, qu'on peut résoudre pour trouver un paramètre.
* Tout vecteur se coupe en une partie **parallèle** à une direction et une partie **perpendiculaire**, et Pythagore relie leurs longueurs.

Prérequis : [10. Produit scalaire et projection orthogonale](10-produit-scalaire-et-projection.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Deux définitions, un seul nombre

&#x20;

Le cours part de la **définition géométrique** : pour deux vecteurs non nuls qui font un angle $$\theta \in [0, \pi]$$,

$$\Large \vec{u} \cdot \vec{v} = \lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\cos\theta$$

(et $$\vec{u} \cdot \vec{0} = 0$$). Dans une base **orthonormée**, on calcule avec les coordonnées :

$$\Large \vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + u_3v_3$$

&#x20;

**Pourquoi c'est la même chose ?** On écrit $$\vec{u} = u_1\vec{e}_1 + u_2\vec{e}_2$$ et $$\vec{v} = v_1\vec{e}_1 + v_2\vec{e}_2$$, et on développe comme un produit de parenthèses (4 termes). Dans une base orthonormée :

* $$\vec{e}_1 \cdot \vec{e}_2 = 0$$ (perpendiculaires) : les deux termes « croisés » disparaissent ;
* $$\vec{e}_1 \cdot \vec{e}_1 = \vec{e}_2 \cdot \vec{e}_2 = 1$$ (longueur 1) : il reste $$u_1v_1 + u_2v_2$$.

C'est pour cela que la formule en coordonnées **exige une base orthonormée**.

&#x20;

{% hint style="danger" %}
**Pas d'associativité.** $$\vec{u} \cdot \vec{v}$$ est un nombre, donc $$\vec{u} \cdot \vec{v} \cdot \vec{w}$$ **n'a pas de sens**. Et les deux façons de mettre des parenthèses donnent des vecteurs différents : avec $$\vec{u} = (1, -2, 3)$$, $$\vec{v} = (2, 1, -1)$$ et $$\vec{w} = (-1, 0, 1)$$, on a $$\vec{u} \cdot \vec{v} = -3$$ et $$\vec{v} \cdot \vec{w} = -3$$, puis

$$(\vec{u} \cdot \vec{v})\,\vec{w} = (3, 0, -3) \qquad \text{mais} \qquad (\vec{v} \cdot \vec{w})\,\vec{u} = (-3, 6, -9)$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Développer comme une identité remarquable

&#x20;

Le produit scalaire est **symétrique** et **distributif** : on développe exactement comme $$(a + b)^2$$ ou $$(a + b)(a - b)$$. Avec $$\vec{x} \cdot \vec{x} = \lVert\vec{x}\rVert^2$$ :

$$\Large \lVert\vec{a} + \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 + 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\Large \lVert\vec{a} - \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 - 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\Large (\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = \lVert\vec{a}\rVert^2 - \lVert\vec{b}\rVert^2$$

&#x20;

**Le lien avec le théorème du cosinus.** Dans le triangle construit sur $$\vec{a}$$ et $$\vec{b}$$, le troisième côté est $$\vec{a} - \vec{b}$$. La deuxième formule, avec $$\vec{a} \cdot \vec{b} = \lVert\vec{a}\rVert\lVert\vec{b}\rVert\cos\theta$$, devient

$$\large c^2 = a^2 + b^2 - 2ab\cos\theta$$

C'est exactement la loi des cosinus (ou théorème du cosinus) du [chapitre 1](../trigonometrie/01-angles-et-triangles.md) : il n'y a rien de nouveau à apprendre.

&#x20;

### Exercice 2 de la série 6

&#x20;

*On sait seulement que $$\lVert\vec{a}\rVert = 4$$, $$\lVert\vec{b}\rVert = 5$$ et $$\vec{a} \cdot \vec{b} = 3$$.* On n'a pas les coordonnées : on **développe**.

&#x20;

**a)** $$\lVert\vec{a} + \vec{b}\rVert^2 = 16 + 2 \cdot 3 + 25 = 47$$, donc $$\lVert\vec{a} + \vec{b}\rVert = \color{#2F9E44}\sqrt{47}$$.

Pour $$2\vec{a} - \vec{b}$$, on développe en gardant les coefficients :

$$\large \lVert 2\vec{a} - \vec{b}\rVert^2 = 4\lVert\vec{a}\rVert^2 - 4\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2 = 64 - 12 + 25 = 77 \quad\Rightarrow\quad \color{#2F9E44}\sqrt{77}$$

**b)** $$(\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = 16 - 25 = \color{#2F9E44}-9$$.

**c)** $$\cos\theta = \frac{3}{4 \cdot 5} = 0{,}15$$, donc $$\theta = \arccos(0{,}15) \approx \color{#2F9E44}81{,}4°$$.

**d)** Cauchy-Schwarz (section suivante) : $$|3| \leq 4 \cdot 5 = 20$$. Vérifiée.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · L'inégalité de Cauchy-Schwarz

&#x20;

Comme $$|\cos\theta| \leq 1$$,

$$\Large \boxed{|\vec{u} \cdot \vec{v}| \leq \lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}$$

avec **égalité** seulement si les vecteurs sont **colinéaires** ($$\cos\theta = \pm 1$$).

&#x20;

**À quoi ça sert ?** C'est elle qui garantit que $$\frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\lVert\vec{v}\rVert}$$ est toujours entre −1 et 1, donc qu'on peut toujours en prendre l'arccos. Si tu trouves un cosinus de 1,3, tu sais qu'il y a une **erreur de calcul**.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Nature et mesure d'un angle

&#x20;

Les normes sont positives : le signe de $$\vec{u} \cdot \vec{v}$$ est celui de $$\cos\theta$$. On lit donc la nature de l'angle **avant** tout calcul.

| $$\vec{u} \cdot \vec{v}$$ | Angle θ |
| -------------------------- | ------- |
| > 0 | aigu (< 90°) |
| = 0 | droit (90°) |
| < 0 | obtus (> 90°) |

Puis la mesure : $$\theta = \arccos\left(\frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}\right)$$.

&#x20;

### Exercice 1 de la série 6

&#x20;

$$\vec{a} = (2, -1, 3)$$, $$\vec{b} = (-1, 4, 2)$$, $$\vec{c} = (0, 5, -2)$$.

| Paire | Calcul | Résultat | Angle |
| ----- | ------ | -------- | ----- |
| $$\vec{a} \cdot \vec{b}$$ | −2 − 4 + 6 | 0 | droit |
| $$\vec{a} \cdot \vec{c}$$ | 0 − 5 − 6 | −11 | obtus |
| $$\vec{b} \cdot \vec{c}$$ | 0 + 20 − 4 | 16 | aigu |

**c)** $$\lVert\vec{a}\rVert = \sqrt{4 + 1 + 9} = \sqrt{14}$$ et $$\vec{a} \cdot \vec{a} = 4 + 1 + 9 = 14 = \lVert\vec{a}\rVert^2$$.

&#x20;

### Exercice 3 de la série 6 : la diagonale d'un cube

&#x20;

Dans un cube unité, l'arête $$\vec{a} = (1, 0, 0)$$ et la diagonale principale $$\vec{b} = (1, 1, 1)$$ partent du même sommet.

$$\large \vec{a} \cdot \vec{b} = 1 \qquad \lVert\vec{a}\rVert = 1 \qquad \lVert\vec{b}\rVert = \sqrt{3} \qquad \cos\theta = \frac{1}{\sqrt{3}} \qquad \theta \approx \color{#2F9E44}54{,}7°$$

**d)** Avec l'arête (0, 1, 0) ou (0, 0, 1), le produit scalaire vaut encore 1 et les normes sont les mêmes : la diagonale fait **le même angle** avec les trois arêtes. Elle est « équitable » par symétrie du cube.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · L'orthogonalité, une équation à résoudre

&#x20;

$$\Large \vec{u} \perp \vec{v} \iff \vec{u} \cdot \vec{v} = 0$$

Cette équation sert dans les deux sens : **vérifier** une perpendicularité, ou **trouver** une inconnue qui la rend vraie.

&#x20;

{% hint style="success" %}
**Fabriquer un vecteur orthogonal à la main**

* Dans ℝ² : $$(a, b) \perp (-b, a)$$ (on échange et on change un signe). Vérification : $$-ab + ba = 0$$.
* Dans ℝ³ : on met **une coordonnée à 0** et on applique l'astuce du plan aux deux autres. Pour $$\vec{u} = (1, -2, 3)$$ : avec la 3e à 0, $$(2, 1, 0)$$ ; avec la 2e à 0, $$(-3, 0, 1)$$. Ces deux vecteurs sont orthogonaux à $$\vec{u}$$ et non colinéaires entre eux.
{% endhint %}

&#x20;

### Exercice 4 de la série 6 : choisir un paramètre

&#x20;

$$\vec{a} = (1, 1, 2)$$, $$\vec{b} = (1, 0, -1)$$, $$\vec{c} = (3, -1, 0)$$.

**a)** $$\vec{u} = \vec{a} + \alpha\vec{b} = (1 + \alpha, 1, 2 - \alpha)$$. On impose $$\vec{u} \cdot \vec{c} = 0$$ :

$$\large 3(1 + \alpha) - 1 + 0 = 0 \iff 2 + 3\alpha = 0 \iff \color{#2F9E44}\alpha = -\frac{2}{3}$$

**b) Contrôle** : $$\vec{u} = \left(\frac{1}{3}, 1, \frac{8}{3}\right)$$ et $$\vec{u} \cdot \vec{c} = 1 - 1 + 0 = 0$$.

**c)** On veut $$\lVert\vec{a} + \beta\vec{b}\rVert = 4$$. On élève au carré pour se débarrasser de la racine :

$$\large (1 + \beta)^2 + 1 + (2 - \beta)^2 = 16 \iff 2\beta^2 - 2\beta + 6 = 16 \iff \beta^2 - \beta - 5 = 0$$

$$\large \beta = \frac{1 \pm \sqrt{21}}{2} \qquad (\approx 2{,}79 \text{ ou } -1{,}79)$$

&#x20;

### Exercice 5 de la série 6 : une perpendicularité cachée dans un carré

&#x20;

*Carré ABCD de côté 2, I milieu de [AB], J milieu de [AD], K milieu de [ID]. Que dire de (AK) et (BJ) ?*

On place le carré dans un repère : A(0, 0), B(2, 0), D(0, 2). Les milieux : I(1, 0), J(0, 1), et K milieu de I(1, 0) et D(0, 2), soit $$K\left(\frac{1}{2}, 1\right)$$.

$$\large \overrightarrow{AK} = \left(\frac{1}{2}, 1\right) \qquad \overrightarrow{BJ} = (0 - 2, 1 - 0) = (-2, 1) \qquad \overrightarrow{AK} \cdot \overrightarrow{BJ} = -1 + 1 = 0$$

Les droites (AK) et (BJ) sont **perpendiculaires**. Le repère transforme une question de géométrie en un calcul de trois lignes : c'est toute l'idée de la géométrie analytique.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Décomposition parallèle-orthogonale

&#x20;

On coupe $$\vec{u}$$ en deux morceaux par rapport à une direction $$\vec{a} \neq \vec{0}$$ :

$$\Large \vec{u} = \underbrace{\vec{u}_{\parallel}}_{\text{le long de } \vec{a}} + \underbrace{\vec{u}_{\perp}}_{\text{perpendiculaire à } \vec{a}} \qquad \vec{u}_{\parallel} = \operatorname{proj}_{\vec{a}}(\vec{u}) = \frac{\vec{u} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}\,\vec{a} \qquad \vec{u}_{\perp} = \vec{u} - \vec{u}_{\parallel}$$

Les deux morceaux sont perpendiculaires : **Pythagore** s'applique,

$$\Large \lVert\vec{u}\rVert^2 = \lVert\vec{u}_{\parallel}\rVert^2 + \lVert\vec{u}_{\perp}\rVert^2$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg10b-decomposition.png" alt="Décomposition parallèle-orthogonale" width="480"><figcaption><p>u = (4 ; 3) coupé le long de a = (2 ; 1) : un morceau sur la droite de a, l'autre perpendiculaire.</p></figcaption></figure>

&#x20;

{% hint style="success" %}
**Deux contrôles systématiques**

1. $$\vec{u}_{\perp} \cdot \vec{a} = 0$$ (le reste est bien perpendiculaire).
2. $$\lVert\vec{u}_{\parallel}\rVert^2 + \lVert\vec{u}_{\perp}\rVert^2 = \lVert\vec{u}\rVert^2$$.
{% endhint %}

&#x20;

### Exercice 7 de la série 6 (dans le plan)

&#x20;

$$\vec{a} = (2, 1)$$ et $$\vec{u} = (4, 3)$$.

$$\large \vec{u} \cdot \vec{a} = 8 + 3 = 11 \qquad \vec{a} \cdot \vec{a} = 5 \qquad \vec{u}_{\parallel} = \frac{11}{5}(2, 1) = \color{#2F9E44}\left(\frac{22}{5}, \frac{11}{5}\right)$$

$$\large \vec{u}_{\perp} = (4, 3) - \left(\frac{22}{5}, \frac{11}{5}\right) = \color{#2F9E44}\left(-\frac{2}{5}, \frac{4}{5}\right)$$

Contrôles : $$\vec{u}_{\perp} \cdot \vec{a} = -\frac{4}{5} + \frac{4}{5} = 0$$, et $$\frac{121}{5} + \frac{4}{5} = 25 = \lVert\vec{u}\rVert^2$$.

&#x20;

### Exercice 6 de la série 6 (dans l'espace)

&#x20;

$$\vec{a} = (1, 1, 1)$$ et $$\vec{u} = (1, 1, 0)$$ : $$\vec{u} \cdot \vec{a} = 2$$, $$\vec{a} \cdot \vec{a} = 3$$.

$$\large \vec{u}_{\parallel} = \frac{2}{3}(1, 1, 1) \qquad \vec{u}_{\perp} = \left(\frac{1}{3}, \frac{1}{3}, -\frac{2}{3}\right)$$

Contrôles : $$\vec{u}_{\perp} \cdot \vec{a} = \frac{1 + 1 - 2}{3} = 0$$ ; $$\lVert\vec{u}_{\parallel}\rVert^2 = \frac{4}{3}$$, $$\lVert\vec{u}_{\perp}\rVert^2 = \frac{2}{3}$$, et leur somme vaut 2 $$= \lVert\vec{u}\rVert^2$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Applications

&#x20;

### Exercice 8 : le travail d'une force

&#x20;

Une force $$\vec{F} = (120, 50)$$ N déplace une caisse de $$\vec{u} = (8, 0)$$ m. Le travail est $$W = \vec{F} \cdot \vec{u}$$.

<figure><img src="../../../.gitbook/assets/alg10b-travail.png" alt="Décomposition d'une force" width="460"><figcaption><p>Seule la partie de F parallèle au déplacement travaille.</p></figcaption></figure>

**a)** $$W = 120 \cdot 8 + 50 \cdot 0 = \color{#2F9E44}960 \text{ J}$$.

**b)** Le déplacement est horizontal : $$\vec{F}_{\parallel} = (120, 0)$$ N et $$\vec{F}_{\perp} = (0, 50)$$ N.

**c)** $$\lVert\vec{F}\rVert = \sqrt{14\,400 + 2\,500} = 130$$, donc $$\cos\theta = \frac{960}{130 \cdot 8} = \frac{12}{13}$$ et $$\theta \approx \color{#2F9E44}22{,}6°$$.

**d)** $$\vec{F}_{\perp} \cdot \vec{u} = 0$$ : la partie verticale tire la caisse vers le haut, mais ne la fait pas avancer. Elle ne fournit **aucun travail**.

&#x20;

### Exercice 9 : comparer des mots avec la similarité cosinus

&#x20;

Un modèle d'embeddings (utilisé par les grands modèles de langage) associe à chaque mot un vecteur ; deux mots de sens proche ont des directions proches. On mesure la ressemblance par

$$\Large s(\vec{u}, \vec{v}) = \frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert} = \cos\theta$$

Avec chat = (2, 1, 0), chien = (1, 2, 0), vélo = (0, 0, 2) :

* normes : $$\sqrt{5}$$, $$\sqrt{5}$$, 2 ;
* $$s(\text{chat}, \text{chien}) = \frac{2 + 2 + 0}{5} = 0{,}8$$ : directions proches ;
* $$s(\text{chat}, \text{vélo}) = \frac{0}{2\sqrt{5}} = 0$$ : directions perpendiculaires, aucun rapport.

**Chien** est le plus proche de chat. On compare des **directions**, pas des longueurs : un texte deux fois plus long a un vecteur plus long, mais parle du même sujet.

&#x20;

### Exercice 10 : traverser une rivière

&#x20;

Le bateau avance à $$\vec{v}_b = (0, 3)$$ m/s vers l'autre rive (largeur 120 m) ; le courant le pousse de $$\vec{v}_c = (1, 0)$$ m/s.

<figure><img src="../../../.gitbook/assets/alg10b-bateau.png" alt="Traversée d'une rivière" width="420"><figcaption><p>La vitesse réelle est la somme : le bateau dérive vers la droite.</p></figcaption></figure>

**a)** $$\vec{v} = \vec{v}_b + \vec{v}_c = (1, 3)$$ et $$\lVert\vec{v}\rVert = \sqrt{10} \approx 3{,}16$$ m/s.

**b)** Le courant est **horizontal** : il ne change pas la composante vers l'autre rive (3 m/s). Temps : $$\frac{120}{3} = 40$$ s.

**c)** En 40 s, le courant pousse de $$40 \cdot 1 = 40$$ m : $$C = (40, 120)$$, soit **40 m** à droite de B.

**d)** $$\vec{v} \cdot \vec{v}_b = 0 + 9 = 9$$, $$\cos\theta = \frac{9}{\sqrt{10} \cdot 3} = \frac{3}{\sqrt{10}}$$, $$\theta \approx 18{,}4°$$.

**e)** On veut $$\vec{v}_b' + (1, 0) = (0, 3)$$, donc $$\vec{v}_b' = (-1, 3)$$ : il faut **pointer vers la gauche**, contre le courant.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Exercices

&#x20;

### Exercice 1 — Développer sans coordonnées

On sait que $$\lVert\vec{u}\rVert = 3$$, $$\lVert\vec{v}\rVert = 2$$ et que l'angle entre eux vaut 60°. Calculer $$\lVert\vec{u} - 2\vec{v}\rVert$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

Commencer par $$\vec{u} \cdot \vec{v} = 3 \cdot 2 \cdot \cos 60°$$, puis développer le carré.

</details>

<details>

<summary>Solution détaillée</summary>

$$\vec{u} \cdot \vec{v} = 6 \cdot \frac{1}{2} = 3$$. Puis

$$\lVert\vec{u} - 2\vec{v}\rVert^2 = 9 - 4 \cdot 3 + 4 \cdot 4 = 13$$

donc $$\lVert\vec{u} - 2\vec{v}\rVert = \sqrt{13}$$.

</details>

&#x20;

### Exercice 2 — Paramètre et décomposition

$$\vec{a} = (2, -1, 2)$$ et $$\vec{u} = (k, 4, 1)$$.

a) Pour quelle valeur de k a-t-on $$\vec{u} \perp \vec{a}$$ ?
b) Pour k = 5, décomposer $$\vec{u}$$ en parties parallèle et perpendiculaire à $$\vec{a}$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) $$\vec{u} \cdot \vec{a} = 2k - 4 + 2$$. b) $$\vec{a} \cdot \vec{a} = 9$$.

</details>

<details>

<summary>Solution détaillée</summary>

<mark style="color:orange;">a)</mark> $$2k - 2 = 0$$, donc $$k = 1$$.

<mark style="color:orange;">b)</mark> $$\vec{u} = (5, 4, 1)$$, $$\vec{u} \cdot \vec{a} = 10 - 4 + 2 = 8$$. Donc $$\vec{u}_{\parallel} = \frac{8}{9}(2, -1, 2)$$ et

$$\vec{u}_{\perp} = (5, 4, 1) - \left(\frac{16}{9}, -\frac{8}{9}, \frac{16}{9}\right) = \left(\frac{29}{9}, \frac{44}{9}, -\frac{7}{9}\right)$$

Contrôle : $$\vec{u}_{\perp} \cdot \vec{a} = \frac{58 - 44 - 14}{9} = 0$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$\vec{u} \cdot \vec{v} = \lVert\vec{u}\rVert\lVert\vec{v}\rVert\cos\theta = u_1v_1 + u_2v_2 + u_3v_3$$ (base orthonormée). C'est un nombre ; $$\vec{u} \cdot \vec{v} \cdot \vec{w}$$ n'existe pas.
* On développe comme $$(a + b)^2$$ : $$\lVert\vec{a} \pm \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 \pm 2\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$ (théorème du cosinus).
* Cauchy-Schwarz : $$|\vec{u} \cdot \vec{v}| \leq \lVert\vec{u}\rVert\lVert\vec{v}\rVert$$ ; un cosinus hors de [−1 ; 1] signale une erreur.
* Signe du produit scalaire = nature de l'angle. Orthogonal ⟺ produit scalaire nul.
* $$(a, b) \perp (-b, a)$$ ; dans ℝ³, une coordonnée à 0 et la même astuce.
* $$\vec{u} = \vec{u}_{\parallel} + \vec{u}_{\perp}$$, avec deux contrôles : $$\vec{u}_{\perp} \cdot \vec{a} = 0$$ et Pythagore.
{% endhint %}

&#x20;

**Suite** → [11. Produit vectoriel et produit mixte](11-produit-vectoriel-et-mixte.md), puis [11 bis](11b-produit-vectoriel-en-pratique.md).
