---
description: Corrigés de la série 9 sur les droites et plans de l'espace — écrire une droite, positions de deux droites (dont gauches), intersection de deux plans, projetés et distances, construire un plan, appartenance, positions droite-plan et plan-plan.
icon: cube
cover: https://placehold.co/1600x500/0f172a/facc15?text=Droites+et+plans+de+l%27espace
coverY: 0
---

# 12 ter. Droites et plans de l'espace en pratique

<mark style="color:blue;">**Les exercices de la série 9, corrigés pas à pas. Chaque section commence par un rappel court, puis on calcule.**</mark>

&#x20;

{% hint style="info" %}
**Avant de commencer**

La théorie complète est dans [12. Droites et plans](12-droites-et-plans.md), sections 06 à 09.

* Une droite de l'espace s'écrit en **paramétrique**. Une seule équation cartésienne = un **plan**.
* Dans $$ax + by + cz + d = 0$$, le vecteur $$(a, b, c)$$ est **normal** au plan.
* Produit vectoriel : teste le **parallélisme**. Produit mixte : teste la **coplanarité**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Écrire une droite de l'espace (exercice 1)

&#x20;

**Rappel.** Un point $$A$$ et un directeur $$\vec{d}$$ :

$$\Large \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} x_A \\ y_A \\ z_A \end{pmatrix} + t\begin{pmatrix} d_1 \\ d_2 \\ d_3 \end{pmatrix}$$

On peut aussi éliminer $$t$$ (**écriture symétrique**) : ce sont **deux** équations, donc deux plans.

$$\Large \frac{x - x_A}{d_1} = \frac{y - y_A}{d_2} = \frac{z - z_A}{d_3}$$

&#x20;

### Exercice 1 de la série 9

$$\large d : \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 \\ -2 \\ 3 \end{pmatrix} + t\begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}$$

&#x20;

**a) Point et direction**

$$\large A(1, -2, 3) \qquad \vec{d} = (2, 1, -1)$$

&#x20;

**b) Trois points**

$$\large t = -2 : \ (-3, -4, 5)$$

$$\large t = 0 : \ (1, -2, 3)$$

$$\large t = 3 : \ (7, 1, 0)$$

&#x20;

**c) Appartenance**

Pour $$P(5, 0, 1)$$, la ligne $$x$$ donne $$t$$ :

$$\large 1 + 2t = 5 \quad\Rightarrow\quad t = 2$$

On vérifie $$y$$ et $$z$$ avec ce **même** $$t$$ :

$$\large y = -2 + 2 = 0 \ \checkmark$$

$$\large z = 3 - 2 = 1 \ \checkmark$$

$$P$$ est sur $$d$$.

&#x20;

Pour $$Q(-1, -3, 5)$$ :

$$\large 1 + 2t = -1 \quad\Rightarrow\quad t = -1$$

$$\large y = -2 - 1 = -3 \ \checkmark$$

$$\large z = 3 + 1 = 4 \neq 5$$

$$Q$$ n'est **pas** sur $$d$$.

&#x20;

**d) Paramétriques et symétrique**

$$\large \begin{cases} x = 1 + 2t \\ y = -2 + t \\ z = 3 - t \end{cases}$$

$$\large \frac{x - 1}{2} = \frac{y + 2}{1} = \frac{z - 3}{-1}$$

&#x20;

**e) Parallèle à $$d$$ par $$A'(0, 1, -2)$$** : même directeur.

$$\large d' : (0, 1, -2) + t\,(2, 1, -1)$$

&#x20;

**f) Par $$B(-1, 0, 2)$$ et $$C(3, 2, 0)$$**

$$\large \overrightarrow{BC} = (4, 2, -2) = 2\,(2, 1, -1)$$

$$\large (BC) : (-1, 0, 2) + t\,(2, 1, -1)$$

Même direction que $$d$$ : cette droite est **parallèle** à $$d$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les quatre positions de deux droites (exercice 2)

&#x20;

**Rappel.** Dans l'espace, deux droites peuvent être **confondues**, **parallèles**, **sécantes** ou **gauches** (ni parallèles, ni sécantes, comme deux routes d'un échangeur).

<figure><img src="../../../.gitbook/assets/alg12c-positions-droites.png" alt="Quatre positions relatives de deux droites" width="760"><figcaption><p>Confondues, parallèles, sécantes, gauches.</p></figcaption></figure>

