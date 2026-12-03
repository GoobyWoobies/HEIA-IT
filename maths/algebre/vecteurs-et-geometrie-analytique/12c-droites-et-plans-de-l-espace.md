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

* Une droite de l'espace s'écrit **en paramétrique**. Une seule équation cartésienne décrit un **plan** : il en faut **deux** pour une droite.
* Deux droites de l'espace sont **confondues**, **parallèles distinctes**, **sécantes** ou **gauches**.
* Le produit vectoriel teste le parallélisme, le **produit mixte** teste la coplanarité.
* Dans $$ax + by + cz + d = 0$$, le vecteur $$(a, b, c)$$ est **normal** au plan.
* Un angle géométrique est choisi entre $$0°$$ et $$90°$$ ; une distance est toujours $$\geq 0$$.

Prérequis : [12. Droites et plans](12-droites-et-plans.md), [11 bis](11b-produit-vectoriel-en-pratique.md) et [12 bis](12b-droites-du-plan-en-pratique.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Écrire une droite de l'espace

&#x20;

Comme dans le plan, une droite est fixée par un point $$A$$ et un vecteur directeur $$\vec{d} \neq \vec{0}$$ :

$$\Large \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} x_A \\ y_A \\ z_A \end{pmatrix} + t\begin{pmatrix} d_1 \\ d_2 \\ d_3 \end{pmatrix}, \quad t \in \mathbb{R}$$

&#x20;

Si les trois composantes de $$\vec{d}$$ sont non nulles, on peut éliminer $$t$$. On obtient l'**écriture symétrique** :

$$\Large \frac{x - x_A}{d_1} = \frac{y - y_A}{d_2} = \frac{z - z_A}{d_3}$$

C'est en réalité **deux** équations (il y a deux signes $$=$$), donc l'intersection de deux plans.

&#x20;

{% hint style="warning" %}
**Pourquoi pas de vecteur normal pour une droite de l'espace ?**

Dans le plan, une seule direction est perpendiculaire à une droite. Dans l'espace, il y en a une **infinité** : toutes celles d'un plan. Un vecteur normal ne suffit donc pas à décrire une droite.
{% endhint %}

&#x20;

### Exercice 1 de la série 9

&#x20;

$$\large d : \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 \\ -2 \\ 3 \end{pmatrix} + t\begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}$$

&#x20;

**a) Point et direction**

$$\large A(1, -2, 3) \qquad \vec{d} = (2, 1, -1)$$

&#x20;

**b) Trois points de la droite**

$$\large t = -2 : \ (-3, -4, 5) \qquad t = 0 : \ (1, -2, 3) \qquad t = 3 : \ (7, 1, 0)$$

&#x20;

**c) Appartenance**

Pour $$P(5, 0, 1)$$, la coordonnée $$x$$ impose une valeur de $$t$$ :

$$\large 1 + 2t = 5 \iff t = 2$$

On vérifie les deux autres coordonnées avec cette **même** valeur :

$$\large y = -2 + 2 = 0 \ \checkmark \qquad z = 3 - 2 = 1 \ \checkmark$$

Donc $$P \in d$$.

&#x20;

Pour $$Q(-1, -3, 5)$$ :

$$\large 1 + 2t = -1 \iff t = -1$$

$$\large y = -2 - 1 = -3 \ \checkmark \qquad z = 3 + 1 = 4 \neq 5 \ \times$$

Donc $$Q \notin d$$.

&#x20;

**d) Paramétriques et symétrique**

$$\large \begin{cases} x = 1 + 2t \\ y = -2 + t \\ z = 3 - t \end{cases} \qquad\qquad \frac{x - 1}{2} = \frac{y + 2}{1} = \frac{z - 3}{-1}$$

&#x20;

**e) Parallèle à $$d$$ par $$A'(0, 1, -2)$$** : même directeur.

$$\large d' : (0, 1, -2) + t(2, 1, -1)$$

&#x20;

**f) Par $$B(-1, 0, 2)$$ et $$C(3, 2, 0)$$**

$$\large \overrightarrow{BC} = (4, 2, -2) = 2\,(2, 1, -1)$$

$$\large (BC) : (-1, 0, 2) + t(2, 1, -1)$$

