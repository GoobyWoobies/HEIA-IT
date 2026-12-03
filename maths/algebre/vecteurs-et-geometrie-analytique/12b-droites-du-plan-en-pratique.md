---
description: Les droites du plan en pratique — point d'ancrage, vecteur directeur et normal, les cinq écritures et les conversions, construire une droite parallèle ou perpendiculaire, appartenance, positions relatives, angle, projeté orthogonal et symétrique, distances, triangle, réalité virtuelle et robot mobile.
icon: chart-line
cover: https://placehold.co/1600x500/0f172a/f472b6?text=Droites+du+plan
coverY: 0
---

# 12 bis. Droites du plan en pratique

<mark style="color:blue;">**Les outils de la série 8 : lire une droite dans n'importe quelle écriture, la construire à partir de données, et calculer intersections, angles, projetés et distances.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Une droite = un **point d'ancrage** $$A$$ (sa position) + une **direction** (vecteur directeur $$\vec{d}$$, ou vecteur normal $$\vec{n}$$).
* Dans $$ax + by + c = 0$$ : $$\vec{n} = (a, b)$$ est **normal** et $$\vec{d} = (-b, a)$$ est **directeur**.
* **Parallèle** à une droite : on garde son vecteur normal. **Perpendiculaire** : son vecteur normal devient notre vecteur directeur.
* Un point est sur une droite paramétrée s'il existe **une même valeur de** $$t$$ pour toutes les coordonnées.
* Projeté : $$H = A + \operatorname{proj}_{\vec{d}}(\overrightarrow{AP})$$. Distance : $$\dfrac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}}$$.

Prérequis : [12. Droites et plans](12-droites-et-plans.md) et [10 bis](10b-produit-scalaire-en-pratique.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Une droite, plusieurs écritures

&#x20;

Toutes les écritures décrivent **le même ensemble de points**. Chacune met en avant une information différente.

| Écriture | Forme | On lit directement |
| -------- | ----- | ------------------ |
| Vectorielle | $$\overrightarrow{OM} = \overrightarrow{OA} + t\,\vec{d}$$ | point $$A$$, direction $$\vec{d}$$ |
| Paramétrique | $$x = x_A + t\,d_1, \ \ y = y_A + t\,d_2$$ | point $$A$$, direction $$\vec{d}$$ |
| Symétrique | $$\frac{x - x_A}{d_1} = \frac{y - y_A}{d_2}$$ | point $$A$$, direction $$\vec{d}$$ (si $$d_1d_2 \neq 0$$) |
| Cartésienne | $$ax + by + c = 0$$ | normale $$\vec{n} = (a, b)$$ |
| Explicite | $$y = mx + h$$ | pente $$m$$, ordonnée à l'origine $$h$$ |

Une droite verticale $$x = x_A$$ n'a **pas** d'écriture explicite.

&#x20;

**D'où vient l'équation cartésienne ?** Un point $$M$$ est sur la droite si le déplacement $$\overrightarrow{AM}$$ est perpendiculaire à la normale :

$$\Large \vec{n} \cdot \overrightarrow{AM} = 0 \iff a(x - x_A) + b(y - y_A) = 0$$

En développant, on obtient $$ax + by + c = 0$$ avec $$c = -(ax_A + by_A)$$.

&#x20;

**Le paramètre $$t$$** donne la position sur la droite :

* $$t = 0$$ donne le point $$A$$ ;
* $$t > 0$$ avance dans le sens de $$\vec{d}$$ ;
* $$t < 0$$ recule.

Le choix de $$A$$ et de $$\vec{d}$$ n'est pas unique : tout autre point de la droite et tout multiple non nul de $$\vec{d}$$ conviennent.

&#x20;

{% hint style="warning" %}
Multiplier **toute** l'équation par un nombre non nul ne change pas la droite :

$$2x - 3y + 6 = 0 \quad \text{et} \quad -4x + 6y - 12 = 0 \quad \text{sont la même droite.}$$

Changer **seulement** $$c$$ déplace la droite parallèlement à elle-même.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Passer d'une écriture à l'autre

&#x20;

{% hint style="success" %}
**Paramétrique → cartésienne**

1. Lire $$A$$ et $$\vec{d} = (d_1, d_2)$$.
2. Prendre la normale $$\vec{n} = (d_2, -d_1)$$ : on échange et on change un signe.
3. Écrire $$\vec{n} \cdot \overrightarrow{AM} = 0$$ et développer.

**Cartésienne → paramétrique**

1. Trouver un point : poser $$x = 0$$ (ou $$y = 0$$) et calculer l'autre coordonnée.
2. Prendre $$\vec{d} = (-b, a)$$.

**Cartésienne → explicite** : isoler $$y$$ (possible si $$b \neq 0$$), avec $$m = -\frac{a}{b}$$.
{% endhint %}

&#x20;

### Exercice 1 de la série 8 : lire trois droites

&#x20;

$$\large d_1 : 3x - 2y + 6 = 0 \qquad d_2 : \begin{cases} x = 4 - 3t \\ y = -1 + 2t \end{cases} \qquad d_3 : y = -\frac{1}{2}x + 3$$

&#x20;

**a) et b) Ce qu'on lit**

