---
description: Corrigés de la série 7 sur le produit vectoriel — calcul et contrôles, main droite, normale et aire, parallélisme avec paramètres, déterminant et sens de rotation, produit mixte, distances, moment d'une force, rampe et panneau solaire.
icon: hand-point-up
cover: https://placehold.co/1600x500/0f172a/fb923c?text=Produit+vectoriel+en+pratique
coverY: 0
---

# 11 bis. Produit vectoriel en pratique : orientation, normales et moments

<mark style="color:blue;">**Les exercices de la série 7, corrigés pas à pas. Chaque section commence par un rappel court, puis on calcule.**</mark>

&#x20;

{% hint style="info" %}
**Avant de commencer**

La théorie complète est dans [11. Produit vectoriel et produit mixte](11-produit-vectoriel-et-mixte.md).

* $$\vec{u} \times \vec{v}$$ : un **vecteur** perpendiculaire aux deux, de longueur = aire du parallélogramme.
* Calcul : cacher une ligne, produit en croix des deux autres. Puis **deux contrôles**.
* $$[\vec{u}, \vec{v}, \vec{w}] = (\vec{u} \times \vec{v}) \cdot \vec{w}$$ : un **nombre**, le volume.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le sens : la main droite

&#x20;

**Rappel.** $$\vec{u} \times \vec{v}$$ est perpendiculaire au plan de $$\vec{u}$$ et $$\vec{v}$$. Il reste à savoir **de quel côté** il pointe.

* **Les doigts qui se referment** : les quatre doigts tournent de $$\vec{u}$$ vers $$\vec{v}$$ (par le plus petit angle). Le **pouce** donne $$\vec{u} \times \vec{v}$$.
* **Les trois doigts** : index $$= \vec{u}$$, majeur $$= \vec{v}$$, pouce $$=$$ le résultat. C'est le geste dessiné sur le billet suisse de 200 francs.

&#x20;

**Dessiner un vecteur perpendiculaire à la feuille**

* ⊙ (point dans un cercle) : le vecteur **sort** de la feuille, vers toi.
* ⊗ (croix dans un cercle) : le vecteur **entre** dans la feuille.

Si $$\vec{u}$$ pointe vers la droite et $$\vec{v}$$ vers le haut : $$\vec{u} \times \vec{v}$$ est ⊙ et $$\vec{v} \times \vec{u}$$ est ⊗.

&#x20;

{% hint style="danger" %}
**Ne pas confondre**

* $$\vec{u} \cdot \vec{v} = 0$$ : **perpendiculaires**.
* $$\vec{u} \times \vec{v} = \vec{0}$$ : **parallèles** (colinéaires).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Calculer puis contrôler (exercice 1)

&#x20;

**Rappel.**

$$\Large \vec{u} \times \vec{v} = \begin{pmatrix} u_2v_3 - u_3v_2 \\ u_3v_1 - u_1v_3 \\ u_1v_2 - u_2v_1 \end{pmatrix}$$

Lignes $$(2, 3)$$, puis $$(3, 1)$$, puis $$(1, 2)$$. Toujours « descendante moins montante ».

&#x20;

### Exercice 1 de la série 7

$$\large \vec{u} = (2, -1, -2) \qquad \vec{v} = (-1, 2, 3)$$

&#x20;

**a) Le produit vectoriel**

1re ligne (lignes 2 et 3) :

$$\large (-1) \cdot 3 - (-2) \cdot 2 = -3 + 4 = 1$$

2e ligne (lignes 3 et 1) :

$$\large (-2) \cdot (-1) - 2 \cdot 3 = 2 - 6 = -4$$

3e ligne (lignes 1 et 2) :

$$\large 2 \cdot 2 - (-1) \cdot (-1) = 4 - 1 = 3$$

$$\Large \vec{u} \times \vec{v} = (1, -4, 3)$$

&#x20;

**b) Les contrôles**

$$\large (1, -4, 3) \cdot (2, -1, -2) = 2 + 4 - 6 = 0 \ \checkmark$$

$$\large (1, -4, 3) \cdot (-1, 2, 3) = -1 - 8 + 9 = 0 \ \checkmark$$

&#x20;

**c) $$\vec{v} \times \vec{u}$$ sans recalculer**

On échange, donc on change le signe :

