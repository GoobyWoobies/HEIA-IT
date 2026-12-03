---
description: Droites et plans de l'espace en pratique — représentations d'une droite, les quatre positions de deux droites (dont les droites gauches), droite intersection de deux plans, projeté et distance point-droite, distance entre droites gauches, construire un plan, changer de représentation, projeté sur un plan et symétrique, positions droite-plan et plan-plan.
icon: cube
cover: https://placehold.co/1600x500/0f172a/facc15?text=Droites+et+plans+de+l%27espace
coverY: 0
---

# 12 ter. Droites et plans de l'espace en pratique

<mark style="color:blue;">**Les outils de la série 9 : dans l'espace, deux droites peuvent ne jamais se croiser sans être parallèles. On apprend à le détecter, puis à projeter, mesurer et intersecter droites et plans.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Une droite de l'espace s'écrit **en paramétrique** : une seule équation cartésienne décrit un **plan**, il en faut **deux** pour une droite.
* Deux droites de l'espace : **confondues**, **parallèles distinctes**, **sécantes** ou **gauches**. Le produit vectoriel teste le parallélisme, le **produit mixte** teste la coplanarité.
* Dans $$ax + by + cz + d = 0$$, le vecteur (a, b, c) est **normal** au plan.
* Projeté sur un plan : $$H = P - \lambda\vec{n}$$ avec $$\lambda = \frac{ax_P + by_P + cz_P + d}{a^2 + b^2 + c^2}$$.
* Un angle géométrique est choisi dans [0° ; 90°] ; une distance est toujours ≥ 0.

Prérequis : [12. Droites et plans](12-droites-et-plans.md), [11 bis](11b-produit-vectoriel-en-pratique.md) et [12 bis](12b-droites-du-plan-en-pratique.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Écrire une droite de l'espace

&#x20;

Comme dans le plan, une droite est fixée par un point A et un vecteur directeur $$\vec{d} \neq \vec{0}$$ :

$$\Large \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} x_A \\ y_A \\ z_A \end{pmatrix} + t\begin{pmatrix} d_1 \\ d_2 \\ d_3 \end{pmatrix}, \quad t \in \mathbb{R}$$

Si les trois composantes de $$\vec{d}$$ sont non nulles, on peut éliminer t et obtenir l'**écriture symétrique** :

$$\Large \frac{x - x_A}{d_1} = \frac{y - y_A}{d_2} = \frac{z - z_A}{d_3}$$

C'est en réalité **deux** équations (deux signes « = »), donc l'intersection de deux plans.

&#x20;

{% hint style="warning" %}
**Pourquoi pas de vecteur normal pour une droite de l'espace ?** Dans le plan, une seule direction est perpendiculaire à une droite. Dans l'espace, il y en a une **infinité** : toutes celles d'un plan. Un vecteur normal ne suffit donc pas à décrire une droite.
{% endhint %}

&#x20;

### Exercice 1 de la série 9

&#x20;

$$d : (1, -2, 3) + t(2, 1, -1)$$.

**a)** Point d'ancrage (1, −2, 3), directeur (2, 1, −1).

**b)** t = −2 : (−3, −4, 5) ; t = 0 : (1, −2, 3) ; t = 3 : (7, 1, 0).

**c)** P(5, 0, 1) : x donne t = 2, puis y = −2 + 2 = 0 et z = 3 − 2 = 1. Donc $$P \in d$$. Q(−1, −3, 5) : x donne t = −1, y = −3 convient, mais z = 3 + 1 = 4 ≠ 5. Donc $$Q \notin d$$.

**d)** Paramétriques $$x = 1 + 2t,\ y = -2 + t,\ z = 3 - t$$, et symétrique $$\frac{x - 1}{2} = \frac{y + 2}{1} = \frac{z - 3}{-1}$$.

**e)** Parallèle à d par A(0, 1, −2) : même directeur, $$(0, 1, -2) + t(2, 1, -1)$$.