| | $$d_1$$ | $$d_2$$ | $$d_3$$ |
| - | ------- | ------- | ------- |
| Point d'ancrage | $$(0, 3)$$ | $$(4, -1)$$ | $$(0, 3)$$ |
| Vecteur directeur | $$(2, 3)$$ | $$(-3, 2)$$ | $$(2, -1)$$ |
| Vecteur normal | $$(3, -2)$$ | $$(2, 3)$$ | $$(1, 2)$$ |
| Un 2e point | $$(-2, 0)$$ | $$(1, 1)$$ | $$(2, 2)$$ |

&#x20;

**c) Paramétriques de $$d_1$$ et $$d_3$$**

$$\large d_1 : (0, 3) + t(2, 3) \qquad d_3 : (0, 3) + t(2, -1)$$

&#x20;

**d) Cartésienne de $$d_2$$**

Avec la normale $$(2, 3)$$ et le point $$(4, -1)$$ :

$$\large 2(x - 4) + 3(y + 1) = 0 \iff 2x + 3y - 5 = 0$$

Et pour $$d_3$$, on multiplie par $$2$$ et on passe tout à gauche :

$$\large 2y = -x + 6 \iff x + 2y - 6 = 0$$

&#x20;

**e) Parallèles ou perpendiculaires ?**

On compare les directeurs deux à deux.

$$\large d_1, d_2 : \quad (2, 3) \cdot (-3, 2) = -6 + 6 = 0$$

$$d_1$$ et $$d_2$$ sont **perpendiculaires**.

$$\large d_1, d_3 : \quad \det = 2 \cdot (-1) - 3 \cdot 2 = -8 \neq 0 \qquad (2, 3) \cdot (2, -1) = 1 \neq 0$$

$$\large d_2, d_3 : \quad \det = (-3)(-1) - 2 \cdot 2 = -1 \neq 0 \qquad (-3, 2) \cdot (2, -1) = -8 \neq 0$$

Ces deux paires ne sont ni parallèles ni perpendiculaires.

&#x20;

**f) Le point $$P(2, 6)$$**

$$\large d_1 : 3 \cdot 2 - 2 \cdot 6 + 6 = 0 \ \checkmark \qquad d_2 : 4 + 18 - 5 \neq 0 \qquad d_3 : 2 + 12 - 6 \neq 0$$

$$P$$ n'est que sur $$d_1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Construire une droite à partir de données

&#x20;

{% hint style="success" %}
**Les deux réflexes**

* **Parallèle** à $$ax + by + c = 0$$ : même normale. On écrit $$ax + by + c' = 0$$ et on trouve $$c'$$ avec le point.
* **Perpendiculaire** à $$ax + by + c = 0$$ : la normale $$(a, b)$$ de la droite donnée devient notre **vecteur directeur**.
{% endhint %}

&#x20;

### Exercice 2 de la série 8

&#x20;

**a) Par $$A(-2, 3)$$ et $$B(4, -1)$$**