$$\large \vec{v} \times \vec{u} = (-1, 4, -3)$$

&#x20;

**d) $$(2\,\vec{u} - \vec{v}) \times \vec{v}$$**

On développe comme un produit, avec $$\vec{v} \times \vec{v} = \vec{0}$$ :

$$\large (2\,\vec{u} - \vec{v}) \times \vec{v} = 2\,(\vec{u} \times \vec{v}) - \vec{v} \times \vec{v}$$

$$\large = 2\,(1, -4, 3)$$

$$\large = (2, -8, 6)$$

&#x20;

**e) Colinéaires ?**

Non, car $$\vec{u} \times \vec{v} \neq \vec{0}$$.

&#x20;

{% hint style="warning" %}
Les contrôles vérifient seulement la **perpendicularité**. Le vecteur opposé les passerait aussi : une erreur de signe sur les trois lignes à la fois ne se voit pas. Respecte bien l'ordre du calcul.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Normale, angle et aire (exercice 2)

&#x20;

**Rappel.** $$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$ est perpendiculaire au plan $$(ABC)$$. L'aire du triangle vaut $$\frac{\lVert\vec{n}\rVert}{2}$$. L'angle se calcule avec le **produit scalaire**.

&#x20;

### Exercice 2 de la série 7

$$\large A(1, 0, 0) \qquad B(2, 1, 0) \qquad C(0, 2, 1)$$

&#x20;

**a) Les deux vecteurs**

$$\large \overrightarrow{AB} = (1, 1, 0) \qquad \overrightarrow{AC} = (-1, 2, 1)$$

&#x20;

**b) Une normale au plan $$(ABC)$$**

$$\large n_1 = 1 \cdot 1 - 0 \cdot 2 = 1$$

$$\large n_2 = 0 \cdot (-1) - 1 \cdot 1 = -1$$

$$\large n_3 = 1 \cdot 2 - 1 \cdot (-1) = 3$$

$$\large \vec{n} = (1, -1, 3)$$

Contrôles :

$$\large \vec{n} \cdot \overrightarrow{AB} = 1 - 1 + 0 = 0 \ \checkmark$$

$$\large \vec{n} \cdot \overrightarrow{AC} = -1 - 2 + 3 = 0 \ \checkmark$$

&#x20;

**c) L'angle en $$A$$**

$$\large \overrightarrow{AB} \cdot \overrightarrow{AC} = -1 + 2 + 0 = 1$$

$$\large \cos\theta = \frac{1}{\sqrt{2}\,\sqrt{6}} = \frac{1}{\sqrt{12}}$$

$$\large \theta \approx 73{,}2°$$

&#x20;

**d) Les aires**

$$\large \lVert\vec{n}\rVert = \sqrt{1 + 1 + 9} = \sqrt{11}$$

Parallélogramme :

$$\large \mathcal{A} = \sqrt{11}$$

Triangle :

$$\large \mathcal{A}_{ABC} = \frac{\sqrt{11}}{2} \approx 1{,}66$$

&#x20;

**e) Si on échange $$B$$ et $$C$$**

$$\large \overrightarrow{AC} \times \overrightarrow{AB} = -\vec{n}$$

La normale se retourne, mais l'aire ne change pas.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Trouver des paramètres pour être parallèles (exercice 3)

&#x20;

**Rappel.**

$$\Large \vec{a} \parallel \vec{b} \iff \vec{a} \times \vec{b} = \vec{0}$$

Cela donne **trois équations** (une par ligne).

&#x20;

### Exercice 3 de la série 7

$$\large \vec{a} = (3, -r, 1) \qquad \vec{b} = (1, 2, s)$$

&#x20;

**a) Le produit vectoriel**

$$\large n_1 = (-r) \cdot s - 1 \cdot 2 = -rs - 2$$

$$\large n_2 = 1 \cdot 1 - 3 \cdot s = 1 - 3s$$

$$\large n_3 = 3 \cdot 2 - (-r) \cdot 1 = 6 + r$$

&#x20;

**b) Les trois lignes doivent valoir $$0$$**

$$\large 6 + r = 0 \quad\Rightarrow\quad r = -6$$

$$\large 1 - 3s = 0 \quad\Rightarrow\quad s = \frac{1}{3}$$

On vérifie la première ligne :

$$\large -(-6) \cdot \frac{1}{3} - 2 = 2 - 2 = 0 \ \checkmark$$

