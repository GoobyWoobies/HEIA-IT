---
description: Les premières notions sur les nombres complexes — puissances de j, égalité de deux complexes, plan de Gauss, module et distance, argument principal, conversions, addition et soustraction vues comme des déplacements.
icon: seedling
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Premi%C3%A8res+notions
coverY: 0
---

# 7 bis. Premières notions : puissances de j, distance et déplacements

<mark style="color:blue;">**Les bases qui manquaient pour la série 10 : calculer avec j, lire un complexe comme un point, mesurer une distance et voir l'addition comme un déplacement.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* Les puissances de $$j$$ **tournent en rond** : $$1, j, -1, -j$$, puis on recommence. Pour $$j^n$$, seul le **reste de** $$n$$ **divisé par 4** compte.
* Deux complexes sont égaux quand leurs **parties réelles** sont égales **et** leurs **parties imaginaires** aussi : une égalité complexe donne **deux** équations réelles.
* $$|z - w|$$ est la **distance** entre les points $$z$$ et $$w$$ du plan de Gauss.
* L'**argument principal** est l'angle choisi dans $$]-\pi\,;\,\pi]$$. On le trouve avec un angle de référence et le quadrant.
* Additionner un complexe, c'est **déplacer** un point. $$z_2 - z_1$$ est le **déplacement qui mène de** $$z_1$$ **à** $$z_2$$.

Ce chapitre se lit **avant** [7. Nombres complexes : formes et opérations](07-nombres-complexes.md).
{% endhint %}

{% hint style="warning" %}
**Notation** : la série 10 écrit l'unité imaginaire $$i$$. À la HEIA (et dans ces notes), on écrit $$j$$, car $$i$$ désigne le courant électrique. C'est le même nombre : $$j^2 = -1$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les puissances de j tournent en rond

&#x20;

Tout part d'une seule règle : $$j^2 = -1$$. En multipliant par $$j$$ à chaque fois :

$$\Large j^0 = 1 \qquad j^1 = j \qquad j^2 = -1 \qquad j^3 = j^2 \cdot j = -j \qquad j^4 = j^2 \cdot j^2 = 1$$

Arrivé à $$j^4 = 1$$, on est **revenu au départ**, et le cycle recommence :

$$\large j^5 = j \qquad j^6 = -1 \qquad j^7 = -j \qquad j^8 = 1 \qquad \dots$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-puissances-j.png" alt="Les puissances de j sur le cercle" width="420"><figcaption><p>Multiplier par j fait tourner le point d'un quart de tour : 1 → j → −1 → −j → 1.</p></figcaption></figure>

&#x20;

**Pourquoi un quart de tour ?** Le nombre $$j$$ a pour module $$1$$ et pour argument $$\frac{\pi}{2}$$. Multiplier par $$j$$ ajoute donc $$\frac{\pi}{2}$$ à l'argument sans changer la longueur (règle du produit, [chapitre 7](07-nombres-complexes.md)). Quatre quarts de tour font un tour complet.

&#x20;

{% hint style="success" %}
**Méthode pour $$j^n$$**

1. Diviser $$n$$ par $$4$$ et garder le **reste** $$r$$ (qui vaut $$0$$, $$1$$, $$2$$ ou $$3$$).
2. $$j^n = j^r$$, car chaque paquet de 4 vaut $$j^4 = 1$$.

| Reste $$r$$ | $$0$$ | $$1$$ | $$2$$ | $$3$$ |
| ----------- | ----- | ----- | ----- | ----- |
| $$j^n$$ | $$1$$ | $$j$$ | $$-1$$ | $$-j$$ |
{% endhint %}

&#x20;

### Exercice 1 de la série 10

&#x20;

**a) Les puissances**

$$\large 27 = 4 \cdot 6 + 3 \quad\Rightarrow\quad j^{27} = j^3 = -j$$

$$\large 42 = 4 \cdot 10 + 2 \quad\Rightarrow\quad j^{42} = j^2 = -1$$

$$\large 73 = 4 \cdot 18 + 1 \quad\Rightarrow\quad j^{73} = j$$

$$\large 100 = 4 \cdot 25 + 0 \quad\Rightarrow\quad j^{100} = 1$$

&#x20;

**b) Mettre sous la forme $$a + bj$$**