$$\large \overrightarrow{AB} = (6, -4) = 2\,(3, -2) \qquad \vec{d} = (3, -2) \qquad \vec{n} = (2, 3)$$

$$\large (-2, 3) + t(3, -2)$$

$$\large 2(x + 2) + 3(y - 3) = 0 \iff 2x + 3y - 5 = 0$$

Contrôle avec $$B$$ : $$\ 8 - 3 - 5 = 0$$.

&#x20;

**b) Par $$C(1, -2)$$, parallèle à $$\vec{u} = (3, 5)$$**

$$\large (1, -2) + t(3, 5) \qquad \vec{n} = (5, -3)$$

$$\large 5(x - 1) - 3(y + 2) = 0 \iff 5x - 3y - 11 = 0$$

&#x20;

**c) Par $$D(4, 1)$$, de normale $$(2, -3)$$**

$$\large 2(x - 4) - 3(y - 1) = 0 \iff 2x - 3y - 5 = 0$$

$$\large \vec{d} = (3, 2) \qquad (4, 1) + t(3, 2)$$

&#x20;

**d) Par $$E(-1, 4)$$, parallèle à $$2x - y + 7 = 0$$**

On garde la normale $$(2, -1)$$ :

$$\large 2x - y + c = 0 \qquad E : \ -2 - 4 + c = 0 \iff c = 6$$

$$\large 2x - y + 6 = 0 \qquad (-1, 4) + t(1, 2)$$

&#x20;

**e) Par $$F(3, 0)$$, perpendiculaire à $$x + 4y - 2 = 0$$**

La normale $$(1, 4)$$ de la droite donnée devient notre directeur. Notre normale est donc $$(4, -1)$$ :

$$\large 4(x - 3) - y = 0 \iff 4x - y - 12 = 0$$

$$\large (3, 0) + t(1, 4)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Appartenance et points particuliers

&#x20;

{% hint style="danger" %}
Pour une droite **paramétrée**, il faut **la même valeur de** $$t$$ dans toutes les équations. Trouver $$t = 1$$ dans la première et $$t = 3$$ dans la seconde prouve que le point **n'est pas** sur la droite.
{% endhint %}

&#x20;

### Exercice 3 de la série 8

&#x20;

$$\large d : \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -3 \\ 2 \end{pmatrix} + t\begin{pmatrix} 4 \\ -3 \end{pmatrix}$$

&#x20;

**a) Trois points**

$$\large t = -1 : \ (-7, 5) \qquad t = 0 : \ (-3, 2) \qquad t = 2 : \ (5, -4)$$

&#x20;

**b) Appartenance**

Pour $$P(5, -4)$$ :

$$\large -3 + 4t = 5 \iff t = 2 \qquad y = 2 - 6 = -4 \ \checkmark$$

Donc $$P \in d$$.

Pour $$Q(1, 0)$$ :

$$\large -3 + 4t = 1 \iff t = 1 \qquad y = 2 - 3 = -1 \neq 0$$

Donc $$Q \notin d$$.

&#x20;

**c) Intersections avec les axes**

Axe des abscisses, $$y = 0$$ :

$$\large 2 - 3t = 0 \iff t = \frac{2}{3} \qquad x = -3 + \frac{8}{3} = -\frac{1}{3} \qquad \left(-\frac{1}{3},\ 0\right)$$

Axe des ordonnées, $$x = 0$$ :

$$\large -3 + 4t = 0 \iff t = \frac{3}{4} \qquad y = 2 - \frac{9}{4} = -\frac{1}{4} \qquad \left(0,\ -\frac{1}{4}\right)$$

&#x20;

**d) Cartésienne et explicite**

$$\large \vec{n} = (3, 4) \qquad 3(x + 3) + 4(y - 2) = 0 \iff 3x + 4y + 1 = 0$$

$$\large y = -\frac{3}{4}x - \frac{1}{4}$$

On retrouve l'ordonnée à l'origine $$-\frac{1}{4}$$ du point c).

&#x20;

**e) Une autre paramétrisation de la même droite**

