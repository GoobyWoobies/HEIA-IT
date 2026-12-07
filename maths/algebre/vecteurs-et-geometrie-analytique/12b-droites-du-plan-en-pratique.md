---
description: Corrigés de la série 8 sur les droites du plan — lire une droite, conversions, parallèle et perpendiculaire, appartenance, positions relatives, angle, projeté et symétrique, distances, triangle, réalité virtuelle et robot mobile.
icon: chart-line
cover: https://placehold.co/1600x500/0f172a/f472b6?text=Droites+du+plan
coverY: 0
---

# 12 bis. Droites du plan en pratique

<mark style="color:blue;">**Les exercices de la série 8, corrigés pas à pas. Chaque section commence par un rappel court, puis on calcule.**</mark>

&#x20;

{% hint style="info" %}
**Avant de commencer**

La théorie complète est dans [12. Droites et plans](12-droites-et-plans.md).

* Une droite = un **point** + une **direction**.
* Dans $$ax + by + c = 0$$ : normal $$\vec{n} = (a, b)$$, directeur $$\vec{d} = (-b, a)$$.
* Parallèle : même normal. Perpendiculaire : l'ancien normal devient le directeur.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Lire une droite (exercice 1)

&#x20;

**Rappel.**

| Écriture | Forme | On lit |
| -------- | ----- | ------ |
| Paramétrique | $$x = x_A + t\,d_1, \quad y = y_A + t\,d_2$$ | un point et le directeur |
| Cartésienne | $$ax + by + c = 0$$ | le normal $$(a, b)$$ |
| Explicite | $$y = mx + h$$ | la pente $$m$$ et le point $$(0, h)$$ |

{% hint style="success" %}
**D'où vient la cartésienne ?** Un point $$M$$ est sur la droite si $$\overrightarrow{AM}$$ est perpendiculaire au normal :

$$\vec{n} \cdot \overrightarrow{AM} = 0 \iff a(x - x_A) + b(y - y_A) = 0$$

C'est la formule qu'on utilise dans tous les exercices pour écrire une cartésienne.
{% endhint %}

&#x20;

### Exercice 1 de la série 8 : lire trois droites

$$\large d_1 : 3x - 2y + 6 = 0 \qquad d_2 : \begin{cases} x = 4 - 3t \\ y = -1 + 2t \end{cases} \qquad d_3 : y = -\frac{1}{2}x + 3$$

&#x20;

**a) et b) Ce qu'on lit**

| | $$d_1$$ | $$d_2$$ | $$d_3$$ |
| - | ------- | ------- | ------- |
| Un point | $$(0, 3)$$ | $$(4, -1)$$ | $$(0, 3)$$ |
| Directeur | $$(2, 3)$$ | $$(-3, 2)$$ | $$(2, -1)$$ |
| Normal | $$(3, -2)$$ | $$(2, 3)$$ | $$(1, 2)$$ |
| Un 2e point | $$(-2, 0)$$ | $$(1, 1)$$ | $$(2, 2)$$ |

&#x20;

**c) Paramétriques de $$d_1$$ et $$d_3$$**

$$\large d_1 : (0, 3) + t\,(2, 3)$$

$$\large d_3 : (0, 3) + t\,(2, -1)$$

&#x20;

**d) Cartésienne de $$d_2$$**

Normal $$(2, 3)$$ et point $$(4, -1)$$ :

$$\large 2(x - 4) + 3(y + 1) = 0$$

$$\large 2x + 3y - 5 = 0$$

&#x20;

Cartésienne de $$d_3$$ : on multiplie par $$2$$ et on passe tout à gauche.

$$\large 2y = -x + 6$$

$$\large x + 2y - 6 = 0$$

&#x20;

**e) Parallèles ou perpendiculaires ?** On compare les directeurs deux à deux.

$$d_1$$ et $$d_2$$ :

$$\large (2, 3) \cdot (-3, 2) = -6 + 6 = 0$$

**Perpendiculaires.**

$$d_1$$ et $$d_3$$ :

$$\large \det = 2 \cdot (-1) - 3 \cdot 2 = -8 \neq 0$$

$$\large (2, 3) \cdot (2, -1) = 1 \neq 0$$

Ni parallèles ni perpendiculaires.

$$d_2$$ et $$d_3$$ :

