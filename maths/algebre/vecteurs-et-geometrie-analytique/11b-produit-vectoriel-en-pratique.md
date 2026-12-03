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

* $$\vec{u} \times \vec{v}$$ est un **vecteur** perpendiculaire à $$\vec{u}$$ et à $$\vec{v}$$. Son sens est donné par la **main droite**, sa norme est l'**aire du parallélogramme**.
* On le calcule avec la **règle de Sarrus**, puis on fait **toujours** deux contrôles : $$(\vec{u} \times \vec{v}) \cdot \vec{u} = 0$$ et $$(\vec{u} \times \vec{v}) \cdot \vec{v} = 0$$.
* **Échanger** les facteurs change le signe : $$\vec{v} \times \vec{u} = -\,\vec{u} \times \vec{v}$$.
* Dans le plan, le **déterminant** $$u_1v_2 - u_2v_1$$ donne l'aire et le **sens de rotation**.
* Le **produit mixte** $$[\vec{u}, \vec{v}, \vec{w}]$$ est un volume **orienté** : son signe dit si le triplet est direct ou indirect, et $$0$$ veut dire coplanaire.

Prérequis : [11. Produit vectoriel et produit mixte](11-produit-vectoriel-et-mixte.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Un vecteur décrit par trois informations

&#x20;

Pour $$\vec{u}$$ et $$\vec{v}$$ non colinéaires, le vecteur $$\vec{n} = \vec{u} \times \vec{v}$$ se décrit par :

| Information | Valeur |
| ----------- | ------ |
| **Direction** | perpendiculaire au plan qui contient $$\vec{u}$$ et $$\vec{v}$$ |
| **Sens** | règle de la main droite : $$(\vec{u}, \vec{v}, \vec{n})$$ est **direct** |
| **Norme** | $$\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\sin\theta$$, l'aire du parallélogramme construit sur $$\vec{u}$$ et $$\vec{v}$$ |

Si $$\vec{u}$$ et $$\vec{v}$$ sont colinéaires (ou si l'un est nul), le parallélogramme est aplati :

$$\large \vec{u} \times \vec{v} = \vec{0}$$

&#x20;

### La règle de la main droite, deux façons

&#x20;

* **Les doigts qui se referment** : les quatre doigts tournent de $$\vec{u}$$ vers $$\vec{v}$$ par le plus petit angle. Le **pouce** indique $$\vec{u} \times \vec{v}$$.
* **Les trois doigts** : l'index suit $$\vec{u}$$, le majeur suit $$\vec{v}$$, le pouce donne le résultat. Le billet suisse de 200 francs montre ce geste pour les trois axes $$x$$, $$y$$, $$z$$.

&#x20;

### Dessiner un vecteur perpendiculaire à la feuille

&#x20;

* **⊙** (un point dans un cercle) : le vecteur **sort** de la feuille, vers toi. Tu vois la pointe de la flèche.
* **⊗** (une croix dans un cercle) : le vecteur **entre** dans la feuille. Tu vois l'empennage.

Si $$\vec{u}$$ pointe vers la droite et $$\vec{v}$$ vers le haut, alors $$\vec{u} \times \vec{v}$$ est ⊙ et $$\vec{v} \times \vec{u}$$ est ⊗.

&#x20;

{% hint style="danger" %}
**Ne pas confondre** (pour deux vecteurs non nuls)

* $$\vec{u} \cdot \vec{v} = 0$$ : $$\cos\theta = 0$$, les vecteurs sont **perpendiculaires**.
* $$\vec{u} \times \vec{v} = \vec{0}$$ : $$\sin\theta = 0$$, les vecteurs sont **colinéaires**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Calculer avec Sarrus, puis contrôler

&#x20;

Dans une base orthonormée directe, les vecteurs de base suivent l'ordre cyclique :

$$\Large \vec{e}_1 \times \vec{e}_2 = \vec{e}_3 \qquad \vec{e}_2 \times \vec{e}_3 = \vec{e}_1 \qquad \vec{e}_3 \times \vec{e}_1 = \vec{e}_2$$

En développant, on en déduit :

$$\Large \vec{u} \times \vec{v} = \begin{pmatrix} u_2v_3 - u_3v_2 \\ u_3v_1 - u_1v_3 \\ u_1v_2 - u_2v_1 \end{pmatrix}$$

&#x20;

{% hint style="success" %}
**La règle de Sarrus en pratique**

On écrit $$\vec{u}$$ et $$\vec{v}$$ en colonnes. Chaque composante est un « produit en croix » sur les **deux autres lignes**, dans l'ordre cyclique :

* 1re composante, lignes **2 et 3** : $$u_2v_3 - u_3v_2$$ ;
* 2e composante, lignes **3 et 1** : $$u_3v_1 - u_1v_3$$ ;
* 3e composante, lignes **1 et 2** : $$u_1v_2 - u_2v_1$$.

Toujours « descendante moins montante ». Puis **deux produits scalaires de contrôle**, qui doivent valoir $$0$$.
{% endhint %}

&#x20;

### Exercice 1 de la série 7

&#x20;

$$\large \vec{u} = (2, -1, -2) \qquad \vec{v} = (-1, 2, 3)$$

&#x20;

**a) Le produit vectoriel**

$$\large \vec{u} \times \vec{v} = \begin{pmatrix} (-1)(3) - (-2)(2) \\ (-2)(-1) - (2)(3) \\ (2)(2) - (-1)(-1) \end{pmatrix} = \begin{pmatrix} -3 + 4 \\ 2 - 6 \\ 4 - 1 \end{pmatrix} = \begin{pmatrix} 1 \\ -4 \\ 3 \end{pmatrix}$$

&#x20;

**b) Les contrôles**

