---
description: Les vecteurs expliqués simplement — coordonnées, « arrivée moins départ », opérations, Chasles, milieu et barycentre, combinaisons linéaires, indépendance, base, coordonnées dans une base et dimension.
icon: arrows-up-down-left-right
---

# 9. Vecteurs, combinaisons linéaires et bases

<mark style="color:blue;">**Un vecteur est un déplacement. Tout le chapitre revient à additionner des déplacements et à se demander lesquels sont vraiment différents.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Un vecteur se calcule par **« arrivée moins départ »** : $$\overrightarrow{AB} = B - A$$.
* On additionne et on multiplie **coordonnée par coordonnée**.
* Des vecteurs sont **indépendants** si aucun ne peut se fabriquer avec les autres.
* Une **base** = juste assez de vecteurs indépendants pour atteindre tout l'espace. Dans une base, chaque vecteur a des **coordonnées uniques**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Un vecteur, c'est un déplacement

&#x20;

Un vecteur dit **comment aller d'un point à un autre**. Il a trois informations :

* une **direction** (la droite sur laquelle il est posé) ;
* un **sens** (le côté où pointe la flèche) ;
* une **norme** (sa longueur).

Peu importe où on le dessine : deux flèches identiques déplacées sur la feuille sont **le même vecteur**.

&#x20;

On l'écrit en **colonne** :

$$\Large \vec{v} = \begin{pmatrix} v_1 \\ v_2 \\ v_3 \end{pmatrix}$$

&#x20;

### Le vecteur entre deux points

{% hint style="success" %}
**Règle d'or : arrivée moins départ.**

$$\Large \overrightarrow{AB} = B - A$$
{% endhint %}

&#x20;

Exemple avec $$A(1, 2)$$ et $$B(4, 6)$$ :

$$\large \overrightarrow{AB} = \begin{pmatrix} 4 - 1 \\ 6 - 2 \end{pmatrix}$$

$$\large \overrightarrow{AB} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$$

Pour aller de $$A$$ à $$B$$, on fait $$3$$ pas à droite et $$4$$ pas en haut.

&#x20;

### La norme (la longueur)

C'est Pythagore :

$$\Large \lVert\vec{v}\rVert = \sqrt{v_1^2 + v_2^2 + v_3^2}$$

&#x20;

Avec l'exemple :

$$\large \lVert\overrightarrow{AB}\rVert = \sqrt{3^2 + 4^2}$$

$$\large \lVert\overrightarrow{AB}\rVert = \sqrt{25} = 5$$

La distance entre $$A$$ et $$B$$ vaut $$5$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les trois opérations

&#x20;

<figure><img src="../../../.gitbook/assets/alg09b-operations.png" alt="Addition, soustraction et multiplication par un scalaire" width="780"><figcaption><p>Addition (parallélogramme), soustraction, multiplication par un nombre.</p></figcaption></figure>

&#x20;

Tout se fait **ligne par ligne**.

&#x20;

**Addition** : on met les flèches bout à bout.

$$\large \begin{pmatrix} 1 \\ 2 \end{pmatrix} + \begin{pmatrix} 3 \\ -1 \end{pmatrix} = \begin{pmatrix} 4 \\ 1 \end{pmatrix}$$

&#x20;

**Multiplication par un nombre** $$\lambda$$ : on étire la flèche. Si $$\lambda < 0$$, elle se retourne.

$$\large 3 \begin{pmatrix} 1 \\ 2 \end{pmatrix} = \begin{pmatrix} 3 \\ 6 \end{pmatrix} \qquad -1 \begin{pmatrix} 1 \\ 2 \end{pmatrix} = \begin{pmatrix} -1 \\ -2 \end{pmatrix}$$

&#x20;

**Soustraction** : on ajoute l'opposé.

$$\large \begin{pmatrix} 1 \\ 2 \end{pmatrix} - \begin{pmatrix} 3 \\ -1 \end{pmatrix} = \begin{pmatrix} -2 \\ 3 \end{pmatrix}$$

&#x20;

**Vecteur unitaire** (longueur $$1$$, même sens) : on divise par la norme.

