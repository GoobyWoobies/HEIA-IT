---
description: Droites et plans expliqués simplement — un point plus une direction, vecteur directeur et normal, conversions, parallèle et perpendiculaire, intersections, positions relatives, droites gauches, angles, projetés et distances, dans le plan et dans l'espace.
icon: layer-group
---

# 12. Droites et plans

<mark style="color:blue;">**Une droite, c'est un point de départ plus une direction. Un plan, c'est un point de départ plus deux directions, ou plus simplement un point et une normale.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* **Vecteur directeur** $$\vec{d}$$ : la direction dans laquelle on avance **le long** de la droite.
* **Vecteur normal** $$\vec{n}$$ : une flèche **perpendiculaire** à la droite (ou au plan).
* Dans une équation cartésienne $$ax + by + c = 0$$ ou $$ax + by + cz + d = 0$$, les coefficients de $$x$$, $$y$$, $$z$$ forment le **vecteur normal**.
* Presque tout se résout en **injectant** une écriture paramétrique dans une équation cartésienne.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Directeur ou normal ?

&#x20;

<figure><img src="../../../.gitbook/assets/alg12-normal-directeur.png" alt="Vecteur normal et directeur" width="440"><figcaption><p>Le directeur suit la droite, le normal lui est perpendiculaire.</p></figcaption></figure>

&#x20;

| | Vecteur **directeur** $$\vec{d}$$ | Vecteur **normal** $$\vec{n}$$ |
| --- | --- | --- |
| Position | **le long** de la droite | **perpendiculaire** |
| Se lit dans | l'écriture **paramétrique** | l'écriture **cartésienne** |

&#x20;

{% hint style="success" %}
**Passer de l'un à l'autre dans le plan** : on échange les deux nombres et on change un signe.

$$\Large \vec{n} = (a, b) \quad\Longleftrightarrow\quad \vec{d} = (-b, a)$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les écritures d'une droite du plan

&#x20;

| Écriture | Forme | On lit |
| -------- | ----- | ------ |
| Paramétrique | $$x = x_A + t\,d_1, \quad y = y_A + t\,d_2$$ | un point $$A$$ et le directeur $$\vec{d}$$ |
| Cartésienne | $$ax + by + c = 0$$ | le normal $$\vec{n} = (a, b)$$ |
| Explicite | $$y = mx + h$$ | la pente $$m$$ |

&#x20;

**Le paramètre $$t$$** dit où on est sur la droite : $$t = 0$$ donne $$A$$, $$t = 1$$ avance d'un $$\vec{d}$$, $$t = -1$$ recule d'un $$\vec{d}$$.

&#x20;

{% hint style="warning" %}
* Une droite **verticale** $$x = 3$$ n'a pas d'écriture explicite.
* Multiplier **toute** l'équation par un nombre ne change pas la droite : $$x - 2y + 1 = 0$$ et $$2x - 4y + 2 = 0$$ sont la même droite.
{% endhint %}

&#x20;

### Paramétrique vers cartésienne

**Méthode** : isoler $$t$$ dans une équation, le remplacer dans l'autre.

&#x20;

**Exemple** : $$x = -3t$$ et $$y = t - \frac{4}{3}$$.

On isole $$t$$ dans la première :

$$\large t = -\frac{x}{3}$$

On remplace dans la deuxième :

$$\large y = -\frac{x}{3} - \frac{4}{3}$$

On multiplie par $$3$$ et on range tout à gauche :

$$\large 3y = -x - 4$$

$$\Large x + 3y + 4 = 0$$

&#x20;

### Cartésienne vers paramétrique

**Méthode** : trouver un point (poser $$x = 0$$), puis prendre $$\vec{d} = (-b, a)$$.

&#x20;

**Exemple** : $$2x - y + 4 = 0$$.

Un point, avec $$x = 0$$ :