{% hint style="success" %}
**Méthode pour $$d_1 : A_1 + t\,\vec{d}_1$$ et $$d_2 : A_2 + s\,\vec{d}_2$$**

1. $$\vec{d}_1 \times \vec{d}_2 = \vec{0}$$ ? Oui : directions parallèles. $$A_2$$ sur $$d_1$$ : **confondues**, sinon **parallèles**.
2. Non : calculer le produit mixte $$\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)$$. Nul : **sécantes**. Pas nul : **gauches**.
{% endhint %}

&#x20;

#### I. Première paire

$$\large d_1 : (0, 0, 0) + t\,(1, 1, 0) \qquad d_2 : (2, 0, 0) + s\,(-1, 1, 0)$$

&#x20;

**Étape 1 — Directions**

$$\large \vec{d}_1 \times \vec{d}_2 = (0, 0, 2) \neq \vec{0}$$

Pas parallèles.

&#x20;

**Étape 2 — Produit mixte**

$$\large \overrightarrow{A_1A_2} = (2, 0, 0)$$

$$\large (2, 0, 0) \cdot (0, 0, 2) = 0$$

Nul : **sécantes**.

&#x20;

**Étape 3 — Le point d'intersection**

On égale les coordonnées des deux droites :

$$\large \begin{cases} t = 2 - s \\ t = s \\ 0 = 0 \end{cases}$$

$$\large t = s = 1$$

$$\large I = (1, 1, 0)$$

&#x20;

#### II. Deuxième paire

$$\large d_3 : (0, 0, 0) + t\,(1, 2, -1) \qquad d_4 : (1, 0, 2) + s\,(2, 4, -2)$$

&#x20;

**Étape 1 — Directions**

$$\large (2, 4, -2) = 2\,(1, 2, -1)$$

Directions parallèles.

&#x20;

**Étape 2 — $$(1, 0, 2)$$ est-il sur $$d_3$$ ?**

La ligne $$x$$ donne $$t = 1$$. Alors :

$$\large y = 2 \cdot 1 = 2 \neq 0$$

Non : **parallèles**.

&#x20;

#### III. Troisième paire

$$\large d_5 : (0, 0, 0) + t\,(1, 0, 0) \qquad d_6 : (0, 1, 1) + s\,(0, 1, 0)$$

&#x20;

**Étape 1 — Directions**

$$\large \vec{d}_5 \times \vec{d}_6 = (0, 0, 1) \neq \vec{0}$$

&#x20;

**Étape 2 — Produit mixte**

$$\large \overrightarrow{A_1A_2} = (0, 1, 1)$$

$$\large (0, 1, 1) \cdot (0, 0, 1) = 1 \neq 0$$

**Gauches.** Contrôle : la ligne $$z$$ du système donnerait $$0 = 1$$, impossible.

&#x20;

#### IV. Quatrième paire

$$\large d_7 : (1, 2, -1) + t\,(1, -1, 2) \qquad d_8 : (3, 0, 3) + s\,(-2, 2, -4)$$

&#x20;

**Étape 1 — Directions**

$$\large (-2, 2, -4) = -2\,(1, -1, 2)$$

Directions parallèles.

&#x20;

**Étape 2 — $$(3, 0, 3)$$ est-il sur $$d_7$$ ?**

Avec $$t = 2$$ :

$$\large (1 + 2,\ 2 - 2,\ -1 + 4) = (3, 0, 3) \ \checkmark$$

Oui : **confondues**.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Intersection de deux plans (exercice 3)

&#x20;

**Rappel.** La droite commune est perpendiculaire aux deux normaux :

$$\Large \vec{d} = \vec{n}_1 \times \vec{n}_2$$

Pour un point : résoudre le système en prenant une variable comme paramètre.

&#x20;

$$\large \Pi_1 : x + y + z = 2 \qquad \Pi_2 : x - y + z = 0$$

&#x20;

**a) Parallèles ?**

$$\large \vec{n}_1 = (1, 1, 1) \qquad \vec{n}_2 = (1, -1, 1)$$

Pas colinéaires : les plans **se coupent**.

&#x20;

**b) Direction de la droite commune**

$$\large 1 \cdot 1 - 1 \cdot (-1) = 2$$