Cette droite est **parallèle à $$d$$**.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les quatre positions de deux droites

&#x20;

<figure><img src="../../../.gitbook/assets/alg12c-positions-droites.png" alt="Quatre positions relatives de deux droites" width="760"><figcaption><p>Confondues, parallèles distinctes, sécantes, gauches. Les droites gauches ne sont dans aucun plan commun.</p></figcaption></figure>

&#x20;

Dans le plan, deux droites non parallèles se coupent toujours. **Dans l'espace, non.**

Pense à deux routes d'un échangeur autoroutier, l'une au-dessus de l'autre : elles ne sont pas parallèles et ne se rencontrent jamais. Elles sont **gauches**.

&#x20;

{% hint style="success" %}
**Méthode pour $$d_1 : A_1 + t\,\vec{d}_1$$ et $$d_2 : A_2 + s\,\vec{d}_2$$**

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

**Pourquoi le produit mixte ?** Deux droites non parallèles se coupent exactement quand elles sont dans un même plan. C'est le cas quand $$\overrightarrow{A_1A_2}$$, $$\vec{d}_1$$ et $$\vec{d}_2$$ sont coplanaires, donc quand leur produit mixte est nul.

&#x20;

### Exercice 2 de la série 9

&#x20;

#### I. Première paire

$$\large d_1 : (0, 0, 0) + t(1, 1, 0) \qquad d_2 : (2, 0, 0) + s(-1, 1, 0)$$

&#x20;

**Étape 1 — Directions**

$$\large \vec{d}_1 \times \vec{d}_2 = (0, 0, 2) \neq \vec{0}$$

Les droites ne sont pas parallèles.

&#x20;

**Étape 2 — Coplanarité**

$$\large \overrightarrow{A_1A_2} = (2, 0, 0)$$

$$\large [\overrightarrow{A_1A_2}, \vec{d}_1, \vec{d}_2] = (2, 0, 0) \cdot (0, 0, 2) = 0$$

Coplanaires et non parallèles : <mark style="color:green;">**sécantes**</mark>.

&#x20;

**Étape 3 — Point d'intersection**

On égale les coordonnées des deux droites :

$$\large \begin{cases} t = 2 - s \\ t = s \\ 0 = 0 \end{cases} \iff t = s = 1$$

$$\large I = (1, 1, 0)$$

&#x20;

#### II. Deuxième paire

$$\large d_3 : (0, 0, 0) + t(1, 2, -1) \qquad d_4 : (1, 0, 2) + s(2, 4, -2)$$

&#x20;

**Étape 1 — Directions**

$$\large (2, 4, -2) = 2\,(1, 2, -1)$$

Les directions sont parallèles.

&#x20;

**Étape 2 — Le point $$(1, 0, 2)$$ est-il sur $$d_3$$ ?**

$$\large x : \ t = 1 \qquad\Rightarrow\qquad y = 2t = 2 \neq 0$$

Non : <mark style="color:green;">**parallèles distinctes**</mark>.

&#x20;

#### III. Troisième paire

$$\large d_5 : (0, 0, 0) + t(1, 0, 0) \qquad d_6 : (0, 1, 1) + s(0, 1, 0)$$

&#x20;

**Étape 1 — Directions**

$$\large \vec{d}_5 \times \vec{d}_6 = (0, 0, 1) \neq \vec{0}$$

&#x20;

**Étape 2 — Coplanarité**

$$\large \overrightarrow{A_1A_2} = (0, 1, 1)$$

$$\large [\overrightarrow{A_1A_2}, \vec{d}_5, \vec{d}_6] = (0, 1, 1) \cdot (0, 0, 1) = 1 \neq 0$$

Non coplanaires : <mark style="color:green;">**gauches**</mark>.

Contrôle : sur $$z$$, le système imposerait $$0 = 1$$, ce qui est impossible.

&#x20;

#### IV. Quatrième paire

$$\large d_7 : (1, 2, -1) + t(1, -1, 2) \qquad d_8 : (3, 0, 3) + s(-2, 2, -4)$$

&#x20;

**Étape 1 — Directions**

$$\large (-2, 2, -4) = -2\,(1, -1, 2)$$

