---
description: Le produit scalaire expliqué simplement — calcul, signe et angle, perpendicularité, développements, projection (l'ombre d'un vecteur), projeté d'un point, meilleure approximation et reconnaissance d'un quadrilatère.
icon: ruler-combined
---

# 10. Produit scalaire, angles et projection orthogonale

<mark style="color:blue;">**Le produit scalaire est un nombre qui dit si deux vecteurs vont dans le même sens. Avec lui, on mesure des angles et on projette des ombres.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Calcul : on multiplie ligne par ligne et on additionne. $$\vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + u_3v_3$$.
* Son **signe** donne l'angle : positif = aigu, nul = droit, négatif = obtus.
* **Perpendiculaires** $$\iff$$ produit scalaire **nul**.
* La **projection** est l'**ombre** d'un vecteur sur une direction.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Calculer un produit scalaire

&#x20;

On multiplie **ligne par ligne**, puis on **additionne**. Le résultat est un **nombre**, pas un vecteur.

$$\Large \vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + u_3v_3$$

&#x20;

Exemple avec $$\vec{u} = (2, -1, 3)$$ et $$\vec{v} = (1, 4, 2)$$ :

$$\large \vec{u} \cdot \vec{v} = 2 \cdot 1 + (-1) \cdot 4 + 3 \cdot 2$$

$$\large \vec{u} \cdot \vec{v} = 2 - 4 + 6 = 4$$

&#x20;

{% hint style="info" %}
**Notations.** Le cours écrit aussi $$(\vec{u}, \vec{v})$$ ou $$(\vec{u}, \vec{v})_2$$. C'est la même chose que $$\vec{u} \cdot \vec{v}$$.
{% endhint %}

&#x20;

**Lien avec la norme** : un vecteur multiplié par lui-même donne sa longueur au carré.

$$\Large \vec{u} \cdot \vec{u} = \lVert\vec{u}\rVert^2$$

&#x20;

**Règles de calcul** : comme avec des nombres.

$$\large \vec{u} \cdot \vec{v} = \vec{v} \cdot \vec{u}$$

$$\large \vec{u} \cdot (\vec{v} + \vec{w}) = \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$$

$$\large (\lambda\,\vec{u}) \cdot \vec{v} = \lambda\,(\vec{u} \cdot \vec{v})$$

&#x20;

{% hint style="danger" %}
$$\vec{u} \cdot \vec{v}$$ est un nombre. L'écriture $$\vec{u} \cdot \vec{v} \cdot \vec{w}$$ **n'a pas de sens**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le signe donne l'angle

&#x20;

L'autre formule du produit scalaire contient l'angle $$\theta$$ entre les deux vecteurs :

$$\Large \vec{u} \cdot \vec{v} = \lVert\vec{u}\rVert\,\lVert\vec{v}\rVert\cos\theta$$

Les normes sont toujours positives. Donc le **signe** du produit scalaire est celui de $$\cos\theta$$.

<figure><img src="../../../.gitbook/assets/alg10-signe-produit-scalaire.png" alt="Signe du produit scalaire" width="760"><figcaption><p>Le signe du produit scalaire donne la nature de l'angle.</p></figcaption></figure>

&#x20;

| $$\vec{u} \cdot \vec{v}$$ | Angle | En mots |
| ------------------------- | ----- | ------- |
| $$> 0$$ | aigu ($$< 90°$$) | ils vont **dans le même sens** |
| $$= 0$$ | droit ($$90°$$) | ils sont **perpendiculaires** |
| $$< 0$$ | obtus ($$> 90°$$) | ils vont **en sens opposés** |

&#x20;

{% hint style="success" %}
**La règle la plus utilisée du chapitre**

$$\Large \vec{u} \perp \vec{v} \iff \vec{u} \cdot \vec{v} = 0$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Mesurer un angle

&#x20;

On isole $$\cos\theta$$ dans la formule :

$$\Large \cos\theta = \frac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}$$

&#x20;

**Exemple** : angle entre $$\vec{u} = (1, 1, 0)$$ et $$\vec{v} = (1, 0, 1)$$.