$$\large (5, -4) + s(-8, 6)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Positions relatives et intersection

&#x20;

{% hint style="success" %}
**Décider en deux étapes**

1. **Comparer les directions** avec le déterminant des directeurs (le produit vectoriel du plan, voir [11 bis](11b-produit-vectoriel-en-pratique.md)). S'il est non nul : **sécantes**.
2. S'il est nul (directions parallèles) : tester **un point** de la première dans la seconde. Il y est : **confondues**. Sinon : **parallèles distinctes**.
{% endhint %}

&#x20;

### Exercice 4 de la série 8

&#x20;

#### I. $$\ d_1 : x + 2y - 7 = 0 \ $$ et $$\ d_2 : 3x - y - 7 = 0$$

$$\large \vec{d}_1 = (-2, 1) \qquad \vec{d}_2 = (1, 3) \qquad \det = (-2) \cdot 3 - 1 \cdot 1 = -7 \neq 0$$

Les droites sont **sécantes**. De $$d_2$$, on tire $$y = 3x - 7$$, qu'on remplace dans $$d_1$$ :

$$\large x + 2(3x - 7) - 7 = 0 \iff 7x = 21 \iff x = 3 \qquad y = 2$$

$$\large I = (3, 2)$$

&#x20;

#### II. $$\ d_3 : 2x - 4y + 5 = 0 \ $$ et $$\ d_4 : x - 2y - 3 = 0$$

$$\large (2, -4) = 2\,(1, -2)$$

Les normales sont colinéaires : droites **parallèles**. On multiplie $$d_4$$ par $$2$$ :

$$\large 2x - 4y - 6 = 0$$

La constante diffère de celle de $$d_3$$ : **parallèles distinctes**, pas d'intersection.

&#x20;

#### III. $$\ d_5 : (1, -3) + t(2, 1) \ $$ et $$\ d_6 : (5, -1) + s(-4, -2)$$

$$\large (-4, -2) = -2\,(2, 1)$$

Directions parallèles. Le point $$(5, -1)$$ est-il sur $$d_5$$ ?

$$\large 1 + 2t = 5 \iff t = 2 \qquad y = -3 + 2 = -1 \ \checkmark$$

Oui : **confondues**.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · L'angle entre deux droites

&#x20;

Une droite n'a pas de sens : $$\vec{d}$$ et $$-\vec{d}$$ décrivent la même. On prend donc le **plus petit** angle, grâce à une valeur absolue :

$$\Large \cos\alpha = \frac{|\vec{d}_1 \cdot \vec{d}_2|}{\lVert\vec{d}_1\rVert\,\lVert\vec{d}_2\rVert} \qquad 0 \leq \alpha \leq \frac{\pi}{2}$$

&#x20;

### Exercice 5 de la série 8

&#x20;

**a) Les directeurs**

$$d_1 : 2x - y + 1 = 0$$ a pour normale $$(2, -1)$$, donc pour directeur :

$$\large \vec{d}_1 = (1, 2) \qquad \vec{d}_2 = (2, 1)$$

&#x20;

**b) L'angle**

$$\large \cos\alpha = \frac{|2 + 2|}{\sqrt{5}\,\sqrt{5}} = \frac{4}{5} \qquad \alpha \approx 36{,}9°$$

&#x20;

**c) Perpendiculaires ?** Non, car $$\vec{d}_1 \cdot \vec{d}_2 = 4 \neq 0$$.

&#x20;

**d) La droite à 45°**

Un directeur à $$45°$$ de l'axe des $$x$$ est $$(1, 1)$$, donc une pente $$m = 1$$. Par $$A(2, 1)$$ :

$$\large y - 1 = 1 \cdot (x - 2) \iff d_3 : y = x - 1$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Projeté orthogonal et symétrique

&#x20;

Le **projeté orthogonal** $$H$$ de $$P$$ sur la droite $$d : A + t\,\vec{d}$$ est le point de $$d$$ le plus proche de $$P$$. Il est caractérisé par :

$$\large H \in d \qquad \text{et} \qquad \overrightarrow{HP} \perp \vec{d}$$