Les directions sont parallèles.

&#x20;

**Étape 2 — Le point $$(3, 0, 3)$$ est-il sur $$d_7$$ ?**

$$\large t = 2 : \quad (1 + 2,\ 2 - 2,\ -1 + 4) = (3, 0, 3) \ \checkmark$$

Oui : <mark style="color:green;">**confondues**</mark>.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Une droite comme intersection de deux plans

&#x20;

Deux plans non parallèles se coupent selon une droite. Sa direction est **perpendiculaire aux deux normales** :

$$\Large \vec{d} = \vec{n}_1 \times \vec{n}_2$$

Pour trouver un point, on résout le système en prenant une variable comme paramètre.

&#x20;

### Exercice 3 de la série 9

&#x20;

$$\large \Pi_1 : x + y + z = 2 \qquad \Pi_2 : x - y + z = 0$$

&#x20;

**a) Les plans sont-ils parallèles ?**

$$\large \vec{n}_1 = (1, 1, 1) \qquad \vec{n}_2 = (1, -1, 1)$$

Ces normales ne sont pas colinéaires : les plans **ne sont pas parallèles**.

&#x20;

**b) Direction de la droite d'intersection**

$$\large \vec{n}_1 \times \vec{n}_2 = \begin{pmatrix} 1 \cdot 1 - 1 \cdot (-1) \\ 1 \cdot 1 - 1 \cdot 1 \\ 1 \cdot (-1) - 1 \cdot 1 \end{pmatrix} = \begin{pmatrix} 2 \\ 0 \\ -2 \end{pmatrix}$$

&#x20;

**c) Résoudre le système**

En soustrayant les deux équations :

$$\large 2y = 2 \iff y = 1$$

On pose $$z = t$$. La deuxième équation donne alors :

$$\large x - 1 + t = 0 \iff x = 1 - t$$

$$\large r : \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} + t\begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix}$$

Le directeur $$(-1, 0, 1)$$ est bien colinéaire à $$(2, 0, -2)$$.

&#x20;

**d) Contrôle**

Le point $$(1, 1, 0)$$ vérifie les deux équations :

$$\large 1 + 1 + 0 = 2 \ \checkmark \qquad 1 - 1 + 0 = 0 \ \checkmark$$

Le directeur est perpendiculaire aux deux normales :

$$\large \vec{n}_1 \cdot \vec{d} = -1 + 0 + 1 = 0 \qquad \vec{n}_2 \cdot \vec{d} = -1 - 0 + 1 = 0$$

&#x20;

**e) Droite par $$A(2, -1, 3)$$, parallèle aux deux plans** : même direction que $$r$$.

$$\large (2, -1, 3) + t(1, 0, -1)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Projeté d'un point sur une droite

&#x20;

Exactement comme dans le plan ([12 bis](12b-droites-du-plan-en-pratique.md)) :

$$\Large H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d}$$

$$\Large \operatorname{dist}(P, d) = \lVert\overrightarrow{HP}\rVert = \frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert} \qquad S = 2H - P$$

&#x20;

La formule cartésienne de distance du plan **n'existe pas** pour une droite de l'espace (il n'y a pas de normale unique). On utilise le produit vectoriel.

&#x20;

### Exercice 4 de la série 9

&#x20;

$$\large d : (1, -1, 0) + t(2, 1, 2) \qquad P(4, 3, 5)$$

&#x20;

**a) Le vecteur $$\overrightarrow{AP}$$**

$$\large \overrightarrow{AP} = (4 - 1,\ 3 + 1,\ 5 - 0) = (3, 4, 5)$$

&#x20;

**b) La projection**

$$\large \overrightarrow{AP} \cdot \vec{d} = 6 + 4 + 10 = 20 \qquad \vec{d} \cdot \vec{d} = 4 + 1 + 4 = 9$$

$$\large \overrightarrow{AH} = \frac{20}{9}\,(2, 1, 2)$$

&#x20;

**c) Le point $$H$$**

$$\large H = \left(1 + \frac{40}{9},\ -1 + \frac{20}{9},\ \frac{40}{9}\right) = \left(\frac{49}{9},\ \frac{11}{9},\ \frac{40}{9}\right)$$