$$\large -y + 4 = 0 \quad\Rightarrow\quad y = 4 \quad\Rightarrow\quad A(0, 4)$$

Le directeur, avec $$a = 2$$ et $$b = -1$$ :

$$\large \vec{d} = (-b, a) = (1, 2)$$

L'écriture paramétrique :

$$\Large x = t, \quad y = 4 + 2t$$

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Construire une parallèle ou une perpendiculaire

&#x20;

{% hint style="success" %}
**Les deux réflexes**

* **Parallèle** à $$ax + by + c = 0$$ : on garde $$a$$ et $$b$$, on cherche le nouveau $$c$$ avec le point.
* **Perpendiculaire** à $$ax + by + c = 0$$ : le normal $$(a, b)$$ de l'ancienne droite devient le **directeur** de la nouvelle.
{% endhint %}

&#x20;

**Exemple** : droites passant par $$P(1, 1)$$, parallèle puis perpendiculaire à $$2x - y + 4 = 0$$.

&#x20;

**Parallèle** : même début d'équation.

$$\large 2x - y + c = 0$$

On place $$P$$ :

$$\large 2 - 1 + c = 0 \quad\Rightarrow\quad c = -1$$

$$\Large 2x - y - 1 = 0$$

&#x20;

**Perpendiculaire** : le directeur est $$(2, -1)$$.

$$\Large x = 1 + 2t, \quad y = 1 - t$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Intersection et position de deux droites du plan

&#x20;

Deux droites du plan sont soit **sécantes** (un point commun), soit **parallèles**, soit **confondues**.

{% hint style="success" %}
**Méthode**

1. Comparer les directions : si les normaux (ou directeurs) ne sont pas colinéaires, elles sont **sécantes**.
2. Sinon, tester un point de l'une dans l'autre : il y est, **confondues** ; il n'y est pas, **parallèles**.
3. Pour le point d'intersection : résoudre le système des deux équations.
{% endhint %}

&#x20;

**Exemple** : $$d_1 : x + 2y - 7 = 0$$ et $$d_2 : 3x - y - 7 = 0$$.

Les normaux $$(1, 2)$$ et $$(3, -1)$$ ne sont pas colinéaires : sécantes.

De $$d_2$$ :

$$\large y = 3x - 7$$

Dans $$d_1$$ :

$$\large x + 2(3x - 7) - 7 = 0$$

$$\large 7x - 21 = 0$$

$$\large x = 3 \qquad y = 2$$

Le point d'intersection est $$(3, 2)$$.

&#x20;

{% hint style="danger" %}
**Un point est-il sur une droite paramétrique ?** Il faut trouver **la même valeur de** $$t$$ dans toutes les équations. Si on trouve $$t = 1$$ dans l'une et $$t = 3$$ dans l'autre, le point n'est **pas** sur la droite.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Angle et distance dans le plan

&#x20;

### Angle entre deux droites

On prend l'angle entre les directeurs. La **valeur absolue** garantit un angle entre $$0°$$ et $$90°$$ (une droite n'a pas de sens) :

$$\Large \cos\theta = \frac{\lvert\vec{d}_1 \cdot \vec{d}_2\rvert}{\lVert\vec{d}_1\rVert\,\lVert\vec{d}_2\rVert}$$

&#x20;

### Distance d'un point à une droite

On remplace les coordonnées du point dans l'équation, puis on divise par la longueur du normal :

$$\Large d(P, \Delta) = \frac{\lvert a\,x_P + b\,y_P + c\rvert}{\sqrt{a^2 + b^2}}$$

&#x20;

**Exemple** : distance de $$P(4, 1)$$ à $$3x + 4y - 6 = 0$$.

$$\large d = \frac{\lvert 3 \cdot 4 + 4 \cdot 1 - 6\rvert}{\sqrt{9 + 16}}$$

$$\large d = \frac{10}{5} = 2$$

&#x20;

### Projeté et symétrique

