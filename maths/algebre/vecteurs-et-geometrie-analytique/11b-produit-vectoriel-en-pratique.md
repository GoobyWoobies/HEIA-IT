---
description: Le produit vectoriel en pratique — direction, sens et norme, règle de la main droite, règle de Sarrus et contrôles, parallélisme avec paramètres, déterminant et orientation dans le plan, produit mixte et orientation d'un triplet, moment d'une force, inclinaison d'une rampe et panneau solaire.
icon: hand-point-up
cover: https://placehold.co/1600x500/0f172a/fb923c?text=Produit+vectoriel+en+pratique
coverY: 0
---

# 11 bis. Produit vectoriel en pratique : orientation, normales et moments

<mark style="color:blue;">**Les outils de la série 7 : calculer un produit vectoriel sans se tromper, savoir dans quel sens il pointe, et s'en servir pour des normales, des aires, des volumes et des rotations.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* $$\vec{u} \times \vec{v}$$ est un **vecteur** perpendiculaire à $$\vec{u}$$ et à $$\vec{v}$$, de sens donné par la **main droite** et de norme égale à l'**aire du parallélogramme**.
* On le calcule avec la **règle de Sarrus**, puis on fait **toujours** deux contrôles : $$(\vec{u} \times \vec{v}) \cdot \vec{u} = 0$$ et $$(\vec{u} \times \vec{v}) \cdot \vec{v} = 0$$.
* **Échanger** les facteurs change le signe : $$\vec{v} \times \vec{u} = -\vec{u} \times \vec{v}$$.
* Dans le plan, le **déterminant** $$u_1v_2 - u_2v_1$$ donne l'aire et le **sens de rotation** (> 0 antihoraire, < 0 horaire).
* Le **produit mixte** $$[\vec{u}, \vec{v}, \vec{w}]$$ est un volume **orienté** : son signe dit si le triplet est direct ou indirect, et 0 veut dire coplanaire.