&#x20;

**d) Contrôle**

$$\large \overrightarrow{HP} = \frac{1}{9}\,(-13, 16, 5)$$

$$\large \overrightarrow{HP} \cdot \vec{d} = \frac{-26 + 16 + 10}{9} = 0 \ \checkmark$$

&#x20;

**e) Distance et symétrique**

$$\large \operatorname{dist}(P, d) = \lVert\overrightarrow{HP}\rVert = \frac{\sqrt{169 + 256 + 25}}{9} = \frac{\sqrt{450}}{9} = \frac{5\sqrt{2}}{3} \approx 2{,}36$$

Contrôle avec le produit vectoriel :

$$\large \overrightarrow{AP} \times \vec{d} = (3, 4, -5) \qquad \frac{\lVert(3, 4, -5)\rVert}{\lVert\vec{d}\rVert} = \frac{\sqrt{50}}{3} = \frac{5\sqrt{2}}{3} \ \checkmark$$

Symétrique :

$$\large S = 2H - P = \left(\frac{62}{9},\ -\frac{5}{9},\ \frac{35}{9}\right)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Distance entre deux droites gauches

&#x20;

La direction $$\vec{d}_1 \times \vec{d}_2$$ est perpendiculaire aux **deux** droites. La distance est la longueur de la projection de $$\overrightarrow{A_1A_2}$$ sur cette direction : un volume divisé par une aire.

$$\Large \operatorname{dist}(d_1, d_2) = \frac{\left|\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)\right|}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg12c-gauches.png" alt="Perpendiculaire commune à deux droites gauches" width="460"><figcaption><p>Le segment [H₁H₂] est perpendiculaire aux deux droites : c'est le chemin le plus court.</p></figcaption></figure>

&#x20;

{% hint style="danger" %}
Cette formule est réservée aux droites **non parallèles**. Si $$\vec{d}_1 \times \vec{d}_2 = \vec{0}$$, on diviserait par $$0$$ : on utilise alors la distance point-droite.
{% endhint %}

&#x20;

### Exercice 5 de la série 9

&#x20;

#### Première paire

$$\large d_1 : (0, 0, 0) + t(1, 0, 0) \qquad d_2 : (0, 1, 1) + s(0, 1, 0)$$

Le produit mixte vaut $$1$$ (section 02) et $$\lVert(0, 0, 1)\rVert = 1$$ :

$$\large \operatorname{dist}(d_1, d_2) = \frac{1}{1} = 1$$

Pieds de la perpendiculaire commune :

$$\large H_1 = (0, 0, 0) \qquad H_2 = (0, 0, 1) \quad (s = -1)$$

&#x20;

#### Seconde paire

$$\large d_3 : (1, 0, 0) + t(1, 1, 0) \qquad d_4 : (0, 0, 2) + s(1, -1, 0)$$

&#x20;

**a) Gauches ?**

$$\large \vec{d}_3 \times \vec{d}_4 = (0, 0, -2) \qquad \overrightarrow{A_1A_2} = (-1, 0, 2)$$

$$\large [\overrightarrow{A_1A_2}, \vec{d}_3, \vec{d}_4] = (-1, 0, 2) \cdot (0, 0, -2) = -4 \neq 0$$

Les droites sont **gauches**.

&#x20;

**b) Distance**

$$\large \operatorname{dist}(d_3, d_4) = \frac{\lvert -4 \rvert}{\lVert(0, 0, -2)\rVert} = \frac{4}{2} = 2$$

&#x20;

**c) Perpendiculaire commune**

On prend un point général sur chaque droite :

$$\large H_1 = (1 + t,\ t,\ 0) \qquad H_2 = (s,\ -s,\ 2)$$

$$\large \overrightarrow{H_1H_2} = (s - 1 - t,\ -s - t,\ 2)$$

On impose qu'il soit perpendiculaire aux deux directeurs :

$$\large \begin{cases} \overrightarrow{H_1H_2} \cdot (1, 1, 0) = -1 - 2t = 0 \\ \overrightarrow{H_1H_2} \cdot (1, -1, 0) = 2s - 1 = 0 \end{cases} \iff t = -\frac{1}{2}, \quad s = \frac{1}{2}$$