**f)** Par B(−1, 0, 2) et C(3, 2, 0) : $$\overrightarrow{BC} = (4, 2, -2) = 2(2, 1, -1)$$, donc $$(-1, 0, 2) + t(2, 1, -1)$$. Cette droite est **parallèle à d**.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les quatre positions de deux droites

&#x20;

<figure><img src="../../../.gitbook/assets/alg12c-positions-droites.png" alt="Quatre positions relatives de deux droites" width="760"><figcaption><p>Confondues, parallèles distinctes, sécantes, gauches. Les droites gauches ne sont dans aucun plan commun.</p></figcaption></figure>

&#x20;

Dans le plan, deux droites non parallèles se coupent toujours. **Dans l'espace, non** : pense à deux routes d'un échangeur autoroutier, l'une passant au-dessus de l'autre. Elles ne sont pas parallèles et ne se rencontrent jamais : elles sont **gauches**.

&#x20;

{% hint style="success" %}
**Méthode pour $$d_1 : A_1 + t\vec{d}_1$$ et $$d_2 : A_2 + s\vec{d}_2$$**

```mermaid
flowchart TD
    A["Calculer d1 × d2"] --> B{"Nul ?"}
    B -- "Oui : directions parallèles" --> C{"A2 est sur d1 ?"}
    C -- "Oui" --> D["Confondues"]
    C -- "Non" --> E["Parallèles distinctes"]
    B -- "Non" --> F{"Produit mixte [A1A2, d1, d2] nul ?"}
    F -- "Oui : coplanaires" --> G["Sécantes : résoudre le système"]
    F -- "Non" --> H["Gauches"]
```
{% endhint %}

&#x20;

**Pourquoi le produit mixte ?** Deux droites non parallèles se coupent exactement quand elles sont dans un même plan, donc quand $$\overrightarrow{A_1A_2}$$, $$\vec{d}_1$$ et $$\vec{d}_2$$ sont coplanaires : produit mixte nul.

&#x20;

### Exercice 2 de la série 9

&#x20;

**I.** $$d_1 : (0, 0, 0) + t(1, 1, 0)$$ et $$d_2 : (2, 0, 0) + s(-1, 1, 0)$$.
$$\vec{d}_1 \times \vec{d}_2 = (0, 0, 2) \neq \vec{0}$$ ; $$\overrightarrow{A_1A_2} = (2, 0, 0)$$ et $$[\overrightarrow{A_1A_2}, \vec{d}_1, \vec{d}_2] = (2, 0, 0) \cdot (0, 0, 2) = 0$$. **Sécantes**. Système : $$t = 2 - s$$ et $$t = s$$, donc t = s = 1 et l'intersection est (1, 1, 0).

**II.** $$d_3 : (0, 0, 0) + t(1, 2, -1)$$ et $$d_4 : (1, 0, 2) + s(2, 4, -2)$$.
$$(2, 4, -2) = 2(1, 2, -1)$$ : parallèles. (1, 0, 2) sur $$d_3$$ ? x impose t = 1, mais alors y = 2 ≠ 0. **Parallèles distinctes**.

**III.** $$d_5 : (0, 0, 0) + t(1, 0, 0)$$ et $$d_6 : (0, 1, 1) + s(0, 1, 0)$$.
$$\vec{d}_5 \times \vec{d}_6 = (0, 0, 1)$$, $$\overrightarrow{A_1A_2} = (0, 1, 1)$$, produit mixte = 1 ≠ 0. **Gauches** (le système imposerait 0 = 1 sur z).

**IV.** $$d_7 : (1, 2, -1) + t(1, -1, 2)$$ et $$d_8 : (3, 0, 3) + s(-2, 2, -4)$$.
$$(-2, 2, -4) = -2(1, -1, 2)$$ : parallèles. (3, 0, 3) sur $$d_7$$ ? t = 2 donne (3, 0, 3) : oui. **Confondues**.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Une droite comme intersection de deux plans

&#x20;

Deux plans non parallèles se coupent selon une droite. Sa direction est **perpendiculaire aux deux normales**, donc

$$\Large \vec{d} = \vec{n}_1 \times \vec{n}_2$$

Pour un point, on résout le système en prenant une variable comme paramètre.