Produit scalaire :

$$\large \vec{u} \cdot \vec{v} = 1 + 0 + 0 = 1$$

Normes :

$$\large \lVert\vec{u}\rVert = \sqrt{2} \qquad \lVert\vec{v}\rVert = \sqrt{2}$$

Cosinus :

$$\large \cos\theta = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}$$

$$\large \theta = \arccos\left(\frac{1}{2}\right) = 60°$$

&#x20;

{% hint style="warning" %}
**Contrôle automatique (Cauchy-Schwarz).** Un cosinus est toujours entre $$-1$$ et $$1$$. Si tu trouves $$1{,}3$$, il y a une erreur de calcul.
{% endhint %}

&#x20;

**Similarité cosinus.** On peut comparer des listes de réponses (questionnaires, documents) avec ce cosinus : proche de $$1$$ = profils semblables, $$0$$ = sans rapport, négatif = opposés.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Développer comme une identité remarquable

&#x20;

On développe exactement comme $$(a + b)^2$$, en remplaçant $$a^2$$ par $$\lVert\vec{a}\rVert^2$$ :

$$\Large \lVert\vec{a} + \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 + 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\Large \lVert\vec{a} - \vec{b}\rVert^2 = \lVert\vec{a}\rVert^2 - 2\,\vec{a} \cdot \vec{b} + \lVert\vec{b}\rVert^2$$

$$\Large (\vec{a} + \vec{b}) \cdot (\vec{a} - \vec{b}) = \lVert\vec{a}\rVert^2 - \lVert\vec{b}\rVert^2$$

&#x20;

**Exemple** : $$\lVert\vec{a}\rVert = 3$$, $$\lVert\vec{b}\rVert = 2$$ et $$\vec{a} \cdot \vec{b} = 1$$. Que vaut $$\lVert\vec{a} + \vec{b}\rVert$$ ?

$$\large \lVert\vec{a} + \vec{b}\rVert^2 = 9 + 2 \cdot 1 + 4$$

$$\large \lVert\vec{a} + \vec{b}\rVert^2 = 15$$

$$\large \lVert\vec{a} + \vec{b}\rVert = \sqrt{15}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Trouver un vecteur perpendiculaire

&#x20;

{% hint style="success" %}
**Astuce dans le plan** : on échange les deux nombres et on change un signe.

$$\Large (a, b) \perp (-b, a)$$

**Dans l'espace** : on met une coordonnée à $$0$$ et on fait la même astuce avec les deux autres.

$$(1, -2, 3) \perp (2, 1, 0)$$
{% endhint %}

&#x20;

**Trouver un paramètre.** Exemple : pour quel $$k$$ a-t-on $$(k, 2, 1) \perp (1, -1, 3)$$ ?

On écrit « produit scalaire $$= 0$$ » :

$$\large k \cdot 1 + 2 \cdot (-1) + 1 \cdot 3 = 0$$

$$\large k + 1 = 0$$

$$\large k = -1$$

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · La projection : l'ombre d'un vecteur

&#x20;

Imagine une lampe au-dessus de $$\vec{v}$$, qui éclaire perpendiculairement à la droite portée par $$\vec{a}$$. L'**ombre** de $$\vec{v}$$ sur cette droite est sa **projection** :

$$\Large \operatorname{proj}_{\vec{a}}(\vec{v}) = \frac{\vec{v} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}\,\vec{a}$$

* Le nombre $$\frac{\vec{v} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}$$ dit **combien de fois** $$\vec{a}$$ tient dans l'ombre.
* Ce qui reste, $$\vec{v} - \operatorname{proj}_{\vec{a}}(\vec{v})$$, est **perpendiculaire** à $$\vec{a}$$.

<figure><img src="../../../.gitbook/assets/alg10-projection.png" alt="Projection orthogonale" width="480"><figcaption></figcaption></figure>

&#x20;

### Couper un vecteur en deux morceaux

Tout vecteur se coupe en un morceau **parallèle** à $$\vec{a}$$ et un morceau **perpendiculaire** :