On regroupe les nombres « sans $$j$$ » d'un côté et les « avec $$j$$ » de l'autre, comme on regroupe les $$x$$ dans un polynôme.

$$\large 3 + 2j - 5 + 7j = (3 - 5) + (2 + 7)\,j = -2 + 9j$$

$$\large 4 - 3j - (1 + 5j) = 4 - 3j - 1 - 5j = 3 - 8j$$

Dans le dernier, on remplace d'abord $$j^2$$ par $$-1$$ :

$$\large 2j^2 - 3j + 6 = 2 \cdot (-1) - 3j + 6 = 4 - 3j$$

&#x20;

**c) Parties réelle et imaginaire**

| Nombre | $$\operatorname{Re}$$ | $$\operatorname{Im}$$ |
| ------ | --------------------- | --------------------- |
| $$-2 + 9j$$ | $$-2$$ | $$9$$ |
| $$3 - 8j$$ | $$3$$ | $$-8$$ |
| $$4 - 3j$$ | $$4$$ | $$-3$$ |

&#x20;

{% hint style="danger" %}
La partie imaginaire est le **nombre réel** devant $$j$$, **sans le** $$j$$ :

$$\operatorname{Im}(4 - 3j) = -3 \qquad \text{et non} \qquad -3j$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Égalité de deux nombres complexes

&#x20;

Un complexe, c'est un **couple** de deux nombres réels : sa partie réelle et sa partie imaginaire. Deux couples sont égaux quand ils ont la même première composante **et** la même seconde :

$$\Large \boxed{a + bj = c + dj \iff \begin{cases} a = c \\ b = d \end{cases}} \qquad a, b, c, d \in \mathbb{R}$$

&#x20;

C'est l'outil le plus utile des nombres complexes : **une seule égalité complexe donne deux équations réelles**. Pense aux coordonnées d'un point : $$(x\,;\,y) = (4\,;\,3)$$ veut dire $$x = 4$$ et $$y = 3$$.

&#x20;

### Exercice 2 de la série 10

&#x20;

**Premier cas**

$$\large x + (y - 1)\,j = 4 + 3j$$

On identifie les parties réelles, puis les parties imaginaires :

$$\large \begin{cases} x = 4 \\ y - 1 = 3 \end{cases} \iff x = 4, \quad y = 4$$

&#x20;

**Second cas**

$$\large (2x - y) + (x + y)\,j = 7 + 2j$$

$$\large \begin{cases} 2x - y = 7 \\ x + y = 2 \end{cases}$$

En additionnant les deux équations, $$y$$ disparaît :

$$\large 3x = 9 \iff x = 3 \qquad y = 2 - 3 = -1$$

Contrôle :

$$\large 2 \cdot 3 - (-1) = 7 \ \checkmark \qquad 3 + (-1) = 2 \ \checkmark$$

&#x20;

{% hint style="warning" %}
Cette méthode n'est valable que si $$x$$ et $$y$$ sont **réels**. L'énoncé le précise (« les nombres réels $$x$$ et $$y$$ ») : sans cette précision, on ne pourrait pas séparer les deux parties.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Lire un complexe comme un point du plan de Gauss

&#x20;

Le nombre $$z = a + bj$$ correspond au point $$M(a\,;\,b)$$ :

* la partie réelle se lit **à l'horizontale** ;
* la partie imaginaire se lit **à la verticale**.

On dit que $$z$$ est l'**affixe** du point $$M$$, et que $$M$$ est l'**image** de $$z$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-plan-gauss.png" alt="Points de la série 10 et leurs symétriques" width="520"><figcaption><p>Les quatre points de l'exercice 3 (pleins) et leurs symétriques par rapport à l'axe réel (creux).</p></figcaption></figure>

&#x20;

### Les quadrants

&#x20;

| Quadrant | Signe de $$\operatorname{Re}$$ | Signe de $$\operatorname{Im}$$ | Exemple |
| -------- | ------------------------------ | ------------------------------ | ------- |
| I (en haut à droite) | $$+$$ | $$+$$ | $$z_1 = 3 + 2j$$ |
| II (en haut à gauche) | $$-$$ | $$+$$ | $$z_2 = -2 + 4j$$ |
| III (en bas à gauche) | $$-$$ | $$-$$ | $$-1 - j$$ |
| IV (en bas à droite) | $$+$$ | $$-$$ | $$z_3 = 2 - 3j$$ |