Prérequis : [11. Produit vectoriel et produit mixte](11-produit-vectoriel-et-mixte.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Un vecteur décrit par trois informations

&#x20;

Comme tout vecteur, $$\vec{n} = \vec{u} \times \vec{v}$$ (pour $$\vec{u}$$, $$\vec{v}$$ non colinéaires) se décrit par :

| Information | Valeur |
| ----------- | ------ |
| **Direction** | perpendiculaire au plan qui contient $$\vec{u}$$ et $$\vec{v}$$ |
| **Sens** | règle de la main droite : $$(\vec{u}, \vec{v}, \vec{n})$$ est **direct** |
| **Norme** | $$\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\sin\theta$$ = aire du parallélogramme construit sur $$\vec{u}$$ et $$\vec{v}$$ |

Si $$\vec{u}$$ et $$\vec{v}$$ sont colinéaires (ou si l'un est nul), le parallélogramme est aplati : $$\vec{u} \times \vec{v} = \vec{0}$$.

&#x20;

### La règle de la main droite, deux façons

&#x20;

* **Les doigts qui se referment** : les quatre doigts tournent de $$\vec{u}$$ vers $$\vec{v}$$ par le plus petit angle ; le **pouce** indique $$\vec{u} \times \vec{v}$$.
* **Les trois doigts** : l'index suit $$\vec{u}$$, le majeur suit $$\vec{v}$$, le pouce donne le résultat. Le billet suisse de 200 francs montre ce geste pour les trois axes x, y, z.

&#x20;

### Dessiner un vecteur perpendiculaire à la feuille

&#x20;

* **⊙** (un point dans un cercle) : le vecteur **sort** de la feuille, vers toi. Tu vois la pointe de la flèche.
* **⊗** (une croix dans un cercle) : le vecteur **entre** dans la feuille. Tu vois l'empennage.

Si $$\vec{u}$$ pointe vers la droite et $$\vec{v}$$ vers le haut, $$\vec{u} \times \vec{v}$$ est ⊙ et $$\vec{v} \times \vec{u}$$ est ⊗.

&#x20;

{% hint style="danger" %}
**Ne pas confondre** (pour deux vecteurs non nuls) :

* $$\vec{u} \cdot \vec{v} = 0$$ : $$\cos\theta = 0$$, les vecteurs sont **perpendiculaires** ;
* $$\vec{u} \times \vec{v} = \vec{0}$$ : $$\sin\theta = 0$$, les vecteurs sont **colinéaires**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Calculer avec Sarrus, puis contrôler

&#x20;

Dans une base orthonormée directe, les vecteurs de base suivent l'ordre cyclique

$$\Large \vec{e}_1 \times \vec{e}_2 = \vec{e}_3 \qquad \vec{e}_2 \times \vec{e}_3 = \vec{e}_1 \qquad \vec{e}_3 \times \vec{e}_1 = \vec{e}_2$$

et on en déduit, en développant :

$$\Large \vec{u} \times \vec{v} = \begin{pmatrix} u_2v_3 - u_3v_2 \\ u_3v_1 - u_1v_3 \\ u_1v_2 - u_2v_1 \end{pmatrix}$$

&#x20;

{% hint style="success" %}
**La règle de Sarrus en pratique**

On écrit $$\vec{u}$$ et $$\vec{v}$$ en colonnes, et on calcule chaque composante par un « produit en croix » sur les **deux autres lignes**, dans l'ordre cyclique :

* 1re composante : lignes **2 et 3** → $$u_2v_3 - u_3v_2$$ ;
* 2e composante : lignes **3 et 1** → $$u_3v_1 - u_1v_3$$ ;
* 3e composante : lignes **1 et 2** → $$u_1v_2 - u_2v_1$$.

Toujours « descendante moins montante ». Puis **deux produits scalaires de contrôle**, qui doivent valoir 0.
{% endhint %}

&#x20;

### Exercice 1 de la série 7

&#x20;

$$\vec{u} = (2, -1, -2)$$ et $$\vec{v} = (-1, 2, 3)$$.

**a)** Composante par composante :

$$\large \vec{u} \times \vec{v} = \begin{pmatrix} (-1)(3) - (-2)(2) \\ (-2)(-1) - (2)(3) \\ (2)(2) - (-1)(-1) \end{pmatrix} = \begin{pmatrix} -3 + 4 \\ 2 - 6 \\ 4 - 1 \end{pmatrix} = \color{#2F9E44}\begin{pmatrix} 1 \\ -4 \\ 3 \end{pmatrix}$$

**b) Contrôles** : $$(1, -4, 3) \cdot \vec{u} = 2 + 4 - 6 = 0$$ et $$(1, -4, 3) \cdot \vec{v} = -1 - 8 + 9 = 0$$.

**c)** Sans recalculer : $$\vec{v} \times \vec{u} = -(\vec{u} \times \vec{v}) = (-1, 4, -3)$$.

**d) Bilinéarité** : on développe comme un produit, en sachant que $$\vec{v} \times \vec{v} = \vec{0}$$ :

$$\large (2\vec{u} - \vec{v}) \times \vec{v} = 2(\vec{u} \times \vec{v}) - \vec{v} \times \vec{v} = 2(1, -4, 3) = \color{#2F9E44}(2, -8, 6)$$

**e)** $$\vec{u} \times \vec{v} \neq \vec{0}$$ : les vecteurs **ne sont pas colinéaires**.

{% hint style="warning" %}
Les deux contrôles prouvent seulement que le résultat est **perpendiculaire**. Le vecteur opposé passerait aussi les contrôles : une erreur de signe sur les trois composantes ne serait pas détectée. Pour le sens, on se fie à l'ordre du calcul et à la main droite.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Normale, angle et aire d'un triangle

&#x20;

### Exercice 2 de la série 7

&#x20;

A(1, 0, 0), B(2, 1, 0), C(0, 2, 1).