$$\large 1 \cdot 1 - 1 \cdot 1 = 0$$

$$\large 1 \cdot (-1) - 1 \cdot 1 = -2$$

$$\large \vec{n}_1 \times \vec{n}_2 = (2, 0, -2)$$

&#x20;

**c) Résoudre le système**

On soustrait les deux équations :

$$\large 2y = 2$$

$$\large y = 1$$

On pose $$z = t$$. La deuxième équation devient :

$$\large x - 1 + t = 0$$

$$\large x = 1 - t$$

$$\Large r : (1, 1, 0) + t\,(-1, 0, 1)$$

Le directeur $$(-1, 0, 1)$$ est bien colinéaire à $$(2, 0, -2)$$.

&#x20;

**d) Contrôles**

Le point $$(1, 1, 0)$$ est dans les deux plans :

$$\large 1 + 1 + 0 = 2 \ \checkmark$$

$$\large 1 - 1 + 0 = 0 \ \checkmark$$

&#x20;

**e) Droite par $$A(2, -1, 3)$$, parallèle aux deux plans** : même direction que $$r$$.

$$\large (2, -1, 3) + t\,(1, 0, -1)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Projeté d'un point sur une droite (exercice 4)

&#x20;

**Rappel.** Comme dans le plan :

$$\Large H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad S = 2H - P$$

Distance (pas de formule cartésienne pour une droite de l'espace) :

$$\Large d(P, d) = \frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert}$$

&#x20;

$$\large d : (1, -1, 0) + t\,(2, 1, 2) \qquad P(4, 3, 5)$$

&#x20;

**a) Le vecteur $$\overrightarrow{AP}$$**

$$\large \overrightarrow{AP} = (4 - 1,\ 3 + 1,\ 5 - 0) = (3, 4, 5)$$

&#x20;

**b) La projection**

$$\large \overrightarrow{AP} \cdot \vec{d} = 6 + 4 + 10 = 20$$

$$\large \vec{d} \cdot \vec{d} = 4 + 1 + 4 = 9$$

$$\large \overrightarrow{AH} = \frac{20}{9}\,(2, 1, 2)$$

&#x20;

**c) Le point $$H$$**

$$\large H = \left(1 + \frac{40}{9},\ -1 + \frac{20}{9},\ \frac{40}{9}\right)$$

$$\large H = \left(\frac{49}{9},\ \frac{11}{9},\ \frac{40}{9}\right)$$

&#x20;

**d) Contrôle**

$$\large \overrightarrow{HP} = \frac{1}{9}\,(-13, 16, 5)$$

$$\large \overrightarrow{HP} \cdot \vec{d} = \frac{-26 + 16 + 10}{9} = 0 \ \checkmark$$

&#x20;

**e) Distance**

$$\large \lVert\overrightarrow{HP}\rVert = \frac{\sqrt{169 + 256 + 25}}{9} = \frac{\sqrt{450}}{9}$$

$$\large d(P, d) = \frac{5\sqrt{2}}{3} \approx 2{,}36$$

Contrôle avec le produit vectoriel :

$$\large \overrightarrow{AP} \times \vec{d} = (3, 4, -5)$$

$$\large \frac{\lVert(3, 4, -5)\rVert}{\lVert\vec{d}\rVert} = \frac{\sqrt{50}}{3} = \frac{5\sqrt{2}}{3} \ \checkmark$$

&#x20;

**f) Symétrique**

$$\large S = 2H - P = \left(\frac{98}{9} - 4,\ \frac{22}{9} - 3,\ \frac{80}{9} - 5\right)$$

$$\large S = \left(\frac{62}{9},\ -\frac{5}{9},\ \frac{35}{9}\right)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Distance entre deux droites gauches (exercice 5)

&#x20;

**Rappel.**

$$\Large d(d_1, d_2) = \frac{\lvert\overrightarrow{A_1A_2} \cdot (\vec{d}_1 \times \vec{d}_2)\rvert}{\lVert\vec{d}_1 \times \vec{d}_2\rVert}$$

<figure><img src="../../../.gitbook/assets/alg12c-gauches.png" alt="Perpendiculaire commune à deux droites gauches" width="460"><figcaption><p>Le segment le plus court est perpendiculaire aux deux droites.</p></figcaption></figure>