On le calcule avec la projection du [chapitre 10](10-produit-scalaire-et-projection.md) :

$$\Large \overrightarrow{AH} = \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad H = A + \overrightarrow{AH}$$

&#x20;

Le **symétrique** $$S$$ de $$P$$ est de l'autre côté de la droite, à la même distance. $$H$$ est le milieu de $$[PS]$$, donc :

$$\Large S = 2H - P$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg12b-projete.png" alt="Projeté orthogonal et symétrique" width="520"><figcaption><p>H est le pied de la perpendiculaire menée de P ; S est le symétrique de P.</p></figcaption></figure>

&#x20;

### Exercice 6 de la série 8

&#x20;

$$\large P(6, 5) \qquad d : (1, -1) + t(2, 1)$$

&#x20;

**a) Le vecteur $$\overrightarrow{AP}$$**

$$\large \overrightarrow{AP} = (6 - 1,\ 5 + 1) = (5, 6)$$

&#x20;

**b) La projection**

$$\large \overrightarrow{AP} \cdot \vec{d} = 10 + 6 = 16 \qquad \vec{d} \cdot \vec{d} = 5$$

$$\large \overrightarrow{AH} = \frac{16}{5}\,(2, 1) = \left(\frac{32}{5},\ \frac{16}{5}\right)$$

&#x20;

**c) Le point $$H$$**

$$\large H = \left(1 + \frac{32}{5},\ -1 + \frac{16}{5}\right) = \left(\frac{37}{5},\ \frac{11}{5}\right)$$

&#x20;

**d) Contrôles**

$$H$$ est le point de paramètre $$t = \frac{16}{5}$$, donc $$H \in d$$. Et :

$$\large \overrightarrow{HP} = \left(-\frac{7}{5},\ \frac{14}{5}\right) \qquad \overrightarrow{HP} \cdot \vec{d} = -\frac{14}{5} + \frac{14}{5} = 0 \ \checkmark$$

&#x20;

**e) Le symétrique**

$$\large S = 2H - P = \left(\frac{74}{5} - 6,\ \frac{22}{5} - 5\right) = \left(\frac{44}{5},\ -\frac{3}{5}\right)$$

&#x20;

Au passage, la distance de $$P$$ à $$d$$ :

$$\large \lVert\overrightarrow{HP}\rVert = \frac{\sqrt{49 + 196}}{5} = \frac{7}{\sqrt{5}} \approx 3{,}13$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Distances

&#x20;

**Point-droite**, deux formules qui donnent la même valeur :

$$\Large \operatorname{dist}(P, d) = \frac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}} = \frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert}$$

* La première vient de la projection de $$\overrightarrow{AP}$$ sur la normale.
* La seconde vient de « aire = base × hauteur ». Dans le plan, le produit vectoriel se réduit au déterminant.

&#x20;

**Droite-droite**

* $$0$$ si les droites se coupent ou sont confondues ;
* si elles sont parallèles distinctes : distance d'un point de l'une à l'autre.

Avec la **même** normale $$(a, b)$$ :

$$\Large \operatorname{dist}(d_1, d_2) = \frac{|c_2 - c_1|}{\sqrt{a^2 + b^2}}$$

&#x20;

### Exercice 7 de la série 8

&#x20;

$$\large P(4, -2) \qquad d_1 : 3x + 4y - 12 = 0 \qquad d_2 : 3x + 4y + 8 = 0$$

&#x20;

**a) Formule cartésienne**

$$\large \operatorname{dist}(P, d_1) = \frac{|3 \cdot 4 + 4 \cdot (-2) - 12|}{\sqrt{9 + 16}} = \frac{|-8|}{5} = \frac{8}{5} = 1{,}6$$

&#x20;

**b) Avec le produit vectoriel**

On choisit $$A(4, 0) \in d_1$$ et le directeur $$\vec{d}_1 = (-4, 3)$$ :

$$\large \overrightarrow{AP} = (0, -2) \qquad \det(\overrightarrow{AP}, \vec{d}_1) = 0 \cdot 3 - (-2)(-4) = -8$$