$$\large \det = (-3) \cdot (-1) - 2 \cdot 2 = -1 \neq 0$$

$$\large (-3, 2) \cdot (2, -1) = -8 \neq 0$$

Ni parallèles ni perpendiculaires.

&#x20;

**f) Le point $$P(2, 6)$$**

$$\large d_1 : \ 3 \cdot 2 - 2 \cdot 6 + 6 = 0 \ \checkmark$$

$$\large d_2 : \ 2 \cdot 2 + 3 \cdot 6 - 5 = 17 \neq 0$$

$$\large d_3 : \ 2 + 2 \cdot 6 - 6 = 8 \neq 0$$

$$P$$ est seulement sur $$d_1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Construire une droite (exercice 2)

&#x20;

{% hint style="success" %}
**Méthode**

1. Trouver un **point** et un **normal** (ou un directeur).
2. Cartésienne : $$a(x - x_A) + b(y - y_A) = 0$$.
3. Paramétrique : $$A + t\,\vec{d}$$, avec $$\vec{d} = (-b, a)$$.
{% endhint %}

&#x20;

**a) Par $$A(-2, 3)$$ et $$B(4, -1)$$**

$$\large \overrightarrow{AB} = (6, -4) = 2\,(3, -2)$$

On prend le directeur simplifié et son normal :

$$\large \vec{d} = (3, -2) \qquad \vec{n} = (2, 3)$$

Paramétrique :

$$\large (-2, 3) + t\,(3, -2)$$

Cartésienne :

$$\large 2(x + 2) + 3(y - 3) = 0$$

$$\large 2x + 3y - 5 = 0$$

Contrôle avec $$B$$ :

$$\large 8 - 3 - 5 = 0 \ \checkmark$$

&#x20;

**b) Par $$C(1, -2)$$, de direction $$\vec{u} = (3, 5)$$**

$$\large (1, -2) + t\,(3, 5) \qquad \vec{n} = (5, -3)$$

$$\large 5(x - 1) - 3(y + 2) = 0$$

$$\large 5x - 3y - 11 = 0$$

&#x20;

**c) Par $$D(4, 1)$$, de normal $$(2, -3)$$**

$$\large 2(x - 4) - 3(y - 1) = 0$$

$$\large 2x - 3y - 5 = 0$$

Directeur et paramétrique :

$$\large \vec{d} = (3, 2) \qquad (4, 1) + t\,(3, 2)$$

&#x20;

**d) Par $$E(-1, 4)$$, parallèle à $$2x - y + 7 = 0$$**

On garde le même normal :

$$\large 2x - y + c = 0$$

On place $$E$$ :

$$\large -2 - 4 + c = 0$$

$$\large c = 6$$

$$\large 2x - y + 6 = 0 \qquad (-1, 4) + t\,(1, 2)$$

&#x20;

**e) Par $$F(3, 0)$$, perpendiculaire à $$x + 4y - 2 = 0$$**

Le normal $$(1, 4)$$ de la droite donnée devient notre **directeur**. Notre normal est donc $$(4, -1)$$ :

$$\large 4(x - 3) - (y - 0) = 0$$

$$\large 4x - y - 12 = 0$$

$$\large (3, 0) + t\,(1, 4)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Appartenance et points particuliers (exercice 3)

&#x20;

{% hint style="danger" %}
**Un point est sur une droite paramétrée** seulement si on trouve **la même valeur de $$t$$** dans toutes les équations.
{% endhint %}

&#x20;

$$\large d : \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -3 \\ 2 \end{pmatrix} + t\begin{pmatrix} 4 \\ -3 \end{pmatrix}$$

&#x20;

**a) Trois points**

$$\large t = -1 : \ (-7, 5)$$

$$\large t = 0 : \ (-3, 2)$$

$$\large t = 2 : \ (5, -4)$$

&#x20;

**b) Appartenance**

Pour $$P(5, -4)$$, la ligne $$x$$ donne :

$$\large -3 + 4t = 5 \quad\Rightarrow\quad t = 2$$

On vérifie la ligne $$y$$ avec ce $$t$$ :

$$\large 2 - 3 \cdot 2 = -4 \ \checkmark$$

$$P$$ est sur $$d$$.

&#x20;