{% hint style="danger" %}
Seulement pour des droites **non parallèles** (sinon on divise par $$0$$). Pour des droites parallèles : distance d'un point de l'une à l'autre droite.
{% endhint %}

&#x20;

#### Première paire

$$\large d_1 : (0, 0, 0) + t\,(1, 0, 0) \qquad d_2 : (0, 1, 1) + s\,(0, 1, 0)$$

Le produit mixte vaut $$1$$ (section 02) et $$\lVert(0, 0, 1)\rVert = 1$$ :

$$\large d(d_1, d_2) = \frac{1}{1} = 1$$

Les deux points les plus proches :

$$\large H_1 = (0, 0, 0) \qquad H_2 = (0, 0, 1)$$

&#x20;

#### Seconde paire

$$\large d_3 : (1, 0, 0) + t\,(1, 1, 0) \qquad d_4 : (0, 0, 2) + s\,(1, -1, 0)$$

&#x20;

**a) Gauches ?**

$$\large \vec{d}_3 \times \vec{d}_4 = (0, 0, -2)$$

$$\large \overrightarrow{A_1A_2} = (-1, 0, 2)$$

$$\large (-1, 0, 2) \cdot (0, 0, -2) = -4 \neq 0$$

Oui, **gauches**.

&#x20;

**b) Distance**

$$\large d(d_3, d_4) = \frac{\lvert -4\rvert}{\lVert(0, 0, -2)\rVert} = \frac{4}{2} = 2$$

&#x20;

**c) Les deux points les plus proches**

Un point quelconque sur chaque droite :

$$\large H_1 = (1 + t,\ t,\ 0) \qquad H_2 = (s,\ -s,\ 2)$$

$$\large \overrightarrow{H_1H_2} = (s - 1 - t,\ -s - t,\ 2)$$

Il doit être perpendiculaire aux deux directeurs.

Avec $$(1, 1, 0)$$ :

$$\large (s - 1 - t) + (-s - t) = 0$$

$$\large -1 - 2t = 0 \quad\Rightarrow\quad t = -\frac{1}{2}$$

Avec $$(1, -1, 0)$$ :

$$\large (s - 1 - t) - (-s - t) = 0$$

$$\large 2s - 1 = 0 \quad\Rightarrow\quad s = \frac{1}{2}$$

$$\large H_1 = \left(\frac{1}{2},\ -\frac{1}{2},\ 0\right) \qquad H_2 = \left(\frac{1}{2},\ -\frac{1}{2},\ 2\right)$$

&#x20;

**d) Contrôle**

$$\large \lVert\overrightarrow{H_1H_2}\rVert = \lVert(0, 0, 2)\rVert = 2 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Construire un plan (exercice 6)

&#x20;

**Rappel.** Il faut un point et un normal :

$$\Large a(x - x_A) + b(y - y_A) + c(z - z_A) = 0$$

* Trois points : $$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$.
* Deux directions : $$\vec{n} = \vec{u} \times \vec{v}$$.
* Cartésienne vers paramétrique : un point et deux vecteurs perpendiculaires à $$\vec{n}$$ (une coordonnée à $$0$$, on échange les deux autres et on change un signe).

&#x20;

**a) $$\Pi_1$$ par $$A(1, 0, -1)$$, de normal $$\vec{n} = (2, -1, 3)$$**

$$\large 2(x - 1) - (y - 0) + 3(z + 1) = 0$$

$$\large \Pi_1 : 2x - y + 3z + 1 = 0$$

Deux directions perpendiculaires à $$\vec{n}$$ :

$$\large (1, 2, 0) \cdot (2, -1, 3) = 0 \qquad (0, 3, 1) \cdot (2, -1, 3) = 0$$

$$\large \Pi_1 : (1, 0, -1) + s\,(1, 2, 0) + t\,(0, 3, 1)$$

&#x20;

**b) $$\Pi_2$$ par $$A(1, 0, -1)$$, $$B(1, 2, 1)$$, $$C(0, -3, 2)$$**

$$\large \overrightarrow{AB} = (0, 2, 2) \qquad \overrightarrow{AC} = (-1, -3, 3)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (12, -2, 2) = 2\,(6, -1, 1)$$

$$\large 6(x - 1) - y + (z + 1) = 0$$

$$\large \Pi_2 : 6x - y + z - 5 = 0$$

&#x20;