$$\large H_1 = \left(\frac{1}{2},\ -\frac{1}{2},\ 0\right) \qquad H_2 = \left(\frac{1}{2},\ -\frac{1}{2},\ 2\right)$$

&#x20;

**d) Contrôle**

$$\large \lVert\overrightarrow{H_1H_2}\rVert = \lVert(0, 0, 2)\rVert = 2 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Construire un plan

&#x20;

Un plan est fixé par l'une de ces données :

* trois points non alignés $$A$$, $$B$$, $$C$$ ;
* un point et **deux** directions non colinéaires $$\vec{u}$$, $$\vec{v}$$ ;
* un point et une **normale** $$\vec{n}$$.

&#x20;

{% hint style="success" %}
**Les deux passages**

* **Paramétrique → cartésienne** : $$\vec{n} = \vec{u} \times \vec{v}$$, puis $$\vec{n} \cdot \overrightarrow{AM} = 0$$.
* **Cartésienne → paramétrique** : un point (fixer deux coordonnées), puis deux vecteurs orthogonaux à $$\vec{n}$$. Astuce de [10 bis](10b-produit-scalaire-en-pratique.md) : une coordonnée à $$0$$, on échange les deux autres et on change un signe.
{% endhint %}

&#x20;

### Exercice 6 de la série 9

&#x20;

**a) $$\Pi_1$$ par $$A(1, 0, -1)$$, de normale $$\vec{n} = (2, -1, 3)$$**

$$\large 2(x - 1) - y + 3(z + 1) = 0$$

$$\large \Pi_1 : 2x - y + 3z + 1 = 0$$

Deux directions orthogonales à $$\vec{n}$$ :

$$\large (1, 2, 0) \cdot (2, -1, 3) = 0 \qquad (0, 3, 1) \cdot (2, -1, 3) = 0$$

$$\large \Pi_1 : (1, 0, -1) + s(1, 2, 0) + t(0, 3, 1)$$

&#x20;

**b) $$\Pi_2$$ par $$A(1, 0, -1)$$, $$B(1, 2, 1)$$, $$C(0, -3, 2)$$**

$$\large \overrightarrow{AB} = (0, 2, 2) \qquad \overrightarrow{AC} = (-1, -3, 3)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (12, -2, 2) = 2\,(6, -1, 1)$$

$$\large 6(x - 1) - y + (z + 1) = 0$$

$$\large \Pi_2 : 6x - y + z - 5 = 0$$

&#x20;

**c) $$\Pi_3$$ par $$D(0, 1, 2)$$, parallèle à $$\vec{u} = (1, 2, 0)$$ et $$\vec{v} = (2, -1, 1)$$**

$$\large \vec{n} = \vec{u} \times \vec{v} = \begin{pmatrix} 2 \cdot 1 - 0 \cdot (-1) \\ 0 \cdot 2 - 1 \cdot 1 \\ 1 \cdot (-1) - 2 \cdot 2 \end{pmatrix} = \begin{pmatrix} 2 \\ -1 \\ -5 \end{pmatrix}$$

$$\large 2x - (y - 1) - 5(z - 2) = 0$$

$$\large \Pi_3 : 2x - y - 5z + 11 = 0$$

Contrôle avec $$D$$ :

$$\large 0 - 1 - 10 + 11 = 0 \ \checkmark$$

&#x20;

**d) Contrôle des directions** (exemple pour $$\Pi_3$$)

$$\large (1, 2, 0) \cdot (2, -1, -5) = 2 - 2 + 0 = 0 \qquad (2, -1, 1) \cdot (2, -1, -5) = 4 + 1 - 5 = 0$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Changer de représentation et tester l'appartenance

&#x20;

* Avec une équation **cartésienne** : on remplace $$x$$, $$y$$, $$z$$ et on regarde si on obtient $$0$$.
* Avec une représentation **paramétrique** : il faut une **même paire** $$(s, t)$$ pour les trois coordonnées. Il est souvent plus rapide de convertir d'abord en cartésienne.

&#x20;

### Exercice 7 de la série 9

&#x20;