$$\Large \hat{v} = \frac{\vec{v}}{\lVert\vec{v}\rVert}$$

$$\large \hat{v} = \frac{1}{5}\begin{pmatrix} 3 \\ 4 \end{pmatrix} = \begin{pmatrix} 0{,}6 \\ 0{,}8 \end{pmatrix}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · La relation de Chasles

&#x20;

Aller de $$A$$ à $$B$$, puis de $$B$$ à $$C$$, c'est aller de $$A$$ à $$C$$ :

$$\Large \overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$$

Les lettres du milieu **s'emboîtent** (le $$B$$ disparaît).

<figure><img src="../../../.gitbook/assets/alg09-chasles.png" alt="Arrivée moins départ et Chasles" width="720"><figcaption></figcaption></figure>

&#x20;

{% hint style="success" %}
**Méthode pour simplifier une somme de vecteurs**

1. Un signe moins retourne la flèche : $$-\overrightarrow{XY} = \overrightarrow{YX}$$.
2. On réordonne pour que les lettres s'emboîtent.
3. On contracte. Un trajet qui revient au départ vaut $$\vec{0}$$.
{% endhint %}

&#x20;

**Exemple** : simplifier $$\overrightarrow{AB} - \overrightarrow{AC} + \overrightarrow{DB} - \overrightarrow{DC}$$.

On retourne les deux vecteurs avec un moins :

$$\large \overrightarrow{AB} + \overrightarrow{CA} + \overrightarrow{DB} + \overrightarrow{CD}$$

On réordonne :

$$\large (\overrightarrow{CA} + \overrightarrow{AB}) + (\overrightarrow{CD} + \overrightarrow{DB})$$

On contracte :

$$\large \overrightarrow{CB} + \overrightarrow{CB} = 2\,\overrightarrow{CB}$$

&#x20;

### Résoudre une équation vectorielle

On la traite **comme une équation normale**. Avec des points, on exprime tout depuis **un même point de départ** (souvent $$A$$) grâce à Chasles.

&#x20;

**Exemple** : trouver $$M$$ tel que $$2\,\overrightarrow{MA} + 3\,\overrightarrow{BM} = \overrightarrow{AB}$$.

On écrit tout depuis $$A$$ :

$$\large \overrightarrow{MA} = -\overrightarrow{AM}$$

$$\large \overrightarrow{BM} = \overrightarrow{BA} + \overrightarrow{AM} = \overrightarrow{AM} - \overrightarrow{AB}$$

On remplace :

$$\large -2\,\overrightarrow{AM} + 3\,\overrightarrow{AM} - 3\,\overrightarrow{AB} = \overrightarrow{AB}$$

$$\large \overrightarrow{AM} = 4\,\overrightarrow{AB}$$

$$M$$ est sur la droite $$(AB)$$, quatre fois plus loin que $$B$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Points utiles : milieu, partage, barycentre, parallélogramme

&#x20;

| Situation | Formule |
| --------- | ------- |
| Milieu $$M$$ de $$[AB]$$ | $$M = \dfrac{A + B}{2}$$ |
| Point $$P$$ au $$k$$-ième du chemin de $$A$$ vers $$B$$ | $$P = A + k\,\overrightarrow{AB}$$ |
| Barycentre $$S$$ d'un triangle | $$S = \dfrac{A + B + C}{3}$$ |
| Parallélogramme $$ABCD$$ | $$\overrightarrow{AB} = \overrightarrow{DC}$$ et $$\overrightarrow{AD} = \overrightarrow{BC}$$ |

&#x20;

<figure><img src="../../../.gitbook/assets/alg09-barycentre.png" alt="Barycentre d'un triangle" width="420"><figcaption><p>Le barycentre S est à l'intersection des médianes.</p></figcaption></figure>

&#x20;

{% hint style="info" %}
**Partage d'un segment.** « $$P$$ coupe $$[DC]$$ dans les proportions $$1 : 3$$ » veut dire : on coupe $$[DC]$$ en $$1 + 3 = 4$$ morceaux et $$P$$ est après le premier.