**a)** $$\overrightarrow{AB} = (1, 1, 0)$$ et $$\overrightarrow{AC} = (-1, 2, 1)$$.

**b)** Une normale au plan (ABC) :

$$\large \vec{n} = \overrightarrow{AB} \times \overrightarrow{AC} = \begin{pmatrix} 1 \cdot 1 - 0 \cdot 2 \\ 0 \cdot (-1) - 1 \cdot 1 \\ 1 \cdot 2 - 1 \cdot (-1) \end{pmatrix} = \color{#2F9E44}\begin{pmatrix} 1 \\ -1 \\ 3 \end{pmatrix}$$

Contrôles : $$\vec{n} \cdot \overrightarrow{AB} = 1 - 1 = 0$$ et $$\vec{n} \cdot \overrightarrow{AC} = -1 - 2 + 3 = 0$$.

**c)** L'angle se calcule avec le **produit scalaire** : $$\overrightarrow{AB} \cdot \overrightarrow{AC} = -1 + 2 = 1$$, $$\cos\theta = \frac{1}{\sqrt{2}\sqrt{6}} = \frac{1}{\sqrt{12}}$$, $$\theta \approx 73{,}2°$$.

**d)** $$\lVert\vec{n}\rVert = \sqrt{1 + 1 + 9} = \sqrt{11}$$ : aire du parallélogramme $$\sqrt{11}$$, aire du triangle $$\frac{\sqrt{11}}{2} \approx 1{,}66$$.

**e)** Échanger B et C, c'est calculer $$\overrightarrow{AC} \times \overrightarrow{AB} = -\vec{n}$$ : la normale se **retourne**, mais sa norme, donc l'aire, ne change pas.

&#x20;

{% hint style="info" %}
**Contrôle croisé** : $$\lVert\vec{n}\rVert = \lVert\overrightarrow{AB}\rVert\lVert\overrightarrow{AC}\rVert\sin\theta$$ donne $$\sin\theta = \frac{\sqrt{11}}{\sqrt{12}}$$. Et on a bien $$\sin^2\theta + \cos^2\theta = \frac{11}{12} + \frac{1}{12} = 1$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Le parallélisme, une équation vectorielle

&#x20;

$$\Large \vec{a} \parallel \vec{b} \iff \vec{a} \times \vec{b} = \vec{0}$$

Géométriquement : des vecteurs parallèles construisent un parallélogramme **aplati**, d'aire nulle. Le produit vectoriel nul donne **trois** équations, qu'on peut résoudre pour trouver des paramètres.

&#x20;

### Exercice 3 de la série 7

&#x20;

$$\vec{a} = (3, -r, 1)$$ et $$\vec{b} = (1, 2, s)$$.

**a)**

$$\large \vec{a} \times \vec{b} = \begin{pmatrix} (-r)s - 1 \cdot 2 \\ 1 \cdot 1 - 3s \\ 3 \cdot 2 - (-r) \cdot 1 \end{pmatrix} = \begin{pmatrix} -rs - 2 \\ 1 - 3s \\ 6 + r \end{pmatrix}$$

**b)** Les trois composantes doivent être nulles : la 3e donne $$r = -6$$, la 2e $$s = \frac{1}{3}$$. On **vérifie** la 1re : $$-(-6)\cdot\frac{1}{3} - 2 = 2 - 2 = 0$$. Donc <mark style="color:green;">r = −6 et s = 1/3</mark>.

**c) Autre méthode** : $$\vec{a} = \lambda\vec{b}$$. La 1re coordonnée donne $$\lambda = 3$$, puis $$-r = 2 \cdot 3$$, soit $$r = -6$$, et $$1 = 3s$$, soit $$s = \frac{1}{3}$$. Même résultat.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Dans le plan : le déterminant et le sens de rotation

&#x20;

Dans ℝ², on ajoute une 3e coordonnée nulle pour utiliser le produit vectoriel :

