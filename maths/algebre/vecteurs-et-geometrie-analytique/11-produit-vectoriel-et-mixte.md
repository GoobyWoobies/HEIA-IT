---
description: Le produit vectoriel et le produit mixte expliqués simplement — calcul pas à pas, règle de la main droite, aires, volumes, coplanarité, distance point-droite et point-plan, sens de rotation dans le plan.
icon: cube
---

# 11. Produit vectoriel et produit mixte

<mark style="color:blue;">**Le produit vectoriel fabrique un vecteur perpendiculaire à deux autres. Sa longueur est une aire. Le produit mixte va un cran plus loin : c'est un volume.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* $$\vec{a} \times \vec{b}$$ est un **vecteur** perpendiculaire à $$\vec{a}$$ et à $$\vec{b}$$. Il n'existe que dans $$\mathbb{R}^3$$.
* Sa **longueur** = l'**aire** du parallélogramme construit sur $$\vec{a}$$ et $$\vec{b}$$.
* Le **produit mixte** $$[\vec{a}, \vec{b}, \vec{c}] = (\vec{a} \times \vec{b}) \cdot \vec{c}$$ est un **nombre** : le **volume** de la « boîte » construite sur les trois vecteurs.
* Résultat nul : $$\vec{a} \times \vec{b} = \vec{0}$$ si **parallèles**, $$[\vec{a}, \vec{b}, \vec{c}] = 0$$ si **coplanaires**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · À quoi ressemble $$\vec{a} \times \vec{b}$$ ?

&#x20;

Pose $$\vec{a}$$ et $$\vec{b}$$ à plat sur une table. $$\vec{a} \times \vec{b}$$ est un vecteur **planté droit** dans la table.

| Information | Valeur |
| ----------- | ------ |
| **Direction** | perpendiculaire à $$\vec{a}$$ et à $$\vec{b}$$ |
| **Sens** | règle de la **main droite** |
| **Longueur** | l'aire du parallélogramme construit sur $$\vec{a}$$ et $$\vec{b}$$ |

<figure><img src="../../../.gitbook/assets/alg11-produit-vectoriel.png" alt="Produit vectoriel" width="460"><figcaption><p>a × b est perpendiculaire au plan de a et b ; sa longueur est l'aire du parallélogramme vert.</p></figcaption></figure>

&#x20;

{% hint style="info" %}
**Main droite** : les quatre doigts tournent de $$\vec{a}$$ vers $$\vec{b}$$, le **pouce** donne $$\vec{a} \times \vec{b}$$. Autre geste : index $$= \vec{a}$$, majeur $$= \vec{b}$$, pouce $$=$$ le résultat.
{% endhint %}

&#x20;

La longueur se calcule aussi avec l'angle $$\theta$$ entre les deux vecteurs :

$$\Large \lVert\vec{a} \times \vec{b}\rVert = \lVert\vec{a}\rVert\,\lVert\vec{b}\rVert\sin\theta$$

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le calculer sans se tromper

&#x20;

$$\Large \vec{a} \times \vec{b} = \begin{pmatrix} a_2b_3 - a_3b_2 \\ a_3b_1 - a_1b_3 \\ a_1b_2 - a_2b_1 \end{pmatrix}$$

&#x20;

{% hint style="success" %}
**Méthode : cacher une ligne**

Écris $$\vec{a}$$ et $$\vec{b}$$ côte à côte, en colonnes.

* **1re ligne du résultat** : cache la ligne 1, fais le produit en croix des lignes **2 et 3**.
* **2e ligne** : produit en croix des lignes **3 et 1** (dans cet ordre).
* **3e ligne** : produit en croix des lignes **1 et 2**.

Produit en croix = « descendante moins montante ».

Puis **toujours** contrôler : le résultat est perpendiculaire à $$\vec{a}$$ et à $$\vec{b}$$, donc les deux produits scalaires valent $$0$$.
{% endhint %}

&#x20;

**Exemple** : $$\vec{a} = (1, 2, 0)$$ et $$\vec{b} = (-1, 1, 2)$$.

&#x20;

1re ligne (lignes 2 et 3) :

$$\large a_2b_3 - a_3b_2 = 2 \cdot 2 - 0 \cdot 1 = 4$$