**c) $$\Pi_3$$ par $$D(0, 1, 2)$$, de directions $$\vec{u} = (1, 2, 0)$$ et $$\vec{v} = (2, -1, 1)$$**

$$\large 2 \cdot 1 - 0 \cdot (-1) = 2$$

$$\large 0 \cdot 2 - 1 \cdot 1 = -1$$

$$\large 1 \cdot (-1) - 2 \cdot 2 = -5$$

$$\large \vec{n} = (2, -1, -5)$$

$$\large 2x - (y - 1) - 5(z - 2) = 0$$

$$\large \Pi_3 : 2x - y - 5z + 11 = 0$$

Contrôle avec $$D$$ :

$$\large 0 - 1 - 10 + 11 = 0 \ \checkmark$$

&#x20;

**d) Contrôle des directions de $$\Pi_3$$**

$$\large (1, 2, 0) \cdot (2, -1, -5) = 2 - 2 + 0 = 0 \ \checkmark$$

$$\large (2, -1, 1) \cdot (2, -1, -5) = 4 + 1 - 5 = 0 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Changer d'écriture et tester un point (exercice 7)

&#x20;

**Rappel.** Un point est dans un plan cartésien si, en le remplaçant, on obtient $$0$$. Avec une écriture paramétrique, c'est plus long : on convertit d'abord en cartésienne.

&#x20;

$$\large \Pi_1 : 2x - y + z - 3 = 0 \qquad \Pi_2 : (1, -1, 2) + s\,(1, 2, 0) + t\,(0, 1, 2)$$

&#x20;

**a) Paramétrique de $$\Pi_1$$**

Avec $$x = y = 0$$ :

$$\large z = 3 \quad\Rightarrow\quad \text{point } (0, 0, 3)$$

Deux directions perpendiculaires à $$(2, -1, 1)$$ :

$$\large (1, 2, 0) \qquad (0, 1, 1)$$

$$\large \Pi_1 : (0, 0, 3) + s\,(1, 2, 0) + t\,(0, 1, 1)$$

&#x20;

**b) Cartésienne de $$\Pi_2$$**

$$\large \vec{n}_2 = (1, 2, 0) \times (0, 1, 2) = (4, -2, 1)$$

$$\large 4(x - 1) - 2(y + 1) + (z - 2) = 0$$

$$\large \Pi_2 : 4x - 2y + z - 8 = 0$$

&#x20;

**c) Les points $$P$$, $$Q$$, $$R$$**

| Point | Dans $$\Pi_1$$ ? | Dans $$\Pi_2$$ ? |
| ----- | ---------------- | ---------------- |
| $$P(1, 0, 1)$$ | $$0$$ : **oui** | $$-3$$ : non |
| $$Q(1, -1, 2)$$ | $$2$$ : non | $$0$$ : **oui** |
| $$R(2, -1, -2)$$ | $$0$$ : **oui** | $$0$$ : **oui** |

&#x20;

**d) Position des plans**

Les normaux $$(2, -1, 1)$$ et $$(4, -2, 1)$$ ne sont pas colinéaires : **sécants**.

&#x20;

**e) La droite commune**

$$\large (2, -1, 1) \times (4, -2, 1) = (1, 2, 0)$$

$$R$$ est dans les deux plans, donc :

$$\large (2, -1, -2) + t\,(1, 2, 0)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Projeté d'un point sur un plan (exercice 8)

&#x20;

**Rappel.** On descend le long du normal :

$$\Large H = P - \lambda\,\vec{n} \qquad \lambda = \frac{a\,x_P + b\,y_P + c\,z_P + d}{a^2 + b^2 + c^2}$$

<figure><img src="../../../.gitbook/assets/alg12c-projection-plan.png" alt="Projection d'un point sur un plan" width="460"><figcaption><p>H est le pied de la perpendiculaire ; le symétrique S est de l'autre côté.</p></figcaption></figure>

&#x20;

$$\large P(2, -1, 4) \qquad \Pi : 2x - y + 2z - 5 = 0$$

&#x20;

**a) Le normal**

$$\large \vec{n} = (2, -1, 2) \qquad \lVert\vec{n}\rVert = \sqrt{4 + 1 + 4} = 3$$

&#x20;

**b) Le nombre $$\lambda$$**

On remplace $$P$$ dans l'équation :