Même méthode qu'au [chapitre 10](10-produit-scalaire-et-projection.md) : pour la droite $$A + t\,\vec{d}$$,

$$\Large H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad S = 2H - P$$

<figure><img src="../../../.gitbook/assets/alg12b-projete.png" alt="Projeté orthogonal et symétrique" width="520"><figcaption><p>H est le pied de la perpendiculaire menée de P ; S est le symétrique de P.</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Droites et plans dans l'espace

&#x20;

### Une droite de l'espace

Seulement en **paramétrique** : un point et un directeur.

$$\Large \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} x_A \\ y_A \\ z_A \end{pmatrix} + t\begin{pmatrix} d_1 \\ d_2 \\ d_3 \end{pmatrix}$$

{% hint style="danger" %}
Dans l'espace, **une** équation cartésienne $$ax + by + cz + d = 0$$ décrit un **plan**, pas une droite. Une droite demande **deux** équations (deux plans qui se coupent).
{% endhint %}

&#x20;

### Un plan

Deux écritures :

* **cartésienne** : $$ax + by + cz + d = 0$$, avec le normal $$\vec{n} = (a, b, c)$$ ;
* **paramétrique** : un point et **deux** directeurs non colinéaires.

$$\Large \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \overrightarrow{OP} + k\,\vec{u} + r\,\vec{v}$$

&#x20;

{% hint style="success" %}
**Paramétrique (ou trois points) vers cartésienne**

1. Le normal est perpendiculaire aux deux directeurs : $$\vec{n} = \vec{u} \times \vec{v}$$.
2. Écrire $$ax + by + cz + d = 0$$ avec $$(a, b, c) = \vec{n}$$.
3. Trouver $$d$$ en plaçant un point connu.

Avec trois points : $$\vec{u} = \overrightarrow{AB}$$ et $$\vec{v} = \overrightarrow{AC}$$.
{% endhint %}

&#x20;

{% hint style="success" %}
**Cartésienne vers paramétrique** : on cherche trois points (souvent sur les axes, en mettant deux coordonnées à $$0$$), puis on prend deux vecteurs entre ces points.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Deux droites de l'espace

&#x20;

Dans l'espace, deux droites non parallèles ne se coupent **pas forcément**. Pense à deux routes d'un échangeur, l'une au-dessus de l'autre : elles sont **gauches**.

<figure><img src="../../../.gitbook/assets/alg12c-positions-droites.png" alt="Quatre positions relatives de deux droites" width="760"><figcaption><p>Confondues, parallèles, sécantes, gauches.</p></figcaption></figure>

&#x20;

{% hint style="success" %}
**Méthode pour $$d_1 : A_1 + t\,\vec{d}_1$$ et $$d_2 : A_2 + s\,\vec{d}_2$$**

1. Calculer $$\vec{d}_1 \times \vec{d}_2$$.
2. S'il est **nul**, les directions sont parallèles :
   * $$A_2$$ est sur $$d_1$$ : **confondues** ;
   * sinon : **parallèles**.
3. S'il n'est **pas nul**, calculer le produit mixte $$\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)$$ :
   * nul : **sécantes** (dans un même plan), on résout le système ;
   * pas nul : **gauches**.
{% endhint %}

&#x20;

### Distance entre deux droites gauches

$$\Large d(d_1, d_2) = \frac{\lvert\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)\rvert}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$

C'est un volume divisé par une aire : la **hauteur** entre les deux droites.

<figure><img src="../../../.gitbook/assets/alg12c-gauches.png" alt="Perpendiculaire commune à deux droites gauches" width="460"><figcaption><p>Le segment le plus court est perpendiculaire aux deux droites.</p></figcaption></figure>

&#x20;

**Exemple** : l'axe des $$x$$, et la droite qui passe par $$(0, 1, 1)$$ dans la direction de l'axe des $$y$$.