2e ligne (lignes 3 et 1) :

$$\large a_3b_1 - a_1b_3 = 0 \cdot (-1) - 1 \cdot 2 = -2$$

3e ligne (lignes 1 et 2) :

$$\large a_1b_2 - a_2b_1 = 1 \cdot 1 - 2 \cdot (-1) = 3$$

&#x20;

$$\Large \vec{a} \times \vec{b} = \begin{pmatrix} 4 \\ -2 \\ 3 \end{pmatrix}$$

&#x20;

Contrôles :

$$\large (4, -2, 3) \cdot (1, 2, 0) = 4 - 4 + 0 = 0 \ \checkmark$$

$$\large (4, -2, 3) \cdot (-1, 1, 2) = -4 - 2 + 6 = 0 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Les règles à connaître

&#x20;

**Échanger change le signe** (la flèche se retourne) :

$$\Large \vec{b} \times \vec{a} = -\,\vec{a} \times \vec{b}$$

&#x20;

**Parallèles = résultat nul** (le parallélogramme est aplati, son aire vaut $$0$$) :

$$\Large \vec{a} \parallel \vec{b} \iff \vec{a} \times \vec{b} = \vec{0}$$

En particulier :

$$\large \vec{a} \times \vec{a} = \vec{0}$$

&#x20;

{% hint style="warning" %}
**Ne pas confondre**

* **Perpendiculaires** : produit **scalaire** nul, $$\vec{a} \cdot \vec{b} = 0$$.
* **Parallèles** : produit **vectoriel** nul, $$\vec{a} \times \vec{b} = \vec{0}$$.
{% endhint %}

&#x20;

{% hint style="danger" %}
Les parenthèses comptent : en général $$\vec{a} \times (\vec{b} \times \vec{c}) \neq (\vec{a} \times \vec{b}) \times \vec{c}$$.
{% endhint %}

&#x20;

### Dans le plan : le déterminant

Dans $$\mathbb{R}^2$$, on garde seulement la 3e ligne du produit vectoriel. C'est le **déterminant** :

$$\Large d = a_1b_2 - a_2b_1$$

* $$|d|$$ = aire du parallélogramme (le triangle vaut $$\frac{|d|}{2}$$) ;
* $$d > 0$$ : pour aller de $$\vec{a}$$ vers $$\vec{b}$$, on tourne dans le sens **antihoraire** ;
* $$d < 0$$ : sens **horaire** ;
* $$d = 0$$ : colinéaires.

&#x20;

**Exemple** : $$\vec{a} = (3, 1)$$ et $$\vec{b} = (1, 4)$$.

$$\large d = 3 \cdot 4 - 1 \cdot 1 = 11$$

$$d > 0$$ : de $$\vec{a}$$ vers $$\vec{b}$$, on tourne dans le sens antihoraire. L'aire du parallélogramme vaut $$11$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Aire d'un triangle et distance point-droite

&#x20;

Le triangle $$ABC$$ est la **moitié** du parallélogramme construit sur $$\overrightarrow{AB}$$ et $$\overrightarrow{AC}$$ :

$$\Large \text{Aire}(ABC) = \frac{1}{2}\,\lVert\overrightarrow{AB} \times \overrightarrow{AC}\rVert$$

&#x20;

**Distance de $$C$$ à la droite $$(AB)$$.** C'est la **hauteur** du parallélogramme. Comme aire $$=$$ base $$\times$$ hauteur :

$$\Large d(C, (AB)) = \frac{\text{aire}}{\text{base}} = \frac{\lVert\overrightarrow{AB} \times \overrightarrow{AC}\rVert}{\lVert\overrightarrow{AB}\rVert}$$

<figure><img src="../../../.gitbook/assets/alg11-distance-droite.png" alt="Distance point-droite" width="480"><figcaption><p>La hauteur du parallélogramme est la distance de C à la droite (AB).</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Le produit mixte : un volume

&#x20;

On fait d'abord le produit vectoriel, puis un produit scalaire avec le troisième vecteur :

$$\Large [\vec{a}, \vec{b}, \vec{c}] = (\vec{a} \times \vec{b}) \cdot \vec{c}$$

Le résultat est un **nombre**.