$$\Large (u_1, u_2, 0) \times (v_1, v_2, 0) = (0, 0, d) \qquad d = u_1v_2 - u_2v_1$$

Le nombre d est le **déterminant** des deux vecteurs.

&#x20;

| Signe de d | Rotation la plus courte de $$\vec{u}$$ vers $$\vec{v}$$ |
| ---------- | ---------------------------------------------- |
| d > 0 | **antihoraire** (sens inverse des aiguilles) |
| d < 0 | **horaire** |
| d = 0 | vecteurs colinéaires |

Et $$|d|$$ est l'aire du parallélogramme : l'aire du triangle vaut $$\frac{|d|}{2}$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg11b-orientation.png" alt="Signe du déterminant et sens de rotation" width="560"><figcaption><p>De a vers b, on tourne dans le sens antihoraire (d = 11) ; de b vers c, dans le sens horaire (d = −22).</p></figcaption></figure>

&#x20;

### Exercice 4 de la série 7

&#x20;

$$\vec{a} = (3, 1)$$, $$\vec{b} = (1, 4)$$, $$\vec{c} = (5, -2)$$.

| Paire | Calcul | d | Rotation |
| ----- | ------ | - | -------- |
| $$(\vec{a}, \vec{b})$$ | 3 · 4 − 1 · 1 | 11 | antihoraire |
| $$(\vec{b}, \vec{c})$$ | 1 · (−2) − 4 · 5 | −22 | horaire |
| $$(\vec{c}, \vec{a})$$ | 5 · 1 − (−2) · 3 | 11 | antihoraire |

**c)** Aire du triangle construit sur $$\vec{a}$$ et $$\vec{b}$$ : $$\frac{11}{2} = 5{,}5$$.

**d)** $$(3, 1, 0) \times (1, 4, 0) = (1 \cdot 0 - 0 \cdot 4,\ 0 \cdot 1 - 3 \cdot 0,\ 3 \cdot 4 - 1 \cdot 1) = (0, 0, 11)$$ : la 3e composante est bien le déterminant.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Produit mixte : volume orienté et coplanarité

&#x20;

$$\Large [\vec{u}, \vec{v}, \vec{w}] = (\vec{u} \times \vec{v}) \cdot \vec{w}$$

**Pourquoi un volume ?** $$\vec{n} = \vec{u} \times \vec{v}$$ a pour norme l'aire de la base. La hauteur du parallélépipède est la longueur de la projection de $$\vec{w}$$ sur $$\vec{n}$$, soit $$\frac{|\vec{w} \cdot \vec{n}|}{\lVert\vec{n}\rVert}$$. Aire × hauteur $$= |\vec{w} \cdot \vec{n}|$$.

&#x20;

| Produit mixte | Signification |
| ------------- | ------------- |
| > 0 | $$\vec{w}$$ est du même côté que $$\vec{n}$$ : triplet **direct** |
| < 0 | $$\vec{w}$$ est du côté opposé : triplet **indirect** |
| = 0 | $$\vec{w}$$ est dans le plan de $$\vec{u}$$, $$\vec{v}$$ : **coplanaires**, volume nul, pas une base |

&#x20;

**Règles de permutation** : une permutation **circulaire** ne change rien, $$[\vec{u}, \vec{v}, \vec{w}] = [\vec{v}, \vec{w}, \vec{u}] = [\vec{w}, \vec{u}, \vec{v}]$$ ; **échanger deux** vecteurs change le signe.

&#x20;

### Exercice 5 de la série 7

&#x20;

$$\vec{u} = (1, 0, 1)$$, $$\vec{v} = (0, 2, 0)$$, $$\vec{w} = (1, 1, 0)$$.

**a)** $$\vec{u} \times \vec{v} = (0 \cdot 0 - 1 \cdot 2,\ 1 \cdot 0 - 1 \cdot 0,\ 1 \cdot 2 - 0 \cdot 0) = (-2, 0, 2)$$, puis $$[\vec{u}, \vec{v}, \vec{w}] = -2 + 0 + 0 = \color{#2F9E44}-2$$.

**b)** Négatif : triplet **indirect**.