$$\overrightarrow{DP} = \frac{1}{4}\,\overrightarrow{DC}$$
{% endhint %}

&#x20;

**Barycentre quand on ne connaît que des vecteurs.** On remplace $$B = A + \overrightarrow{AB}$$ et $$C = A + \overrightarrow{AC}$$ :

$$\large S = \frac{A + (A + \overrightarrow{AB}) + (A + \overrightarrow{AC})}{3}$$

$$\large S = A + \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$$

$$\Large A = S - \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Combinaison linéaire : une recette

&#x20;

Une **combinaison linéaire** de $$\vec{a}$$ et $$\vec{b}$$, c'est une recette : « tant de fois $$\vec{a}$$, plus tant de fois $$\vec{b}$$ ».

$$\Large \lambda\,\vec{a} + \mu\,\vec{b} \qquad (\lambda, \mu \text{ sont des nombres})$$

&#x20;

Exemple avec $$\vec{a} = (1, 0, 2)$$ et $$\vec{b} = (0, 1, -1)$$ :

$$\large 2\,\vec{a} + 3\,\vec{b} = \begin{pmatrix} 2 \\ 0 \\ 4 \end{pmatrix} + \begin{pmatrix} 0 \\ 3 \\ -3 \end{pmatrix}$$

$$\large 2\,\vec{a} + 3\,\vec{b} = \begin{pmatrix} 2 \\ 3 \\ 1 \end{pmatrix}$$

&#x20;

Le **span** (espace engendré) est **tout ce qu'on peut fabriquer** avec ces vecteurs, en essayant toutes les recettes :

$$\Large \operatorname{span}(\vec{a}, \vec{b}) = \left\{\lambda\,\vec{a} + \mu\,\vec{b}\right\}$$

* le span d'**un** vecteur non nul est une **droite** ;
* le span de **deux** vecteurs non colinéaires est un **plan**.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Indépendants ou dépendants ?

&#x20;

{% hint style="success" %}
**L'idée simple**

* **Dépendants** : au moins un vecteur se fabrique avec les autres. Il est **en trop**.
* **Indépendants** : aucun ne se fabrique avec les autres. Chacun apporte une **nouvelle direction**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/alg09-dependance.png" alt="Dépendance et indépendance" width="760"><figcaption></figcaption></figure>

&#x20;

La définition officielle dit la même chose : la seule recette qui donne $$\vec{0}$$ est « zéro fois chaque vecteur ».

$$\Large \lambda_1\vec{a}_1 + \lambda_2\vec{a}_2 + \lambda_3\vec{a}_3 = \vec{0} \implies \lambda_1 = \lambda_2 = \lambda_3 = 0$$

&#x20;

### Les tests à connaître

| Situation | Dépendants si… |
| --------- | -------------- |
| $$2$$ vecteurs | l'un est un multiple de l'autre (**colinéaires**) |
| $$2$$ vecteurs de $$\mathbb{R}^2$$ | $$a_1b_2 - a_2b_1 = 0$$ |
| $$3$$ vecteurs de $$\mathbb{R}^3$$ | ils sont dans un même plan (**coplanaires**) |
| plus de $$n$$ vecteurs dans $$\mathbb{R}^n$$ | **toujours** |
| un des vecteurs est $$\vec{0}$$ | **toujours** |

&#x20;

**Exemple du test dans le plan** : $$\vec{a} = (1, 2)$$ et $$\vec{b} = (2, -1)$$.

$$\large a_1b_2 - a_2b_1 = 1 \cdot (-1) - 2 \cdot 2$$

$$\large a_1b_2 - a_2b_1 = -5 \neq 0$$

Ils sont indépendants.

&#x20;

**Exemple avec trois vecteurs** : $$\vec{a} = (1, 0, 1)$$, $$\vec{b} = (0, 1, 1)$$, $$\vec{c} = (1, 1, 0)$$.

On cherche les recettes qui donnent $$\vec{0}$$ :

$$\large \alpha\,\vec{a} + \beta\,\vec{b} + \gamma\,\vec{c} = \vec{0}$$

Une équation par ligne :