<figure><img src="../../../.gitbook/assets/alg11-parallelepipede.png" alt="Parallélépipède" width="440"><figcaption><p>La valeur absolue du produit mixte est le volume de la boîte.</p></figcaption></figure>

&#x20;

**Pourquoi un volume ?** Volume d'une boîte $$=$$ aire du fond $$\times$$ hauteur. $$\vec{a} \times \vec{b}$$ donne l'aire du fond, et le produit scalaire avec $$\vec{c}$$ ajoute la hauteur.

&#x20;

| Produit mixte | Ce que ça veut dire |
| ------------- | ------------------- |
| $$= 0$$ | volume nul : les trois vecteurs sont **coplanaires** (dépendants) |
| $$> 0$$ | $$\vec{c}$$ est du **même côté** que $$\vec{a} \times \vec{b}$$ |
| $$< 0$$ | $$\vec{c}$$ est du **côté opposé** |

&#x20;

**Exemple** : avec $$\vec{a} \times \vec{b} = (4, -2, 3)$$ (section 02) et $$\vec{c} = (2, 1, -1)$$.

$$\large [\vec{a}, \vec{b}, \vec{c}] = 4 \cdot 2 + (-2) \cdot 1 + 3 \cdot (-1)$$

$$\large [\vec{a}, \vec{b}, \vec{c}] = 8 - 2 - 3 = 3$$

$$3 \neq 0$$ : les trois vecteurs ne sont **pas** coplanaires. Ils forment une base de $$\mathbb{R}^3$$.

&#x20;

{% hint style="info" %}
**Ordre des vecteurs.** Tourner en rond ne change rien : $$[\vec{a}, \vec{b}, \vec{c}] = [\vec{b}, \vec{c}, \vec{a}] = [\vec{c}, \vec{a}, \vec{b}]$$. Échanger deux vecteurs change le signe.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Le formulaire

&#x20;

Toutes les formules partent du **même sommet** $$A$$ et utilisent $$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$.

| On cherche | Formule | Idée |
| ---------- | ------- | ---- |
| Aire du triangle $$ABC$$ | $$\dfrac{\lVert\vec{n}\rVert}{2}$$ | moitié du parallélogramme |
| Distance de $$C$$ à $$(AB)$$ | $$\dfrac{\lVert\vec{n}\rVert}{\lVert\overrightarrow{AB}\rVert}$$ | aire / base |
| Volume de la boîte | $$\lvert\vec{n} \cdot \overrightarrow{AD}\rvert$$ | produit mixte |
| Volume du tétraèdre $$ABCD$$ | $$\dfrac{\lvert\vec{n} \cdot \overrightarrow{AD}\rvert}{6}$$ | un sixième de la boîte |
| Volume d'une pyramide à base parallélogramme | $$\dfrac{\lvert\vec{n} \cdot \overrightarrow{AS}\rvert}{3}$$ | deux tétraèdres |
| Distance de $$D$$ au plan $$(ABC)$$ | $$\dfrac{\lvert\vec{n} \cdot \overrightarrow{AD}\rvert}{\lVert\vec{n}\rVert}$$ | volume / aire du fond |

&#x20;

{% hint style="success" %}
**Méthode type examen (quatre points $$A$$, $$B$$, $$C$$, $$D$$)**

1. Calculer $$\overrightarrow{AB}$$, $$\overrightarrow{AC}$$, $$\overrightarrow{AD}$$ (toujours depuis $$A$$).
2. Calculer $$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$ **une seule fois**, et le contrôler.
3. Calculer $$\lVert\vec{n}\rVert$$ et le produit mixte $$\vec{n} \cdot \overrightarrow{AD}$$.
4. Brancher dans le tableau.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Exemples d'examen pas à pas

&#x20;

### Exemple 1 — Le problème complet (Test 3)

*$$A(1, -1, 2)$$, $$B(2, 0, 1)$$, $$C(3, -4, 1)$$, $$D(2, 1, 5)$$, en mètres.*

<figure><img src="../../../.gitbook/assets/alg11-tetraedre.png" alt="Tétraèdre ABCD" width="440"><figcaption></figcaption></figure>

&#x20;

**Étape 1 — Les vecteurs depuis $$A$$**