Pour $$Q(1, 0)$$, la ligne $$x$$ donne :

$$\large -3 + 4t = 1 \quad\Rightarrow\quad t = 1$$

La ligne $$y$$ :

$$\large 2 - 3 \cdot 1 = -1 \neq 0$$

$$Q$$ n'est **pas** sur $$d$$.

&#x20;

**c) Intersections avec les axes**

Axe des $$x$$ ($$y = 0$$) :

$$\large 2 - 3t = 0 \quad\Rightarrow\quad t = \frac{2}{3}$$

$$\large x = -3 + \frac{8}{3} = -\frac{1}{3}$$

Point $$\left(-\frac{1}{3},\ 0\right)$$.

Axe des $$y$$ ($$x = 0$$) :

$$\large -3 + 4t = 0 \quad\Rightarrow\quad t = \frac{3}{4}$$

$$\large y = 2 - \frac{9}{4} = -\frac{1}{4}$$

Point $$\left(0,\ -\frac{1}{4}\right)$$.

&#x20;

**d) Cartésienne et explicite**

Directeur $$(4, -3)$$, donc normal $$(3, 4)$$ :

$$\large 3(x + 3) + 4(y - 2) = 0$$

$$\large 3x + 4y + 1 = 0$$

On isole $$y$$ :

$$\large y = -\frac{3}{4}x - \frac{1}{4}$$

On retrouve le $$-\frac{1}{4}$$ du point c).

&#x20;

**e) Une autre paramétrisation de la même droite**

Un autre point ($$t = 2$$) et un autre directeur ($$-2$$ fois l'ancien) :

$$\large (5, -4) + s\,(-8, 6)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Positions relatives (exercice 4)

&#x20;

{% hint style="success" %}
**Méthode**

1. Comparer les directions (déterminant des directeurs ou des normaux). Non nul : **sécantes**, on résout le système.
2. Nul : tester un point de l'une dans l'autre. Il y est : **confondues**. Sinon : **parallèles**.
{% endhint %}

&#x20;

#### I. $$d_1 : x + 2y - 7 = 0$$ et $$d_2 : 3x - y - 7 = 0$$

Les directeurs :

$$\large \vec{d}_1 = (-2, 1) \qquad \vec{d}_2 = (1, 3)$$

$$\large \det = (-2) \cdot 3 - 1 \cdot 1 = -7 \neq 0$$

**Sécantes.** De $$d_2$$ :

$$\large y = 3x - 7$$

Dans $$d_1$$ :

$$\large x + 2(3x - 7) - 7 = 0$$

$$\large 7x = 21$$

$$\large x = 3 \qquad y = 2$$

$$\large I = (3, 2)$$

&#x20;

#### II. $$d_3 : 2x - 4y + 5 = 0$$ et $$d_4 : x - 2y - 3 = 0$$

$$\large (2, -4) = 2\,(1, -2)$$

Normaux colinéaires : directions parallèles. On multiplie $$d_4$$ par $$2$$ :

$$\large 2x - 4y - 6 = 0$$

Le nombre seul ($$-6$$ contre $$+5$$) est différent : **parallèles**, pas d'intersection.

&#x20;

#### III. $$d_5 : (1, -3) + t\,(2, 1)$$ et $$d_6 : (5, -1) + s\,(-4, -2)$$

$$\large (-4, -2) = -2\,(2, 1)$$

Directions parallèles. Le point $$(5, -1)$$ est-il sur $$d_5$$ ?

$$\large 1 + 2t = 5 \quad\Rightarrow\quad t = 2$$

$$\large -3 + 2 = -1 \ \checkmark$$

Oui : **confondues**.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · L'angle entre deux droites (exercice 5)

&#x20;

**Rappel.** Une droite n'a pas de sens : la valeur absolue donne le plus petit angle, entre $$0°$$ et $$90°$$.

$$\Large \cos\alpha = \frac{\lvert\vec{d}_1 \cdot \vec{d}_2\rvert}{\lVert\vec{d}_1\rVert\,\lVert\vec{d}_2\rVert}$$

&#x20;

**a) Les directeurs**

$$d_1 : 2x - y + 1 = 0$$ a pour normal $$(2, -1)$$, donc :

$$\large \vec{d}_1 = (1, 2) \qquad \vec{d}_2 = (2, 1)$$