&#x20;

### Exercice 3 de la série 9

&#x20;

$$\Pi_1 : x + y + z = 2$$ et $$\Pi_2 : x - y + z = 0$$.

**a)** Normales (1, 1, 1) et (1, −1, 1) : pas colinéaires, plans **non parallèles**.

**b)** $$\vec{n}_1 \times \vec{n}_2 = (1 \cdot 1 - 1 \cdot (-1),\ 1 \cdot 1 - 1 \cdot 1,\ 1 \cdot (-1) - 1 \cdot 1) = (2, 0, -2)$$.

**c)** En soustrayant les équations : $$2y = 2$$, donc y = 1. Avec z = t, la 2e donne $$x = 1 - t$$ :

$$\large r : (1, 1, 0) + t(-1, 0, 1)$$

Le directeur (−1, 0, 1) est bien colinéaire à (2, 0, −2).

**d) Contrôle** : (1, 1, 0) vérifie $$1 + 1 + 0 = 2$$ et $$1 - 1 + 0 = 0$$ ; le directeur vérifie $$\vec{n}_1 \cdot \vec{d} = -1 + 0 + 1 = 0$$ et $$\vec{n}_2 \cdot \vec{d} = -1 - 0 + 1 = 0$$.

**e)** Parallèle aux deux plans, par A(2, −1, 3) : même direction, $$(2, -1, 3) + t(1, 0, -1)$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Projeté d'un point sur une droite

&#x20;

Exactement comme dans le plan ([12 bis](12b-droites-du-plan-en-pratique.md)) :

$$\Large H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad \operatorname{dist}(P, d) = \lVert\overrightarrow{HP}\rVert = \frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert} \qquad S = 2H - P$$

La formule cartésienne de distance du plan **n'existe pas** pour une droite de l'espace (pas de normale unique) : on utilise le produit vectoriel.

&#x20;

### Exercice 4 de la série 9

&#x20;

$$d : (1, -1, 0) + t(2, 1, 2)$$ et P(4, 3, 5).

**a)** $$\overrightarrow{AP} = (3, 4, 5)$$.

**b)** $$\overrightarrow{AP} \cdot \vec{d} = 6 + 4 + 10 = 20$$, $$\vec{d} \cdot \vec{d} = 9$$ : $$\overrightarrow{AH} = \frac{20}{9}(2, 1, 2)$$.

**c)** $$H = \left(1 + \frac{40}{9}, -1 + \frac{20}{9}, \frac{40}{9}\right) = \color{#2F9E44}\left(\frac{49}{9}, \frac{11}{9}, \frac{40}{9}\right)$$.

**d)** $$\overrightarrow{HP} = \frac{1}{9}(-13, 16, 5)$$ et $$\overrightarrow{HP} \cdot \vec{d} = \frac{-26 + 16 + 10}{9} = 0$$.

**e)** $$\operatorname{dist}(P, d) = \frac{\sqrt{169 + 256 + 25}}{9} = \frac{\sqrt{450}}{9} = \color{#2F9E44}\frac{5\sqrt{2}}{3} \approx 2{,}36$$.
Contrôle : $$\overrightarrow{AP} \times \vec{d} = (3, 4, -5)$$, de norme $$\sqrt{50} = 5\sqrt{2}$$, divisée par $$\lVert\vec{d}\rVert = 3$$.
Symétrique : $$S = 2H - P = \left(\frac{62}{9}, -\frac{5}{9}, \frac{35}{9}\right)$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Distance entre deux droites gauches

&#x20;

La direction $$\vec{d}_1 \times \vec{d}_2$$ est perpendiculaire aux **deux** droites. La distance est la longueur de la projection de $$\overrightarrow{A_1A_2}$$ sur cette direction, c'est-à-dire un volume divisé par une aire :

$$\Large \operatorname{dist}(d_1, d_2) = \frac{|\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)|}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$

<figure><img src="../../../.gitbook/assets/alg12c-gauches.png" alt="Perpendiculaire commune à deux droites gauches" width="460"><figcaption><p>Le segment [H₁H₂] est perpendiculaire aux deux droites : c'est le chemin le plus court.</p></figcaption></figure>