&#x20;

**c) Autre méthode : $$\vec{a} = \lambda\,\vec{b}$$**

1re ligne :

$$\large 3 = \lambda$$

2e ligne :

$$\large -r = 2\lambda = 6 \quad\Rightarrow\quad r = -6$$

3e ligne :

$$\large 1 = \lambda s \quad\Rightarrow\quad s = \frac{1}{3}$$

Même résultat.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Dans le plan : le déterminant (exercice 4)

&#x20;

**Rappel.** Dans $$\mathbb{R}^2$$, on garde la 3e ligne du produit vectoriel :

$$\Large d = u_1v_2 - u_2v_1$$

| Signe de $$d$$ | Pour aller de $$\vec{u}$$ vers $$\vec{v}$$ |
| -------------- | ------------------------------------------ |
| $$d > 0$$ | on tourne dans le sens **antihoraire** |
| $$d < 0$$ | on tourne dans le sens **horaire** |
| $$d = 0$$ | colinéaires |

$$|d|$$ est l'aire du parallélogramme. Le triangle vaut la moitié.

<figure><img src="../../../.gitbook/assets/alg11b-orientation.png" alt="Signe du déterminant et sens de rotation" width="560"><figcaption><p>De a vers b, sens antihoraire (d = 11) ; de b vers c, sens horaire (d = −22).</p></figcaption></figure>

&#x20;

### Exercice 4 de la série 7

$$\large \vec{a} = (3, 1) \qquad \vec{b} = (1, 4) \qquad \vec{c} = (5, -2)$$

&#x20;

**a) et b) Déterminants et sens**

$$\large \det(\vec{a}, \vec{b}) = 3 \cdot 4 - 1 \cdot 1 = 11$$

$$11 > 0$$ : antihoraire.

$$\large \det(\vec{b}, \vec{c}) = 1 \cdot (-2) - 4 \cdot 5 = -22$$

$$-22 < 0$$ : horaire.

$$\large \det(\vec{c}, \vec{a}) = 5 \cdot 1 - (-2) \cdot 3 = 11$$

$$11 > 0$$ : antihoraire.

&#x20;

**c) Aire du triangle construit sur $$\vec{a}$$ et $$\vec{b}$$**

$$\large \mathcal{A} = \frac{11}{2} = 5{,}5$$

&#x20;

**d) En ajoutant un $$0$$ en 3e ligne**

$$\large (3, 1, 0) \times (1, 4, 0) = (0, 0, 11)$$

La 3e ligne est bien le déterminant.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Produit mixte (exercices 5 et 6)

&#x20;

**Rappel.**

$$\Large [\vec{u}, \vec{v}, \vec{w}] = (\vec{u} \times \vec{v}) \cdot \vec{w}$$

| Produit mixte | Signification |
| ------------- | ------------- |
| $$> 0$$ | triplet **direct** (comme $$x$$, $$y$$, $$z$$) |
| $$< 0$$ | triplet **indirect** |
| $$= 0$$ | **coplanaires** : volume nul, pas une base |

Tourner en rond ne change rien : $$[\vec{u}, \vec{v}, \vec{w}] = [\vec{v}, \vec{w}, \vec{u}]$$. Échanger deux vecteurs change le signe.

&#x20;

### Exercice 5 de la série 7

$$\large \vec{u} = (1, 0, 1) \qquad \vec{v} = (0, 2, 0) \qquad \vec{w} = (1, 1, 0)$$

&#x20;

**a) Produit vectoriel, puis produit mixte**

$$\large \vec{u} \times \vec{v} = (0 \cdot 0 - 1 \cdot 2,\ 1 \cdot 0 - 1 \cdot 0,\ 1 \cdot 2 - 0 \cdot 0)$$

$$\large \vec{u} \times \vec{v} = (-2, 0, 2)$$

$$\large [\vec{u}, \vec{v}, \vec{w}] = (-2, 0, 2) \cdot (1, 1, 0)$$

$$\large [\vec{u}, \vec{v}, \vec{w}] = -2$$

&#x20;

**b) Orientation** : négatif, le triplet est **indirect**.

&#x20;

**c) Sans recalculer**

On échange les deux premiers, le signe change :

$$\large [\vec{v}, \vec{u}, \vec{w}] = +2$$

