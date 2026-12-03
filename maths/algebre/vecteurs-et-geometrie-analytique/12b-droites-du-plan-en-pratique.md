---
description: Les droites du plan en pratique — point d'ancrage, vecteur directeur et normal, les cinq écritures et les conversions, construire une droite parallèle ou perpendiculaire, appartenance, positions relatives, angle, projeté orthogonal et symétrique, distances, triangle, réalité virtuelle et robot mobile.
icon: chart-line
cover: https://placehold.co/1600x500/0f172a/f472b6?text=Droites+du+plan
coverY: 0
---

# 12 bis. Droites du plan en pratique

<mark style="color:blue;">**Les outils de la série 8 : lire une droite dans n'importe quelle écriture, la construire à partir de données, et calculer intersections, angles, projetés et distances.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Une droite = un **point d'ancrage** A (sa position) + une **direction** (vecteur directeur $$\vec{d}$$, ou vecteur normal $$\vec{n}$$).
* Dans $$ax + by + c = 0$$ : $$\vec{n} = (a, b)$$ est **normal**, $$\vec{d} = (-b, a)$$ est **directeur**.
* **Parallèle** à une droite : on garde son vecteur normal. **Perpendiculaire** : son vecteur normal devient notre vecteur directeur.
* Un point est sur une droite paramétrée s'il existe **une même valeur de t** pour toutes les coordonnées.
* Projeté orthogonal : $$H = A + \operatorname{proj}_{\vec{d}}(\overrightarrow{AP})$$. Distance : $$\frac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}}$$.

Prérequis : [12. Droites et plans](12-droites-et-plans.md) et [10 bis](10b-produit-scalaire-en-pratique.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Une droite, plusieurs écritures

&#x20;

Toutes les écritures décrivent **le même ensemble de points** ; chacune met en avant une information différente.

| Écriture | Forme | On lit directement |
| -------- | ----- | ------------------ |
| Vectorielle | $$\overrightarrow{OM} = \overrightarrow{OA} + t\vec{d}$$ | point A, direction $$\vec{d}$$ |
| Paramétrique | $$x = x_A + td_1, \ \ y = y_A + td_2$$ | point A, direction $$\vec{d}$$ |
| Symétrique | $$\frac{x - x_A}{d_1} = \frac{y - y_A}{d_2}$$ (si $$d_1d_2 \neq 0$$) | point A, direction $$\vec{d}$$ |
| Cartésienne (implicite) | $$ax + by + c = 0$$ | normale $$\vec{n} = (a, b)$$ |
| Explicite | $$y = mx + h$$ (pas pour une verticale) | pente m, ordonnée à l'origine h |

&#x20;

**D'où vient l'équation cartésienne ?** Un point M est sur la droite si le déplacement $$\overrightarrow{AM}$$ est perpendiculaire à la normale :

$$\Large \vec{n} \cdot \overrightarrow{AM} = 0 \iff a(x - x_A) + b(y - y_A) = 0$$

En développant, on obtient $$ax + by + c = 0$$ avec $$c = -(ax_A + by_A)$$.

&#x20;

**Le paramètre t** donne la position sur la droite : t = 0 donne A, t > 0 avance dans le sens de $$\vec{d}$$, t < 0 recule. Le choix de A et de $$\vec{d}$$ n'est pas unique : tout autre point de la droite et tout multiple non nul de $$\vec{d}$$ conviennent.

{% hint style="warning" %}
Multiplier **toute** l'équation $$ax + by + c = 0$$ par un nombre non nul ne change pas la droite ($$2x - 3y + 6 = 0$$ et $$-4x + 6y - 12 = 0$$ sont la même droite). Changer **seulement** c la déplace parallèlement à elle-même.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Passer d'une écriture à l'autre

&#x20;

{% hint style="success" %}
**Paramétrique → cartésienne**

1. Lire A et $$\vec{d} = (d_1, d_2)$$.
2. Prendre la normale $$\vec{n} = (d_2, -d_1)$$ (on échange et on change un signe).
3. Écrire $$\vec{n} \cdot \overrightarrow{AM} = 0$$ et développer.

**Cartésienne → paramétrique**

1. Trouver un point : poser x = 0 (ou y = 0) et calculer l'autre coordonnée.
2. Prendre $$\vec{d} = (-b, a)$$.

**Cartésienne → explicite** : isoler y (possible si b ≠ 0) ; $$m = -\frac{a}{b}$$.
{% endhint %}

&#x20;

### Exercice 1 de la série 8 : lire trois droites

&#x20;

$$d_1 : 3x - 2y + 6 = 0$$, $$d_2 : x = 4 - 3t,\ y = -1 + 2t$$, $$d_3 : y = -\frac{1}{2}x + 3$$.

| | $$d_1$$ | $$d_2$$ | $$d_3$$ |
| - | ------- | ------- | ------- |
| Point d'ancrage | (0, 3) (x = 0) | (4, −1) (t = 0) | (0, 3) (x = 0) |
| Vecteur directeur | (2, 3) | (−3, 2) | (2, −1) (pente −1/2) |
| Vecteur normal | (3, −2) | (2, 3) | (1, 2) |
| Un 2e point | (−2, 0) | (1, 1) (t = 1) | (2, 2) |
| Paramétrique | $$(0, 3) + t(2, 3)$$ | (donnée) | $$(0, 3) + t(2, -1)$$ |
| Cartésienne | (donnée) | $$2x + 3y - 5 = 0$$ | $$x + 2y - 6 = 0$$ |

&#x20;

**Détail pour $$d_2$$** : normale (2, 3), donc $$2(x - 4) + 3(y + 1) = 0$$, soit $$2x + 3y - 5 = 0$$. Pour $$d_3$$ : on multiplie par 2 et on passe tout à gauche, $$2y = -x + 6 \iff x + 2y - 6 = 0$$.

&#x20;

**e) Parallèles ou perpendiculaires ?** On compare les directeurs :