$$\large d_1 : (0, 0, 0) + t\,(1, 0, 0) \qquad d_2 : (0, 1, 1) + s\,(0, 1, 0)$$

&#x20;

Étape 1 — Produit vectoriel des directeurs :

$$\large \vec{d}_1 \times \vec{d}_2 = (0, 0, 1) \neq \vec{0}$$

Pas parallèles.

&#x20;

Étape 2 — Produit mixte :

$$\large \overrightarrow{A_1A_2} = (0, 1, 1)$$

$$\large \overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2) = 0 + 0 + 1 = 1 \neq 0$$

Les droites sont **gauches**.

&#x20;

Étape 3 — Distance :

$$\large d = \frac{\lvert 1\rvert}{\lVert(0, 0, 1)\rVert} = 1$$

La seconde droite passe à une hauteur $$1$$ au-dessus de la première.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Une droite et un plan

&#x20;

<figure><img src="../../../.gitbook/assets/alg12-positions-droite-plan.png" alt="Positions relatives droite-plan" width="780"><figcaption></figcaption></figure>

&#x20;

On compare le directeur $$\vec{d}$$ de la droite au normal $$\vec{n}$$ du plan.

| Test | Position |
| ---- | -------- |
| $$\vec{d} \cdot \vec{n} \neq 0$$ | la droite **traverse** le plan en un point |
| $$\vec{d} \cdot \vec{n} = 0$$ et le point $$A$$ de la droite est dans le plan | la droite est **dans** le plan |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A$$ n'est pas dans le plan | la droite est **parallèle** au plan |

&#x20;

{% hint style="success" %}
**Trouver le point d'intersection** : remplacer $$x$$, $$y$$, $$z$$ de la droite (en fonction de $$t$$) dans l'équation du plan. On obtient une équation en $$t$$ seulement.
{% endhint %}

&#x20;

### Angle entre une droite et un plan

On utilise un **sinus** : l'angle avec le plan est le complément de l'angle avec la normale.

$$\Large \sin\theta = \frac{\lvert\vec{d} \cdot \vec{n}\rvert}{\lVert\vec{d}\rVert\,\lVert\vec{n}\rVert}$$

<figure><img src="../../../.gitbook/assets/alg12-angle-droite-plan.png" alt="Angle droite-plan" width="440"><figcaption><p>L'angle avec le plan est le complément de l'angle avec la normale.</p></figcaption></figure>

&#x20;

### Distance d'un point à un plan

Même idée que dans le plan, avec une coordonnée de plus :

$$\Large d(P, \Pi) = \frac{\lvert a\,x_P + b\,y_P + c\,z_P + d\rvert}{\sqrt{a^2 + b^2 + c^2}}$$

&#x20;

### Projeté d'un point sur un plan

On part de $$P$$ et on descend le long de la normale jusqu'au plan :

$$\Large H = P - \lambda\,\vec{n} \qquad \lambda = \frac{a\,x_P + b\,y_P + c\,z_P + d}{a^2 + b^2 + c^2}$$

<figure><img src="../../../.gitbook/assets/alg12c-projection-plan.png" alt="Projection d'un point sur un plan" width="460"><figcaption><p>H est le pied de la perpendiculaire ; le symétrique S est de l'autre côté.</p></figcaption></figure>

&#x20;

**Exemple** : projeté de $$P(1, 2, 3)$$ sur $$x + y + z - 3 = 0$$.

$$\large \lambda = \frac{1 + 2 + 3 - 3}{1 + 1 + 1} = 1$$

$$\large H = (1, 2, 3) - 1 \cdot (1, 1, 1) = (0, 1, 2)$$

Contrôle :

$$\large 0 + 1 + 2 - 3 = 0 \ \checkmark$$

Symétrique :

$$\large S = 2H - P = (-1, 0, 1)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Deux plans

&#x20;

On compare les deux normaux.