$$\large (1, -4, 3) \cdot \vec{u} = 2 + 4 - 6 = 0 \ \checkmark$$

$$\large (1, -4, 3) \cdot \vec{v} = -1 - 8 + 9 = 0 \ \checkmark$$

&#x20;

**c) Sans recalculer**

$$\large \vec{v} \times \vec{u} = -(\vec{u} \times \vec{v}) = (-1, 4, -3)$$

&#x20;

**d) Par bilinéarité** : on développe comme un produit, en sachant que $$\vec{v} \times \vec{v} = \vec{0}$$.

$$\large (2\vec{u} - \vec{v}) \times \vec{v} = 2\,(\vec{u} \times \vec{v}) - \vec{v} \times \vec{v} = 2\,(1, -4, 3) = (2, -8, 6)$$

&#x20;

**e) Colinéaires ?** Non, car $$\vec{u} \times \vec{v} \neq \vec{0}$$.

&#x20;

{% hint style="warning" %}
Les deux contrôles prouvent seulement que le résultat est **perpendiculaire**. Le vecteur opposé les passerait aussi : une erreur de signe sur les trois composantes ne serait pas détectée. Pour le sens, on se fie à l'ordre du calcul et à la main droite.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Normale, angle et aire d'un triangle

&#x20;

### Exercice 2 de la série 7

&#x20;

$$\large A(1, 0, 0) \qquad B(2, 1, 0) \qquad C(0, 2, 1)$$

&#x20;

**a) Les deux vecteurs**

$$\large \overrightarrow{AB} = (1, 1, 0) \qquad \overrightarrow{AC} = (-1, 2, 1)$$

&#x20;

**b) Une normale au plan $$(ABC)$$**

$$\large \vec{n} = \overrightarrow{AB} \times \overrightarrow{AC} = \begin{pmatrix} 1 \cdot 1 - 0 \cdot 2 \\ 0 \cdot (-1) - 1 \cdot 1 \\ 1 \cdot 2 - 1 \cdot (-1) \end{pmatrix} = \begin{pmatrix} 1 \\ -1 \\ 3 \end{pmatrix}$$

Contrôles :

$$\large \vec{n} \cdot \overrightarrow{AB} = 1 - 1 = 0 \qquad \vec{n} \cdot \overrightarrow{AC} = -1 - 2 + 3 = 0$$

&#x20;

**c) L'angle**, avec le **produit scalaire** :

$$\large \overrightarrow{AB} \cdot \overrightarrow{AC} = -1 + 2 = 1 \qquad \cos\theta = \frac{1}{\sqrt{2}\,\sqrt{6}} = \frac{1}{\sqrt{12}} \qquad \theta \approx 73{,}2°$$