$$\large \Pi_1 : 2x - y + z - 3 = 0 \qquad \Pi_2 : (1, -1, 2) + s(1, 2, 0) + t(0, 1, 2)$$

&#x20;

**a) Paramétrique de $$\Pi_1$$**

Avec $$x = y = 0$$, on trouve $$z = 3$$, donc le point $$(0, 0, 3)$$. Deux directions orthogonales à $$(2, -1, 1)$$ :

$$\large (1, 2, 0) \qquad (0, 1, 1)$$

$$\large \Pi_1 : (0, 0, 3) + s(1, 2, 0) + t(0, 1, 1)$$

&#x20;

**b) Cartésienne de $$\Pi_2$$**

$$\large \vec{n}_2 = (1, 2, 0) \times (0, 1, 2) = (4, -2, 1)$$

$$\large 4(x - 1) - 2(y + 1) + (z - 2) = 0$$

$$\large \Pi_2 : 4x - 2y + z - 8 = 0$$

&#x20;

**c) Appartenance**

| Point | $$\Pi_1 : 2x - y + z - 3$$ | $$\Pi_2 : 4x - 2y + z - 8$$ |
| ----- | -------------------------- | --------------------------- |
| $$P(1, 0, 1)$$ | $$0$$ : **dedans** | $$-3$$ : dehors |
| $$Q(1, -1, 2)$$ | $$2$$ : dehors | $$0$$ : **dedans** |
| $$R(2, -1, -2)$$ | $$0$$ : **dedans** | $$0$$ : **dedans** |

&#x20;

**d) Position des plans**

Les normales $$(2, -1, 1)$$ et $$(4, -2, 1)$$ ne sont pas colinéaires : les plans sont **sécants**.

&#x20;

**e) Direction de l'intersection**

$$\large (2, -1, 1) \times (4, -2, 1) = (1, 2, 0)$$

Comme $$R$$ est dans les deux plans, l'intersection est la droite

$$\large R + t\,(1, 2, 0) = (2, -1, -2) + t(1, 2, 0)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Projeté orthogonal sur un plan

&#x20;

Depuis $$P$$, on descend **le long de la normale** jusqu'au plan :

$$\Large H = P - \lambda\,\vec{n}$$

On trouve $$\lambda$$ en imposant que $$H$$ vérifie l'équation du plan :

$$\Large \lambda = \frac{ax_P + by_P + cz_P + d}{a^2 + b^2 + c^2}$$

$$\Large \operatorname{dist}(P, \Pi) = |\lambda|\,\lVert\vec{n}\rVert = \frac{|ax_P + by_P + cz_P + d|}{\sqrt{a^2 + b^2 + c^2}}$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg12c-projection-plan.png" alt="Projection d'un point sur un plan" width="460"><figcaption><p>H est le pied de la perpendiculaire au plan ; le symétrique S est de l'autre côté, à la même distance.</p></figcaption></figure>

&#x20;

### Exercice 8 de la série 9

&#x20;

$$\large P(2, -1, 4) \qquad \Pi : 2x - y + 2z - 5 = 0$$

&#x20;

**a) La normale**

$$\large \vec{n} = (2, -1, 2) \qquad \lVert\vec{n}\rVert = \sqrt{4 + 1 + 4} = 3$$

&#x20;

**b) Le coefficient $$\lambda$$**

$$\large 2 \cdot 2 - (-1) + 2 \cdot 4 - 5 = 8 \qquad \lambda = \frac{8}{9}$$

&#x20;

**c) Le point $$H$$**

$$\large H = (2, -1, 4) - \frac{8}{9}\,(2, -1, 2) = \left(\frac{2}{9},\ -\frac{1}{9},\ \frac{20}{9}\right)$$

Contrôle :

$$\large \frac{4 + 1 + 40 - 45}{9} = 0 \ \checkmark$$

&#x20;

**d) La distance, de deux façons**

$$\large |\lambda|\,\lVert\vec{n}\rVert = \frac{8}{9} \cdot 3 = \frac{8}{3} \qquad\qquad \frac{|8|}{3} = \frac{8}{3}$$

&#x20;

**e) Le symétrique**