$$\large \frac{|-8|}{\lVert\vec{d}_1\rVert} = \frac{8}{5} = 1{,}6 \ \checkmark$$

&#x20;

**c) $$d_1$$ et $$d_2$$** : même normale $$(3, 4)$$, constantes différentes. **Parallèles distinctes**.

&#x20;

**d) Distance entre les droites, de deux façons**

$$\large \frac{|8 - (-12)|}{5} = \frac{20}{5} = 4$$

Avec le point $$(0, -2)$$ de $$d_2$$ :

$$\large \frac{|0 - 8 - 12|}{5} = 4 \ \checkmark$$

&#x20;

**e) Les parallèles à distance 2**

Elles s'écrivent $$3x + 4y + c = 0$$. On impose :

$$\large \frac{|c - (-12)|}{5} = 2 \iff c + 12 = \pm 10 \iff c = -2 \ \text{ou} \ c = -22$$

$$\large 3x + 4y - 2 = 0 \qquad 3x + 4y - 22 = 0$$

Une de chaque côté de $$d_1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Le triangle formé par trois droites (exercice 8)

&#x20;

$$\large d_1 : y = x + 1 \qquad d_2 : y = -2x + 7 \qquad d_3 : y = \frac{1}{2}x - 2$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg12b-triangle.png" alt="Triangle formé par trois droites" width="480"><figcaption><p>Les sommets sont les intersections deux à deux.</p></figcaption></figure>

&#x20;

**a) Les sommets** : on égale les deux expressions de $$y$$.

$$\large A = d_1 \cap d_2 : \quad x + 1 = -2x + 7 \iff x = 2 \qquad A(2, 3)$$

$$\large B = d_2 \cap d_3 : \quad -2x + 7 = \frac{1}{2}x - 2 \iff x = \frac{18}{5} \qquad B\left(\frac{18}{5},\ -\frac{1}{5}\right)$$

$$\large C = d_3 \cap d_1 : \quad \frac{1}{2}x - 2 = x + 1 \iff x = -6 \qquad C(-6, -5)$$

&#x20;

**c) Les longueurs**

$$\large \overrightarrow{AB} = \left(\frac{8}{5},\ -\frac{16}{5}\right) \qquad AB = \frac{8\sqrt{5}}{5} \approx 3{,}58$$

$$\large \overrightarrow{BC} = \left(-\frac{48}{5},\ -\frac{24}{5}\right) \qquad BC = \frac{24\sqrt{5}}{5} \approx 10{,}73$$

$$\large \overrightarrow{CA} = (8, 8) \qquad CA = 8\sqrt{2} \approx 11{,}31$$

&#x20;

**d) L'aire** avec le déterminant de $$\overrightarrow{AB}$$ et $$\overrightarrow{AC} = (-8, -8)$$ :

$$\large \mathcal{A} = \frac{1}{2}\left|\frac{8}{5} \cdot (-8) - \left(-\frac{16}{5}\right)(-8)\right| = \frac{1}{2}\left|-\frac{64}{5} - \frac{128}{5}\right| = \frac{96}{5} = 19{,}2$$

&#x20;

**e) Contrôle avec la hauteur**

La hauteur issue de $$A$$ est sa distance à $$d_3$$, qui s'écrit $$x - 2y - 4 = 0$$ :

$$\large h = \frac{|2 - 6 - 4|}{\sqrt{5}} = \frac{8}{\sqrt{5}}$$

$$\large \frac{1}{2} \cdot BC \cdot h = \frac{1}{2} \cdot \frac{24\sqrt{5}}{5} \cdot \frac{8}{\sqrt{5}} = \frac{96}{5} = 19{,}2 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Applications : réalité virtuelle et robot mobile

&#x20;

### Exercice 9 : éviter un bureau en réalité virtuelle

&#x20;

Le casque passe en $$A(1, 1)$$ puis $$B(5, 3)$$. Le bord du bureau est $$b : x + 2y - 14 = 0$$.

&#x20;

**a) La trajectoire**, orientée de $$A$$ vers $$B$$ :