&#x20;

**d) Les aires**

$$\large \lVert\vec{n}\rVert = \sqrt{1 + 1 + 9} = \sqrt{11}$$

$$\large \mathcal{A}_{\text{parallélogramme}} = \sqrt{11} \qquad \mathcal{A}_{ABC} = \frac{\sqrt{11}}{2} \approx 1{,}66$$

&#x20;

**e) Échanger $$B$$ et $$C$$**

$$\large \overrightarrow{AC} \times \overrightarrow{AB} = -\vec{n}$$

La normale se **retourne**, mais sa norme, donc l'aire, ne change pas.

&#x20;

{% hint style="info" %}
**Contrôle croisé**

$$\lVert\vec{n}\rVert = \lVert\overrightarrow{AB}\rVert\,\lVert\overrightarrow{AC}\rVert\sin\theta \quad\Rightarrow\quad \sin\theta = \frac{\sqrt{11}}{\sqrt{12}}$$

Et on a bien $$\sin^2\theta + \cos^2\theta = \frac{11}{12} + \frac{1}{12} = 1$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Le parallélisme, une équation vectorielle

&#x20;

$$\Large \vec{a} \parallel \vec{b} \iff \vec{a} \times \vec{b} = \vec{0}$$

Géométriquement, des vecteurs parallèles construisent un parallélogramme **aplati**, d'aire nulle. Le produit vectoriel nul donne **trois** équations, qu'on peut résoudre pour trouver des paramètres.

&#x20;

### Exercice 3 de la série 7

&#x20;

$$\large \vec{a} = (3, -r, 1) \qquad \vec{b} = (1, 2, s)$$

&#x20;

**a) Le produit vectoriel**

$$\large \vec{a} \times \vec{b} = \begin{pmatrix} (-r)\,s - 1 \cdot 2 \\ 1 \cdot 1 - 3s \\ 3 \cdot 2 - (-r) \cdot 1 \end{pmatrix} = \begin{pmatrix} -rs - 2 \\ 1 - 3s \\ 6 + r \end{pmatrix}$$

&#x20;

**b) Les trois composantes doivent être nulles**

$$\large 6 + r = 0 \iff r = -6 \qquad 1 - 3s = 0 \iff s = \frac{1}{3}$$

On vérifie la première composante :

$$\large -(-6) \cdot \frac{1}{3} - 2 = 2 - 2 = 0 \ \checkmark$$

&#x20;

**c) Autre méthode** : $$\vec{a} = \lambda\,\vec{b}$$.

$$\large 3 = \lambda \cdot 1 \iff \lambda = 3 \qquad -r = 2\lambda = 6 \iff r = -6 \qquad 1 = \lambda s \iff s = \frac{1}{3}$$

Même résultat.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Dans le plan : le déterminant et le sens de rotation

&#x20;

Dans $$\mathbb{R}^2$$, on ajoute une 3e coordonnée nulle pour utiliser le produit vectoriel :

$$\Large (u_1, u_2, 0) \times (v_1, v_2, 0) = (0, 0, d) \qquad d = u_1v_2 - u_2v_1$$

Le nombre $$d$$ est le **déterminant** des deux vecteurs.

&#x20;

| Signe de $$d$$ | Rotation la plus courte de $$\vec{u}$$ vers $$\vec{v}$$ |
| -------------- | ------------------------------------------------------- |
| $$d > 0$$ | **antihoraire** (sens inverse des aiguilles) |
| $$d < 0$$ | **horaire** |
| $$d = 0$$ | vecteurs colinéaires |

Et $$|d|$$ est l'aire du parallélogramme : l'aire du triangle vaut $$\frac{|d|}{2}$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg11b-orientation.png" alt="Signe du déterminant et sens de rotation" width="560"><figcaption><p>De a vers b, on tourne dans le sens antihoraire (d = 11) ; de b vers c, dans le sens horaire (d = −22).</p></figcaption></figure>

&#x20;

### Exercice 4 de la série 7

&#x20;