{% hint style="danger" %}
Cette formule est réservée aux droites **non parallèles** : si $$\vec{d}_1 \times \vec{d}_2 = \vec{0}$$, on divise par 0. Pour des droites parallèles, on utilise la distance point-droite.
{% endhint %}

&#x20;

### Exercice 5 de la série 9

&#x20;

**Première paire** : $$d_1 : (0, 0, 0) + t(1, 0, 0)$$ et $$d_2 : (0, 1, 1) + s(0, 1, 0)$$. Produit mixte 1 (voir section 02) et $$\lVert(0, 0, 1)\rVert = 1$$ : distance **1**. Pieds de la perpendiculaire commune : $$H_1 = (0, 0, 0)$$, $$H_2 = (0, 0, 1)$$ (s = −1).

&#x20;

**Seconde paire** : $$d_3 : (1, 0, 0) + t(1, 1, 0)$$ et $$d_4 : (0, 0, 2) + s(1, -1, 0)$$.

**a)** $$\vec{d}_3 \times \vec{d}_4 = (0, 0, -2)$$ et $$\overrightarrow{A_1A_2} = (-1, 0, 2)$$ : produit mixte $$-4 \neq 0$$, **gauches**.

**b)** $$\operatorname{dist} = \frac{|-4|}{2} = \color{#2F9E44}2$$.

**c) Perpendiculaire commune.** On prend un point général de chaque droite, $$H_1 = (1 + t, t, 0)$$ et $$H_2 = (s, -s, 2)$$, et on impose que $$\overrightarrow{H_1H_2} = (s - 1 - t,\ -s - t,\ 2)$$ soit perpendiculaire aux deux directeurs :

$$\large \begin{cases} \overrightarrow{H_1H_2} \cdot (1, 1, 0) = -1 - 2t = 0 \\ \overrightarrow{H_1H_2} \cdot (1, -1, 0) = 2s - 1 = 0 \end{cases} \iff t = -\frac{1}{2}, \ s = \frac{1}{2}$$

$$H_1 = \left(\frac{1}{2}, -\frac{1}{2}, 0\right)$$ et $$H_2 = \left(\frac{1}{2}, -\frac{1}{2}, 2\right)$$.

**d)** $$\lVert\overrightarrow{H_1H_2}\rVert = \lVert(0, 0, 2)\rVert = 2$$ : même distance.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Construire un plan

&#x20;

Un plan est fixé par :

* trois points non alignés A, B, C ;
* un point et **deux** directions non colinéaires $$\vec{u}$$, $$\vec{v}$$ ;
* un point et une **normale** $$\vec{n}$$.

Les passages : **paramétrique → cartésienne** avec $$\vec{n} = \vec{u} \times \vec{v}$$ puis $$\vec{n} \cdot \overrightarrow{AM} = 0$$ ; **cartésienne → paramétrique** en trouvant un point (fixer deux coordonnées) et deux vecteurs orthogonaux à $$\vec{n}$$ (astuce de [10 bis](10b-produit-scalaire-en-pratique.md) : une coordonnée à 0, échanger les deux autres et changer un signe).

&#x20;

### Exercice 6 de la série 9

&#x20;