| Normaux | Position |
| ------- | -------- |
| pas colinéaires | **sécants** : ils se coupent selon une droite |
| colinéaires, et les équations sont multiples | **confondus** |
| colinéaires, mais pas les équations | **parallèles** |

&#x20;

**Droite d'intersection** : sa direction est perpendiculaire aux deux normaux.

$$\Large \vec{d} = \vec{n}_1 \times \vec{n}_2$$

Pour un point : poser $$z = 0$$ et résoudre le système en $$x$$ et $$y$$.

<figure><img src="../../../.gitbook/assets/alg12-deux-plans.png" alt="Deux plans sécants" width="440"><figcaption></figcaption></figure>

&#x20;

**Angle entre deux plans** : angle entre les normaux.

$$\Large \cos\theta = \frac{\lvert\vec{n}_1 \cdot \vec{n}_2\rvert}{\lVert\vec{n}_1\rVert\,\lVert\vec{n}_2\rVert}$$

&#x20;

**Distance entre deux plans parallèles** : d'abord rendre les coefficients de $$x$$, $$y$$, $$z$$ **identiques**.

Exemple : $$2x - y + 2z - 1 = 0$$ et $$4x - 2y + 4z + 6 = 0$$.

On divise la deuxième par $$2$$ :

$$\large 2x - y + 2z + 3 = 0$$

Puis :

$$\large d = \frac{\lvert 3 - (-1)\rvert}{\sqrt{4 + 1 + 4}} = \frac{4}{3}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Exemples d'examen pas à pas

&#x20;

### Exemple 1 — Droites du plan (TE, 2023, « Droites & Co »)

$$\large \Delta_1 : -x + 2y + 1 = 0 \qquad \Delta_2 : x = -3t,\ y = t - \frac{4}{3} \qquad \Delta_3 : x = -\frac{1}{2}$$

<figure><img src="../../../.gitbook/assets/alg12-exemple-droites.png" alt="Exemple 1 : trois droites" width="460"><figcaption></figcaption></figure>

&#x20;

**a) Forme cartésienne de $$\Delta_2$$**

Fait en section 02 :

$$\large \Delta_2 : x + 3y + 4 = 0$$

&#x20;

**b) Les trois droites se coupent-elles en un même point ?**

$$\Delta_1 \cap \Delta_3$$, on remplace $$x = -\frac{1}{2}$$ :

$$\large \frac{1}{2} + 2y + 1 = 0$$

$$\large y = -\frac{3}{4} \qquad I_1\left(-\frac{1}{2},\ -\frac{3}{4}\right)$$

$$\Delta_2 \cap \Delta_3$$, même chose :

$$\large -\frac{1}{2} + 3y + 4 = 0$$

$$\large y = -\frac{7}{6} \qquad I_2\left(-\frac{1}{2},\ -\frac{7}{6}\right)$$

$$I_1 \neq I_2$$ : **non**, elles ne se coupent pas en un même point.

&#x20;

**c) Distance de $$P(-4, -7)$$ à $$\Delta_1$$**

$$\large d = \frac{\lvert -(-4) + 2 \cdot (-7) + 1\rvert}{\sqrt{1 + 4}}$$

$$\large d = \frac{9}{\sqrt{5}} \approx 4{,}02$$

&#x20;

**d) Angle entre $$\Delta_1$$ et $$\Delta_3$$**

Directeurs : $$\vec{n}_1 = (-1, 2)$$ donne $$\vec{d}_1 = (2, 1)$$. $$\Delta_3$$ est verticale : $$\vec{d}_3 = (0, 1)$$.

$$\large \cos\theta = \frac{\lvert 0 + 1\rvert}{\sqrt{5} \cdot 1} = \frac{1}{\sqrt{5}}$$

$$\large \theta \approx 63{,}4°$$

&#x20;

**e) Projection de $$\vec{n}_1$$ sur $$\vec{d}_2 = (-3, 1)$$**