$$\Large \vec{v} = \underbrace{\vec{v}_{\parallel}}_{\text{l'ombre}} + \underbrace{\vec{v}_{\perp}}_{\text{le reste}}$$

&#x20;

**Exemple** : $$\vec{v} = (4, 3)$$ le long de $$\vec{a} = (2, 1)$$.

**Étape 1 — Les deux produits scalaires**

$$\large \vec{v} \cdot \vec{a} = 8 + 3 = 11$$

$$\large \vec{a} \cdot \vec{a} = 4 + 1 = 5$$

&#x20;

**Étape 2 — L'ombre**

$$\large \vec{v}_{\parallel} = \frac{11}{5}\begin{pmatrix} 2 \\ 1 \end{pmatrix}$$

$$\large \vec{v}_{\parallel} = \begin{pmatrix} 22/5 \\ 11/5 \end{pmatrix}$$

&#x20;

**Étape 3 — Le reste**

$$\large \vec{v}_{\perp} = \begin{pmatrix} 4 - 22/5 \\ 3 - 11/5 \end{pmatrix}$$

$$\large \vec{v}_{\perp} = \begin{pmatrix} -2/5 \\ 4/5 \end{pmatrix}$$

&#x20;

**Étape 4 — Contrôle** : le reste doit être perpendiculaire à $$\vec{a}$$.

$$\large \vec{v}_{\perp} \cdot \vec{a} = -\frac{4}{5} + \frac{4}{5} = 0 \ \checkmark$$

<figure><img src="../../../.gitbook/assets/alg10b-decomposition.png" alt="Décomposition parallèle-orthogonale" width="480"><figcaption><p>v = (4 ; 3) coupé le long de a = (2 ; 1).</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Projeté d'un point sur une droite

&#x20;

Le **projeté** $$H$$ de $$P$$ sur la droite $$(AB)$$ est le point de la droite **le plus proche** de $$P$$. On projette $$\overrightarrow{AP}$$ sur la direction $$\overrightarrow{AB}$$.

{% hint style="success" %}
**Méthode**

1. Calculer $$\overrightarrow{AB}$$ et $$\overrightarrow{AP}$$.
2. Projeter : $$\overrightarrow{AH} = \dfrac{\overrightarrow{AP} \cdot \overrightarrow{AB}}{\overrightarrow{AB} \cdot \overrightarrow{AB}}\,\overrightarrow{AB}$$.
3. Le point : $$H = A + \overrightarrow{AH}$$.
4. Distance de $$P$$ à la droite : $$\lVert\overrightarrow{HP}\rVert$$.
5. Symétrique de $$P$$ (de l'autre côté) : $$S = 2H - P$$.
{% endhint %}

Un exemple complet est dans la section 10 (cerf-volant) et l'exercice 1.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Projeter sur un plan : la meilleure approximation

&#x20;

On veut le vecteur $$\vec{w} = \alpha_1\vec{a}_1 + \alpha_2\vec{a}_2$$ **le plus proche** de $$\vec{v}$$. C'est l'ombre de $$\vec{v}$$ sur le plan engendré par $$\vec{a}_1$$ et $$\vec{a}_2$$.

<figure><img src="../../../.gitbook/assets/alg10-projection-plan.png" alt="Projection sur un plan" width="460"><figcaption></figcaption></figure>

&#x20;

{% hint style="success" %}
**L'idée clé** : le reste $$\vec{v} - \vec{w}$$ doit être perpendiculaire à $$\vec{a}_1$$ **et** à $$\vec{a}_2$$.

Cela donne deux équations (les **équations normales**) :

$$\begin{cases} (\vec{a}_1 \cdot \vec{a}_1)\,\alpha_1 + (\vec{a}_1 \cdot \vec{a}_2)\,\alpha_2 = \vec{a}_1 \cdot \vec{v} \\ (\vec{a}_2 \cdot \vec{a}_1)\,\alpha_1 + (\vec{a}_2 \cdot \vec{a}_2)\,\alpha_2 = \vec{a}_2 \cdot \vec{v} \end{cases}$$
{% endhint %}

&#x20;

{% hint style="success" %}
**Méthode**

1. Calculer les **cinq** produits scalaires : $$\vec{a}_1 \cdot \vec{a}_1$$, $$\vec{a}_1 \cdot \vec{a}_2$$, $$\vec{a}_2 \cdot \vec{a}_2$$, $$\vec{a}_1 \cdot \vec{v}$$, $$\vec{a}_2 \cdot \vec{v}$$.
2. Les placer dans le système.
3. Résoudre pour $$\alpha_1$$ et $$\alpha_2$$.
4. Écrire $$\vec{w} = \alpha_1\vec{a}_1 + \alpha_2\vec{a}_2$$.
{% endhint %}

&#x20;

{% hint style="danger" %}
**Cas facile** : si $$\vec{a}_1 \cdot \vec{a}_2 = 0$$, le système se sépare en deux équations simples.

$$\alpha_1 = \frac{\vec{a}_1 \cdot \vec{v}}{\vec{a}_1 \cdot \vec{a}_1} \qquad \alpha_2 = \frac{\vec{a}_2 \cdot \vec{v}}{\vec{a}_2 \cdot \vec{a}_2}$$

Mais **seulement** dans ce cas. Si $$\vec{a}_1$$ et $$\vec{a}_2$$ ne sont pas perpendiculaires, cette formule est **fausse** (question vrai/faux classique).
{% endhint %}

&#x20;

**Pour vérifier qu'un $$\vec{w}$$ donné est la meilleure approximation** : on teste si $$\vec{v} - \vec{w}$$ est perpendiculaire à $$\vec{a}_1$$ et à $$\vec{a}_2$$ (exercice 3).

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Reconnaître un quadrilatère

&#x20;

<figure><img src="../../../.gitbook/assets/alg10-quadrilateres.png" alt="Types de quadrilatères" width="780"><figcaption></figcaption></figure>

&#x20;

{% hint style="success" %}
**Méthode**

1. Calculer les quatre côtés : $$\overrightarrow{AB}$$, $$\overrightarrow{BC}$$, $$\overrightarrow{CD}$$, $$\overrightarrow{DA}$$.
2. **Côtés parallèles ?** Deux côtés opposés sont parallèles si l'un est un multiple de l'autre.
   * deux paires : **parallélogramme** ;
   * une seule paire : **trapèze**.
3. **Longueurs** : les côtés non parallèles ont-ils la même longueur ? Oui : **trapèze isocèle**.
4. **Angle droit ?** Produit scalaire de deux côtés voisins $$= 0$$ : **rectangle** ou **trapèze rectangle**.
5. Aucune paire parallèle mais deux paires de côtés voisins égaux : **cerf-volant**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Exemples d'examen pas à pas

&#x20;

### Exemple 1 — Quel quadrilatère ? (Test 3)

*$$A(3, 2, -1)$$, $$B(4, 0, 1)$$, $$C(2, -2, 3)$$, $$D(-1, -2, 3)$$.*

&#x20;

**Étape 1 — Les côtés** (arrivée moins départ)

$$\large \overrightarrow{AB} = \begin{pmatrix} 1 \\ -2 \\ 2 \end{pmatrix} \quad \overrightarrow{BC} = \begin{pmatrix} -2 \\ -2 \\ 2 \end{pmatrix} \quad \overrightarrow{CD} = \begin{pmatrix} -3 \\ 0 \\ 0 \end{pmatrix} \quad \overrightarrow{DA} = \begin{pmatrix} 4 \\ 4 \\ -4 \end{pmatrix}$$

&#x20;

**Étape 2 — Côtés parallèles**

$$\large \overrightarrow{BC} = -\frac{1}{2}\,\overrightarrow{DA}$$

$$[BC]$$ et $$[DA]$$ sont parallèles. $$\overrightarrow{AB}$$ et $$\overrightarrow{CD}$$ ne le sont pas. C'est un **trapèze**.

&#x20;

**Étape 3 — Les deux autres côtés**

$$\large \lVert\overrightarrow{AB}\rVert = \sqrt{1 + 4 + 4} = 3$$

$$\large \lVert\overrightarrow{CD}\rVert = \sqrt{9} = 3$$

Même longueur : c'est un **trapèze isocèle**.

&#x20;

### Exemple 2 — Trouver des coefficients (Test 3)

*Trouver $$\alpha$$ et $$\beta$$ pour que $$\vec{v} = \alpha\,\vec{a} + \beta\,\vec{b}$$ fasse un angle de $$30°$$ avec $$\vec{c}$$ et ait une longueur $$\sqrt{6}$$.*

$$\large \vec{a} = \begin{pmatrix} 2 \\ -3 \\ 1 \end{pmatrix} \qquad \vec{b} = \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix} \qquad \vec{c} = \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix}$$

&#x20;

**Étape 1 — Condition d'angle.** On calcule les deux côtés de $$\vec{v} \cdot \vec{c} = \lVert\vec{v}\rVert\,\lVert\vec{c}\rVert\cos 30°$$.

À gauche :

$$\large \vec{a} \cdot \vec{c} = 3 \qquad \vec{b} \cdot \vec{c} = 3$$

$$\large \vec{v} \cdot \vec{c} = 3\alpha + 3\beta$$

À droite :

$$\large \sqrt{6} \cdot \sqrt{2} \cdot \frac{\sqrt{3}}{2} = \frac{\sqrt{36}}{2} = 3$$

Donc :

$$\large 3\alpha + 3\beta = 3$$

$$\large \alpha = 1 - \beta$$

&#x20;

**Étape 2 — On écrit $$\vec{v}$$ avec $$\beta$$ seulement**

$$\large \vec{v} = (1 - \beta)\begin{pmatrix} 2 \\ -3 \\ 1 \end{pmatrix} + \beta\begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}$$