$$\large \vec{a} = (3, 1) \qquad \vec{b} = (1, 4) \qquad \vec{c} = (5, -2)$$

&#x20;

**a) et b) Déterminants et sens**

$$\large \det(\vec{a}, \vec{b}) = 3 \cdot 4 - 1 \cdot 1 = 11 > 0 \qquad \text{antihoraire}$$

$$\large \det(\vec{b}, \vec{c}) = 1 \cdot (-2) - 4 \cdot 5 = -22 < 0 \qquad \text{horaire}$$

$$\large \det(\vec{c}, \vec{a}) = 5 \cdot 1 - (-2) \cdot 3 = 11 > 0 \qquad \text{antihoraire}$$

&#x20;

**c) L'aire du triangle construit sur $$\vec{a}$$ et $$\vec{b}$$**

$$\large \mathcal{A} = \frac{11}{2} = 5{,}5$$

&#x20;

**d) Plongement dans l'espace**

$$\large (3, 1, 0) \times (1, 4, 0) = (1 \cdot 0 - 0 \cdot 4,\ 0 \cdot 1 - 3 \cdot 0,\ 3 \cdot 4 - 1 \cdot 1) = (0, 0, 11)$$

La 3e composante est bien le déterminant.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Produit mixte : volume orienté et coplanarité

&#x20;

$$\Large [\vec{u}, \vec{v}, \vec{w}] = (\vec{u} \times \vec{v}) \cdot \vec{w}$$

&#x20;

**Pourquoi un volume ?**

* $$\vec{n} = \vec{u} \times \vec{v}$$ a pour norme l'aire de la base.
* La hauteur du parallélépipède est la longueur de la projection de $$\vec{w}$$ sur $$\vec{n}$$, soit $$\frac{|\vec{w} \cdot \vec{n}|}{\lVert\vec{n}\rVert}$$.
* Aire × hauteur $$= |\vec{w} \cdot \vec{n}|$$.

&#x20;

| Produit mixte | Signification |
| ------------- | ------------- |
| $$> 0$$ | $$\vec{w}$$ est du même côté que $$\vec{n}$$ : triplet **direct** |
| $$< 0$$ | $$\vec{w}$$ est du côté opposé : triplet **indirect** |
| $$= 0$$ | $$\vec{w}$$ est dans le plan de $$\vec{u}$$, $$\vec{v}$$ : **coplanaires**, volume nul, pas une base |

&#x20;

**Règles de permutation**

$$\large [\vec{u}, \vec{v}, \vec{w}] = [\vec{v}, \vec{w}, \vec{u}] = [\vec{w}, \vec{u}, \vec{v}] \qquad [\vec{v}, \vec{u}, \vec{w}] = -[\vec{u}, \vec{v}, \vec{w}]$$

Une permutation **circulaire** ne change rien ; **échanger deux** vecteurs change le signe.

&#x20;

### Exercice 5 de la série 7

&#x20;

$$\large \vec{u} = (1, 0, 1) \qquad \vec{v} = (0, 2, 0) \qquad \vec{w} = (1, 1, 0)$$

&#x20;

**a) Produit vectoriel, puis produit mixte**

$$\large \vec{u} \times \vec{v} = (0 \cdot 0 - 1 \cdot 2,\ 1 \cdot 0 - 1 \cdot 0,\ 1 \cdot 2 - 0 \cdot 0) = (-2, 0, 2)$$

$$\large [\vec{u}, \vec{v}, \vec{w}] = (-2, 0, 2) \cdot (1, 1, 0) = -2$$

&#x20;

**b) Orientation** : le produit mixte est négatif, le triplet est **indirect**.

&#x20;

**c) Sans tout recommencer**

$$\large [\vec{v}, \vec{u}, \vec{w}] = +2 \quad \text{(échange des deux premiers)}$$

$$\large [\vec{v}, \vec{w}, \vec{u}] = [\vec{u}, \vec{v}, \vec{w}] = -2 \quad \text{(permutation circulaire)}$$

&#x20;

**d) Base ?** Le produit mixte n'est pas nul : les vecteurs ne sont pas coplanaires. Ils forment une **base** de $$\mathbb{R}^3$$ (indirecte).