Un point dont une partie est nulle n'est dans **aucun** quadrant : il est sur un axe. Par exemple, $$z_4 = -3j$$ est sur l'axe imaginaire, en dessous de l'origine.

&#x20;

### Les symétries

&#x20;

| Symétrie | Ce qui change | Résultat pour $$z = a + bj$$ |
| -------- | ------------- | ---------------------------- |
| par rapport à l'**axe réel** | le signe de la partie imaginaire | $$\bar{z} = a - bj$$ (le **conjugué**) |
| par rapport à l'**axe imaginaire** | le signe de la partie réelle | $$-\bar{z} = -a + bj$$ |
| par rapport à l'**origine** | les deux signes | $$-z = -a - bj$$ |

&#x20;

Pour l'exercice 3, les symétriques par rapport à l'axe réel sont :

$$\large \bar{z}_1 = 3 - 2j \qquad \bar{z}_2 = -2 - 4j \qquad \bar{z}_3 = 2 + 3j \qquad \bar{z}_4 = 3j$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Module et distance

&#x20;

Le **module** $$|z|$$ est la distance entre l'origine et le point $$z$$. Par Pythagore, avec les deux côtés $$a$$ et $$b$$ du triangle rectangle :

$$\Large \boxed{|a + bj| = \sqrt{a^2 + b^2}}$$

C'est une **longueur** : le module est toujours positif ou nul, et il ne vaut $$0$$ que pour $$z = 0$$.

&#x20;

**La distance entre deux points.** Le nombre $$z - w$$ est le déplacement qui va de $$w$$ à $$z$$. Sa longueur est donc la distance entre les deux points :

$$\Large \boxed{\operatorname{dist}(z, w) = |z - w|}$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-distance.png" alt="Distance entre deux complexes" width="460"><figcaption><p>La distance entre z₁ et z₂ est le module de z₁ − z₂ : c'est l'hypoténuse d'un triangle de côtés 5 et 6.</p></figcaption></figure>

&#x20;

### Exercice 4 de la série 10

&#x20;

**a) Les modules**

$$\large |3 + 4j| = \sqrt{9 + 16} = 5$$

$$\large |-2 - 2j| = \sqrt{4 + 4} = 2\sqrt{2}$$

$$\large |1 - \sqrt{3}\,j| = \sqrt{1 + 3} = 2$$

Les signes disparaissent, car on élève au carré.

&#x20;

**b) Distance entre $$z_1 = 3 + 4j$$ et $$z_2 = -2 - 2j$$**

$$\large z_1 - z_2 = (3 - (-2)) + (4 - (-2))\,j = 5 + 6j$$

$$\large |z_1 - z_2| = \sqrt{25 + 36} = \sqrt{61} \approx 7{,}81$$

&#x20;

**c) L'ensemble des $$z$$ tels que $$|z| = 5$$**

Ce sont tous les points à distance $$5$$ de l'origine : le **cercle de centre** $$O$$ **et de rayon** $$5$$. En posant $$z = x + yj$$, on retrouve :

$$\large x^2 + y^2 = 25$$

Plus généralement, $$|z - w| = R$$ est le cercle de **centre** $$w$$ et de rayon $$R$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Trouver l'argument principal sans se tromper

&#x20;

Un argument de $$z$$ est un angle $$\varphi$$ entre l'axe réel positif et le segment $$[Oz]$$. On peut ajouter des tours complets : si $$\varphi$$ convient, alors tous les $$\varphi + 2k\pi$$ conviennent aussi ($$k \in \mathbb{Z}$$).

Pour avoir **une seule** réponse, on choisit l'**argument principal**, celui qui tombe dans $$]-\pi\,;\,\pi]$$ :

* les points du haut ont un argument entre $$0$$ et $$\pi$$ ;
* les points du bas ont un argument entre $$-\pi$$ et $$0$$.

&#x20;

{% hint style="success" %}
**Méthode en 3 étapes, avec un croquis**

1. **Placer** le point et repérer son quadrant (ou son demi-axe).
2. Calculer l'**angle de référence** $$\alpha$$, l'angle aigu avec l'axe réel : $$\tan\alpha = \frac{|b|}{|a|}$$. On reconnaît en général une valeur du cercle trigonométrique ($$\frac{\pi}{6}$$, $$\frac{\pi}{4}$$, $$\frac{\pi}{3}$$).
3. **Placer l'angle** selon le quadrant :