On tourne en rond, rien ne change :

$$\large [\vec{v}, \vec{w}, \vec{u}] = -2$$

&#x20;

**d) Une base ?** Le produit mixte n'est pas nul : oui, c'est une base de $$\mathbb{R}^3$$.

&#x20;

**e) Volumes**

$$\large V_{\text{boîte}} = |-2| = 2$$

$$\large V_{\text{tétraèdre}} = \frac{2}{6} = \frac{1}{3}$$

&#x20;

### Exercice 6 de la série 7 : quatre points

$$\large A(1, 1, 1) \qquad B(3, 2, 1) \qquad C(0, -1, 1) \qquad D(7, 0, 0)$$

&#x20;

**a) Les trois vecteurs depuis $$A$$**

$$\large \overrightarrow{AB} = (2, 1, 0) \qquad \overrightarrow{AC} = (-1, -2, 0) \qquad \overrightarrow{AD} = (6, -1, -1)$$

&#x20;

**b) Le produit mixte**

Les deux premières lignes de $$\overrightarrow{AB} \times \overrightarrow{AC}$$ valent $$0$$ (à cause des $$0$$ en 3e ligne). La troisième :

$$\large 2 \cdot (-2) - 1 \cdot (-1) = -3$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (0, 0, -3)$$

$$\large [\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}] = (0, 0, -3) \cdot (6, -1, -1)$$

$$\large = 3$$

&#x20;

**c) Coplanaires ?** Non, car $$3 \neq 0$$.

&#x20;

**d) et e) Volumes**

$$\large V_{\text{boîte}} = 3$$

$$\large V_{ABCD} = \frac{3}{6} = \frac{1}{2}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Distances par aire et volume (exercice 7)

&#x20;

**Rappel.** Une distance est une **hauteur** :

$$\large \text{hauteur} = \frac{\text{aire}}{\text{base}} \qquad \text{hauteur} = \frac{\text{volume}}{\text{aire du fond}}$$

&#x20;

### Partie I : distance de $$P$$ à la droite $$(AB)$$

$$\large A(-1, 0, 0) \qquad B(2, 1, -1) \qquad P(3, 3, 1)$$

&#x20;

**Les vecteurs**

$$\large \overrightarrow{AB} = (3, 1, -1) \qquad \overrightarrow{AP} = (4, 3, 1)$$

&#x20;

**Le produit vectoriel**

$$\large 1 \cdot 1 - (-1) \cdot 3 = 4$$

$$\large (-1) \cdot 4 - 3 \cdot 1 = -7$$

$$\large 3 \cdot 3 - 1 \cdot 4 = 5$$

$$\large \overrightarrow{AB} \times \overrightarrow{AP} = (4, -7, 5)$$

&#x20;

**L'angle**

$$\large \overrightarrow{AB} \cdot \overrightarrow{AP} = 12 + 3 - 1 = 14$$

$$\large \cos\theta = \frac{14}{\sqrt{11}\,\sqrt{26}}$$

$$\large \theta \approx 34{,}1°$$

&#x20;

**La distance** (aire divisée par la base)

$$\large d = \frac{\lVert(4, -7, 5)\rVert}{\lVert\overrightarrow{AB}\rVert}$$

$$\large d = \frac{\sqrt{90}}{\sqrt{11}} \approx 2{,}86$$

&#x20;

### Partie II : distance de $$P$$ au plan $$(ABC)$$

$$\large A(1, 0, 0) \qquad B(2, 1, 0) \qquad C(0, 2, 1) \qquad P(1, 0, 2)$$

&#x20;

La normale est celle de l'exercice 2 :

$$\large \vec{n} = (1, -1, 3) \qquad \overrightarrow{AP} = (0, 0, 2)$$

Aire du fond :

$$\large \lVert\vec{n}\rVert = \sqrt{11}$$

Volume :

$$\large |\vec{n} \cdot \overrightarrow{AP}| = |0 + 0 + 6| = 6$$

Distance :

$$\large d = \frac{6}{\sqrt{11}} \approx 1{,}81$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications

&#x20;

### Exercice 8 : tourner un écrou avec une clé

Le **moment** d'une force mesure son efficacité pour faire tourner :

$$\Large \vec{M} = \overrightarrow{OA} \times \vec{F}$$

Ici, l'endroit où on pousse ($$A$$) compte.