$$\large \begin{cases} \alpha + \gamma = 0 \\ \beta + \gamma = 0 \\ \alpha + \beta = 0 \end{cases}$$

Les deux premières donnent $$\alpha = -\gamma$$ et $$\beta = -\gamma$$. Dans la troisième :

$$\large -\gamma - \gamma = 0$$

$$\large \gamma = 0 \quad\Rightarrow\quad \alpha = 0 \quad\text{et}\quad \beta = 0$$

Seule la recette nulle marche : ils sont **indépendants**.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Base et coordonnées dans une base

&#x20;

Une **base**, ce sont des vecteurs :

* **indépendants** (aucun en trop) ;
* **générateurs** (on peut fabriquer tous les vecteurs de l'espace).

&#x20;

| Espace | Une base contient | Condition |
| ------ | ----------------- | --------- |
| $$\mathbb{R}^2$$ | $$2$$ vecteurs | non colinéaires |
| $$\mathbb{R}^3$$ | $$3$$ vecteurs | non coplanaires |
| $$\mathbb{R}^n$$ | $$n$$ vecteurs | indépendants |

{% hint style="success" %}
**Raccourci** : dans $$\mathbb{R}^n$$, $$n$$ vecteurs indépendants forment **automatiquement** une base.
{% endhint %}

&#x20;

### Les coordonnées dans une base

Les **coordonnées** de $$\vec{v}$$ dans la base $$(\vec{a}, \vec{b})$$ sont les nombres de la recette :

$$\Large \vec{v} = \alpha\,\vec{a} + \beta\,\vec{b} \quad\Longleftrightarrow\quad [\vec{v}]_{\mathcal{B}} = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}$$

Changer de base change les coordonnées, **pas la flèche**.

&#x20;

{% hint style="success" %}
**Méthode**

1. Écrire $$\vec{v} = \alpha\,\vec{a} + \beta\,\vec{b}$$.
2. Écrire **une équation par ligne**.
3. Résoudre le système.
4. Contrôler en recalculant la recette.
{% endhint %}

&#x20;

**Exemple** : $$\vec{a} = (1, 2)$$, $$\vec{b} = (2, -1)$$, $$\vec{v} = (5, 0)$$.

$$\large \begin{pmatrix} 5 \\ 0 \end{pmatrix} = \alpha\begin{pmatrix} 1 \\ 2 \end{pmatrix} + \beta\begin{pmatrix} 2 \\ -1 \end{pmatrix}$$

Une équation par ligne :

$$\large \begin{cases} \alpha + 2\beta = 5 \\ 2\alpha - \beta = 0 \end{cases}$$

La deuxième donne :

$$\large \beta = 2\alpha$$

Dans la première :

$$\large \alpha + 4\alpha = 5$$

$$\large \alpha = 1 \qquad \beta = 2$$

$$\Large [\vec{v}]_{\mathcal{B}} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$

Contrôle :

$$\large 1 \cdot (1, 2) + 2 \cdot (2, -1) = (5, 0) \ \checkmark$$

&#x20;

### Lecture sur un dessin

Sur une grille construite avec $$\vec{a}_1$$ et $$\vec{a}_2$$, on **compte les pas**. Ici, pour atteindre le bout de $$\vec{v}$$, on recule de $$2$$ fois $$\vec{a}_1$$ et on avance de $$1$$ fois $$\vec{a}_2$$ :

$$\large \vec{v} = -2\,\vec{a}_1 + \vec{a}_2 \qquad [\vec{v}]_{\mathcal{B}} = \begin{pmatrix} -2 \\ 1 \end{pmatrix}$$

<figure><img src="../../../.gitbook/assets/alg09-base-graphique.png" alt="Lecture graphique dans une base" width="440"><figcaption><p>La grille oblique est construite sur les vecteurs de la base.</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · La dimension d'un span

&#x20;

La **dimension** = le nombre de directions **vraiment différentes**. C'est le nombre de vecteurs indépendants qu'on peut garder.

&#x20;

{% hint style="success" %}
**Méthode : on garde ou on jette**