$$\large (1, 1) + t(4, 2), \quad t \geq 0 \qquad (t = 1 \text{ en } B)$$

&#x20;

**b) Parallèle au bureau ?**

$$\large (4, 2) \cdot (1, 2) = 8 \neq 0$$

La direction n'est pas perpendiculaire à la normale du bureau : la trajectoire **n'est pas parallèle** au bord.

&#x20;

**c) Le point de contact** : on injecte la trajectoire dans l'équation du bord.

$$\large (1 + 4t) + 2(1 + 2t) - 14 = 0 \iff 8t = 11 \iff t = \frac{11}{8}$$

$$\large C = \left(1 + \frac{11}{2},\ 1 + \frac{11}{4}\right) = (6{,}5\ ;\ 3{,}75)$$

Comme $$t > 1$$, le contact a lieu **après** $$B$$ : la personne va heurter le bureau.

&#x20;

**d) L'angle** entre les directeurs $$(2, 1)$$ et $$(-2, 1)$$ :

$$\large \cos\alpha = \frac{|-4 + 1|}{\sqrt{5}\,\sqrt{5}} = \frac{3}{5} \qquad \alpha \approx 53{,}1°$$

&#x20;

**e) Distance du contrôleur $$P(4, 4)$$**

La trajectoire en cartésienne (normale $$(1, -2)$$) :

$$\large (x - 1) - 2(y - 1) = 0 \iff x - 2y + 1 = 0$$

$$\large \operatorname{dist}(P) = \frac{|4 - 8 + 1|}{\sqrt{5}} = \frac{3}{\sqrt{5}} \approx 1{,}34 \text{ m}$$

&#x20;

**f) Le temps de $$B$$ à $$C$$**

$$\large BC = \lVert(1{,}5\ ;\ 0{,}75)\rVert \approx 1{,}68 \text{ m} \qquad \frac{1{,}68}{1{,}5} \approx 1{,}12 \text{ s}$$

&#x20;

### Exercice 10 : un robot face à une zone confidentielle

&#x20;

$$\large r : (-2, 1) + t(3, 2), \ t \geq 0 \qquad \text{zone interdite} : 2x - y - 8 \geq 0 \qquad S(4, 6)$$

Le robot doit rester à au moins $$1{,}2$$ m du capteur $$S$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg12b-robot.png" alt="Robot mobile et zone interdite" width="520"><figcaption><p>La trajectoire entre dans la zone grisée et passe trop près du capteur S.</p></figcaption></figure>

&#x20;

**a) Entre-t-il dans la zone ?**

Au départ :

$$\large 2 \cdot (-2) - 1 - 8 = -13 < 0$$

Le robot est hors de la zone. Le long de la trajectoire :

$$\large 2(-2 + 3t) - (1 + 2t) - 8 = 4t - 13$$

Ce nombre s'annule en $$t = \frac{13}{4}$$, au point $$\left(\frac{31}{4},\ \frac{15}{2}\right)$$, puis devient **positif** : le robot **entre** dans la zone.

&#x20;

{% hint style="info" %}
**Le signe de $$ax + by + c$$** indique de quel côté de la droite on se trouve : tous les points d'un même côté donnent le même signe. C'est ce qui définit un **demi-plan**.
{% endhint %}

&#x20;

**b) L'angle avec le bord**

Le bord a pour normale $$(2, -1)$$, donc pour directeur $$(1, 2)$$ :

$$\large \cos\alpha = \frac{|3 + 4|}{\sqrt{13}\,\sqrt{5}} = \frac{7}{\sqrt{65}} \qquad \alpha \approx 29{,}7°$$

&#x20;

**c) Le projeté du capteur**

$$\large \overrightarrow{AS} = (6, 5) \qquad \overrightarrow{AS} \cdot \vec{d} = 18 + 10 = 28 \qquad \vec{d} \cdot \vec{d} = 13$$

$$\large H = (-2, 1) + \frac{28}{13}\,(3, 2) = \left(\frac{58}{13},\ \frac{69}{13}\right) \approx (4{,}46\ ;\ 5{,}31)$$