**c)** $$[\vec{v}, \vec{u}, \vec{w}]$$ échange les deux premiers : $$+2$$. $$[\vec{v}, \vec{w}, \vec{u}]$$ est une permutation circulaire de $$[\vec{u}, \vec{v}, \vec{w}]$$ : $$-2$$.

**d)** Produit mixte non nul : pas coplanaires, donc ils forment une **base** de ℝ³ (indirecte).

**e)** Parallélépipède : $$|-2| = 2$$. Tétraèdre : $$\frac{2}{6} = \frac{1}{3}$$.

&#x20;

### Exercice 6 de la série 7 : quatre points

&#x20;

A(1, 1, 1), B(3, 2, 1), C(0, −1, 1), D(7, 0, 0).

$$\large \overrightarrow{AB} = (2, 1, 0) \qquad \overrightarrow{AC} = (-1, -2, 0) \qquad \overrightarrow{AD} = (6, -1, -1)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (0, 0, -4 + 1) = (0, 0, -3) \qquad [\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}] = 0 + 0 + 3 = \color{#2F9E44}3$$

Non nul : A, B, C, D **ne sont pas coplanaires**. Parallélépipède : 3 ; tétraèdre ABCD : $$\frac{3}{6} = \frac{1}{2}$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Distances par aire et volume (exercice 7)

&#x20;

L'idée : une distance est une **hauteur**, qu'on isole dans « aire = base × hauteur » ou « volume = aire de base × hauteur ».

&#x20;

**Partie I : distance de P à la droite (AB).** A(−1, 0, 0), B(2, 1, −1), P(3, 3, 1).

$$\large \overrightarrow{AB} = (3, 1, -1) \qquad \overrightarrow{AP} = (4, 3, 1) \qquad \overrightarrow{AB} \times \overrightarrow{AP} = (1 + 3,\ -4 - 3,\ 9 - 4) = (4, -7, 5)$$

* Angle : $$\overrightarrow{AB} \cdot \overrightarrow{AP} = 12 + 3 - 1 = 14$$, $$\cos\theta = \frac{14}{\sqrt{11}\sqrt{26}}$$, $$\theta \approx 34{,}1°$$.
* Distance (aire du parallélogramme divisée par la base) :

$$\large \operatorname{dist}(P, (AB)) = \frac{\lVert(4, -7, 5)\rVert}{\lVert\overrightarrow{AB}\rVert} = \frac{\sqrt{90}}{\sqrt{11}} \approx \color{#2F9E44}2{,}86$$

&#x20;

**Partie II : distance de P au plan (ABC).** A(1, 0, 0), B(2, 1, 0), C(0, 2, 1), P(1, 0, 2). La normale est celle de la section 03, $$\vec{n} = (1, -1, 3)$$, et $$\overrightarrow{AP} = (0, 0, 2)$$.

* Aire de la base : $$\sqrt{11}$$.
* Volume : $$|\vec{n} \cdot \overrightarrow{AP}| = |6| = 6$$.
* Distance : $$\frac{6}{\sqrt{11}} \approx \color{#2F9E44}1{,}81$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications

&#x20;

### Exercice 8 : tourner un écrou avec une clé

&#x20;

Le **moment** d'une force par rapport à O est $$\vec{M} = \overrightarrow{OA} \times \vec{F}$$ : c'est l'exemple type d'un **vecteur lié**, car le point d'application A compte. Sa norme (en N·m) mesure l'efficacité pour faire tourner.

<figure><img src="../../../.gitbook/assets/alg11b-cle.png" alt="Moment d'une force sur une clé" width="480"><figcaption><p>Vue de dessus : le moment sort de la feuille (⊙), l'écrou tourne dans le sens antihoraire.</p></figcaption></figure>

$$\overrightarrow{OA} = (0{,}20;\ 0;\ 0)$$ m et $$\vec{F} = (0;\ 30;\ 0)$$ N.

**a)** $$\vec{M} = (0 \cdot 0 - 0 \cdot 30,\ 0 \cdot 0 - 0{,}2 \cdot 0,\ 0{,}2 \cdot 30 - 0 \cdot 0) = (0, 0, 6)$$, donc $$\lVert\vec{M}\rVert = \color{#2F9E44}6 \text{ N·m}$$.

**b)** $$\vec{M}$$ pointe vers +z, donc vers l'observateur placé au-dessus : vu d'en haut, l'écrou tourne dans le sens **antihoraire** (main droite : les doigts tournent de x vers y, le pouce monte).

**c)** Au milieu de la clé, $$\overrightarrow{OA'} = (0{,}10;\ 0;\ 0)$$ et $$\vec{M}' = (0, 0, 3)$$ : **deux fois moins efficace**. C'est pourquoi une clé longue aide.

**d)** Pousser le long du manche, $$\vec{F} = (30, 0, 0)$$, est colinéaire à $$\overrightarrow{OA}$$ : $$\vec{M} = \vec{0}$$, l'écrou **ne tourne pas**.

&#x20;

### Exercice 9 : une rampe est-elle trop inclinée ?

&#x20;

Rampe rectangulaire A(0, 0, 0), B(0, 2, 0), C(4, 0, 1). L'inclinaison est l'angle aigu entre la normale de la rampe (vers le haut) et la verticale $$\vec{k} = (0, 0, 1)$$. Limite : 18°.

**a)** $$\overrightarrow{AB} = (0, 2, 0)$$, $$\overrightarrow{AC} = (4, 0, 1)$$, $$\overrightarrow{AB} \times \overrightarrow{AC} = (2 \cdot 1 - 0,\ 0 - 0,\ 0 - 2 \cdot 4) = (2, 0, -8)$$.