1. On garde le premier vecteur (s'il n'est pas nul).
2. Pour chaque vecteur suivant, on se demande : **peut-on le fabriquer avec ceux qu'on a gardés ?**
   * Oui : on le jette (il n'apporte rien).
   * Non : on le garde.
3. La dimension = le nombre de vecteurs gardés.
{% endhint %}

&#x20;

**Exemple (Test 3A)** : dimension de $$V = \operatorname{span}(\vec{a}_1, \vec{a}_2, \vec{a}_3, \vec{a}_4)$$.

$$\large \vec{a}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \\ 1 \end{pmatrix} \quad \vec{a}_2 = \begin{pmatrix} -1 \\ 1 \\ 1 \\ -1 \end{pmatrix} \quad \vec{a}_3 = \begin{pmatrix} -1 \\ 4 \\ 2 \\ -1 \end{pmatrix} \quad \vec{a}_4 = \begin{pmatrix} 1 \\ 0 \\ -1 \\ 1 \end{pmatrix}$$

&#x20;

**Étape 1 — $$\vec{a}_1$$ et $$\vec{a}_2$$**

La 3e ligne de $$\vec{a}_1$$ vaut $$0$$, pas celle de $$\vec{a}_2$$ : ils ne sont pas multiples l'un de l'autre. On garde les deux.

&#x20;

**Étape 2 — $$\vec{a}_3$$ se fabrique-t-il ?**

On cherche $$\vec{a}_3 = \lambda_1\vec{a}_1 + \lambda_2\vec{a}_2$$. La 3e ligne donne :

$$\large 0 \cdot \lambda_1 + 1 \cdot \lambda_2 = 2 \quad\Rightarrow\quad \lambda_2 = 2$$

La 1re ligne donne :

$$\large \lambda_1 - \lambda_2 = -1 \quad\Rightarrow\quad \lambda_1 = 1$$

On vérifie les lignes 2 et 4 :

$$\large 2 \cdot 1 + 1 \cdot 2 = 4 \ \checkmark \qquad 1 \cdot 1 - 1 \cdot 2 = -1 \ \checkmark$$

Donc $$\vec{a}_3 = \vec{a}_1 + 2\,\vec{a}_2$$ : on le **jette**.

&#x20;

**Étape 3 — $$\vec{a}_4$$ se fabrique-t-il ?**

On cherche $$\vec{a}_4 = \lambda_1\vec{a}_1 + \lambda_2\vec{a}_2$$. La 3e ligne :

$$\large \lambda_2 = -1$$

La 2e ligne :

$$\large 2\lambda_1 + \lambda_2 = 0 \quad\Rightarrow\quad \lambda_1 = \frac{1}{2}$$

On vérifie la 1re ligne :

$$\large \lambda_1 - \lambda_2 = \frac{1}{2} + 1 = \frac{3}{2} \neq 1$$

Contradiction : impossible de le fabriquer. On le **garde**.

&#x20;

**Conclusion**

On a gardé $$\vec{a}_1$$, $$\vec{a}_2$$, $$\vec{a}_4$$ :

$$\Large \dim V = 3$$

* Les quatre vecteurs sont **dépendants** (sinon la dimension serait $$4$$).
* Ils ne forment **pas** une base de $$\mathbb{R}^4$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exemples d'examen pas à pas

&#x20;

### Exemple 1 — Compléter un parallélogramme (Test 3)

*$$ABCD$$ est un parallélogramme avec $$A(-1, -3)$$ et $$B(3, 5)$$. Le point $$P(4, 8)$$ est sur $$[DC]$$, dans les proportions $$3 : 1$$ (plus près de $$C$$). Trouver $$C$$ et $$D$$.*

&#x20;

**Étape 1 — Le côté connu.** Dans un parallélogramme, $$\overrightarrow{DC} = \overrightarrow{AB}$$ :

$$\large \overrightarrow{AB} = \begin{pmatrix} 3 - (-1) \\ 5 - (-3) \end{pmatrix} = \begin{pmatrix} 4 \\ 8 \end{pmatrix} = \overrightarrow{DC}$$

&#x20;

**Étape 2 — Le partage.** $$P$$ est aux $$\frac{3}{4}$$ du chemin de $$D$$ vers $$C$$ :

$$\large \overrightarrow{DP} = \frac{3}{4}\begin{pmatrix} 4 \\ 8 \end{pmatrix} = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$$

&#x20;

**Étape 3 — Le point $$D$$.** On recule depuis $$P$$ :

$$\large D = P - \overrightarrow{DP}$$

$$\large D = (4 - 3,\ 8 - 6) = (1, 2)$$

&#x20;

**Étape 4 — Le point $$C$$.** On avance depuis $$D$$ :

$$\large C = D + \overrightarrow{DC}$$

$$\large C = (1 + 4,\ 2 + 8) = (5, 10)$$

&#x20;

**Étape 5 — Contrôle.**

$$\large \overrightarrow{AD} = (2, 5) \qquad \overrightarrow{BC} = (2, 5) \ \checkmark$$

&#x20;

{% hint style="danger" %}
**Toujours vérifier que le parallélogramme n'est pas aplati** : $$\overrightarrow{AB}$$ et $$\overrightarrow{AD}$$ ne doivent pas être colinéaires. Ici :

$$4 \cdot 5 - 8 \cdot 2 = 4 \neq 0$$

Certaines variantes d'examen donnent un parallélogramme aplati : il faut alors le dire (voir l'exercice 1).
{% endhint %}