$$\large \overrightarrow{AB} = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix} \qquad \overrightarrow{AC} = \begin{pmatrix} 2 \\ -3 \\ -1 \end{pmatrix} \qquad \overrightarrow{AD} = \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix}$$

&#x20;

**Étape 2 — Le produit vectoriel**

$$\large n_1 = 1 \cdot (-1) - (-1) \cdot (-3) = -4$$

$$\large n_2 = (-1) \cdot 2 - 1 \cdot (-1) = -1$$

$$\large n_3 = 1 \cdot (-3) - 1 \cdot 2 = -5$$

$$\large \vec{n} = \begin{pmatrix} -4 \\ -1 \\ -5 \end{pmatrix} \qquad \lVert\vec{n}\rVert = \sqrt{16 + 1 + 25} = \sqrt{42}$$

Contrôle :

$$\large \vec{n} \cdot \overrightarrow{AB} = -4 - 1 + 5 = 0 \ \checkmark$$

&#x20;

**Étape 3 — Le produit mixte**

$$\large \vec{n} \cdot \overrightarrow{AD} = -4 - 2 - 15 = -21$$

&#x20;

**a) Aire du triangle $$ABC$$**

$$\large \frac{\sqrt{42}}{2} \approx 3{,}24 \text{ m}^2$$

&#x20;

**b) Distance de $$C$$ à $$(AB)$$**

$$\large \frac{\sqrt{42}}{\sqrt{3}} = \sqrt{14} \approx 3{,}74 \text{ m}$$

&#x20;

**c) Distance de $$D$$ au plan $$(ABC)$$**

$$\large \frac{21}{\sqrt{42}} = \frac{\sqrt{42}}{2} \approx 3{,}24 \text{ m}$$

&#x20;

**d) Volume du tétraèdre**

$$\large V = \frac{21}{6} = 3{,}5 \text{ m}^3$$

&#x20;

**e) Angle entre $$\overrightarrow{AD}$$ et la normale du côté de $$D$$**

Le produit mixte est **négatif** : $$D$$ est du côté opposé à $$\vec{n}$$. La normale qui pointe vers $$D$$ est donc :

$$\large -\vec{n} = \begin{pmatrix} 4 \\ 1 \\ 5 \end{pmatrix}$$

$$\large \cos\gamma = \frac{(-\vec{n}) \cdot \overrightarrow{AD}}{\lVert\vec{n}\rVert\,\lVert\overrightarrow{AD}\rVert} = \frac{21}{\sqrt{42}\,\sqrt{14}}$$

$$\large \cos\gamma = \frac{\sqrt{3}}{2}$$

$$\large \gamma = 30°$$

&#x20;

**f) Point $$X$$ sur la droite $$(AD)$$, du côté de $$D$$, avec un volume $$V(ABCX) = 7 \text{ m}^3$$**

On pose $$\overrightarrow{AX} = \lambda\,\overrightarrow{AD}$$ avec $$\lambda > 0$$. Le volume est multiplié par $$\lambda$$ :

$$\large \frac{21\,\lambda}{6} = 7$$

$$\large \lambda = 2$$

$$\large X = A + 2\,\overrightarrow{AD} = (3, 3, 8)$$

&#x20;

### Exemple 2 — Pyramide à base carrée (TE, « Maison des lapins crétins »)

*Base $$A(1, 1, 0)$$, $$B(5, -1, 0)$$, $$C(7, 3, 0)$$, $$D(3, 5, 0)$$, sommet $$S(4, 2, 9)$$. Montrer que la base est un carré et calculer le volume.*

<figure><img src="../../../.gitbook/assets/alg11-pyramide.png" alt="Pyramide" width="400"><figcaption></figcaption></figure>

&#x20;

**Étape 1 — La base est un carré**

$$\large \overrightarrow{AB} = \begin{pmatrix} 4 \\ -2 \\ 0 \end{pmatrix} = \overrightarrow{DC} \qquad \overrightarrow{AD} = \begin{pmatrix} 2 \\ 4 \\ 0 \end{pmatrix}$$

* $$\overrightarrow{AB} = \overrightarrow{DC}$$ : parallélogramme ;
* $$\lVert\overrightarrow{AB}\rVert = \lVert\overrightarrow{AD}\rVert = \sqrt{20}$$ : losange ;
* $$\overrightarrow{AB} \cdot \overrightarrow{AD} = 8 - 8 = 0$$ : angle droit.