* $$d_1$$ et $$d_2$$ : $$(2, 3) \cdot (-3, 2) = -6 + 6 = 0$$, donc **perpendiculaires** ;
* $$d_1$$ et $$d_3$$ : déterminant $$2 \cdot (-1) - 3 \cdot 2 = -8 \neq 0$$ (pas parallèles), produit scalaire $$4 - 3 = 1 \neq 0$$ (pas perpendiculaires) ;
* $$d_2$$ et $$d_3$$ : déterminant $$(-3)(-1) - 2 \cdot 2 = -1 \neq 0$$, produit scalaire $$-8 \neq 0$$ : ni l'un ni l'autre.

**f) P(2, 6)** : $$3 \cdot 2 - 2 \cdot 6 + 6 = 0$$, donc $$P \in d_1$$. Pour $$d_2$$ : $$4 + 18 - 5 \neq 0$$. Pour $$d_3$$ : $$2 + 12 - 6 \neq 0$$. P n'est que sur $$d_1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Construire une droite à partir de données

&#x20;

{% hint style="success" %}
**Les deux réflexes**

* **Parallèle** à $$ax + by + c = 0$$ : même normale, on écrit $$ax + by + c' = 0$$ et on trouve c' avec le point.
* **Perpendiculaire** à $$ax + by + c = 0$$ : la normale (a, b) de la droite donnée devient notre **vecteur directeur**.
{% endhint %}

&#x20;

### Exercice 2 de la série 8

&#x20;

**a) Par A(−2, 3) et B(4, −1).** $$\overrightarrow{AB} = (6, -4)$$, qu'on simplifie en $$\vec{d} = (3, -2)$$. Paramétrique : $$(-2, 3) + t(3, -2)$$. Normale (2, 3) : $$2(x + 2) + 3(y - 3) = 0$$, soit $$\color{#2F9E44}2x + 3y - 5 = 0$$. Contrôle avec B : $$8 - 3 - 5 = 0$$.