&#x20;

**b) L'angle**

$$\large \cos\alpha = \frac{\lvert 2 + 2\rvert}{\sqrt{5}\,\sqrt{5}} = \frac{4}{5}$$

$$\large \alpha \approx 36{,}9°$$

&#x20;

**c) Perpendiculaires ?**

$$\large \vec{d}_1 \cdot \vec{d}_2 = 4 \neq 0$$

Non.

&#x20;

**d) La droite à $$45°$$ par $$A(2, 1)$$**

Un directeur à $$45°$$ est $$(1, 1)$$ : la pente vaut $$1$$.

$$\large y - 1 = 1 \cdot (x - 2)$$

$$\large d_3 : y = x - 1$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Projeté et symétrique (exercice 6)

&#x20;

**Rappel.** Pour la droite $$A + t\,\vec{d}$$ :

$$\Large H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad S = 2H - P$$

<figure><img src="../../../.gitbook/assets/alg12b-projete.png" alt="Projeté orthogonal et symétrique" width="520"><figcaption><p>H est le pied de la perpendiculaire menée de P ; S est le symétrique de P.</p></figcaption></figure>

&#x20;

$$\large P(6, 5) \qquad d : (1, -1) + t\,(2, 1)$$

&#x20;

**a) Le vecteur $$\overrightarrow{AP}$$**

$$\large \overrightarrow{AP} = (6 - 1,\ 5 + 1) = (5, 6)$$

&#x20;

**b) La projection**

$$\large \overrightarrow{AP} \cdot \vec{d} = 10 + 6 = 16$$

$$\large \vec{d} \cdot \vec{d} = 4 + 1 = 5$$

$$\large \overrightarrow{AH} = \frac{16}{5}\,(2, 1) = \left(\frac{32}{5},\ \frac{16}{5}\right)$$

&#x20;

**c) Le point $$H$$**

$$\large H = \left(1 + \frac{32}{5},\ -1 + \frac{16}{5}\right)$$

$$\large H = \left(\frac{37}{5},\ \frac{11}{5}\right)$$

&#x20;

**d) Contrôle**

$$\large \overrightarrow{HP} = \left(-\frac{7}{5},\ \frac{14}{5}\right)$$

$$\large \overrightarrow{HP} \cdot \vec{d} = -\frac{14}{5} + \frac{14}{5} = 0 \ \checkmark$$

&#x20;

**e) Le symétrique**

$$\large S = 2H - P = \left(\frac{74}{5} - 6,\ \frac{22}{5} - 5\right)$$

$$\large S = \left(\frac{44}{5},\ -\frac{3}{5}\right)$$

&#x20;

Au passage, la distance de $$P$$ à $$d$$ :

$$\large \lVert\overrightarrow{HP}\rVert = \frac{\sqrt{49 + 196}}{5} = \frac{7}{\sqrt{5}} \approx 3{,}13$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Distances (exercice 7)

&#x20;

**Rappel.**

$$\Large d(P, d) = \frac{\lvert a\,x_P + b\,y_P + c\rvert}{\sqrt{a^2 + b^2}}$$

Deux droites parallèles avec **le même** $$a$$ et $$b$$ :

$$\Large d(d_1, d_2) = \frac{\lvert c_2 - c_1\rvert}{\sqrt{a^2 + b^2}}$$

&#x20;

$$\large P(4, -2) \qquad d_1 : 3x + 4y - 12 = 0 \qquad d_2 : 3x + 4y + 8 = 0$$

&#x20;

**a) Avec la formule**

$$\large d(P, d_1) = \frac{\lvert 3 \cdot 4 + 4 \cdot (-2) - 12\rvert}{\sqrt{9 + 16}}$$

$$\large = \frac{\lvert -8\rvert}{5} = 1{,}6$$

&#x20;

**b) Avec le déterminant** (aire / base)

Un point $$A(4, 0)$$ de $$d_1$$ et son directeur $$\vec{d}_1 = (-4, 3)$$ :

$$\large \overrightarrow{AP} = (0, -2)$$

$$\large \det(\overrightarrow{AP}, \vec{d}_1) = 0 \cdot 3 - (-2) \cdot (-4) = -8$$

$$\large d = \frac{\lvert -8\rvert}{\lVert\vec{d}_1\rVert} = \frac{8}{5} = 1{,}6 \ \checkmark$$