$$\large \vec{v} = \begin{pmatrix} 2 \\ 3\beta - 3 \\ 1 \end{pmatrix}$$

&#x20;

**Étape 3 — Condition de longueur** $$\lVert\vec{v}\rVert^2 = 6$$

$$\large 4 + (3\beta - 3)^2 + 1 = 6$$

$$\large (3\beta - 3)^2 = 1$$

$$\large 3\beta - 3 = 1 \quad \text{ou} \quad 3\beta - 3 = -1$$

&#x20;

**Résultat** : deux solutions.

$$\Large \beta = \frac{4}{3},\ \alpha = -\frac{1}{3} \qquad \text{ou} \qquad \beta = \frac{2}{3},\ \alpha = \frac{1}{3}$$

&#x20;

### Exemple 3 — Comparer des avis (Test 3)

*Trois personnes répondent à cinq questions (de $$-2$$ à $$2$$). Qui a les avis les plus proches, les plus opposés, sans rapport ?*

$$\large \vec{a} = (-1, 2, 2, 0, 1) \qquad \vec{b} = (-1, -2, 1, 0, -1) \qquad \vec{c} = (1, 0, 2, -1, 1)$$

&#x20;

On calcule les trois produits scalaires :

$$\large \vec{a} \cdot \vec{b} = 1 - 4 + 2 + 0 - 1 = -2$$