| Quadrant | I | II | III | IV |
| -------- | - | -- | --- | -- |
| Argument principal | $$\alpha$$ | $$\pi - \alpha$$ | $$-\pi + \alpha$$ | $$-\alpha$$ |
{% endhint %}

&#x20;

Les demi-axes se lisent directement :

| Demi-axe | réels $$> 0$$ | réels $$< 0$$ | imaginaires $$> 0$$ | imaginaires $$< 0$$ |
| -------- | ------------- | ------------- | ------------------- | ------------------- |
| Argument | $$0$$ | $$\pi$$ | $$\frac{\pi}{2}$$ | $$-\frac{\pi}{2}$$ |

&#x20;

### Exercice 5 de la série 10

&#x20;

**Pour $$1 + j$$** : quadrant I.

$$\large \tan\alpha = \frac{1}{1} = 1 \quad\Rightarrow\quad \alpha = \frac{\pi}{4} \qquad \arg = \frac{\pi}{4} + 2k\pi$$

&#x20;

**Pour $$-1 + \sqrt{3}\,j$$** : quadrant II.

$$\large \tan\alpha = \sqrt{3} \quad\Rightarrow\quad \alpha = \frac{\pi}{3} \qquad \arg = \pi - \frac{\pi}{3} = \frac{2\pi}{3} \qquad \frac{2\pi}{3} + 2k\pi$$

&#x20;

**Pour $$-2 - 2j$$** : quadrant III.

$$\large \tan\alpha = 1 \quad\Rightarrow\quad \alpha = \frac{\pi}{4} \qquad \arg = -\pi + \frac{\pi}{4} = -\frac{3\pi}{4} \qquad -\frac{3\pi}{4} + 2k\pi$$

&#x20;

**Pour $$\sqrt{3} - j$$** : quadrant IV.

$$\large \tan\alpha = \frac{1}{\sqrt{3}} \quad\Rightarrow\quad \alpha = \frac{\pi}{6} \qquad \arg = -\frac{\pi}{6} \qquad -\frac{\pi}{6} + 2k\pi$$

&#x20;

**c) Pourquoi $$0$$ n'a pas d'argument ?** Le point $$0$$ est l'origine elle-même : il n'y a pas de segment dont on pourrait mesurer la direction. N'importe quel angle « marcherait », donc aucun n'a de sens. C'est la même idée que le vecteur nul, qui n'a pas de direction.

&#x20;

{% hint style="danger" %}
**Piège classique** : la calculatrice donne $$\arctan\left(\frac{b}{a}\right)$$, toujours entre $$-\frac{\pi}{2}$$ et $$\frac{\pi}{2}$$.

Pour $$-2 - 2j$$, elle donne $$\arctan(1) = \frac{\pi}{4}$$ : c'est la direction **opposée** ! Le croquis évite cette erreur.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Changer de forme dans les deux sens

&#x20;

On utilise le module $$r$$ et l'argument $$\varphi$$ :

$$\Large a + bj = r\,(\cos\varphi + j\sin\varphi) = r\,e^{j\varphi}$$

&#x20;

### Exercice 6 : de la forme algébrique aux autres formes

&#x20;

**$$z_1 = 1 + \sqrt{3}\,j$$** : quadrant I, $$\alpha = \frac{\pi}{3}$$.

$$\large r = \sqrt{1 + 3} = 2 \qquad z_1 = 2\left(\cos\frac{\pi}{3} + j\sin\frac{\pi}{3}\right) = 2\,e^{j\frac{\pi}{3}}$$

&#x20;

**$$z_2 = -3 + 3j$$** : quadrant II, $$\alpha = \frac{\pi}{4}$$.

$$\large r = \sqrt{9 + 9} = 3\sqrt{2} \qquad z_2 = 3\sqrt{2}\left(\cos\frac{3\pi}{4} + j\sin\frac{3\pi}{4}\right) = 3\sqrt{2}\,e^{j\frac{3\pi}{4}}$$

&#x20;

**$$z_3 = -2\sqrt{3} - 2j$$** : quadrant III.

$$\large r = \sqrt{12 + 4} = 4 \qquad \tan\alpha = \frac{2}{2\sqrt{3}} = \frac{1}{\sqrt{3}} \quad\Rightarrow\quad \alpha = \frac{\pi}{6}$$