&#x20;

**c) $$d_1$$ et $$d_2$$**

Même normal $$(3, 4)$$, nombres seuls différents : **parallèles**.

&#x20;

**d) Distance entre les droites**

$$\large \frac{\lvert 8 - (-12)\rvert}{5} = \frac{20}{5} = 4$$

Contrôle avec le point $$(0, -2)$$ de $$d_2$$ :

$$\large \frac{\lvert 0 - 8 - 12\rvert}{5} = 4 \ \checkmark$$

&#x20;

**e) Les parallèles à $$d_1$$ à distance $$2$$**

Elles s'écrivent $$3x + 4y + c = 0$$ :

$$\large \frac{\lvert c - (-12)\rvert}{5} = 2$$

$$\large c + 12 = 10 \quad\text{ou}\quad c + 12 = -10$$

$$\large c = -2 \quad\text{ou}\quad c = -22$$

$$\large 3x + 4y - 2 = 0 \qquad 3x + 4y - 22 = 0$$

Une de chaque côté de $$d_1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Le triangle formé par trois droites (exercice 8)

&#x20;

$$\large d_1 : y = x + 1 \qquad d_2 : y = -2x + 7 \qquad d_3 : y = \frac{1}{2}x - 2$$

<figure><img src="../../../.gitbook/assets/alg12b-triangle.png" alt="Triangle formé par trois droites" width="480"><figcaption><p>Les sommets sont les intersections deux à deux.</p></figcaption></figure>

&#x20;

**a) Les sommets** : on égale les deux expressions de $$y$$.

$$A = d_1 \cap d_2$$ :

$$\large x + 1 = -2x + 7$$

$$\large x = 2 \qquad A(2, 3)$$

$$B = d_2 \cap d_3$$ :

$$\large -2x + 7 = \frac{1}{2}x - 2$$

$$\large \frac{5}{2}x = 9$$

$$\large x = \frac{18}{5} \qquad B\left(\frac{18}{5},\ -\frac{1}{5}\right)$$

$$C = d_3 \cap d_1$$ :

$$\large \frac{1}{2}x - 2 = x + 1$$

$$\large x = -6 \qquad C(-6, -5)$$

&#x20;

**c) Les longueurs**

$$\large \overrightarrow{AB} = \left(\frac{8}{5},\ -\frac{16}{5}\right) \qquad AB = \frac{8\sqrt{5}}{5} \approx 3{,}58$$

$$\large \overrightarrow{BC} = \left(-\frac{48}{5},\ -\frac{24}{5}\right) \qquad BC = \frac{24\sqrt{5}}{5} \approx 10{,}73$$

$$\large \overrightarrow{CA} = (8, 8) \qquad CA = 8\sqrt{2} \approx 11{,}31$$

&#x20;

**d) L'aire** avec le déterminant de $$\overrightarrow{AB}$$ et $$\overrightarrow{AC} = (-8, -8)$$

$$\large \det = \frac{8}{5} \cdot (-8) - \left(-\frac{16}{5}\right) \cdot (-8)$$

$$\large \det = -\frac{64}{5} - \frac{128}{5} = -\frac{192}{5}$$

$$\large \mathcal{A} = \frac{1}{2} \cdot \frac{192}{5} = \frac{96}{5} = 19{,}2$$

&#x20;

**e) Contrôle avec la hauteur**

La hauteur issue de $$A$$ est sa distance à $$d_3$$, qui s'écrit $$x - 2y - 4 = 0$$ :

$$\large h = \frac{\lvert 2 - 6 - 4\rvert}{\sqrt{5}} = \frac{8}{\sqrt{5}}$$

$$\large \mathcal{A} = \frac{1}{2} \cdot BC \cdot h = \frac{1}{2} \cdot \frac{24\sqrt{5}}{5} \cdot \frac{8}{\sqrt{5}}$$

$$\large \mathcal{A} = \frac{96}{5} = 19{,}2 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Applications : réalité virtuelle et robot

&#x20;

### Exercice 9 : éviter un bureau en réalité virtuelle

Le casque passe en $$A(1, 1)$$ puis en $$B(5, 3)$$. Le bord du bureau est $$b : x + 2y - 14 = 0$$.