**b) Par C(1, −2), parallèle à $$\vec{u} = (3, 5)$$.** Paramétrique : $$(1, -2) + t(3, 5)$$. Normale (5, −3) : $$5(x - 1) - 3(y + 2) = 0$$, soit $$\color{#2F9E44}5x - 3y - 11 = 0$$.

**c) Par D(4, 1), de normale (2, −3).** $$2(x - 4) - 3(y - 1) = 0$$, soit $$\color{#2F9E44}2x - 3y - 5 = 0$$. Directeur (3, 2) : $$(4, 1) + t(3, 2)$$.

**d) Par E(−1, 4), parallèle à $$2x - y + 7 = 0$$.** On garde la normale : $$2x - y + c = 0$$, et E donne $$-2 - 4 + c = 0$$, $$c = 6$$. Donc $$\color{#2F9E44}2x - y + 6 = 0$$, paramétrique $$(-1, 4) + t(1, 2)$$.

**e) Par F(3, 0), perpendiculaire à $$x + 4y - 2 = 0$$.** La normale (1, 4) devient le directeur, la nouvelle normale est (4, −1) : $$4(x - 3) - y = 0$$, soit $$\color{#2F9E44}4x - y - 12 = 0$$, paramétrique $$(3, 0) + t(1, 4)$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Appartenance et points particuliers

&#x20;

{% hint style="danger" %}
Pour une droite **paramétrée**, il faut **la même valeur de t** dans toutes les équations. Trouver t = 1 dans la première et t = 3 dans la seconde prouve que le point **n'est pas** sur la droite.
{% endhint %}

&#x20;

### Exercice 3 de la série 8

&#x20;

$$d : (x, y) = (-3, 2) + t(4, -3)$$.

**a)** t = −1 : (−7, 5) ; t = 0 : (−3, 2) ; t = 2 : (5, −4).

**b)** P(5, −4) : la 1re coordonnée donne t = 2, et la 2e donne bien 2 − 6 = −4. Donc $$P \in d$$. Q(1, 0) : la 1re donne t = 1, mais alors y = 2 − 3 = −1 ≠ 0. Donc $$Q \notin d$$.

**c) Axes.** Axe des abscisses (y = 0) : $$2 - 3t = 0$$, $$t = \frac{2}{3}$$, $$x = -3 + \frac{8}{3} = -\frac{1}{3}$$, d'où le point $$\left(-\frac{1}{3}, 0\right)$$. Axe des ordonnées (x = 0) : $$t = \frac{3}{4}$$, $$y = 2 - \frac{9}{4} = -\frac{1}{4}$$, d'où le point $$\left(0, -\frac{1}{4}\right)$$.

**d)** Normale (3, 4) : $$3(x + 3) + 4(y - 2) = 0$$, soit $$3x + 4y + 1 = 0$$. Explicite : $$y = -\frac{3}{4}x - \frac{1}{4}$$ (on retrouve l'ordonnée à l'origine du c).

**e)** Une autre paramétrisation : partir de (5, −4) avec le directeur (−8, 6), soit $$(5, -4) + s(-8, 6)$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Positions relatives et intersection

&#x20;

{% hint style="success" %}
**Décider en deux étapes**