$$\large 2 \cdot 2 - (-1) + 2 \cdot 4 - 5 = 8$$

$$\large \lambda = \frac{8}{9}$$

&#x20;

**c) Le point $$H$$**

$$\large H = (2, -1, 4) - \frac{8}{9}\,(2, -1, 2)$$

$$\large H = \left(\frac{2}{9},\ -\frac{1}{9},\ \frac{20}{9}\right)$$

Contrôle :

$$\large \frac{4 + 1 + 40 - 45}{9} = 0 \ \checkmark$$

&#x20;

**d) La distance, de deux façons**

$$\large |\lambda|\,\lVert\vec{n}\rVert = \frac{8}{9} \cdot 3 = \frac{8}{3}$$

$$\large \frac{\lvert 8\rvert}{3} = \frac{8}{3} \ \checkmark$$

&#x20;

**e) Le symétrique**

$$\large S = 2H - P = \left(\frac{4}{9} - 2,\ -\frac{2}{9} + 1,\ \frac{40}{9} - 4\right)$$

$$\large S = \left(-\frac{14}{9},\ \frac{7}{9},\ \frac{4}{9}\right)$$

&#x20;

**f) Le signe**

$$\large 2x_P - y_P + 2z_P - 5 = 8 > 0$$

$$P$$ est du côté vers lequel pointe $$\vec{n}$$. De l'autre côté, on trouverait un nombre négatif.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Une droite et un plan (exercice 9)

&#x20;

**Rappel.**

| Test | Position | Distance |
| ---- | -------- | -------- |
| $$\vec{d} \cdot \vec{n} \neq 0$$ | la droite **traverse** le plan | $$0$$ |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A$$ dans le plan | **dans** le plan | $$0$$ |
| $$\vec{d} \cdot \vec{n} = 0$$ et $$A$$ hors du plan | **parallèle** | $$d(A, \Pi)$$ |

Angle avec un **sinus** :

$$\Large \sin\beta = \frac{\lvert\vec{d} \cdot \vec{n}\rvert}{\lVert\vec{d}\rVert\,\lVert\vec{n}\rVert}$$

&#x20;

$$\large \Pi : x + y + z - 2 = 0 \qquad \vec{n} = (1, 1, 1)$$

&#x20;

#### Droite $$d_1 : t\,(1, 1, 1)$$

$$\large \vec{d}_1 \cdot \vec{n} = 3 \neq 0$$

La droite traverse le plan. On injecte $$(t, t, t)$$ :

$$\large 3t - 2 = 0$$

$$\large t = \frac{2}{3} \qquad I = \left(\frac{2}{3},\ \frac{2}{3},\ \frac{2}{3}\right)$$

Angle :

$$\large \sin\beta = \frac{3}{\sqrt{3}\,\sqrt{3}} = 1$$

$$\large \beta = 90°$$

La droite est **perpendiculaire** au plan.

&#x20;

#### Droite $$d_2 : (1, 1, 0) + s\,(1, -1, 0)$$

$$\large \vec{d}_2 \cdot \vec{n} = 1 - 1 + 0 = 0$$

$$\large 1 + 1 + 0 - 2 = 0$$

Direction parallèle et point dans le plan : **dans** le plan.

&#x20;

#### Droite $$d_3 : (0, 0, 3) + u\,(1, -1, 0)$$

$$\large \vec{d}_3 \cdot \vec{n} = 0$$

$$\large 0 + 0 + 3 - 2 = 1 \neq 0$$

Direction parallèle, point hors du plan : **parallèle**.

$$\large d(d_3, \Pi) = \frac{\lvert 1\rvert}{\sqrt{3}} \approx 0{,}58$$

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Deux plans (exercice 10)

&#x20;

**Rappel.**

| Normaux | Position |
| ------- | -------- |
| pas colinéaires | **sécants**, droite de direction $$\vec{n}_1 \times \vec{n}_2$$ |
| colinéaires, équations multiples | **confondus** |
| colinéaires, équations pas multiples | **parallèles** |

Angle :

$$\Large \cos\alpha = \frac{\lvert\vec{n}_1 \cdot \vec{n}_2\rvert}{\lVert\vec{n}_1\rVert\,\lVert\vec{n}_2\rVert}$$