$$\large \vec{a} \cdot \vec{c} = -1 + 0 + 4 + 0 + 1 = 4$$

$$\large \vec{b} \cdot \vec{c} = -1 + 0 + 2 + 0 - 1 = 0$$

&#x20;

On lit les signes :

* $$A$$ et $$C$$ : positif, avis **semblables** ;
* $$A$$ et $$B$$ : négatif, avis **opposés** ;
* $$B$$ et $$C$$ : nul, avis **sans rapport** (complémentaires).

&#x20;

### Exemple 4 — Construire un cerf-volant (Test 3)

*$$A(-1, 3, 2)$$, $$B(3, 3, 0)$$, $$C(2, -3, -1)$$. On cherche $$D$$ pour que $$ABCD$$ soit un cerf-volant d'axe $$(AC)$$ : $$D$$ est le symétrique de $$B$$ par rapport à la droite $$(AC)$$.*

<figure><img src="../../../.gitbook/assets/alg10-cerf-volant.png" alt="Construction du cerf-volant" width="400"><figcaption></figcaption></figure>

&#x20;

**Étape 1 — Les vecteurs**

$$\large \overrightarrow{AB} = \begin{pmatrix} 4 \\ 0 \\ -2 \end{pmatrix} \qquad \overrightarrow{AC} = \begin{pmatrix} 3 \\ -6 \\ -3 \end{pmatrix}$$