**b)** La composante verticale est négative : on prend l'opposé et on simplifie, $$\vec{n} = (-1, 0, 4)$$.

**c)** $$\cos\alpha = \frac{\vec{n} \cdot \vec{k}}{\lVert\vec{n}\rVert} = \frac{4}{\sqrt{17}}$$, $$\alpha \approx 14{,}0°$$ : **la limite est respectée**.

**d)** $$\overrightarrow{AB} \cdot \overrightarrow{AC} = 0$$ (c'est bien un rectangle) et la surface vaut $$\lVert(2, 0, -8)\rVert = \sqrt{68} \approx 8{,}25$$ m².

**e)** Avec C'(4, 0, 2) : $$\overrightarrow{AB} \times \overrightarrow{AC'} = (4, 0, -8)$$, normale $$(-1, 0, 2)$$, $$\cos\alpha = \frac{2}{\sqrt{5}}$$, $$\alpha \approx 26{,}6°$$ : **trop incliné**.

&#x20;

### Exercice 10 : orienter un panneau solaire

&#x20;

Arêtes $$\vec{u} = (2, 0, 0)$$ et $$\vec{v} = (0, 1, 1)$$, direction du Soleil $$\vec{s} = (0, -1, 2)$$. Plus l'angle d'incidence β entre $$\vec{s}$$ et la normale est petit, mieux le panneau reçoit la lumière.

**a)** $$\vec{u} \cdot \vec{v} = 0$$ : arêtes perpendiculaires. Surface : $$2 \cdot \sqrt{2} = 2\sqrt{2} \approx 2{,}83$$ m².

**b)** $$\vec{n} = \vec{u} \times \vec{v} = (0 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 2 \cdot 1,\ 2 \cdot 1 - 0 \cdot 0) = (0, -2, 2)$$ : 3e composante positive, la normale pointe **vers le haut**.