$$\large S = 2H - P = \left(\frac{4}{9} - 2,\ -\frac{2}{9} + 1,\ \frac{40}{9} - 4\right) = \left(-\frac{14}{9},\ \frac{7}{9},\ \frac{4}{9}\right)$$

&#x20;

**f) Le signe**

$$\large 2x_P - y_P + 2z_P - 5 = 8 > 0$$

$$P$$ est du **côté vers lequel pointe** $$\vec{n}$$. Un point de l'autre côté donnerait un nombre négatif.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Position d'une droite par rapport à un plan

&#x20;

On compare la direction $$\vec{d}$$ de la droite à la normale $$\vec{n}$$ du plan.

| Test | Position | Distance |
| ---- | -------- | -------- |
| $$\vec{d} \cdot \vec{n} \neq 0$$ | **sécante** (un point commun) | $$0$$ |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A \in \Pi$$ | **contenue** dans le plan | $$0$$ |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A \notin \Pi$$ | **parallèle** distincte | $$\operatorname{dist}(A, \Pi)$$ |

&#x20;

Angle droite-plan, avec un **sinus** (complément de l'angle avec la normale) :

$$\Large \sin\beta = \frac{|\vec{d} \cdot \vec{n}|}{\lVert\vec{d}\rVert\,\lVert\vec{n}\rVert}$$

&#x20;

### Exercice 9 de la série 9

&#x20;

$$\large \Pi : x + y + z - 2 = 0 \qquad \vec{n} = (1, 1, 1)$$

&#x20;

#### Droite $$d_1 : t\,(1, 1, 1)$$

$$\large \vec{d}_1 \cdot \vec{n} = 3 \neq 0$$

La droite est **sécante**. On injecte $$(t, t, t)$$ dans l'équation :

$$\large 3t - 2 = 0 \iff t = \frac{2}{3} \qquad I = \left(\frac{2}{3},\ \frac{2}{3},\ \frac{2}{3}\right)$$

Angle :

$$\large \sin\beta = \frac{3}{\sqrt{3}\,\sqrt{3}} = 1 \qquad \beta = 90°$$

La droite est **perpendiculaire** au plan : sa direction est la normale.

&#x20;

#### Droite $$d_2 : (1, 1, 0) + s\,(1, -1, 0)$$

$$\large \vec{d}_2 \cdot \vec{n} = 1 - 1 + 0 = 0 \qquad 1 + 1 + 0 - 2 = 0$$

Direction parallèle au plan et point dans le plan : **contenue** dans $$\Pi$$, distance $$0$$.

&#x20;

#### Droite $$d_3 : (0, 0, 3) + u\,(1, -1, 0)$$

$$\large \vec{d}_3 \cdot \vec{n} = 0 \qquad 0 + 0 + 3 - 2 = 1 \neq 0$$

Direction parallèle, point hors du plan : **parallèle** distincte.

$$\large \operatorname{dist}(d_3, \Pi) = \frac{|1|}{\sqrt{3}} = \frac{1}{\sqrt{3}} \approx 0{,}58$$

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Position de deux plans

&#x20;

| Normales | Équations | Position | Distance |
| -------- | --------- | -------- | -------- |
| non colinéaires | | **sécants** selon une droite de direction $$\vec{n}_1 \times \vec{n}_2$$ | $$0$$ |
| colinéaires | l'une est multiple de l'autre | **confondus** | $$0$$ |
| colinéaires | pas multiples | **parallèles distincts** | $$\frac{\lvert d_2 - d_1 \rvert}{\sqrt{a^2 + b^2 + c^2}}$$ |

&#x20;

Angle entre deux plans :

$$\Large \cos\alpha = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\lVert\vec{n}_1\rVert\,\lVert\vec{n}_2\rVert}$$

&#x20;

{% hint style="danger" %}
La formule de distance ne s'applique qu'**après** avoir rendu identiques les coefficients de $$x$$, $$y$$, $$z$$ dans les deux équations, signe compris.
{% endhint %}

&#x20;

### Exercice 10 de la série 9

&#x20;

#### I. $$\ x + y + z = 2 \ $$ et $$\ x - y + z = 0$$

Sécants (section 03). Angle :