&#x20;

**e) Volumes**

$$\large V_{\text{parallélépipède}} = |-2| = 2 \qquad V_{\text{tétraèdre}} = \frac{2}{6} = \frac{1}{3}$$

&#x20;

### Exercice 6 de la série 7 : quatre points

&#x20;

$$\large A(1, 1, 1) \qquad B(3, 2, 1) \qquad C(0, -1, 1) \qquad D(7, 0, 0)$$

&#x20;

**a) Les trois vecteurs issus de $$A$$**

$$\large \overrightarrow{AB} = (2, 1, 0) \qquad \overrightarrow{AC} = (-1, -2, 0) \qquad \overrightarrow{AD} = (6, -1, -1)$$

&#x20;

**b) Le produit mixte**

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (0,\ 0,\ -4 + 1) = (0, 0, -3)$$

$$\large [\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}] = (0, 0, -3) \cdot (6, -1, -1) = 3$$

&#x20;

**c) Coplanaires ?** Non, car le produit mixte vaut $$3 \neq 0$$.

&#x20;

**d) et e) Volumes**

$$\large V_{\text{parallélépipède}} = 3 \qquad V_{ABCD} = \frac{3}{6} = \frac{1}{2}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Distances par aire et volume (exercice 7)

&#x20;

L'idée : une distance est une **hauteur**, qu'on isole dans l'une de ces formules :

$$\large \text{aire} = \text{base} \times \text{hauteur} \qquad \text{volume} = \text{aire de base} \times \text{hauteur}$$

&#x20;

### Partie I : distance de $$P$$ à la droite $$(AB)$$

$$\large A(-1, 0, 0) \qquad B(2, 1, -1) \qquad P(3, 3, 1)$$

&#x20;

**Les vecteurs**

$$\large \overrightarrow{AB} = (3, 1, -1) \qquad \overrightarrow{AP} = (4, 3, 1)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AP} = (1 \cdot 1 - (-1) \cdot 3,\ (-1) \cdot 4 - 3 \cdot 1,\ 3 \cdot 3 - 1 \cdot 4) = (4, -7, 5)$$

&#x20;

**L'angle**

$$\large \overrightarrow{AB} \cdot \overrightarrow{AP} = 12 + 3 - 1 = 14 \qquad \cos\theta = \frac{14}{\sqrt{11}\,\sqrt{26}} \qquad \theta \approx 34{,}1°$$

&#x20;

**La distance** (aire du parallélogramme divisée par la base)

$$\large \operatorname{dist}(P, (AB)) = \frac{\lVert(4, -7, 5)\rVert}{\lVert\overrightarrow{AB}\rVert} = \frac{\sqrt{90}}{\sqrt{11}} \approx 2{,}86$$

&#x20;

### Partie II : distance de $$P$$ au plan $$(ABC)$$

$$\large A(1, 0, 0) \qquad B(2, 1, 0) \qquad C(0, 2, 1) \qquad P(1, 0, 2)$$

La normale est celle de la section 03, et :

$$\large \vec{n} = (1, -1, 3) \qquad \overrightarrow{AP} = (0, 0, 2)$$

&#x20;

$$\large \text{aire de la base} = \lVert\vec{n}\rVert = \sqrt{11} \qquad \text{volume} = |\vec{n} \cdot \overrightarrow{AP}| = 6$$

$$\large \operatorname{dist}(P, (ABC)) = \frac{6}{\sqrt{11}} \approx 1{,}81$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Applications

&#x20;

### Exercice 8 : tourner un écrou avec une clé

&#x20;

Le **moment** d'une force par rapport à $$O$$ est :

$$\Large \vec{M} = \overrightarrow{OA} \times \vec{F}$$

C'est l'exemple type d'un **vecteur lié** : le point d'application $$A$$ compte. Sa norme, en N·m, mesure l'efficacité pour faire tourner.

&#x20;

<figure><img src="../../../.gitbook/assets/alg11b-cle.png" alt="Moment d'une force sur une clé" width="480"><figcaption><p>Vue de dessus : le moment sort de la feuille (⊙), l'écrou tourne dans le sens antihoraire.</p></figcaption></figure>

&#x20;