C'est un **carré**.

&#x20;

**Étape 2 — Le produit vectoriel**

$$\large \overrightarrow{AB} \times \overrightarrow{AD} = \begin{pmatrix} 0 \\ 0 \\ 20 \end{pmatrix}$$

&#x20;

**Étape 3 — Le produit mixte**

$$\large \overrightarrow{AS} = \begin{pmatrix} 3 \\ 1 \\ 9 \end{pmatrix}$$

$$\large (\overrightarrow{AB} \times \overrightarrow{AD}) \cdot \overrightarrow{AS} = 20 \cdot 9 = 180$$

&#x20;

**Étape 4 — Le volume** (pyramide à base parallélogramme $$=$$ deux tétraèdres)

$$\Large V = \frac{180}{3} = 60$$

Contrôle avec la formule classique :

$$\large V = \frac{1}{3} \cdot \text{aire de base} \cdot \text{hauteur} = \frac{1}{3} \cdot 20 \cdot 9 = 60 \ \checkmark$$

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Exercices

&#x20;

### Exercice 1 — Calculs directs (Test 3)

Calculer $$\vec{a} \cdot \vec{b}$$, $$\vec{a} \times \vec{b}$$ et $$[\vec{a}, \vec{b}, \vec{c}]$$.

$$\large \vec{a} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} \qquad \vec{b} = \begin{pmatrix} 1 \\ -1 \\ 3 \end{pmatrix} \qquad \vec{c} = \begin{pmatrix} 3 \\ 1 \\ -1 \end{pmatrix}$$

<details>

<summary>Indice</summary>

Cache une ligne à la fois pour le produit vectoriel, puis fais le produit scalaire du résultat avec $$\vec{c}$$.

</details>

<details>

<summary>Solution</summary>

**Produit scalaire**

$$\large \vec{a} \cdot \vec{b} = 1 - 1 + 0 = 0$$

&#x20;

**Produit vectoriel**

$$\large 1 \cdot 3 - 0 \cdot (-1) = 3$$

$$\large 0 \cdot 1 - 1 \cdot 3 = -3$$

$$\large 1 \cdot (-1) - 1 \cdot 1 = -2$$

$$\large \vec{a} \times \vec{b} = \begin{pmatrix} 3 \\ -3 \\ -2 \end{pmatrix}$$

Contrôle :

$$\large (3, -3, -2) \cdot (1, -1, 3) = 3 + 3 - 6 = 0 \ \checkmark$$

&#x20;

**Produit mixte**

$$\large [\vec{a}, \vec{b}, \vec{c}] = 9 - 3 + 2 = 8$$

</details>

&#x20;

### Exercice 2 — Tétraèdre (Test 3, 2023)

$$A(1, 2, 2)$$, $$B(2, 1, -2)$$, $$C(1, 1, 1)$$, $$D(0, -2, 3)$$. Calculer :

* a) le volume du tétraèdre $$ABCD$$ ;
* b) l'aire du triangle $$ABC$$ ;
* c) la distance de $$D$$ au plan $$(ABC)$$.

<details>

<summary>Indice</summary>

Pars de $$A$$. Calcule $$\vec{n} = \overrightarrow{AB} \times \overrightarrow{AC}$$, puis $$\vec{n} \cdot \overrightarrow{AD}$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Vecteurs**

$$\large \overrightarrow{AB} = \begin{pmatrix} 1 \\ -1 \\ -4 \end{pmatrix} \quad \overrightarrow{AC} = \begin{pmatrix} 0 \\ -1 \\ -1 \end{pmatrix} \quad \overrightarrow{AD} = \begin{pmatrix} -1 \\ -4 \\ 1 \end{pmatrix}$$

&#x20;

**Étape 2 — Produit vectoriel**

$$\large n_1 = (-1)(-1) - (-4)(-1) = 1 - 4 = -3$$

$$\large n_2 = (-4) \cdot 0 - 1 \cdot (-1) = 1$$

$$\large n_3 = 1 \cdot (-1) - (-1) \cdot 0 = -1$$