1. **Comparer les directions** : déterminant des directeurs $$d_{1x}d_{2y} - d_{1y}d_{2x}$$ (c'est le produit vectoriel du plan, voir [11 bis](11b-produit-vectoriel-en-pratique.md)). Non nul : **sécantes**.
2. S'il est nul (directions parallèles) : tester **un point** de la première dans la seconde. Il y est : **confondues** ; sinon : **parallèles distinctes**.
{% endhint %}

&#x20;

### Exercice 4 de la série 8

&#x20;

**I.** $$d_1 : x + 2y - 7 = 0$$ et $$d_2 : 3x - y - 7 = 0$$. Directeurs (−2, 1) et (1, 3) : déterminant $$-6 - 1 = -7 \neq 0$$, **sécantes**. De $$d_2$$, $$y = 3x - 7$$ ; dans $$d_1$$ : $$x + 6x - 14 - 7 = 0$$, $$x = 3$$, $$y = 2$$. Intersection <mark style="color:green;">I(3, 2)</mark>.

**II.** $$d_3 : 2x - 4y + 5 = 0$$ et $$d_4 : x - 2y - 3 = 0$$. Normales (2, −4) = 2 · (1, −2) : **parallèles**. En multipliant $$d_4$$ par 2 : $$2x - 4y - 6 = 0$$, qui diffère de $$d_3$$ par la constante. **Parallèles distinctes**, pas d'intersection.

**III.** $$d_5 : (1, -3) + t(2, 1)$$ et $$d_6 : (5, -1) + s(-4, -2)$$. Directeurs : $$(-4, -2) = -2 \cdot (2, 1)$$, parallèles. Le point (5, −1) est-il sur $$d_5$$ ? $$1 + 2t = 5$$ donne t = 2, et $$-3 + 2 = -1$$ : oui. **Confondues**.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · L'angle entre deux droites

&#x20;

Une droite n'a pas de sens : $$\vec{d}$$ et $$-\vec{d}$$ décrivent la même. On prend donc le **plus petit** angle, grâce à une valeur absolue :

$$\Large \cos\alpha = \frac{|\vec{d}_1 \cdot \vec{d}_2|}{\lVert\vec{d}_1\rVert\,\lVert\vec{d}_2\rVert} \qquad 0 \leq \alpha \leq \frac{\pi}{2}$$

&#x20;

### Exercice 5 de la série 8

&#x20;

$$d_1 : 2x - y + 1 = 0$$ a pour directeur (1, 2) ; $$d_2$$ a pour directeur (2, 1).

$$\large \cos\alpha = \frac{|2 + 2|}{\sqrt{5}\sqrt{5}} = \frac{4}{5} \qquad \alpha \approx \color{#2F9E44}36{,}9°$$

Produit scalaire 4 ≠ 0 : pas perpendiculaires.

**d)** Un directeur à 45° de l'axe des x est (1, 1), soit une pente 1. Par A(2, 1) : $$y - 1 = 1 \cdot (x - 2)$$, donc $$d_3 : y = x - 1$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Projeté orthogonal et symétrique

&#x20;

Le **projeté orthogonal** H de P sur la droite $$d : A + t\vec{d}$$ est le point de d le plus proche de P. Il est caractérisé par $$H \in d$$ et $$\overrightarrow{HP} \perp \vec{d}$$. On le calcule avec la projection de [10](10-produit-scalaire-et-projection.md) :

$$\Large \overrightarrow{AH} = \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\,\vec{d} \qquad H = A + \overrightarrow{AH}$$

Le **symétrique** S de P par rapport à d est de l'autre côté, à la même distance : H est le milieu de [PS], donc $$S = 2H - P$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg12b-projete.png" alt="Projeté orthogonal et symétrique" width="520"><figcaption><p>H est le pied de la perpendiculaire menée de P ; S est le symétrique de P.</p></figcaption></figure>

&#x20;

### Exercice 6 de la série 8

&#x20;

P(6, 5) et $$d : (1, -1) + t(2, 1)$$.

**a)** $$\overrightarrow{AP} = (5, 6)$$.

**b)** $$\overrightarrow{AP} \cdot \vec{d} = 10 + 6 = 16$$, $$\vec{d} \cdot \vec{d} = 5$$ : $$\overrightarrow{AH} = \frac{16}{5}(2, 1) = \left(\frac{32}{5}, \frac{16}{5}\right)$$.

**c)** $$H = \left(1 + \frac{32}{5}, -1 + \frac{16}{5}\right) = \color{#2F9E44}\left(\frac{37}{5}, \frac{11}{5}\right)$$.

**d)** $$H \in d$$ (c'est le point de paramètre $$t = \frac{16}{5}$$). $$\overrightarrow{HP} = \left(-\frac{7}{5}, \frac{14}{5}\right)$$ et $$\overrightarrow{HP} \cdot \vec{d} = -\frac{14}{5} + \frac{14}{5} = 0$$.

**e)** $$S = 2H - P = \left(\frac{74}{5} - 6, \frac{22}{5} - 5\right) = \color{#2F9E44}\left(\frac{44}{5}, -\frac{3}{5}\right)$$.

Au passage, la distance de P à d vaut $$\lVert\overrightarrow{HP}\rVert = \frac{\sqrt{49 + 196}}{5} = \frac{7}{\sqrt{5}} \approx 3{,}13$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Distances

&#x20;

**Point-droite**, deux formules qui donnent la même valeur :

$$\Large \operatorname{dist}(P, d) = \frac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}} = \frac{\lVert\overrightarrow{AP} \times \vec{d}\rVert}{\lVert\vec{d}\rVert}$$