&#x20;

### Exemple 2 — Retrouver un triangle depuis son barycentre (Test 3)

*On connaît le barycentre $$S(3, 3, 2)$$ et deux côtés. Trouver $$A$$, $$B$$, $$C$$.*

$$\large \overrightarrow{AB} = \begin{pmatrix} -1 \\ -5 \\ -1 \end{pmatrix} \qquad \overrightarrow{AC} = \begin{pmatrix} -2 \\ -1 \\ 1 \end{pmatrix}$$

&#x20;

**Étape 1 — La formule** (section 04) :

$$\large A = S - \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$$

&#x20;

**Étape 2 — La somme, puis le tiers.**

$$\large \overrightarrow{AB} + \overrightarrow{AC} = \begin{pmatrix} -3 \\ -6 \\ 0 \end{pmatrix}$$

$$\large \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right) = \begin{pmatrix} -1 \\ -2 \\ 0 \end{pmatrix}$$

&#x20;

**Étape 3 — Les trois sommets.**

$$\large A = (3 + 1,\ 3 + 2,\ 2 - 0) = (4, 5, 2)$$

$$\large B = A + \overrightarrow{AB} = (3, 0, 1)$$

$$\large C = A + \overrightarrow{AC} = (2, 4, 3)$$

&#x20;

**Étape 4 — Contrôle.**

$$\large \frac{A + B + C}{3} = \left(\frac{9}{3},\ \frac{9}{3},\ \frac{6}{3}\right) = (3, 3, 2) = S \ \checkmark$$

&#x20;

### Exemple 3 — Coordonnées dans une base de $$\mathbb{R}^3$$ (Test 3A)

$$\large \vec{a}_1 = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix} \quad \vec{a}_2 = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} \quad \vec{a}_3 = \begin{pmatrix} 0 \\ 1 \\ 2 \end{pmatrix} \quad \vec{v} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$$

&#x20;

**Étape 1 — Le système** ($$\vec{v} = \lambda_1\vec{a}_1 + \lambda_2\vec{a}_2 + \lambda_3\vec{a}_3$$, une ligne à la fois) :

$$\large \begin{cases} \lambda_1 + \lambda_2 = 1 \\ -\lambda_1 + \lambda_2 + \lambda_3 = 0 \\ \lambda_1 + 2\lambda_3 = 0 \end{cases}$$

&#x20;

**Étape 2 — Tout exprimer avec $$\lambda_1$$.**

$$\large \lambda_2 = 1 - \lambda_1$$

$$\large \lambda_3 = -\frac{\lambda_1}{2}$$

&#x20;

**Étape 3 — Remplacer dans la 2e équation.**

$$\large -\lambda_1 + (1 - \lambda_1) - \frac{\lambda_1}{2} = 0$$