$$\large \varphi = -\pi + \frac{\pi}{6} = -\frac{5\pi}{6} \qquad z_3 = 4\left(\cos\left(-\frac{5\pi}{6}\right) + j\sin\left(-\frac{5\pi}{6}\right)\right) = 4\,e^{-j\frac{5\pi}{6}}$$

&#x20;

**$$z_4 = 4j$$** : demi-axe imaginaire positif.

$$\large r = 4 \qquad z_4 = 4\left(\cos\frac{\pi}{2} + j\sin\frac{\pi}{2}\right) = 4\,e^{j\frac{\pi}{2}}$$

&#x20;

### Exercice 7 : revenir à la forme algébrique

&#x20;

On calcule le cosinus et le sinus, puis on multiplie par $$r$$.

$$\large 2\left(\cos\frac{\pi}{3} + j\sin\frac{\pi}{3}\right) = 2\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,j\right) = 1 + \sqrt{3}\,j$$

&#x20;

$$\large 4\left(\cos\left(-\frac{\pi}{2}\right) + j\sin\left(-\frac{\pi}{2}\right)\right) = 4\,(0 - j) = -4j$$

&#x20;

$$\large 3\,e^{j\pi} = 3\,(\cos\pi + j\sin\pi) = 3\,(-1 + 0j) = -3$$

&#x20;

$$\large 2\sqrt{2}\,e^{j\frac{3\pi}{4}} = 2\sqrt{2}\left(-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}\,j\right) = -2 + 2j$$

&#x20;

**Contrôle des modules**

$$\large |1 + \sqrt{3}\,j| = 2 \qquad |-4j| = 4 \qquad |-3| = 3 \qquad |-2 + 2j| = \sqrt{8} = 2\sqrt{2}$$

On retrouve bien les modules annoncés. Ce contrôle rapide attrape la plupart des erreurs de signe ou de valeur.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Addition et soustraction : des déplacements

&#x20;

On calcule **composante par composante** : les parties réelles ensemble, les parties imaginaires ensemble.

$$\Large (a + bj) + (c + dj) = (a + c) + (b + d)\,j$$

$$\Large (a + bj) - (c + dj) = (a - c) + (b - d)\,j$$

&#x20;

**Le sens géométrique.** Un complexe se comporte comme un **vecteur** du plan :

* ajouter $$w$$ à $$z$$, c'est **déplacer** le point $$z$$ de $$w$$ (même règle du parallélogramme que pour les vecteurs, voir [9 bis](../vecteurs-et-geometrie-analytique/09b-vecteurs-en-pratique.md)) ;
* $$z - w$$ est le **déplacement qui mène de** $$w$$ **à** $$z$$ (« arrivée moins départ »).

&#x20;

### Exercices 8 et 9 de la série 10

&#x20;

$$\large z_1 = 3 - 2j \qquad z_2 = -1 + 5j \qquad z_3 = 4 + j$$

&#x20;

**Additions**

$$\large z_1 + z_2 = (3 - 1) + (-2 + 5)\,j = 2 + 3j$$

$$\large z_2 + z_3 = (-1 + 4) + (5 + 1)\,j = 3 + 6j$$

$$\large z_1 + z_2 + z_3 = (3 - 1 + 4) + (-2 + 5 + 1)\,j = 6 + 4j$$

$$\large 2z_1 + z_3 = (6 + 4) + (-4 + 1)\,j = 10 - 3j$$

&#x20;

**Soustractions**

$$\large z_1 - z_2 = (3 + 1) + (-2 - 5)\,j = 4 - 7j$$

$$\large z_2 - z_3 = (-1 - 4) + (5 - 1)\,j = -5 + 4j$$

$$\large z_1 - (z_2 + z_3) = (3 - 2j) - (3 + 6j) = -8j$$

&#x20;

**Soustraire, c'est ajouter l'opposé**

$$\large -z_2 = 1 - 5j \qquad z_1 + (-z_2) = (3 - 2j) + (1 - 5j) = 4 - 7j = z_1 - z_2 \ \checkmark$$

&#x20;

**L'ordre compte**

$$\large z_2 - z_1 = -4 + 7j = -(z_1 - z_2)$$

C'est le même déplacement **parcouru dans l'autre sens** : la soustraction n'est pas commutative.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Application : piloter une navette (exercice 10)

&#x20;