La première vient de la projection de $$\overrightarrow{AP}$$ sur la normale ; la seconde de « aire = base × hauteur » (avec une 3e coordonnée nulle, le produit vectoriel devient le déterminant).

**Droite-droite** : 0 si elles se coupent ou sont confondues ; si elles sont parallèles distinctes, c'est la distance d'un point de l'une à l'autre. Avec la **même** normale, $$\operatorname{dist}(d_1, d_2) = \frac{|c_2 - c_1|}{\sqrt{a^2 + b^2}}$$.

&#x20;

### Exercice 7 de la série 8

&#x20;

P(4, −2), $$d_1 : 3x + 4y - 12 = 0$$, $$d_2 : 3x + 4y + 8 = 0$$.

**a)** $$\operatorname{dist}(P, d_1) = \frac{|12 - 8 - 12|}{5} = \frac{8}{5} = 1{,}6$$.

**b)** Avec A(4, 0) ∈ $$d_1$$, $$\overrightarrow{AP} = (0, -2)$$ et $$\vec{d}_1 = (-4, 3)$$ : déterminant $$0 \cdot 3 - (-2)(-4) = -8$$, donc $$\frac{|-8|}{5} = 1{,}6$$. Même résultat.

**c)** Même normale (3, 4), constantes différentes : parallèles distinctes.

**d)** $$\frac{|8 - (-12)|}{5} = 4$$, ou avec le point (0, −2) de $$d_2$$ : $$\frac{|0 - 8 - 12|}{5} = 4$$.

**e)** Les parallèles à $$d_1$$ s'écrivent $$3x + 4y + c = 0$$. On veut $$\frac{|c + 12|}{5} = 2$$, donc $$c + 12 = \pm 10$$ : $$\color{#2F9E44}3x + 4y - 2 = 0$$ et $$\color{#2F9E44}3x + 4y - 22 = 0$$, une de chaque côté.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Le triangle formé par trois droites (exercice 8)

&#x20;

$$d_1 : y = x + 1$$, $$d_2 : y = -2x + 7$$, $$d_3 : y = \frac{1}{2}x - 2$$.

<figure><img src="../../../.gitbook/assets/alg12b-triangle.png" alt="Triangle formé par trois droites" width="480"><figcaption><p>Les sommets sont les intersections deux à deux.</p></figcaption></figure>

**a) Sommets** (on égale les deux expressions de y) :

* $$A = d_1 \cap d_2$$ : $$x + 1 = -2x + 7$$, $$x = 2$$ : <mark style="color:green;">A(2, 3)</mark> ;
* $$B = d_2 \cap d_3$$ : $$-2x + 7 = \frac{1}{2}x - 2$$, $$x = \frac{18}{5}$$ : <mark style="color:green;">B(3,6 ; −0,2)</mark> ;
* $$C = d_3 \cap d_1$$ : $$\frac{1}{2}x - 2 = x + 1$$, $$x = -6$$ : <mark style="color:green;">C(−6, −5)</mark>.

**c) Longueurs** : $$\overrightarrow{AB} = (1{,}6;\ -3{,}2)$$, $$AB = \sqrt{12{,}8} \approx 3{,}58$$ ; $$\overrightarrow{BC} = (-9{,}6;\ -4{,}8)$$, $$BC = \sqrt{115{,}2} \approx 10{,}73$$ ; $$\overrightarrow{CA} = (8, 8)$$, $$CA = 8\sqrt{2} \approx 11{,}31$$.

**d) Aire** avec le déterminant de $$\overrightarrow{AB}$$ et $$\overrightarrow{AC} = (-8, -8)$$ :