&#x20;

**a) La trajectoire**, de $$A$$ vers $$B$$ :

$$\large (1, 1) + t\,(4, 2), \quad t \geq 0$$

On est en $$B$$ pour $$t = 1$$.

&#x20;

**b) Parallèle au bureau ?**

$$\large (4, 2) \cdot (1, 2) = 8 \neq 0$$

La trajectoire n'est pas perpendiculaire au normal du bureau : elle **n'est pas parallèle** au bord.

&#x20;

**c) Le point de contact** : on injecte la trajectoire dans l'équation du bord.

$$\large (1 + 4t) + 2(1 + 2t) - 14 = 0$$

$$\large 8t - 11 = 0$$

$$\large t = \frac{11}{8}$$

$$\large C = \left(1 + \frac{11}{2},\ 1 + \frac{11}{4}\right) = (6{,}5\ ;\ 3{,}75)$$

$$t > 1$$ : le contact arrive **après** $$B$$. La personne va heurter le bureau.

&#x20;

**d) L'angle**, entre les directeurs $$(2, 1)$$ et $$(-2, 1)$$

$$\large \cos\alpha = \frac{\lvert -4 + 1\rvert}{\sqrt{5}\,\sqrt{5}} = \frac{3}{5}$$

$$\large \alpha \approx 53{,}1°$$

&#x20;

**e) Distance du contrôleur $$P(4, 4)$$ à la trajectoire**

Cartésienne de la trajectoire (normal $$(1, -2)$$) :

$$\large (x - 1) - 2(y - 1) = 0$$

$$\large x - 2y + 1 = 0$$

$$\large d = \frac{\lvert 4 - 8 + 1\rvert}{\sqrt{5}} = \frac{3}{\sqrt{5}} \approx 1{,}34 \text{ m}$$

&#x20;

**f) Le temps de $$B$$ à $$C$$** (à $$1{,}5$$ m/s)

$$\large BC = \lVert(1{,}5\ ;\ 0{,}75)\rVert \approx 1{,}68 \text{ m}$$

$$\large t = \frac{1{,}68}{1{,}5} \approx 1{,}12 \text{ s}$$

&#x20;

### Exercice 10 : un robot face à une zone interdite

$$\large r : (-2, 1) + t\,(3, 2), \ t \geq 0 \qquad \text{zone interdite} : 2x - y - 8 \geq 0 \qquad S(4, 6)$$

Le robot doit rester à au moins $$1{,}2$$ m du capteur $$S$$.

<figure><img src="../../../.gitbook/assets/alg12b-robot.png" alt="Robot mobile et zone interdite" width="520"><figcaption><p>La trajectoire entre dans la zone grisée et passe trop près du capteur S.</p></figcaption></figure>

&#x20;

{% hint style="info" %}
**Le signe de $$ax + by + c$$** dit de quel côté de la droite on est. Tous les points d'un même côté donnent le même signe.
{% endhint %}

&#x20;

**a) Entre-t-il dans la zone ?**

Au départ :

$$\large 2 \cdot (-2) - 1 - 8 = -13 < 0$$

Le robot est hors de la zone. Le long de la trajectoire :

$$\large 2(-2 + 3t) - (1 + 2t) - 8 = 4t - 13$$

Ce nombre s'annule en $$t = \frac{13}{4}$$, puis devient **positif** : le robot **entre** dans la zone, au point :

$$\large \left(\frac{31}{4},\ \frac{15}{2}\right)$$

&#x20;

**b) L'angle avec le bord**

Le bord a pour normal $$(2, -1)$$, donc pour directeur $$(1, 2)$$ :

$$\large \cos\alpha = \frac{\lvert 3 + 4\rvert}{\sqrt{13}\,\sqrt{5}} = \frac{7}{\sqrt{65}}$$

$$\large \alpha \approx 29{,}7°$$

&#x20;

**c) Le projeté du capteur sur la trajectoire**

$$\large \overrightarrow{AS} = (6, 5)$$

$$\large \overrightarrow{AS} \cdot \vec{d} = 18 + 10 = 28 \qquad \vec{d} \cdot \vec{d} = 13$$

$$\large H = (-2, 1) + \frac{28}{13}\,(3, 2)$$