{% hint style="danger" %}
Pour la distance entre deux plans parallèles, il faut d'abord rendre **identiques** les coefficients de $$x$$, $$y$$, $$z$$, signes compris.
{% endhint %}

&#x20;

#### I. $$x + y + z = 2$$ et $$x - y + z = 0$$

Sécants (section 03). Angle :

$$\large \cos\alpha = \frac{\lvert 1 - 1 + 1\rvert}{\sqrt{3}\,\sqrt{3}} = \frac{1}{3}$$

$$\large \alpha \approx 70{,}5°$$

Droite commune :

$$\large (1, 1, 0) + t\,(-1, 0, 1)$$

&#x20;

#### II. $$2x - y + 2z - 1 = 0$$ et $$4x - 2y + 4z + 6 = 0$$

On divise la seconde par $$2$$ :

$$\large 2x - y + 2z + 3 = 0$$

Même normal, nombres seuls différents : **parallèles**.

$$\large d = \frac{\lvert 3 - (-1)\rvert}{\sqrt{4 + 1 + 4}} = \frac{4}{3}$$

&#x20;

#### III. $$2x - y + 2z - 1 = 0$$ et $$-6x + 3y - 6z + 3 = 0$$

$$\large -6x + 3y - 6z + 3 = -3\,(2x - y + 2z - 1)$$

La seconde est un multiple de la première : **confondus**.

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices d'entraînement

&#x20;

### Exercice 1 — Sécantes ou gauches ?

$$\large d_1 : (1, 0, 2) + t\,(1, 2, -1) \qquad d_2 : (0, 1, 1) + s\,(2, 1, 0)$$

<details>

<summary>Indice</summary>

Produit vectoriel des directeurs, puis produit mixte avec $$\overrightarrow{A_1A_2} = (-1, 1, -1)$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Directions**

$$\large \vec{d}_1 \times \vec{d}_2 = (1, -2, -3) \neq \vec{0}$$

Pas parallèles.

&#x20;

**Étape 2 — Produit mixte**

$$\large (-1, 1, -1) \cdot (1, -2, -3) = -1 - 2 + 3 = 0$$

**Sécantes.**

&#x20;

**Étape 3 — Intersection**

$$\large \begin{cases} 1 + t = 2s \\ 2t = 1 + s \\ 2 - t = 1 \end{cases}$$

La 3e ligne donne :

$$\large t = 1$$

La 2e ligne donne :

$$\large s = 1$$

La 1re ligne est vérifiée :

$$\large 1 + 1 = 2 \ \checkmark$$

$$\large I = (2, 2, 1)$$

</details>

&#x20;

### Exercice 2 — Projeté sur un plan

Projeter $$P(1, 2, 3)$$ sur $$\Pi : x + 2y - 2z + 6 = 0$$, puis donner la distance.

<details>

<summary>Indice</summary>

$$\vec{n} = (1, 2, -2)$$ et $$\lVert\vec{n}\rVert^2 = 9$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — $$\lambda$$**

$$\large 1 + 4 - 6 + 6 = 5$$

$$\large \lambda = \frac{5}{9}$$

&#x20;

**Étape 2 — $$H$$**

$$\large H = (1, 2, 3) - \frac{5}{9}\,(1, 2, -2)$$

$$\large H = \left(\frac{4}{9},\ \frac{8}{9},\ \frac{37}{9}\right)$$

Contrôle :

$$\large \frac{4 + 16 - 74 + 54}{9} = 0 \ \checkmark$$

&#x20;

**Étape 3 — Distance**

$$\large d(P, \Pi) = \frac{\lvert 5\rvert}{3} = \frac{5}{3}$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* Point sur une droite paramétrée : la même valeur de $$t$$ pour $$x$$, $$y$$ et $$z$$.
* Deux droites : $$\vec{d}_1 \times \vec{d}_2$$, puis le produit mixte. Sécantes si nul, gauches sinon.
* Deux plans : direction commune $$\vec{n}_1 \times \vec{n}_2$$.
* Projeté sur une droite : comme dans le plan. Sur un plan : $$H = P - \lambda\,\vec{n}$$.
* Droite-plan : $$\vec{d} \cdot \vec{n}$$ décide, angle avec un **sinus**. Plan-plan : angle avec un **cosinus**.
{% endhint %}

&#x20;

**Suite** → [13. Coordonnées polaires](13-coordonnees-polaires.md).