$$\large \frac{1}{2}\left|1{,}6 \cdot (-8) - (-3{,}2)(-8)\right| = \frac{1}{2}|-12{,}8 - 25{,}6| = \color{#2F9E44}19{,}2$$

**e) Contrôle** : la hauteur issue de A est sa distance à $$d_3$$, qui s'écrit $$x - 2y - 4 = 0$$ : $$\frac{|2 - 6 - 4|}{\sqrt{5}} = \frac{8}{\sqrt{5}}$$. Puis $$\frac{1}{2} \cdot BC \cdot h = \frac{1}{2} \cdot 4{,}8\sqrt{5} \cdot \frac{8}{\sqrt{5}} = 19{,}2$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · Applications : réalité virtuelle et robot mobile

&#x20;

### Exercice 9 : éviter un bureau en réalité virtuelle

&#x20;

Le casque passe en A(1, 1) puis B(5, 3) ; le bord du bureau est $$b : x + 2y - 14 = 0$$.

**a)** Trajectoire orientée de A vers B : $$(1, 1) + t(4, 2)$$, t ≥ 0 (t = 1 en B).

**b)** $$(4, 2) \cdot (1, 2) = 8 \neq 0$$ : la direction n'est pas perpendiculaire à la normale du bureau, donc la trajectoire **n'est pas parallèle** au bord.

**c)** On injecte : $$(1 + 4t) + 2(1 + 2t) - 14 = 0$$, $$8t = 11$$, $$t = \frac{11}{8}$$. Contact en $$C = (6{,}5;\ 3{,}75)$$. Comme t > 1, c'est **après** B : la personne va bien heurter le bureau.

**d)** Directeurs (2, 1) et (−2, 1) : $$\cos\alpha = \frac{|-4 + 1|}{5} = \frac{3}{5}$$, $$\alpha \approx 53{,}1°$$.

**e)** Trajectoire en cartésienne : normale (1, −2), $$x - 2y + 1 = 0$$. Distance de P(4, 4) : $$\frac{|4 - 8 + 1|}{\sqrt{5}} = \frac{3}{\sqrt{5}} \approx 1{,}34$$ m.

**f)** $$BC = \lVert(1{,}5;\ 0{,}75)\rVert \approx 1{,}68$$ m, soit $$\frac{1{,}68}{1{,}5} \approx 1{,}12$$ s avant le choc.

&#x20;

### Exercice 10 : un robot face à une zone confidentielle

&#x20;

Trajectoire $$r : (-2, 1) + t(3, 2)$$, t ≥ 0. Zone interdite : $$2x - y - 8 \geq 0$$. Capteur S(4, 6), à éviter à moins de 1,2 m.

<figure><img src="../../../.gitbook/assets/alg12b-robot.png" alt="Robot mobile et zone interdite" width="520"><figcaption><p>La trajectoire entre dans la zone grisée et passe trop près du capteur S.</p></figcaption></figure>

**a)** Au départ, $$2(-2) - 1 - 8 = -13 < 0$$ : hors de la zone. Sur la trajectoire, $$2(-2 + 3t) - (1 + 2t) - 8 = 4t - 13$$. Il s'annule en $$t = \frac{13}{4}$$, au point $$\left(\frac{31}{4}, \frac{15}{2}\right)$$, et devient **positif** ensuite : le robot **entre** dans la zone.

{% hint style="info" %}
**Le signe de $$ax + by + c$$** indique de quel côté de la droite on se trouve : tous les points d'un même côté donnent le même signe. C'est ce qui définit un **demi-plan**.
{% endhint %}

**b)** Directeurs (3, 2) et (1, 2) (le bord a pour normale (2, −1)) : $$\cos\alpha = \frac{7}{\sqrt{13}\sqrt{5}}$$, $$\alpha \approx 29{,}7°$$.

**c)** $$\overrightarrow{AS} = (6, 5)$$, $$\overrightarrow{AS} \cdot \vec{d} = 28$$, $$\vec{d} \cdot \vec{d} = 13$$ : $$H = (-2, 1) + \frac{28}{13}(3, 2) = \left(\frac{58}{13}, \frac{69}{13}\right) \approx (4{,}46;\ 5{,}31)$$.