**a) Π₁ par A(1, 0, −1), de normale (2, −1, 3).** $$2(x - 1) - y + 3(z + 1) = 0$$, soit $$\color{#2F9E44}2x - y + 3z + 1 = 0$$. Directions orthogonales à $$\vec{n}$$ : (1, 2, 0) et (0, 3, 1). Paramétrique : $$(1, 0, -1) + s(1, 2, 0) + t(0, 3, 1)$$.

**b) Π₂ par A(1, 0, −1), B(1, 2, 1), C(0, −3, 2).** $$\overrightarrow{AB} = (0, 2, 2)$$, $$\overrightarrow{AC} = (-1, -3, 3)$$, $$\overrightarrow{AB} \times \overrightarrow{AC} = (12, -2, 2) = 2(6, -1, 1)$$. Équation $$6(x - 1) - y + (z + 1) = 0$$, soit $$\color{#2F9E44}6x - y + z - 5 = 0$$.

**c) Π₃ par D(0, 1, 2), parallèle à (1, 2, 0) et (2, −1, 1).** $$\vec{n} = (2 \cdot 1 - 0 \cdot (-1),\ 0 \cdot 2 - 1 \cdot 1,\ 1 \cdot (-1) - 2 \cdot 2) = (2, -1, -5)$$. Équation $$2x - (y - 1) - 5(z - 2) = 0$$, soit $$\color{#2F9E44}2x - y - 5z + 11 = 0$$. Contrôle avec D : $$0 - 1 - 10 + 11 = 0$$.

**d)** Dans chaque cas, les deux directions ont un produit scalaire nul avec la normale (par exemple $$(1, 2, 0) \cdot (2, -1, -5) = 0$$ et $$(2, -1, 1) \cdot (2, -1, -5) = 4 + 1 - 5 = 0$$).

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Changer de représentation et tester l'appartenance

&#x20;

* Avec une équation **cartésienne** : remplacer x, y, z et regarder si on obtient 0.
* Avec une représentation **paramétrique** : chercher une **même paire (s, t)** pour les trois coordonnées (ou convertir d'abord en cartésienne, c'est plus rapide).

&#x20;

### Exercice 7 de la série 9

&#x20;

$$\Pi_1 : 2x - y + z - 3 = 0$$ et $$\Pi_2 : (1, -1, 2) + s(1, 2, 0) + t(0, 1, 2)$$.

**a)** Pour $$\Pi_1$$ : le point (0, 0, 3) (x = y = 0) et deux directions orthogonales à (2, −1, 1), par exemple (1, 2, 0) et (0, 1, 1). Donc $$(0, 0, 3) + s(1, 2, 0) + t(0, 1, 1)$$.

**b)** Normale de $$\Pi_2$$ : $$(1, 2, 0) \times (0, 1, 2) = (4, -2, 1)$$. Équation $$4(x - 1) - 2(y + 1) + (z - 2) = 0$$, soit $$4x - 2y + z - 8 = 0$$.

**c)**

| Point | $$\Pi_1 : 2x - y + z - 3$$ | $$\Pi_2 : 4x - 2y + z - 8$$ |
| ----- | -------------------------- | --------------------------- |
| P(1, 0, 1) | 0 : **dedans** | −3 : dehors |
| Q(1, −1, 2) | 2 : dehors | 0 : **dedans** (c'est le point d'ancrage) |
| R(2, −1, −2) | 0 : **dedans** | 0 : **dedans** |

**d)** Normales (2, −1, 1) et (4, −2, 1) non colinéaires : plans **sécants**.

**e)** Direction de l'intersection : $$(2, -1, 1) \times (4, -2, 1) = (1, 2, 0)$$. Comme R est dans les deux plans, l'intersection est la droite $$R + t(1, 2, 0)$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Projeté orthogonal sur un plan

&#x20;

Depuis P, on descend **le long de la normale** jusqu'au plan : $$H = P - \lambda\vec{n}$$. On trouve λ en imposant que H vérifie l'équation du plan :

$$\Large \lambda = \frac{ax_P + by_P + cz_P + d}{a^2 + b^2 + c^2} \qquad \operatorname{dist}(P, \Pi) = |\lambda|\,\lVert\vec{n}\rVert = \frac{|ax_P + by_P + cz_P + d|}{\sqrt{a^2 + b^2 + c^2}}$$

<figure><img src="../../../.gitbook/assets/alg12c-projection-plan.png" alt="Projection d'un point sur un plan" width="460"><figcaption><p>H est le pied de la perpendiculaire au plan ; le symétrique S est de l'autre côté, à la même distance.</p></figcaption></figure>

&#x20;

### Exercice 8 de la série 9

&#x20;

P(2, −1, 4) et $$\Pi : 2x - y + 2z - 5 = 0$$.

**a)** $$\vec{n} = (2, -1, 2)$$, $$\lVert\vec{n}\rVert = 3$$.