&#x20;

**Étape 2 — Projeter $$B$$ sur $$(AC)$$**

$$\large \overrightarrow{AB} \cdot \overrightarrow{AC} = 12 + 0 + 6 = 18$$

$$\large \overrightarrow{AC} \cdot \overrightarrow{AC} = 9 + 36 + 9 = 54$$

$$\large \overrightarrow{AS} = \frac{18}{54}\,\overrightarrow{AC} = \frac{1}{3}\,\overrightarrow{AC} = \begin{pmatrix} 1 \\ -2 \\ -1 \end{pmatrix}$$

$$\large S = A + \overrightarrow{AS} = (0, 1, 1)$$

&#x20;

**Étape 3 — Le symétrique**

$$\large D = 2S - B$$

$$\large D = (0 - 3,\ 2 - 3,\ 2 - 0) = (-3, -1, 2)$$

&#x20;

**Étape 4 — Contrôle** : $$[BD]$$ doit être perpendiculaire à $$(AC)$$.

$$\large \overrightarrow{BS} = (-3, -2, 1)$$

$$\large \overrightarrow{BS} \cdot \overrightarrow{AC} = -9 + 12 - 3 = 0 \ \checkmark$$

&#x20;

### Exemple 5 — Reconstruire un signal (Test 3)

*Trouver $$\vec{s} = \alpha_1\vec{s}_1 + \alpha_2\vec{s}_2$$ le plus proche de $$\vec{y}$$.*

$$\large \vec{y} = (-1, 2, 1, 4) \qquad \vec{s}_1 = (0, 2, -1, 0) \qquad \vec{s}_2 = (-1, 1, 2, 2)$$

&#x20;

**Étape 1 — Les cinq produits scalaires**

$$\large \vec{s}_1 \cdot \vec{s}_1 = 5 \qquad \vec{s}_1 \cdot \vec{s}_2 = 0 \qquad \vec{s}_2 \cdot \vec{s}_2 = 10$$

$$\large \vec{s}_1 \cdot \vec{y} = 3 \qquad \vec{s}_2 \cdot \vec{y} = 13$$

&#x20;

**Étape 2 — Le système.** Comme $$\vec{s}_1 \cdot \vec{s}_2 = 0$$, c'est le cas facile :

$$\large 5\,\alpha_1 = 3 \quad\Rightarrow\quad \alpha_1 = \frac{3}{5}$$

$$\large 10\,\alpha_2 = 13 \quad\Rightarrow\quad \alpha_2 = \frac{13}{10}$$

&#x20;

**Étape 3 — Le résultat**

$$\large \vec{s} = \frac{3}{5}\,\vec{s}_1 + \frac{13}{10}\,\vec{s}_2$$

$$\Large \vec{s} = \frac{1}{10}\begin{pmatrix} -13 \\ 25 \\ 20 \\ 26 \end{pmatrix}$$

<figure><img src="../../../.gitbook/assets/alg10-signal.png" alt="Reconstruction du signal" width="560"><figcaption><p>Les écarts en pointillés rouges sont les plus petits possibles.</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Projeté d'un point sur une droite (Test 3, 2023)

$$A(1, 3, 1)$$, $$B(3, 1, 1)$$ et $$C(0, 4, 3)$$. Trouver le projeté $$C'$$ de $$C$$ sur la droite $$(AB)$$, puis la distance de $$C$$ à cette droite.