**d)** En cartésienne, $$r : 2x - 3y + 7 = 0$$. $$\operatorname{dist}(S, r) = \frac{|8 - 18 + 7|}{\sqrt{13}} = \frac{3}{\sqrt{13}} \approx 0{,}83$$ m < 1,2 m : **contrainte non respectée**.

**e)** Parallèle par P(0, −2) : $$2x - 3y + c = 0$$ avec $$6 + c = 0$$, soit $$2x - 3y - 6 = 0$$, paramétrique $$(0, -2) + t(3, 2)$$. Distance à r : $$\frac{|-6 - 7|}{\sqrt{13}} = \sqrt{13} \approx 3{,}61$$ m.

**f)** On veut $$\frac{|8 - 18 + c|}{\sqrt{13}} = 1{,}2$$, donc $$c = 10 \pm 1{,}2\sqrt{13}$$ : $$c \approx 14{,}33$$ ou $$c \approx 5{,}67$$. Deux droites conviennent, une de chaque côté du capteur.

&#x20;

***

&#x20;

## <mark style="color:purple;">11</mark> · Exercices

&#x20;

### Exercice 1 — Conversions et perpendiculaire

$$d : (x, y) = (2, -1) + t(1, 3)$$.

a) Écrire d en cartésienne puis en explicite. b) Donner la droite perpendiculaire à d passant par O.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) Normale (3, −1). b) Le directeur (1, 3) de d devient la normale de la perpendiculaire.

</details>

<details>

<summary>Solution détaillée</summary>

<mark style="color:orange;">a)</mark> $$3(x - 2) - (y + 1) = 0$$, soit $$3x - y - 7 = 0$$, et $$y = 3x - 7$$.

<mark style="color:orange;">b)</mark> Normale (1, 3), passe par O : $$x + 3y = 0$$, soit $$y = -\frac{1}{3}x$$. Les pentes 3 et $$-\frac{1}{3}$$ ont pour produit −1, signe de perpendicularité.

</details>

&#x20;

### Exercice 2 — Projeté et distance

Projeter P(3, 4) sur $$d : x - y + 1 = 0$$ et calculer la distance.

<details>

<summary>Cliquez pour voir l'indice</summary>

Point d'ancrage A(0, 1), directeur (1, 1).

</details>

<details>

<summary>Solution détaillée</summary>

$$\overrightarrow{AP} = (3, 3)$$, $$\overrightarrow{AP} \cdot \vec{d} = 6$$, $$\vec{d} \cdot \vec{d} = 2$$, donc $$H = (0, 1) + 3(1, 1) = (3, 4)$$. H = P : le point est **sur** la droite ($$3 - 4 + 1 = 0$$), et la distance vaut 0. Toujours tester l'appartenance d'abord.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">12</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$ax + by + c = 0$$ : normale (a, b), directeur (−b, a). Paramétrique → cartésienne avec $$\vec{n} \cdot \overrightarrow{AM} = 0$$.
* Parallèle : même normale. Perpendiculaire : la normale donnée devient le directeur.
* Appartenance à une droite paramétrée : une même valeur de t partout.
* Position relative : déterminant des directeurs, puis test d'un point.
* Angle : $$\cos\alpha = \frac{|\vec{d}_1 \cdot \vec{d}_2|}{\lVert\vec{d}_1\rVert\lVert\vec{d}_2\rVert}$$, toujours entre 0 et 90°.
* Projeté $$H = A + \frac{\overrightarrow{AP} \cdot \vec{d}}{\vec{d} \cdot \vec{d}}\vec{d}$$, symétrique $$S = 2H - P$$.
* Distance $$\frac{|ax_P + by_P + c|}{\sqrt{a^2 + b^2}}$$ ; son signe sans valeur absolue dit de quel côté on est.
{% endhint %}

&#x20;

**Suite** → [12 ter. Droites et plans de l'espace en pratique](12c-droites-et-plans-de-l-espace.md).