$$\large \vec{n}_1 \cdot \vec{d}_2 = 3 + 2 = 5 \qquad \vec{d}_2 \cdot \vec{d}_2 = 10$$

$$\large \operatorname{proj}_{\vec{d}_2}(\vec{n}_1) = \frac{5}{10}\begin{pmatrix} -3 \\ 1 \end{pmatrix} = \begin{pmatrix} -3/2 \\ 1/2 \end{pmatrix}$$

&#x20;

### Exemple 2 — Un plan (TE, 2023, « Plan »)

$$\Large \Pi : 3x - 2y + 4z - 2 = 0$$

&#x20;

**a) Intersections avec les axes** (on met deux coordonnées à $$0$$)

$$\large I_x\left(\frac{2}{3},\ 0,\ 0\right) \qquad I_y(0,\ -1,\ 0) \qquad I_z\left(0,\ 0,\ \frac{1}{2}\right)$$

<figure><img src="../../../.gitbook/assets/alg12-plan-axes.png" alt="Plan et ses traces sur les axes" width="440"><figcaption></figcaption></figure>

&#x20;

**b) Forme paramétrique.** Point $$I_y$$, directeurs vers les deux autres points :

$$\large \vec{u} = \overrightarrow{I_yI_x} = \begin{pmatrix} 2/3 \\ 1 \\ 0 \end{pmatrix} \qquad \vec{v} = \overrightarrow{I_yI_z} = \begin{pmatrix} 0 \\ 1 \\ 1/2 \end{pmatrix}$$

$$\large \Pi : \begin{cases} x = \frac{2}{3}k \\ y = -1 + k + r \\ z = \frac{1}{2}r \end{cases}$$

&#x20;

**c) Intersection avec $$\Delta : x = -1 - t,\ y = 4 + t,\ z = 2 - t$$**

On injecte dans l'équation du plan :

$$\large 3(-1 - t) - 2(4 + t) + 4(2 - t) - 2 = 0$$

$$\large -5 - 9t = 0$$

$$\large t = -\frac{5}{9}$$

On remplace $$t$$ dans la droite :

$$\Large I = \left(-\frac{4}{9},\ \frac{31}{9},\ \frac{23}{9}\right)$$

&#x20;

### Exemple 3 — Droite parallèle à un plan (TE, 2026)

$$\large \Delta : x = 2 + t,\ y = 1 - 4t,\ z = -2t \qquad \Pi : 6x - y + 5z + 5 = 0$$

&#x20;

**Étape 1 — Directeur contre normal**

$$\large \vec{d} = (1, -4, -2) \qquad \vec{n} = (6, -1, 5)$$

$$\large \vec{d} \cdot \vec{n} = 6 + 4 - 10 = 0$$

La droite est **parallèle** au plan (ou dedans).

&#x20;

**Étape 2 — Le point $$A(2, 1, 0)$$ est-il dans le plan ?**

$$\large 6 \cdot 2 - 1 + 5 \cdot 0 + 5 = 16 \neq 0$$

Non : la droite est **strictement parallèle**.

&#x20;

**Étape 3 — Distance**

$$\large d(\Delta, \Pi) = d(A, \Pi) = \frac{16}{\sqrt{36 + 1 + 25}}$$

$$\large d = \frac{16}{\sqrt{62}} \approx 2{,}03$$

&#x20;

### Exemple 4 — Deux plans (TE, 2024, « Plans »)

$$\large \Pi_1 : x = 1 + k,\ y = 2 + r,\ z = 3 - k + 4r \qquad \Pi_2 : 2x + y - z - 1 = 0$$

&#x20;

**a) Forme cartésienne de $$\Pi_1$$**

Les directeurs sont les nombres devant $$k$$ et devant $$r$$ :

$$\large \vec{u} = (1, 0, -1) \qquad \vec{v} = (0, 1, 4)$$

Le normal :