$$\large \frac{5}{2}\lambda_1 = 1$$

$$\large \lambda_1 = \frac{2}{5} \qquad \lambda_2 = \frac{3}{5} \qquad \lambda_3 = -\frac{1}{5}$$

&#x20;

**Résultat**

$$\Large [\vec{v}]_{\mathcal{B}} = \frac{1}{5}\begin{pmatrix} 2 \\ 3 \\ -1 \end{pmatrix}$$

La solution est **unique** : cela confirme que c'est bien une base.

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Exercices

&#x20;

### Exercice 1 — Parallélogramme piège

$$ABCD$$ est un parallélogramme avec $$A(-2, -3)$$ et $$B(2, 5)$$. Le point $$P(1, 3)$$ est sur $$[DC]$$, dans les proportions $$1 : 3$$ (plus près de $$D$$). Trouver $$C$$ et $$D$$.

<details>

<summary>Indice</summary>

$$\overrightarrow{DP} = \frac{1}{4}\,\overrightarrow{DC}$$. N'oublie pas le contrôle « aplati ».

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Côté et partage**

$$\large \overrightarrow{DC} = \overrightarrow{AB} = \begin{pmatrix} 4 \\ 8 \end{pmatrix}$$

$$\large \overrightarrow{DP} = \frac{1}{4}\begin{pmatrix} 4 \\ 8 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$

&#x20;

**Étape 2 — Les points**

$$\large D = P - \overrightarrow{DP} = (0, 1)$$

$$\large C = D + \overrightarrow{DC} = (4, 9)$$

&#x20;

**Étape 3 — Contrôle**

$$\large \overrightarrow{AD} = \begin{pmatrix} 2 \\ 4 \end{pmatrix} = \frac{1}{2}\,\overrightarrow{AB}$$

$$\overrightarrow{AD}$$ est colinéaire à $$\overrightarrow{AB}$$ : les quatre points sont **alignés**. Le parallélogramme est **aplati**, il faut le signaler.

<figure><img src="../../../.gitbook/assets/alg09-parallelogramme.png" alt="Parallélogramme aplati" width="380"><figcaption><p>Les quatre points sont alignés.</p></figcaption></figure>

</details>

&#x20;

### Exercice 2 — Barycentre

Le triangle $$ABC$$ a pour barycentre $$S(-2, 1, -1)$$, avec :

$$\large \overrightarrow{AB} = \begin{pmatrix} 6 \\ 3 \\ -4 \end{pmatrix} \qquad \overrightarrow{AC} = \begin{pmatrix} 0 \\ 6 \\ -2 \end{pmatrix}$$

Trouver $$A$$, $$B$$ et $$C$$.

<details>

<summary>Indice</summary>

$$A = S - \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$$

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Somme et tiers**

$$\large \overrightarrow{AB} + \overrightarrow{AC} = \begin{pmatrix} 6 \\ 9 \\ -6 \end{pmatrix}$$

$$\large \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AC}\right) = \begin{pmatrix} 2 \\ 3 \\ -2 \end{pmatrix}$$

&#x20;

**Étape 2 — Les sommets**

$$\large A = (-2 - 2,\ 1 - 3,\ -1 + 2) = (-4, -2, 1)$$

$$\large B = A + \overrightarrow{AB} = (2, 1, -3)$$

$$\large C = A + \overrightarrow{AC} = (-4, 4, -1)$$

&#x20;

**Étape 3 — Contrôle**

$$\large \frac{A + B + C}{3} = \left(\frac{-6}{3},\ \frac{3}{3},\ \frac{-3}{3}\right) = (-2, 1, -1) \ \checkmark$$

</details>

&#x20;

### Exercice 3 — Dans une base de $$\mathbb{R}^3$$

$$\vec{a} = (1, 0, 1)$$, $$\vec{b} = (0, 1, 1)$$, $$\vec{c} = (1, 1, 0)$$ forment une base (section 06). Trouver les coordonnées de $$\vec{u} = (3, 1, 2)$$ dans cette base.

<details>

<summary>Indice</summary>