<figure><img src="../../../.gitbook/assets/alg11b-cle.png" alt="Moment d'une force sur une clé" width="480"><figcaption><p>Vue de dessus : le moment sort de la feuille (⊙), l'écrou tourne dans le sens antihoraire.</p></figcaption></figure>

$$\large \overrightarrow{OA} = (0{,}20\ ;\ 0\ ;\ 0) \text{ m} \qquad \vec{F} = (0\ ;\ 30\ ;\ 0) \text{ N}$$

&#x20;

**a) Le moment**

Seule la 3e ligne n'est pas nulle :

$$\large 0{,}2 \cdot 30 - 0 \cdot 0 = 6$$

$$\large \vec{M} = (0, 0, 6)$$

$$\large \lVert\vec{M}\rVert = 6 \text{ N·m}$$

&#x20;

**b) Le sens**

$$\vec{M}$$ pointe vers le haut ($$+z$$). Vu d'en haut, l'écrou tourne dans le sens **antihoraire**.

&#x20;

**c) En poussant au milieu de la clé**

$$\large \overrightarrow{OA'} = (0{,}10\ ;\ 0\ ;\ 0)$$

$$\large \vec{M}' = (0, 0, 3)$$

Deux fois moins efficace : une clé longue aide.

&#x20;

**d) En poussant le long du manche**

$$\vec{F} = (30, 0, 0)$$ est parallèle à $$\overrightarrow{OA}$$ :

$$\large \vec{M} = \vec{0}$$

L'écrou ne tourne pas.

&#x20;

### Exercice 9 : une rampe est-elle trop inclinée ?

$$\large A(0, 0, 0) \qquad B(0, 2, 0) \qquad C(4, 0, 1)$$

L'inclinaison est l'angle entre la normale de la rampe (vers le haut) et la verticale $$\vec{k} = (0, 0, 1)$$. La limite est $$18°$$.

&#x20;

**a) Le produit vectoriel**

$$\large \overrightarrow{AB} = (0, 2, 0) \qquad \overrightarrow{AC} = (4, 0, 1)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (2 \cdot 1 - 0,\ 0 - 0,\ 0 - 2 \cdot 4)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (2, 0, -8)$$

&#x20;

**b) Une normale vers le haut**

La 3e ligne est négative : on prend l'opposé, puis on divise par $$2$$.

$$\large \vec{n} = (-1, 0, 4)$$

&#x20;

**c) L'inclinaison**

$$\large \cos\alpha = \frac{\vec{n} \cdot \vec{k}}{\lVert\vec{n}\rVert} = \frac{4}{\sqrt{17}}$$

$$\large \alpha \approx 14{,}0°$$

$$14{,}0° < 18°$$ : la limite est **respectée**.

&#x20;

**d) La surface**

$$\overrightarrow{AB} \cdot \overrightarrow{AC} = 0$$ : c'est un rectangle.

$$\large \mathcal{A} = \lVert(2, 0, -8)\rVert = \sqrt{68} \approx 8{,}25 \text{ m}^2$$

&#x20;

**e) Avec $$C'(4, 0, 2)$$**

$$\large \overrightarrow{AB} \times \overrightarrow{AC'} = (4, 0, -8)$$

$$\large \vec{n}' = (-1, 0, 2)$$

$$\large \cos\alpha' = \frac{2}{\sqrt{5}}$$

$$\large \alpha' \approx 26{,}6°$$

$$26{,}6° > 18°$$ : la rampe est **trop inclinée**.

&#x20;

### Exercice 10 : orienter un panneau solaire

$$\large \vec{u} = (2, 0, 0) \qquad \vec{v} = (0, 1, 1) \qquad \vec{s} = (0, -1, 2)$$

Plus l'angle $$\beta$$ entre le soleil $$\vec{s}$$ et la normale est petit, mieux le panneau reçoit la lumière.

&#x20;

**a) Surface**

$$\vec{u} \cdot \vec{v} = 0$$ : c'est un rectangle.

$$\large \mathcal{A} = 2 \cdot \sqrt{2} \approx 2{,}83 \text{ m}^2$$

&#x20;

**b) La normale**

$$\large \vec{n} = \vec{u} \times \vec{v} = (0 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 2 \cdot 1,\ 2 \cdot 1 - 0 \cdot 0)$$