$$\large \overrightarrow{OA} = (0{,}20\ ;\ 0\ ;\ 0) \text{ m} \qquad \vec{F} = (0\ ;\ 30\ ;\ 0) \text{ N}$$

&#x20;

**a) Le moment**

$$\large \vec{M} = (0 \cdot 0 - 0 \cdot 30,\ 0 \cdot 0 - 0{,}2 \cdot 0,\ 0{,}2 \cdot 30 - 0 \cdot 0) = (0, 0, 6)$$

$$\large \lVert\vec{M}\rVert = 6 \text{ N·m}$$

&#x20;

**b) Le sens** : $$\vec{M}$$ pointe vers $$+z$$, donc vers l'observateur placé au-dessus. Vu d'en haut, l'écrou tourne dans le sens **antihoraire** (les doigts tournent de $$x$$ vers $$y$$, le pouce monte).

&#x20;

**c) Au milieu de la clé**

$$\large \overrightarrow{OA'} = (0{,}10\ ;\ 0\ ;\ 0) \qquad \vec{M}' = (0, 0, 3)$$

Deux fois moins efficace : c'est pourquoi une clé longue aide.

&#x20;

**d) En poussant le long du manche**, $$\vec{F} = (30, 0, 0)$$ est colinéaire à $$\overrightarrow{OA}$$ :

$$\large \vec{M} = \vec{0}$$

L'écrou **ne tourne pas**.

&#x20;

### Exercice 9 : une rampe est-elle trop inclinée ?

&#x20;

$$\large A(0, 0, 0) \qquad B(0, 2, 0) \qquad C(4, 0, 1)$$

L'inclinaison est l'angle aigu entre la normale de la rampe (vers le haut) et la verticale $$\vec{k} = (0, 0, 1)$$. La limite est $$18°$$.

&#x20;

**a) Le produit vectoriel**

$$\large \overrightarrow{AB} = (0, 2, 0) \qquad \overrightarrow{AC} = (4, 0, 1)$$

$$\large \overrightarrow{AB} \times \overrightarrow{AC} = (2 \cdot 1 - 0,\ 0 - 0,\ 0 - 2 \cdot 4) = (2, 0, -8)$$

&#x20;

**b) Une normale vers le haut** : la composante verticale est négative, on prend l'opposé et on simplifie.

$$\large \vec{n} = (-1, 0, 4)$$

&#x20;

**c) L'inclinaison**

$$\large \cos\alpha = \frac{\vec{n} \cdot \vec{k}}{\lVert\vec{n}\rVert} = \frac{4}{\sqrt{17}} \qquad \alpha \approx 14{,}0° < 18°$$

La limite est **respectée**.

&#x20;

**d) La surface** : $$\overrightarrow{AB} \cdot \overrightarrow{AC} = 0$$, c'est bien un rectangle.

$$\large \mathcal{A} = \lVert(2, 0, -8)\rVert = \sqrt{68} \approx 8{,}25 \text{ m}^2$$

&#x20;

**e) Avec $$C'(4, 0, 2)$$**

$$\large \overrightarrow{AB} \times \overrightarrow{AC'} = (4, 0, -8) \qquad \vec{n}' = (-1, 0, 2)$$

$$\large \cos\alpha' = \frac{2}{\sqrt{5}} \qquad \alpha' \approx 26{,}6° > 18°$$

La rampe est **trop inclinée**.

&#x20;

### Exercice 10 : orienter un panneau solaire

&#x20;

$$\large \vec{u} = (2, 0, 0) \qquad \vec{v} = (0, 1, 1) \qquad \vec{s} = (0, -1, 2)$$

Plus l'angle d'incidence $$\beta$$ entre $$\vec{s}$$ et la normale est petit, mieux le panneau reçoit la lumière.

&#x20;

**a) Arêtes et surface**

$$\large \vec{u} \cdot \vec{v} = 0 \qquad \mathcal{A} = 2 \cdot \sqrt{2} = 2\sqrt{2} \approx 2{,}83 \text{ m}^2$$

&#x20;

**b) La normale**