$$\large n_1 = 0 \cdot 4 - (-1) \cdot 1 = 1$$

$$\large n_2 = (-1) \cdot 0 - 1 \cdot 4 = -4$$

$$\large n_3 = 1 \cdot 1 - 0 \cdot 0 = 1$$

$$\large \vec{n}_1 = (1, -4, 1)$$

On place le point $$(1, 2, 3)$$ dans $$x - 4y + z + d = 0$$ :

$$\large 1 - 8 + 3 + d = 0 \quad\Rightarrow\quad d = 4$$

$$\Large \Pi_1 : x - 4y + z + 4 = 0$$

&#x20;

**b) Les plans se coupent-ils ?**

$$\vec{n}_1 = (1, -4, 1)$$ et $$\vec{n}_2 = (2, 1, -1)$$ ne sont pas colinéaires : **oui**. Direction de la droite commune :

$$\large \vec{n}_1 \times \vec{n}_2 = (3, 3, 9)$$

On simplifie par $$3$$ :

$$\large \vec{d} = (1, 1, 3)$$

&#x20;

**c) Angle entre les plans**

$$\large \vec{n}_1 \cdot \vec{n}_2 = 2 - 4 - 1 = -3$$

$$\large \cos\theta = \frac{3}{\sqrt{18}\,\sqrt{6}} = \frac{3}{\sqrt{108}} = \frac{1}{2\sqrt{3}}$$

$$\large \theta \approx 73{,}2°$$

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Droites du plan (TE, 2024)

$$\large \Delta_1 : \frac{1}{2}x - y - \frac{1}{2} = 0 \qquad \Delta_2 : x = -3 - 3t,\ y = t - \frac{1}{3}$$

* a) Écrire $$\Delta_2$$ sous forme cartésienne.
* b) Calculer l'intersection de $$\Delta_1$$ et $$\Delta_2$$.
* c) Calculer l'angle entre les deux droites.

<details>

<summary>Indice</summary>

a) Isole $$t$$ dans l'équation de $$y$$. c) Directeurs $$\vec{d}_1 = (2, 1)$$ et $$\vec{d}_2 = (-3, 1)$$.

</details>

<details>

<summary>Solution</summary>

**a) Cartésienne**

$$\large t = y + \frac{1}{3}$$

$$\large x = -3 - 3\left(y + \frac{1}{3}\right) = -4 - 3y$$

$$\large \Delta_2 : x + 3y + 4 = 0$$

&#x20;

**b) Intersection.** On multiplie $$\Delta_1$$ par $$2$$ :

$$\large x - 2y - 1 = 0 \quad\Rightarrow\quad x = 2y + 1$$

Dans $$\Delta_2$$ :

$$\large 2y + 1 + 3y + 4 = 0$$

$$\large y = -1 \qquad x = -1$$

Intersection en $$(-1, -1)$$.

&#x20;

**c) Angle**

$$\large \cos\theta = \frac{\lvert -6 + 1\rvert}{\sqrt{5}\,\sqrt{10}} = \frac{5}{5\sqrt{2}} = \frac{1}{\sqrt{2}}$$

$$\large \theta = 45°$$

</details>

&#x20;

### Exercice 2 — Droite et plan

$$\large \Pi : 2x - y + 2z - 6 = 0 \qquad \Delta : x = 1 + t,\ y = 2t,\ z = 3 - t$$

* a) Position relative ?
* b) Distance de l'origine au plan.
* c) Angle entre $$\Delta$$ et $$\Pi$$.

<details>

<summary>Indice</summary>

Calcule $$\vec{d} \cdot \vec{n}$$. Pour c), l'angle droite-plan se calcule avec un **sinus**.

</details>

<details>

<summary>Solution</summary>

**a) Position**

$$\large \vec{d} = (1, 2, -1) \qquad \vec{n} = (2, -1, 2)$$

$$\large \vec{d} \cdot \vec{n} = 2 - 2 - 2 = -2 \neq 0$$