$$\large \vec{n} = (0, -2, 2)$$

Sa 3e ligne est positive : elle pointe vers le haut.

&#x20;

**c) Panneau incliné**

$$\large \vec{n} \cdot \vec{s} = 0 + 2 + 4 = 6$$

$$\large \cos\beta_1 = \frac{6}{2\sqrt{2}\,\sqrt{5}} = \frac{3}{\sqrt{10}}$$

$$\large \beta_1 \approx 18{,}4°$$

&#x20;

**d) Panneau à plat** (normale $$\vec{k}$$)

$$\large \cos\beta_2 = \frac{2}{\sqrt{5}}$$

$$\large \beta_2 \approx 26{,}6°$$

&#x20;

**e) Conclusion** : $$\beta_1 < \beta_2$$, le panneau **incliné** est mieux orienté.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices d'entraînement

&#x20;

### Exercice 1 — Calcul, contrôle et aire

$$A(0, 1, 2)$$, $$B(2, 1, 0)$$, $$C(1, 3, 1)$$. Calculer une normale au plan $$(ABC)$$, la contrôler, puis l'aire du triangle.

<details>

<summary>Indice</summary>

$$\overrightarrow{AB} = (2, 0, -2)$$ et $$\overrightarrow{AC} = (1, 2, -1)$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Produit vectoriel**

$$\large 0 \cdot (-1) - (-2) \cdot 2 = 4$$

$$\large (-2) \cdot 1 - 2 \cdot (-1) = 0$$

$$\large 2 \cdot 2 - 0 \cdot 1 = 4$$

$$\large \vec{n} = (4, 0, 4)$$

&#x20;

**Étape 2 — Contrôles**

$$\large (4, 0, 4) \cdot (2, 0, -2) = 8 - 8 = 0 \ \checkmark$$

$$\large (4, 0, 4) \cdot (1, 2, -1) = 4 - 4 = 0 \ \checkmark$$

&#x20;

**Étape 3 — Aire**

$$\large \mathcal{A} = \frac{1}{2}\sqrt{16 + 16}$$

$$\large \mathcal{A} = \frac{4\sqrt{2}}{2} = 2\sqrt{2}$$

</details>

&#x20;

### Exercice 2 — Coplanaires avec un paramètre

Pour quelle valeur de $$m$$ les vecteurs $$\vec{u} = (1, 2, 0)$$, $$\vec{v} = (0, 1, 1)$$ et $$\vec{w} = (2, m, 1)$$ sont-ils coplanaires ?

<details>

<summary>Indice</summary>

Coplanaires $$\iff$$ produit mixte nul. Commence par $$\vec{u} \times \vec{v}$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Produit vectoriel**

$$\large \vec{u} \times \vec{v} = (2 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 1 \cdot 1,\ 1 \cdot 1 - 2 \cdot 0)$$

$$\large \vec{u} \times \vec{v} = (2, -1, 1)$$

&#x20;

**Étape 2 — Produit mixte nul**

$$\large (2, -1, 1) \cdot (2, m, 1) = 0$$

$$\large 4 - m + 1 = 0$$

$$\large m = 5$$

&#x20;

Contrôle :

$$\large \vec{w} = (2, 5, 1) = 2\,\vec{u} + \vec{v} \ \checkmark$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* Calcul : lignes $$(2, 3)$$, $$(3, 1)$$, $$(1, 2)$$, puis deux contrôles par produit scalaire.
* $$\vec{v} \times \vec{u} = -\,\vec{u} \times \vec{v}$$. Parallèles $$\iff \vec{u} \times \vec{v} = \vec{0}$$ (trois équations).
* Plan : $$d = u_1v_2 - u_2v_1$$. Son signe donne le sens de rotation, $$|d|$$ l'aire.
* Produit mixte : $$> 0$$ direct, $$< 0$$ indirect, $$= 0$$ coplanaires.
* Distance = aire / base, ou volume / aire du fond.
* Moment $$\vec{M} = \overrightarrow{OA} \times \vec{F}$$. Inclinaison = angle entre deux normales.
{% endhint %}

&#x20;

**Suite** → [12. Droites et plans](12-droites-et-plans.md), puis [12 bis](12b-droites-du-plan-en-pratique.md) et [12 ter](12c-droites-et-plans-de-l-espace.md).