$$\large \vec{n} = \vec{u} \times \vec{v} = (0 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 2 \cdot 1,\ 2 \cdot 1 - 0 \cdot 0) = (0, -2, 2)$$

Sa 3e composante est positive : elle pointe **vers le haut**.

&#x20;

**c) Position inclinée**

$$\large \cos\beta_1 = \frac{\vec{n} \cdot \vec{s}}{\lVert\vec{n}\rVert\,\lVert\vec{s}\rVert} = \frac{0 + 2 + 4}{2\sqrt{2}\,\sqrt{5}} = \frac{3}{\sqrt{10}} \qquad \beta_1 \approx 18{,}4°$$

&#x20;

**d) À plat**, de normale $$\vec{k}$$ :

$$\large \cos\beta_2 = \frac{2}{\sqrt{5}} \qquad \beta_2 \approx 26{,}6°$$

&#x20;

**e) Conclusion** : $$\beta_1 < \beta_2$$, la position **inclinée** reçoit les rayons plus perpendiculairement.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Calcul, contrôle et aire

Points $$A(0, 1, 2)$$, $$B(2, 1, 0)$$, $$C(1, 3, 1)$$. Calculer une normale au plan $$(ABC)$$, la contrôler, puis l'aire du triangle.

<details>

<summary>Cliquez pour voir l'indice</summary>

$$\overrightarrow{AB} = (2, 0, -2)$$ et $$\overrightarrow{AC} = (1, 2, -1)$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AB} \times \overrightarrow{AC} = (0 \cdot (-1) - (-2) \cdot 2,\ (-2) \cdot 1 - 2 \cdot (-1),\ 2 \cdot 2 - 0 \cdot 1) = (4, 0, 4)$$

&#x20;

Contrôles :

$$(4, 0, 4) \cdot (2, 0, -2) = 8 - 8 = 0 \qquad (4, 0, 4) \cdot (1, 2, -1) = 4 - 4 = 0$$

&#x20;

Aire du triangle :

$$\mathcal{A} = \frac{1}{2}\sqrt{16 + 16} = \frac{4\sqrt{2}}{2} = 2\sqrt{2}$$

</details>

&#x20;

### Exercice 2 — Coplanarité avec un paramètre

Pour quelle valeur de $$m$$ les vecteurs $$\vec{u} = (1, 2, 0)$$, $$\vec{v} = (0, 1, 1)$$ et $$\vec{w} = (2, m, 1)$$ sont-ils coplanaires ?

<details>

<summary>Cliquez pour voir l'indice</summary>

Coplanaires $$\iff$$ produit mixte nul. Commencer par $$\vec{u} \times \vec{v}$$.

</details>

<details>

<summary>Solution détaillée</summary>

$$\vec{u} \times \vec{v} = (2 \cdot 1 - 0 \cdot 1,\ 0 \cdot 0 - 1 \cdot 1,\ 1 \cdot 1 - 2 \cdot 0) = (2, -1, 1)$$

&#x20;

$$[\vec{u}, \vec{v}, \vec{w}] = (2, -1, 1) \cdot (2, m, 1) = 5 - m = 0 \iff m = 5$$

&#x20;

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
* $$\vec{v} \times \vec{u} = -\,\vec{u} \times \vec{v}$$. Parallèles $$\iff \vec{u} \times \vec{v} = \vec{0}$$. Perpendiculaires $$\iff \vec{u} \cdot \vec{v} = 0$$.
* Plan : $$d = u_1v_2 - u_2v_1$$, son signe donne le sens de rotation, $$|d|$$ l'aire.
* $$[\vec{u}, \vec{v}, \vec{w}]$$ : $$> 0$$ direct, $$< 0$$ indirect, $$= 0$$ coplanaire. Circulaire = même valeur, échange = signe opposé.
* Distance = hauteur : aire / base, ou volume / aire de base.
* Moment $$\vec{M} = \overrightarrow{OA} \times \vec{F}$$. Inclinaison et incidence = angle entre deux **normales**.
{% endhint %}

&#x20;

**Suite** → [12. Droites et plans](12-droites-et-plans.md), puis [12 bis](12b-droites-du-plan-en-pratique.md) et [12 ter](12c-droites-et-plans-de-l-espace.md).