**b)** $$2 \cdot 2 - (-1) + 2 \cdot 4 - 5 = 8$$, donc $$\lambda = \frac{8}{9}$$.

**c)** $$H = (2, -1, 4) - \frac{8}{9}(2, -1, 2) = \color{#2F9E44}\left(\frac{2}{9}, -\frac{1}{9}, \frac{20}{9}\right)$$. Contrôle : $$\frac{4 + 1 + 40 - 45}{9} = 0$$.

**d)** $$\operatorname{dist} = \frac{8}{9} \cdot 3 = \frac{8}{3}$$, et la formule cartésienne donne $$\frac{|8|}{3} = \frac{8}{3}$$.

**e)** $$S = 2H - P = \left(\frac{4}{9} - 2, -\frac{2}{9} + 1, \frac{40}{9} - 4\right) = \left(-\frac{14}{9}, \frac{7}{9}, \frac{4}{9}\right)$$.

**f)** Le signe de $$2x_P - y_P + 2z_P - 5 = 8 > 0$$ dit que P est du **côté vers lequel pointe** $$\vec{n}$$. Un point de l'autre côté donnerait un nombre négatif.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Position d'une droite par rapport à un plan

&#x20;

On compare la direction $$\vec{d}$$ de la droite à la normale $$\vec{n}$$ du plan :

| Test | Position | Distance |
| ---- | -------- | -------- |
| $$\vec{d} \cdot \vec{n} \neq 0$$ | **sécante** (un point commun) | 0 |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A \in \Pi$$ | **contenue** dans le plan | 0 |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A \notin \Pi$$ | **parallèle** distincte | $$\operatorname{dist}(A, \Pi)$$ |

Angle droite-plan : $$\sin\beta = \frac{|\vec{d} \cdot \vec{n}|}{\lVert\vec{d}\rVert\lVert\vec{n}\rVert}$$ (un **sinus**, car on mesure le complément de l'angle avec la normale).

&#x20;

### Exercice 9 de la série 9

&#x20;

$$\Pi : x + y + z - 2 = 0$$, $$\vec{n} = (1, 1, 1)$$.

* $$d_1 : t(1, 1, 1)$$ : $$\vec{d} \cdot \vec{n} = 3 \neq 0$$, **sécante**. $$3t - 2 = 0$$, $$t = \frac{2}{3}$$, intersection $$\left(\frac{2}{3}, \frac{2}{3}, \frac{2}{3}\right)$$. $$\sin\beta = \frac{3}{\sqrt{3}\sqrt{3}} = 1$$ : β = 90°, la droite est **perpendiculaire** au plan (sa direction est la normale).
* $$d_2 : (1, 1, 0) + s(1, -1, 0)$$ : $$\vec{d} \cdot \vec{n} = 0$$, et $$1 + 1 + 0 - 2 = 0$$ : **contenue** dans Π, distance 0.
* $$d_3 : (0, 0, 3) + u(1, -1, 0)$$ : $$\vec{d} \cdot \vec{n} = 0$$, et $$0 + 0 + 3 - 2 = 1 \neq 0$$ : **parallèle**, distance $$\frac{1}{\sqrt{3}} \approx 0{,}58$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Position de deux plans

&#x20;

| Normales | Équations | Position | Distance |
| -------- | --------- | -------- | -------- |
| non colinéaires | | **sécants** selon une droite de direction $$\vec{n}_1 \times \vec{n}_2$$ | 0 |
| colinéaires | une est multiple de l'autre | **confondus** | 0 |
| colinéaires | pas multiples | **parallèles distincts** | $$\frac{\lvert d_2 - d_1 \rvert}{\sqrt{a^2 + b^2 + c^2}}$$ (même normale) |

Angle entre deux plans : $$\cos\alpha = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\lVert\vec{n}_1\rVert\lVert\vec{n}_2\rVert}$$.

{% hint style="danger" %}
La formule $$\frac{|d_2 - d_1|}{\sqrt{a^2 + b^2 + c^2}}$$ ne s'applique qu'**après** avoir rendu identiques les coefficients de x, y, z dans les deux équations (même signe compris).
{% endhint %}