$$\large \vec{n} = \begin{pmatrix} -3 \\ 1 \\ -1 \end{pmatrix} \qquad \lVert\vec{n}\rVert = \sqrt{11}$$

&#x20;

**Étape 3 — Produit mixte**

$$\large \vec{n} \cdot \overrightarrow{AD} = 3 - 4 - 1 = -2$$

&#x20;

**Résultats**

$$\large \text{a) } V = \frac{2}{6} = \frac{1}{3}$$

$$\large \text{b) } \mathcal{A} = \frac{\sqrt{11}}{2} \approx 1{,}66$$

$$\large \text{c) } d = \frac{2}{\sqrt{11}} \approx 0{,}60$$

</details>

&#x20;

### Exercice 3 — Vrai ou faux (Test 3, 2023)

* a) $$(\vec{a} + \vec{b}) \times (\vec{a} - \vec{b}) = 2\,(\vec{b} \times \vec{a})$$.
* b) Si $$\vec{a}$$, $$\vec{b}$$, $$\vec{c}$$ sont coplanaires, alors $$(\vec{a} \times \vec{b}) \times \vec{c} = \vec{0}$$.
* c) Si $$\lVert\overrightarrow{AB}\rVert = 4$$, $$\lVert\overrightarrow{AC}\rVert = 3$$ et l'angle en $$A$$ vaut $$30°$$, alors $$\lVert\overrightarrow{AB} \times \overrightarrow{AC}\rVert = 6$$.
* d) $$[\vec{e}_1, \vec{e}_2, \vec{e}_3] = 1$$.

<details>

<summary>Solution</summary>

**a) Vrai.** On développe, avec $$\vec{a} \times \vec{a} = \vec{0}$$ et $$\vec{b} \times \vec{b} = \vec{0}$$ :

$$\large (\vec{a} + \vec{b}) \times (\vec{a} - \vec{b}) = -\,\vec{a} \times \vec{b} + \vec{b} \times \vec{a}$$

$$\large = \vec{b} \times \vec{a} + \vec{b} \times \vec{a} = 2\,(\vec{b} \times \vec{a})$$

&#x20;

**b) Faux.** $$\vec{a} \times \vec{b}$$ est perpendiculaire au plan, $$\vec{c}$$ est dans le plan. Ils sont **perpendiculaires**, pas parallèles : c'est leur produit **scalaire** qui est nul, pas leur produit vectoriel.

&#x20;

**c) Vrai.**

$$\large 4 \cdot 3 \cdot \sin 30° = 12 \cdot \frac{1}{2} = 6$$

&#x20;

**d) Vrai.** C'est le volume du cube de côté $$1$$.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$\vec{a} \times \vec{b}$$ : cacher une ligne, produit en croix des deux autres. Puis contrôler avec deux produits scalaires nuls.
* $$\vec{b} \times \vec{a} = -\,\vec{a} \times \vec{b}$$. Parallèles $$\iff \vec{a} \times \vec{b} = \vec{0}$$.
* $$\lVert\vec{a} \times \vec{b}\rVert$$ = aire du parallélogramme. Triangle : la moitié.
* $$[\vec{a}, \vec{b}, \vec{c}] = (\vec{a} \times \vec{b}) \cdot \vec{c}$$ = volume. $$0$$ = coplanaires.
* Tétraèdre : $$\frac{1}{6}$$ du produit mixte. Distance = aire / base, ou volume / aire du fond.
* Dans le plan : $$d = a_1b_2 - a_2b_1$$, son signe donne le sens de rotation.
{% endhint %}

&#x20;

### Questions de révision

1. Dans quelle direction pointe $$\vec{a} \times \vec{b}$$ ?
2. Comment vérifie-t-on qu'un produit vectoriel est juste ?
3. Pourquoi $$\vec{a} \times \vec{b} = \vec{0}$$ quand les vecteurs sont parallèles ?
4. Que veut dire un produit mixte nul ?
5. Comment obtient-on la distance d'un point à un plan à partir d'un volume et d'une aire ?

&#x20;

**Suite** → [11 bis. Produit vectoriel en pratique](11b-produit-vectoriel-en-pratique.md) (corrigés de la série 7), puis [12. Droites et plans](12-droites-et-plans.md).