La droite traverse le plan. On injecte :

$$\large 2(1 + t) - 2t + 2(3 - t) - 6 = 0$$

$$\large 2 - 2t = 0$$

$$\large t = 1$$

Point d'intersection $$(2, 2, 2)$$.

&#x20;

**b) Distance de l'origine**

$$\large d(O, \Pi) = \frac{\lvert -6\rvert}{\sqrt{4 + 1 + 4}} = \frac{6}{3} = 2$$

&#x20;

**c) Angle**

$$\large \sin\theta = \frac{2}{\sqrt{6} \cdot 3} \approx 0{,}272$$

$$\large \theta \approx 15{,}8°$$

</details>

&#x20;

### Exercice 3 — Plan par trois points

Trouver l'équation cartésienne du plan qui passe par $$A(1, 0, 0)$$, $$B(0, 2, 0)$$ et $$C(0, 0, 3)$$. Puis la distance de $$D(1, 2, 3)$$ à ce plan.

<details>

<summary>Indice</summary>

$$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$, puis $$d$$ avec le point $$A$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Les directeurs**

$$\large \overrightarrow{AB} = (-1, 2, 0) \qquad \overrightarrow{AC} = (-1, 0, 3)$$

&#x20;

**Étape 2 — Le normal**

$$\large n_1 = 2 \cdot 3 - 0 \cdot 0 = 6$$

$$\large n_2 = 0 \cdot (-1) - (-1) \cdot 3 = 3$$

$$\large n_3 = (-1) \cdot 0 - 2 \cdot (-1) = 2$$

$$\large \vec{n} = (6, 3, 2)$$

&#x20;

**Étape 3 — L'équation.** On place $$A$$ dans $$6x + 3y + 2z + d = 0$$ :

$$\large 6 + d = 0 \quad\Rightarrow\quad d = -6$$

$$\Large 6x + 3y + 2z - 6 = 0$$

&#x20;

**Étape 4 — Distance**

$$\large d(D, \Pi) = \frac{\lvert 6 + 6 + 6 - 6\rvert}{\sqrt{36 + 9 + 4}}$$

$$\large d = \frac{12}{7} \approx 1{,}71$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* Cartésienne : les coefficients donnent le **normal**. Paramétrique : on lit un point et le **directeur**.
* Plan : $$\vec{d} = (-b, a)$$. Espace : $$\vec{n} = \vec{u} \times \vec{v}$$.
* Parallèle : même normal. Perpendiculaire : l'ancien normal devient le directeur.
* Intersection droite-plan : injecter la paramétrique dans la cartésienne.
* Deux droites de l'espace : $$\vec{d}_1 \times \vec{d}_2$$, puis le produit mixte. Sécantes, parallèles, confondues ou **gauches**.
* Angles : entre droites ou entre plans avec un **cosinus**, entre une droite et un plan avec un **sinus**.
* Distance point-droite (plan) ou point-plan (espace) : remplacer le point dans l'équation, diviser par $$\lVert\vec{n}\rVert$$.
{% endhint %}

&#x20;

### Questions de révision

1. Dans $$3x - 2y + 5 = 0$$, quel est le vecteur normal ? Et un vecteur directeur ?
2. Pourquoi une seule équation cartésienne ne suffit-elle pas pour une droite de l'espace ?
3. Comment trouve-t-on le point où une droite traverse un plan ?
4. Que sont deux droites gauches, et comment les reconnaît-on ?
5. Pourquoi l'angle entre une droite et un plan se calcule-t-il avec un sinus ?

&#x20;

**Suite** → [12 bis. Droites du plan en pratique](12b-droites-du-plan-en-pratique.md) (série 8), [12 ter. Droites et plans de l'espace](12c-droites-et-plans-de-l-espace.md) (série 9), puis [13. Coordonnées polaires](13-coordonnees-polaires.md).