&#x20;

### Exercice 10 de la série 9

&#x20;

**I.** $$x + y + z = 2$$ et $$x - y + z = 0$$ : sécants (section 03). $$\cos\alpha = \frac{|1 - 1 + 1|}{\sqrt{3}\sqrt{3}} = \frac{1}{3}$$, $$\alpha \approx 70{,}5°$$. Droite d'intersection $$(1, 1, 0) + t(-1, 0, 1)$$, colinéaire à $$\vec{n}_1 \times \vec{n}_2 = (2, 0, -2)$$.

**II.** $$2x - y + 2z - 1 = 0$$ et $$4x - 2y + 4z + 6 = 0$$. On divise la seconde par 2 : $$2x - y + 2z + 3 = 0$$. Même normale, constantes différentes : **parallèles distincts**, angle 0, distance $$\frac{|3 - (-1)|}{3} = \frac{4}{3}$$.

**III.** $$2x - y + 2z - 1 = 0$$ et $$-6x + 3y - 6z + 3 = 0$$ : la seconde vaut $$-3$$ fois la première. **Confondus**, distance 0.

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Sécantes ou gauches ?

$$d_1 : (1, 0, 2) + t(1, 2, -1)$$ et $$d_2 : (0, 1, 1) + s(2, 1, 0)$$. Déterminer leur position.

<details>

<summary>Cliquez pour voir l'indice</summary>

Produit vectoriel des directeurs, puis produit mixte avec $$\overrightarrow{A_1A_2} = (-1, 1, -1)$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\vec{d}_1 \times \vec{d}_2 = (2 \cdot 0 - (-1) \cdot 1,\ (-1) \cdot 2 - 1 \cdot 0,\ 1 \cdot 1 - 2 \cdot 2) = (1, -2, -3) \neq \vec{0}$$ : pas parallèles.

$$(-1, 1, -1) \cdot (1, -2, -3) = -1 - 2 + 3 = 0$$ : coplanaires, donc **sécantes**.

Intersection : $$1 + t = 2s$$, $$2t = 1 + s$$, $$2 - t = 1$$. La 3e donne t = 1, puis s = 1, et la 1re est vérifiée (2 = 2). Point commun : (2, 2, 1).

</details>

&#x20;

### Exercice 2 — Projeté et distance à un plan

Projeter P(1, 2, 3) sur $$\Pi : x + 2y - 2z + 6 = 0$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

$$\vec{n} = (1, 2, -2)$$ et $$\lVert\vec{n}\rVert^2 = 9$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$1 + 4 - 6 + 6 = 5$$, donc $$\lambda = \frac{5}{9}$$ et

$$H = (1, 2, 3) - \frac{5}{9}(1, 2, -2) = \left(\frac{4}{9}, \frac{8}{9}, \frac{37}{9}\right)$$

Contrôle : $$\frac{4 + 16 - 74 + 54}{9} = 0$$. Distance : $$\frac{5}{3}$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* Droite de l'espace : paramétrique (ou deux équations cartésiennes). Une seule équation = un plan.
* Deux droites : $$\vec{d}_1 \times \vec{d}_2$$ (parallélisme), puis produit mixte $$[\overrightarrow{A_1A_2}, \vec{d}_1, \vec{d}_2]$$ (sécantes si 0, gauches sinon).
* Intersection de deux plans : direction $$\vec{n}_1 \times \vec{n}_2$$.
* Point-droite : $$\frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert}$$. Droites gauches : $$\frac{|\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)|}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$.
* Projeté sur un plan : $$H = P - \lambda\vec{n}$$, symétrique $$S = 2H - P$$, signe de $$ax + by + cz + d$$ = côté du plan.
* Droite-plan : $$\vec{d} \cdot \vec{n}$$ décide ; angle avec un **sinus**. Plan-plan : normales colinéaires ou non ; angle avec un **cosinus**.
{% endhint %}

&#x20;

**Suite** → [13. Coordonnées polaires](13-coordonnees-polaires.md).