&#x20;

**d) La distance minimale**

En cartésienne, avec la normale $$(2, -3)$$ :

$$\large r : 2x - 3y + 7 = 0$$

$$\large \operatorname{dist}(S, r) = \frac{|8 - 18 + 7|}{\sqrt{13}} = \frac{3}{\sqrt{13}} \approx 0{,}83 \text{ m} < 1{,}2 \text{ m}$$

La contrainte **n'est pas respectée**.

&#x20;

**e) Parallèle par $$P(0, -2)$$**

$$\large 2x - 3y + c = 0 \qquad 6 + c = 0 \iff c = -6$$

$$\large 2x - 3y - 6 = 0 \qquad (0, -2) + t(3, 2)$$

$$\large \operatorname{dist} = \frac{|-6 - 7|}{\sqrt{13}} = \sqrt{13} \approx 3{,}61 \text{ m}$$

&#x20;

**f) Parallèles à exactement $$1{,}2$$ m du capteur**

$$\large \frac{|8 - 18 + c|}{\sqrt{13}} = 1{,}2 \iff c = 10 \pm 1{,}2\sqrt{13}$$

$$\large c \approx 14{,}33 \qquad \text{ou} \qquad c \approx 5{,}67$$

Deux droites conviennent, une de chaque côté du capteur.

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Conversions et perpendiculaire

$$\large d : (2, -1) + t(1, 3)$$

a) Écrire $$d$$ en cartésienne puis en explicite.
b) Donner la droite perpendiculaire à $$d$$ passant par $$O$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) La normale est $$(3, -1)$$. b) Le directeur $$(1, 3)$$ de $$d$$ devient la normale de la perpendiculaire.

</details>

<details>

<summary>Solution détaillée</summary>

**a)**

$$3(x - 2) - (y + 1) = 0 \iff 3x - y - 7 = 0 \iff y = 3x - 7$$

&#x20;

**b)** Normale $$(1, 3)$$, passe par $$O$$ :

$$x + 3y = 0 \iff y = -\frac{1}{3}x$$

Les pentes $$3$$ et $$-\frac{1}{3}$$ ont pour produit $$-1$$ : c'est le signe de la perpendicularité.

</details>

&#x20;

### Exercice 2 — Projeté et distance

Projeter $$P(3, 4)$$ sur $$d : x - y + 1 = 0$$ et calculer la distance.

<details>

<summary>Cliquez pour voir l'indice</summary>

Point d'ancrage $$A(0, 1)$$, directeur $$(1, 1)$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AP} = (3, 3) \qquad \overrightarrow{AP} \cdot \vec{d} = 6 \qquad \vec{d} \cdot \vec{d} = 2$$

$$H = (0, 1) + 3\,(1, 1) = (3, 4)$$

On trouve $$H = P$$ : le point est **sur** la droite, car $$3 - 4 + 1 = 0$$. La distance vaut $$0$$.

Réflexe : toujours tester l'appartenance d'abord.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$ax + by + c = 0$$ : normale $$(a, b)$$, directeur $$(-b, a)$$. Paramétrique → cartésienne avec $$\vec{n} \cdot \overrightarrow{AM} = 0$$.
* Parallèle : même normale. Perpendiculaire : la normale donnée devient le directeur.
* Appartenance à une droite paramétrée : une même valeur de $$t$$ partout.
* Position relative : déterminant des directeurs, puis test d'un point.
* Angle : $$\cos\alpha = \dfrac{|\vec{d}_1 \cdot \vec{d}_2|}{\lVert\vec{d}_1\rVert\,\lVert\vec{d}_2\rVert}$$, toujours entre $$0°$$ et $$90°$$.
* Projeté $$H = A + \dfrac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d}$$, symétrique $$S = 2H - P$$.
* Distance $$\dfrac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}}$$. Sans valeur absolue, le signe dit de quel côté on est.
{% endhint %}

&#x20;

**Suite** → [12 ter. Droites et plans de l'espace en pratique](12c-droites-et-plans-de-l-espace.md).