En graphisme 2D, une position est un complexe et un déplacement aussi.

$$\large p_0 = -2 + j \qquad d_1 = 3 + 2j \qquad d_2 = -1 + 3j \qquad s = 4 + 5j \qquad a = 2 + 3j$$

La navette part de $$p_0$$, reçoit les commandes $$d_1$$ puis $$d_2$$. La station est en $$s$$, l'astéroïde en $$a$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-navette.png" alt="Trajectoire de la navette" width="520"><figcaption><p>Chaque commande est un déplacement ; la position suivante est la somme.</p></figcaption></figure>

&#x20;

**a) Les positions successives** (position + déplacement)

$$\large p_1 = p_0 + d_1 = (-2 + 3) + (1 + 2)\,j = 1 + 3j$$

$$\large p_2 = p_1 + d_2 = (1 - 1) + (3 + 3)\,j = 6j$$

&#x20;

**c) Le déplacement direct vers la station** (arrivée moins départ)

$$\large s - p_2 = 4 + 5j - 6j = 4 - j$$

Soit $$4$$ unités vers la droite et $$1$$ vers le bas.

&#x20;

**d) Vers l'astéroïde**

$$\large a - p_2 = 2 + 3j - 6j = 2 - 3j$$

$$\large |a - p_2| = \sqrt{4 + 9} = \sqrt{13} \approx 3{,}61$$

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Puissances et égalité

a) Calculer $$j^{2026}$$ et $$j^{15} + j^{16} + j^{17}$$.
b) Trouver les réels $$x$$ et $$y$$ tels que $$(x + 2y) + (3x - y)\,j = 5 + j$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) Restes de la division par $$4$$, par exemple $$2026 = 4 \cdot 506 + 2$$. b) Deux équations réelles, puis substitution.

</details>

<details>

<summary>Solution détaillée</summary>

**a)**

$$j^{2026} = j^2 = -1$$

$$j^{15} + j^{16} + j^{17} = j^3 + j^0 + j^1 = -j + 1 + j = 1$$

&#x20;

**b)**

$$\begin{cases} x + 2y = 5 \\ 3x - y = 1 \end{cases}$$

La seconde donne $$y = 3x - 1$$, donc :

$$x + 6x - 2 = 5 \iff x = 1 \qquad y = 2$$

Contrôle : $$1 + 4 = 5$$ et $$3 - 2 = 1$$.

</details>

&#x20;

### Exercice 2 — Argument, conversion et distance

$$\large z = -\sqrt{3} + j \qquad w = 1 + j$$

a) Donner l'argument principal de $$z$$, puis sa forme exponentielle.
b) Calculer la distance entre les images de $$z$$ et $$w$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) Le point est dans le quadrant II, avec $$\tan\alpha = \frac{1}{\sqrt{3}}$$. b) Calculer $$z - w$$, puis son module.

</details>

<details>

<summary>Solution détaillée</summary>

**a)**

$$r = \sqrt{3 + 1} = 2 \qquad \alpha = \frac{\pi}{6} \qquad \varphi = \pi - \frac{\pi}{6} = \frac{5\pi}{6}$$

$$z = 2\,e^{j\frac{5\pi}{6}}$$

&#x20;

**b)**

$$z - w = (-\sqrt{3} - 1) + 0j \qquad |z - w| = \sqrt{3} + 1 \approx 2{,}73$$

Les deux points sont à la même hauteur : la distance se lit à l'horizontale.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$j^n$$ ne dépend que du reste de $$n$$ par $$4$$ : $$1, j, -1, -j$$.
* $$a + bj = c + dj \iff a = c$$ et $$b = d$$ (avec $$a, b, c, d$$ réels).
* Symétrique par rapport à l'axe réel = conjugué $$\bar{z}$$.
* $$|z - w|$$ = distance entre les points. $$|z - w| = R$$ est un cercle de centre $$w$$.
* Argument principal dans $$]-\pi\,;\,\pi]$$ : angle de référence + quadrant, **toujours avec un croquis**. $$0$$ n'a pas d'argument.
* Addition et soustraction en forme algébrique. $$z_2 - z_1$$ = déplacement de $$z_1$$ vers $$z_2$$.
{% endhint %}

&#x20;

**Suite** → [7. Nombres complexes : formes et opérations](07-nombres-complexes.md) (produits, quotients, puissances).