<details>

<summary>Indice</summary>

$$\overrightarrow{AC'} = \dfrac{\overrightarrow{AC} \cdot \overrightarrow{AB}}{\overrightarrow{AB} \cdot \overrightarrow{AB}}\,\overrightarrow{AB}$$, puis distance $$= \lVert\overrightarrow{C'C}\rVert$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Vecteurs**

$$\large \overrightarrow{AB} = \begin{pmatrix} 2 \\ -2 \\ 0 \end{pmatrix} \qquad \overrightarrow{AC} = \begin{pmatrix} -1 \\ 1 \\ 2 \end{pmatrix}$$

&#x20;

**Étape 2 — Produits scalaires**

$$\large \overrightarrow{AC} \cdot \overrightarrow{AB} = -2 - 2 + 0 = -4$$

$$\large \overrightarrow{AB} \cdot \overrightarrow{AB} = 4 + 4 + 0 = 8$$

&#x20;

**Étape 3 — Projeté**

$$\large \overrightarrow{AC'} = \frac{-4}{8}\,\overrightarrow{AB} = \begin{pmatrix} -1 \\ 1 \\ 0 \end{pmatrix}$$

$$\large C' = A + \overrightarrow{AC'} = (0, 4, 1)$$

&#x20;

**Étape 4 — Distance**