**c)** Incliné : $$\cos\beta_1 = \frac{\vec{n} \cdot \vec{s}}{\lVert\vec{n}\rVert\lVert\vec{s}\rVert} = \frac{0 + 2 + 4}{2\sqrt{2}\,\sqrt{5}} = \frac{3}{\sqrt{10}}$$, $$\beta_1 \approx 18{,}4°$$.

**d)** À plat, normale $$\vec{k}$$ : $$\cos\beta_2 = \frac{2}{\sqrt{5}}$$, $$\beta_2 \approx 26{,}6°$$.

**e)** $$\beta_1 < \beta_2$$ : la position **inclinée** reçoit les rayons plus perpendiculairement.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Calcul, contrôle et aire

Points A(0, 1, 2), B(2, 1, 0), C(1, 3, 1). Calculer une normale au plan (ABC), la contrôler, puis l'aire du triangle.

<details>

<summary>Cliquez pour voir l'indice</summary>

$$\overrightarrow{AB} = (2, 0, -2)$$ et $$\overrightarrow{AC} = (1, 2, -1)$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AB} \times \overrightarrow{AC} = (0 \cdot (-1) - (-2) \cdot 2,\ (-2) \cdot 1 - 2 \cdot (-1),\ 2 \cdot 2 - 0 \cdot 1) = (4, 0, 4)$$

Contrôles : $$(4, 0, 4) \cdot (2, 0, -2) = 8 - 8 = 0$$ et $$(4, 0, 4) \cdot (1, 2, -1) = 4 - 4 = 0$$.

Aire du triangle : $$\frac{1}{2}\sqrt{16 + 16} = \frac{4\sqrt{2}}{2} = 2\sqrt{2}$$.

</details>

&#x20;

### Exercice 2 — Coplanarité avec un paramètre

Pour quelle valeur de m les vecteurs $$\vec{u} = (1, 2, 0)$$, $$\vec{v} = (0, 1, 1)$$ et $$\vec{w} = (2, m, 1)$$ sont-ils coplanaires ?

<details>

<summary>Cliquez pour voir l'indice</summary>

Coplanaires ⟺ produit mixte nul. Commencer par $$\vec{u} \times \vec{v}$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\vec{u} \times \vec{v} = (2 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 1 \cdot 1,\ 1 \cdot 1 - 2 \cdot 0) = (2, -1, 1)$$

$$[\vec{u}, \vec{v}, \vec{w}] = 4 - m + 1 = 5 - m = 0 \iff m = 5$$

Contrôle : $$\vec{w} = (2, 5, 1) = 2\vec{u} + \vec{v}$$ est bien dans le plan de $$\vec{u}$$ et $$\vec{v}$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$\vec{u} \times \vec{v}$$ : perpendiculaire aux deux, sens main droite, norme = aire du parallélogramme.
* Sarrus : lignes (2, 3), (3, 1), (1, 2), « descendante moins montante ». Puis deux contrôles par produit scalaire.
* $$\vec{v} \times \vec{u} = -\vec{u} \times \vec{v}$$ ; parallèles ⟺ $$\vec{u} \times \vec{v} = \vec{0}$$ ; perpendiculaires ⟺ $$\vec{u} \cdot \vec{v} = 0$$.
* Plan : $$d = u_1v_2 - u_2v_1$$, signe = sens de rotation, $$|d|$$ = aire.
* $$[\vec{u}, \vec{v}, \vec{w}]$$ : > 0 direct, < 0 indirect, = 0 coplanaire. Circulaire = même valeur, échange = signe opposé.
* Distance = hauteur : aire / base, volume / aire de base.
* Moment $$\vec{M} = \overrightarrow{OA} \times \vec{F}$$ ; inclinaison et incidence = angle entre deux **normales** (produit scalaire).
{% endhint %}

&#x20;

**Suite** → [12. Droites et plans](12-droites-et-plans.md), puis [12 bis](12b-droites-du-plan-en-pratique.md) et [12 ter](12c-droites-et-plans-de-l-espace.md).