$$\large \cos\alpha = \frac{|1 - 1 + 1|}{\sqrt{3}\,\sqrt{3}} = \frac{1}{3} \qquad \alpha \approx 70{,}5°$$

Droite d'intersection, colinéaire à $$\vec{n}_1 \times \vec{n}_2 = (2, 0, -2)$$ :

$$\large (1, 1, 0) + t(-1, 0, 1)$$

&#x20;

#### II. $$\ 2x - y + 2z - 1 = 0 \ $$ et $$\ 4x - 2y + 4z + 6 = 0$$

On divise la seconde équation par $$2$$ :

$$\large 2x - y + 2z + 3 = 0$$

Même normale, constantes différentes : **parallèles distincts**, angle $$0°$$.

$$\large \operatorname{dist} = \frac{|3 - (-1)|}{\sqrt{4 + 1 + 4}} = \frac{4}{3}$$

&#x20;

#### III. $$\ 2x - y + 2z - 1 = 0 \ $$ et $$\ -6x + 3y - 6z + 3 = 0$$

$$\large -6x + 3y - 6z + 3 = -3\,(2x - y + 2z - 1)$$

La seconde équation est un multiple de la première : **confondus**, distance $$0$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Sécantes ou gauches ?

$$\large d_1 : (1, 0, 2) + t(1, 2, -1) \qquad d_2 : (0, 1, 1) + s(2, 1, 0)$$

Déterminer leur position relative.

<details>

<summary>Cliquez pour voir l'indice</summary>

Produit vectoriel des directeurs, puis produit mixte avec $$\overrightarrow{A_1A_2} = (-1, 1, -1)$$.

</details>

<details>

<summary>Solution détaillée</summary>

**Directions**

$$\vec{d}_1 \times \vec{d}_2 = (1, -2, -3) \neq \vec{0}$$

Pas parallèles.

&#x20;

**Coplanarité**

$$(-1, 1, -1) \cdot (1, -2, -3) = -1 - 2 + 3 = 0$$

Coplanaires : **sécantes**.

&#x20;

**Intersection**

$$\begin{cases} 1 + t = 2s \\ 2t = 1 + s \\ 2 - t = 1 \end{cases}$$

La troisième équation donne $$t = 1$$, la deuxième $$s = 1$$, et la première est vérifiée : $$2 = 2$$.

$$I = (2, 2, 1)$$

</details>

&#x20;

### Exercice 2 — Projeté et distance à un plan

Projeter $$P(1, 2, 3)$$ sur $$\Pi : x + 2y - 2z + 6 = 0$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

$$\vec{n} = (1, 2, -2)$$ et $$\lVert\vec{n}\rVert^2 = 9$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$1 + 4 - 6 + 6 = 5 \qquad \lambda = \frac{5}{9}$$

$$H = (1, 2, 3) - \frac{5}{9}\,(1, 2, -2) = \left(\frac{4}{9},\ \frac{8}{9},\ \frac{37}{9}\right)$$

Contrôle :

$$\frac{4 + 16 - 74 + 54}{9} = 0 \ \checkmark$$

Distance :

$$\operatorname{dist}(P, \Pi) = \frac{5}{3}$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* Droite de l'espace : paramétrique, ou deux équations cartésiennes. Une seule équation = un plan.
* Deux droites : $$\vec{d}_1 \times \vec{d}_2$$ pour le parallélisme, puis $$[\overrightarrow{A_1A_2}, \vec{d}_1, \vec{d}_2]$$ : sécantes si $$0$$, gauches sinon.
* Intersection de deux plans : direction $$\vec{n}_1 \times \vec{n}_2$$.
* Point-droite : $$\dfrac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert}$$. Droites gauches : $$\dfrac{\lvert\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)\rvert}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$.
* Projeté sur un plan : $$H = P - \lambda\vec{n}$$, symétrique $$S = 2H - P$$. Le signe de $$ax + by + cz + d$$ indique le côté.
* Droite-plan : $$\vec{d} \cdot \vec{n}$$ décide, angle avec un **sinus**. Plan-plan : normales colinéaires ou non, angle avec un **cosinus**.
{% endhint %}

&#x20;

**Suite** → [13. Coordonnées polaires](13-coordonnees-polaires.md).