$$\large \overrightarrow{C'C} = (0, 0, 2)$$

$$\large d = \lVert\overrightarrow{C'C}\rVert = 2$$

Contrôle :

$$\large \overrightarrow{C'C} \cdot \overrightarrow{AB} = 0 \ \checkmark$$

</details>

&#x20;

### Exercice 2 — Quel quadrilatère ? (Test 3)

$$A(1, 0, -1)$$, $$B(3, 1, 0)$$, $$C(1, 3, 2)$$, $$D(0, 1, 0)$$.

<details>

<summary>Indice</summary>

Cherche deux côtés proportionnels, puis teste les angles avec le produit scalaire.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Les côtés**

$$\large \overrightarrow{AB} = \begin{pmatrix} 2 \\ 1 \\ 1 \end{pmatrix} \quad \overrightarrow{BC} = \begin{pmatrix} -2 \\ 2 \\ 2 \end{pmatrix} \quad \overrightarrow{CD} = \begin{pmatrix} -1 \\ -2 \\ -2 \end{pmatrix} \quad \overrightarrow{DA} = \begin{pmatrix} 1 \\ -1 \\ -1 \end{pmatrix}$$

&#x20;

**Étape 2 — Parallèles**

$$\large \overrightarrow{BC} = -2\,\overrightarrow{DA}$$

Une seule paire parallèle : **trapèze**.

&#x20;

**Étape 3 — Isocèle ?**

$$\large \lVert\overrightarrow{AB}\rVert = \sqrt{6} \qquad \lVert\overrightarrow{CD}\rVert = 3$$

Longueurs différentes : pas isocèle.

&#x20;

**Étape 4 — Angle droit ?**

$$\large \overrightarrow{AB} \cdot \overrightarrow{BC} = -4 + 2 + 2 = 0$$

Angle droit en $$B$$ : c'est un **trapèze rectangle**.

</details>

&#x20;

### Exercice 3 — Meilleure approximation (Test 3, 2023)

$$\vec{v} = (4, 0, -4, 3)$$, $$\vec{a}_1 = (1, 0, -3, 1)$$, $$\vec{a}_2 = (-1, -1, 1, 2)$$. Le vecteur $$\vec{v}^* = 2\,\vec{a}_1 + \vec{a}_2$$ est-il la meilleure approximation de $$\vec{v}$$ dans $$\operatorname{span}(\vec{a}_1, \vec{a}_2)$$ ? Sinon, la calculer.

<details>

<summary>Indice</summary>

$$\vec{v}^*$$ est la meilleure approximation seulement si $$\vec{v} - \vec{v}^*$$ est perpendiculaire à $$\vec{a}_1$$ **et** à $$\vec{a}_2$$.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Tester $$\vec{v}^*$$**

$$\large \vec{v}^* = (1, -1, -5, 4)$$

$$\large \vec{v} - \vec{v}^* = (3, 1, 1, -1)$$

$$\large (\vec{v} - \vec{v}^*) \cdot \vec{a}_1 = 3 + 0 - 3 - 1 = -1 \neq 0$$

Le reste n'est pas perpendiculaire : **non**, ce n'est pas la meilleure approximation.

&#x20;

**Étape 2 — Les cinq produits scalaires**

$$\large \vec{a}_1 \cdot \vec{a}_1 = 11 \qquad \vec{a}_1 \cdot \vec{a}_2 = -2 \qquad \vec{a}_2 \cdot \vec{a}_2 = 7$$

$$\large \vec{a}_1 \cdot \vec{v} = 19 \qquad \vec{a}_2 \cdot \vec{v} = -2$$

&#x20;

**Étape 3 — Le système**

$$\large \begin{cases} 11\,\alpha_1 - 2\,\alpha_2 = 19 \\ -2\,\alpha_1 + 7\,\alpha_2 = -2 \end{cases}$$

&#x20;

**Étape 4 — Résoudre.** De la 2e ligne :

$$\large \alpha_1 = \frac{7\,\alpha_2 + 2}{2}$$

Dans la 1re (on multiplie tout par $$2$$) :

$$\large 11\,(7\,\alpha_2 + 2) - 4\,\alpha_2 = 38$$

$$\large 73\,\alpha_2 = 16$$

$$\large \alpha_2 = \frac{16}{73} \qquad \alpha_1 = \frac{129}{73}$$

&#x20;

**Résultat**

$$\Large \vec{w} = \frac{1}{73}\,(113,\ -16,\ -371,\ 161)$$

&#x20;

**Contrôle**

$$\large \vec{v} - \vec{w} = \frac{1}{73}\,(179,\ 16,\ 79,\ 58)$$

$$\large (\vec{v} - \vec{w}) \cdot \vec{a}_2 = \frac{-179 - 16 + 79 + 116}{73} = 0 \ \checkmark$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$\vec{u} \cdot \vec{v} = u_1v_1 + u_2v_2 + u_3v_3$$ : un **nombre**.
* Signe : $$> 0$$ aigu, $$= 0$$ perpendiculaire, $$< 0$$ obtus.
* Angle : $$\cos\theta = \dfrac{\vec{u} \cdot \vec{v}}{\lVert\vec{u}\rVert\,\lVert\vec{v}\rVert}$$, toujours entre $$-1$$ et $$1$$.
* Perpendiculaire à $$(a, b)$$ : $$(-b, a)$$.
* Ombre : $$\operatorname{proj}_{\vec{a}}(\vec{v}) = \dfrac{\vec{v} \cdot \vec{a}}{\vec{a} \cdot \vec{a}}\,\vec{a}$$. Le reste est perpendiculaire à $$\vec{a}$$.
* Projeté d'un point : $$H = A + \operatorname{proj}$$. Symétrique : $$S = 2H - P$$.
* Meilleure approximation : le reste est perpendiculaire à $$\vec{a}_1$$ et à $$\vec{a}_2$$, d'où deux équations.
{% endhint %}

&#x20;

### Questions de révision

1. Le produit scalaire de deux vecteurs est négatif. Que sais-tu de leur angle ?
2. Comment trouve-t-on un paramètre $$k$$ qui rend deux vecteurs perpendiculaires ?
3. Que représente $$\operatorname{proj}_{\vec{a}}(\vec{v})$$ sur un dessin ?
4. Comment calcule-t-on le symétrique d'un point par rapport à une droite ?
5. Dans quel cas peut-on calculer $$\alpha_1$$ et $$\alpha_2$$ séparément pour la meilleure approximation ?

&#x20;

**Suite** → [10 bis. Produit scalaire en pratique](10b-produit-scalaire-en-pratique.md) (corrigés de la série 6), puis [11. Produit vectoriel](11-produit-vectoriel-et-mixte.md).