Additionne les trois équations : tu obtiens $$\alpha + \beta + \gamma$$ d'un coup.

</details>

<details>

<summary>Solution</summary>

**Étape 1 — Le système**

$$\large \begin{cases} \alpha + \gamma = 3 \\ \beta + \gamma = 1 \\ \alpha + \beta = 2 \end{cases}$$

&#x20;

**Étape 2 — Additionner les trois lignes**

$$\large 2(\alpha + \beta + \gamma) = 6$$

$$\large \alpha + \beta + \gamma = 3$$

&#x20;

**Étape 3 — Retrancher chaque ligne de ce total**

$$\large \beta = 3 - 3 = 0$$

$$\large \alpha = 3 - 1 = 2$$

$$\large \gamma = 3 - 2 = 1$$

&#x20;

**Résultat**

$$\Large [\vec{u}]_{\mathcal{B}} = \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix}$$

Contrôle :

$$\large 2\,(1, 0, 1) + (1, 1, 0) = (3, 1, 2) \ \checkmark$$

</details>

&#x20;

### Exercice 4 — Vrai ou faux (Test 3A)

* a) Si $$\vec{a} + \vec{b} = \vec{c}$$, alors $$\vec{a}$$, $$\vec{b}$$, $$\vec{c}$$ sont dépendants.
* b) Si $$0\,\vec{a} + 0\,\vec{b} + 0\,\vec{c} = \vec{0}$$, alors $$\vec{a}$$, $$\vec{b}$$, $$\vec{c}$$ sont indépendants.
* c) Trois vecteurs de $$\mathbb{R}^2$$ sont toujours dépendants.
* d) Deux vecteurs de $$\mathbb{R}^3$$ engendrent un espace de dimension au plus $$2$$.
* e) $$\mathbb{R}^2$$ est un sous-espace de $$\mathbb{R}^3$$.

<details>

<summary>Solution</summary>

**a) Vrai.** $$\vec{c}$$ se fabrique avec $$\vec{a}$$ et $$\vec{b}$$ : il est en trop.

**b) Faux.** « Zéro fois chaque vecteur » donne toujours $$\vec{0}$$, pour n'importe quels vecteurs. Ça ne prouve rien.

**c) Vrai.** Plus de $$2$$ vecteurs dans $$\mathbb{R}^2$$ : toujours dépendants.

**d) Vrai.** Deux vecteurs donnent au plus deux directions.

**e) Faux.** Un vecteur de $$\mathbb{R}^2$$ a $$2$$ lignes, un vecteur de $$\mathbb{R}^3$$ en a $$3$$ : ce ne sont pas les mêmes objets.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$\overrightarrow{AB} = B - A$$, norme $$\sqrt{v_1^2 + v_2^2 + v_3^2}$$.
* Chasles : retourner les « moins », emboîter les lettres.
* Milieu $$\frac{A + B}{2}$$, barycentre $$\frac{A + B + C}{3}$$, partage $$A + k\,\overrightarrow{AB}$$.
* Indépendants = aucun vecteur en trop. Dans le plan : $$a_1b_2 - a_2b_1 \neq 0$$.
* Base = indépendants + on atteint tout. Coordonnées = les nombres de la recette, trouvés avec un système.
* Dimension = nombre de vecteurs gardés avec la méthode « on garde ou on jette ».
{% endhint %}

&#x20;

### Questions de révision

1. Comment calcule-t-on le vecteur $$\overrightarrow{AB}$$ à partir des points $$A$$ et $$B$$ ?
2. Que vaut $$\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA}$$ ? Pourquoi ?
3. Que veut dire « trois vecteurs sont dépendants », avec des mots simples ?
4. Pourquoi quatre vecteurs de $$\mathbb{R}^3$$ ne peuvent-ils jamais être indépendants ?
5. Quelle est la méthode pour trouver les coordonnées d'un vecteur dans une base ?

&#x20;

**Suite** → [9 bis. Vecteurs en pratique](09b-vecteurs-en-pratique.md) (corrigés de la série 5), puis [10. Produit scalaire](10-produit-scalaire-et-projection.md).