$$\large H = \left(\frac{58}{13},\ \frac{69}{13}\right) \approx (4{,}46\ ;\ 5{,}31)$$

&#x20;

**d) La distance minimale**

Cartésienne de la trajectoire (normal $$(2, -3)$$) :

$$\large r : 2x - 3y + 7 = 0$$

$$\large d(S, r) = \frac{\lvert 8 - 18 + 7\rvert}{\sqrt{13}} = \frac{3}{\sqrt{13}}$$

$$\large d \approx 0{,}83 \text{ m}$$

$$0{,}83 < 1{,}2$$ : la contrainte **n'est pas respectée**.

&#x20;

**e) Une parallèle par $$P(0, -2)$$**

$$\large 2x - 3y + c = 0$$

$$\large 0 + 6 + c = 0 \quad\Rightarrow\quad c = -6$$

$$\large 2x - 3y - 6 = 0$$

Distance entre les deux trajectoires :

$$\large \frac{\lvert -6 - 7\rvert}{\sqrt{13}} = \sqrt{13} \approx 3{,}61 \text{ m}$$

&#x20;

**f) Les parallèles à exactement $$1{,}2$$ m du capteur**

$$\large \frac{\lvert 8 - 18 + c\rvert}{\sqrt{13}} = 1{,}2$$

$$\large c - 10 = \pm 1{,}2\sqrt{13}$$

$$\large c \approx 14{,}33 \quad\text{ou}\quad c \approx 5{,}67$$

Deux droites conviennent, une de chaque côté du capteur.

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Exercices d'entraînement

&#x20;

### Exercice 1 — Conversions et perpendiculaire

$$\large d : (2, -1) + t\,(1, 3)$$

* a) Écrire $$d$$ en cartésienne, puis en explicite.
* b) Donner la perpendiculaire à $$d$$ passant par $$O$$.

<details>

<summary>Indice</summary>

a) Le normal est $$(3, -1)$$. b) Le directeur $$(1, 3)$$ de $$d$$ devient le normal de la perpendiculaire.

</details>

<details>

<summary>Solution</summary>

**a) Cartésienne et explicite**

$$\large 3(x - 2) - (y + 1) = 0$$

$$\large 3x - y - 7 = 0$$

$$\large y = 3x - 7$$

&#x20;

**b) Perpendiculaire par $$O$$** (normal $$(1, 3)$$)

$$\large x + 3y = 0$$

$$\large y = -\frac{1}{3}x$$

Les pentes $$3$$ et $$-\frac{1}{3}$$ ont un produit égal à $$-1$$ : c'est le signe de la perpendicularité.

</details>

&#x20;

### Exercice 2 — Projeté et distance

Projeter $$P(3, 4)$$ sur $$d : x - y + 1 = 0$$ et calculer la distance.

<details>

<summary>Indice</summary>

Un point $$A(0, 1)$$, un directeur $$(1, 1)$$.

</details>

<details>

<summary>Solution</summary>

$$\large \overrightarrow{AP} = (3, 3)$$

$$\large \overrightarrow{AP} \cdot \vec{d} = 6 \qquad \vec{d} \cdot \vec{d} = 2$$

$$\large H = (0, 1) + 3\,(1, 1) = (3, 4)$$

On trouve $$H = P$$ : le point est **sur** la droite. En effet :

$$\large 3 - 4 + 1 = 0$$

La distance vaut $$0$$. Réflexe : toujours tester l'appartenance d'abord.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · À retenir

&#x20;

{% hint style="success" %}
* Cartésienne : $$a(x - x_A) + b(y - y_A) = 0$$ avec le normal $$(a, b)$$.
* Parallèle : même normal. Perpendiculaire : l'ancien normal devient le directeur.
* Point sur une droite paramétrée : la même valeur de $$t$$ partout.
* Position relative : déterminant des directions, puis test d'un point.
* Angle avec une valeur absolue, toujours entre $$0°$$ et $$90°$$.
* Projeté $$H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d}$$, symétrique $$S = 2H - P$$.
* Distance : remplacer le point dans l'équation, diviser par $$\sqrt{a^2 + b^2}$$. Le signe dit de quel côté on est.
{% endhint %}

&#x20;

**Suite** → [12 ter. Droites et plans de l'espace en pratique](12c-droites-et-plans-de-l-espace.md).
