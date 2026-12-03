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

* Les puissances de j **tournent en rond** : 1, j, −1, −j, puis on recommence. Pour $$j^n$$, seul le **reste de n divisé par 4** compte.
* Deux complexes sont égaux quand leurs **parties réelles sont égales et leurs parties imaginaires aussi** : une égalité complexe donne **deux** équations réelles.
* $$|z - w|$$ est la **distance** entre les points z et w du plan de Gauss.
* L'**argument principal** est l'angle choisi dans $$]-\pi\,;\,\pi]$$. On le trouve avec un angle de référence et le quadrant.
* Additionner un complexe, c'est **déplacer** un point. Soustraire $$z_2 - z_1$$ donne le **déplacement qui mène de $$z_1$$ à $$z_2$$**.

Ce chapitre se lit **avant** [7. Nombres complexes : formes et opérations](07-nombres-complexes.md).
{% endhint %}

{% hint style="warning" %}
**Notation** : la série 10 écrit l'unité imaginaire **i**. À la HEIA (et dans ces notes), on écrit **j**, car i désigne le courant électrique. C'est le même nombre : $$j^2 = -1$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les puissances de j tournent en rond

&#x20;

Tout part d'une seule règle : $$j^2 = -1$$. En multipliant par j à chaque fois, on obtient :

$$\Large j^0 = 1 \qquad j^1 = j \qquad j^2 = -1 \qquad j^3 = j^2 \cdot j = -j \qquad j^4 = j^2 \cdot j^2 = 1$$

Arrivé à $$j^4 = 1$$, on est **revenu au départ**, et le cycle recommence : $$j^5 = j$$, $$j^6 = -1$$, etc.

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-puissances-j.png" alt="Les puissances de j sur le cercle" width="420"><figcaption><p>Multiplier par j fait tourner le point d'un quart de tour : 1 → j → −1 → −j → 1.</p></figcaption></figure>

&#x20;

**Pourquoi un quart de tour ?** Le nombre j a pour module 1 et pour argument $$\frac{\pi}{2}$$. Multiplier par j ajoute donc $$\frac{\pi}{2}$$ à l'argument sans changer la longueur ([chapitre 7](07-nombres-complexes.md), règle du produit). Quatre quarts de tour font un tour complet.

&#x20;

{% hint style="success" %}
**Méthode pour $$j^n$$**

1. Diviser n par 4 et garder le **reste** r (0, 1, 2 ou 3).
2. $$j^n = j^r$$, car chaque paquet de 4 vaut $$j^4 = 1$$.

| reste r | 0 | 1 | 2 | 3 |
| ------- | - | - | - | - |
| $$j^n$$ | 1 | j | −1 | −j |
{% endhint %}

&#x20;

### Exercice 1 de la série 10

&#x20;

**a) Puissances.**

* $$27 = 4 \cdot 6 + 3$$, reste 3 : $$j^{27} = j^3 = \color{#2F9E44}-j$$.
* $$42 = 4 \cdot 10 + 2$$, reste 2 : $$j^{42} = j^2 = \color{#2F9E44}-1$$.
* $$73 = 4 \cdot 18 + 1$$, reste 1 : $$j^{73} = \color{#2F9E44}j$$.
* $$100 = 4 \cdot 25$$, reste 0 : $$j^{100} = \color{#2F9E44}1$$.

&#x20;

**b) Mettre sous la forme a + bj.** On regroupe les nombres « sans j » d'un côté et les « avec j » de l'autre, exactement comme on regroupe les x dans un polynôme.

$$\large 3 + 2j - 5 + 7j = (3 - 5) + (2 + 7)j = \color{#2F9E44}-2 + 9j$$

$$\large 4 - 3j - (1 + 5j) = 4 - 3j - 1 - 5j = \color{#2F9E44}3 - 8j$$

Dans le dernier, on remplace d'abord $$j^2$$ par −1 :

$$\large 2j^2 - 3j + 6 = 2 \cdot (-1) - 3j + 6 = \color{#2F9E44}4 - 3j$$

&#x20;

**c) Parties réelle et imaginaire.** Pour $$-2 + 9j$$ : Re = −2 et Im = 9. Pour $$3 - 8j$$ : Re = 3 et Im = −8. Pour $$4 - 3j$$ : Re = 4 et Im = −3.

{% hint style="danger" %}
La partie imaginaire est le **nombre réel** devant j, **sans le j** : Im(4 − 3j) = −3, et non −3j.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Égalité de deux nombres complexes

&#x20;

Un complexe, c'est un **couple** de deux nombres réels (sa partie réelle et sa partie imaginaire). Deux couples sont égaux quand ils ont la même première composante **et** la même seconde :

$$\Large \boxed{a + bj = c + dj \iff \begin{cases} a = c \\ b = d \end{cases}} \qquad (a, b, c, d \in \mathbb{R})$$

&#x20;

C'est l'outil le plus utile des nombres complexes : **une seule égalité complexe donne deux équations réelles**. Pense aux coordonnées d'un point : (x ; y) = (4 ; 3) veut dire x = 4 et y = 3.

&#x20;

### Exercice 2 de la série 10

&#x20;

**Premier cas** : $$x + (y - 1)j = 4 + 3j$$.

On identifie les parties réelles, puis les parties imaginaires :

$$\large \begin{cases} x = 4 \\ y - 1 = 3 \end{cases} \iff \color{#2F9E44}x = 4, \ y = 4$$

&#x20;

**Second cas** : $$(2x - y) + (x + y)j = 7 + 2j$$.

$$\large \begin{cases} 2x - y = 7 \\ x + y = 2 \end{cases}$$

En additionnant les deux équations, y disparaît : $$3x = 9$$, donc $$x = 3$$, puis $$y = 2 - 3 = -1$$.

**Contrôle** : $$2 \cdot 3 - (-1) = 7$$ et $$3 + (-1) = 2$$. Donc <mark style="color:green;">x = 3 et y = −1</mark>.

{% hint style="warning" %}
Cette méthode n'est valable que si x et y sont **réels**. C'est précisé dans l'énoncé (« les nombres réels x et y ») : sans cette précision, on ne pourrait pas séparer les deux parties.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Lire un complexe comme un point du plan de Gauss

&#x20;

Le nombre $$z = a + bj$$ correspond au point $$M(a\,;\,b)$$ : la partie réelle se lit **à l'horizontale**, la partie imaginaire **à la verticale**. On dit que z est l'**affixe** du point M, et que M est l'**image** de z.

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-plan-gauss.png" alt="Points de la série 10 et leurs symétriques" width="520"><figcaption><p>Les quatre points de l'exercice 3 (pleins) et leurs symétriques par rapport à l'axe réel (creux).</p></figcaption></figure>

&#x20;

### Les quadrants

&#x20;

| Quadrant | Signe de Re | Signe de Im | Exemple |
| -------- | ----------- | ----------- | ------- |
| I (en haut à droite) | + | + | $$z_1 = 3 + 2j$$ |
| II (en haut à gauche) | − | + | $$z_2 = -2 + 4j$$ |
| III (en bas à gauche) | − | − | $$-1 - j$$ |
| IV (en bas à droite) | + | − | $$z_3 = 2 - 3j$$ |

Un point dont une partie est nulle n'est dans **aucun** quadrant : il est sur un axe. Par exemple $$z_4 = -3j$$ est sur l'axe imaginaire, en dessous de l'origine.

&#x20;

### Les symétries

&#x20;

| Symétrie | Ce qui change | Résultat pour z = a + bj |
| -------- | ------------- | ------------------------ |
| par rapport à l'**axe réel** | le signe de la partie imaginaire | $$\bar{z} = a - bj$$ (le **conjugué**) |
| par rapport à l'**axe imaginaire** | le signe de la partie réelle | $$-\bar{z} = -a + bj$$ |
| par rapport à l'**origine** | les deux signes | $$-z = -a - bj$$ |

Pour l'exercice 3 : les symétriques par rapport à l'axe réel sont $$3 - 2j$$, $$-2 - 4j$$, $$2 + 3j$$ et $$3j$$.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Module et distance

&#x20;

Le **module** $$|z|$$ est la distance entre l'origine et le point z. Par Pythagore, avec les deux côtés a et b du triangle rectangle :

$$\Large \boxed{|a + bj| = \sqrt{a^2 + b^2}}$$

C'est une **longueur** : le module est toujours positif ou nul, et il ne vaut 0 que pour z = 0.

&#x20;

**La distance entre deux points.** Le nombre $$z - w$$ est le déplacement qui va de w à z. Sa longueur est donc la distance entre les deux points :

$$\Large \boxed{\text{distance entre les images de } z \text{ et } w = |z - w|}$$

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-distance.png" alt="Distance entre deux complexes" width="460"><figcaption><p>La distance entre z₁ et z₂ est le module de z₁ − z₂ : c'est l'hypoténuse d'un triangle de côtés 5 et 6.</p></figcaption></figure>

&#x20;

### Exercice 4 de la série 10

&#x20;

**a) Modules.**

$$\large |3 + 4j| = \sqrt{9 + 16} = \color{#2F9E44}5 \qquad |-2 - 2j| = \sqrt{4 + 4} = \color{#2F9E44}2\sqrt{2} \qquad |1 - \sqrt{3}\,j| = \sqrt{1 + 3} = \color{#2F9E44}2$$

Les signes disparaissent, car on élève au carré.

&#x20;

**b) Distance entre $$z_1 = 3 + 4j$$ et $$z_2 = -2 - 2j$$.**

$$\large z_1 - z_2 = (3 - (-2)) + (4 - (-2))j = 5 + 6j \qquad |z_1 - z_2| = \sqrt{25 + 36} = \color{#2F9E44}\sqrt{61} \approx 7{,}81$$

&#x20;

**c) L'ensemble des z tels que $$|z| = 5$$.** Ce sont tous les points à distance 5 de l'origine : le **cercle de centre O et de rayon 5**. En posant z = x + yj, on retrouve l'équation $$x^2 + y^2 = 25$$.

Plus généralement, $$|z - w| = R$$ est le cercle de **centre w** et de rayon R.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Trouver l'argument principal sans se tromper

&#x20;

Un argument de z est un angle φ entre l'axe réel positif et le segment [Oz]. Comme on peut ajouter des tours complets, si φ convient, alors tous les $$\varphi + 2k\pi$$ conviennent aussi (k entier).

Pour avoir **une seule** réponse, on choisit l'**argument principal**, celui qui tombe dans $$]-\pi\,;\,\pi]$$ : les points du haut ont un argument entre 0 et π, ceux du bas un argument entre −π et 0.

&#x20;

{% hint style="success" %}
**Méthode en 3 étapes (avec un croquis)**

1. **Placer** le point et repérer son quadrant (ou son demi-axe).
2. Calculer l'**angle de référence** α, l'angle aigu avec l'axe réel : $$\tan \alpha = \frac{|b|}{|a|}$$. On reconnaît en général une valeur du cercle trigonométrique (π/6, π/4, π/3).
3. **Placer l'angle** selon le quadrant :

| Quadrant | I | II | III | IV |
| -------- | - | -- | --- | -- |
| Argument principal | $$\alpha$$ | $$\pi - \alpha$$ | $$-\pi + \alpha$$ | $$-\alpha$$ |
{% endhint %}

&#x20;

Les demi-axes se lisent directement : arg = 0 (réels positifs), π (réels négatifs), $$\frac{\pi}{2}$$ (imaginaires purs positifs), $$-\frac{\pi}{2}$$ (imaginaires purs négatifs).

&#x20;

### Exercice 5 de la série 10

&#x20;

| z | Quadrant | $$\tan\alpha = \frac{\lvert b \rvert}{\lvert a \rvert}$$ | α | Argument principal | Tous les arguments |
| - | -------- | ---------------------- | - | ------------------ | ------------------ |
| $$1 + j$$ | I | 1 | $$\frac{\pi}{4}$$ | $$\frac{\pi}{4}$$ | $$\frac{\pi}{4} + 2k\pi$$ |
| $$-1 + \sqrt{3}\,j$$ | II | $$\sqrt{3}$$ | $$\frac{\pi}{3}$$ | $$\pi - \frac{\pi}{3} = \frac{2\pi}{3}$$ | $$\frac{2\pi}{3} + 2k\pi$$ |
| $$-2 - 2j$$ | III | 1 | $$\frac{\pi}{4}$$ | $$-\pi + \frac{\pi}{4} = -\frac{3\pi}{4}$$ | $$-\frac{3\pi}{4} + 2k\pi$$ |
| $$\sqrt{3} - j$$ | IV | $$\frac{1}{\sqrt{3}}$$ | $$\frac{\pi}{6}$$ | $$-\frac{\pi}{6}$$ | $$-\frac{\pi}{6} + 2k\pi$$ |

&#x20;

**c) Pourquoi 0 n'a pas d'argument ?** Le point 0 est l'origine elle-même : il n'y a pas de segment [O0] dont on pourrait mesurer la direction. N'importe quel angle « marcherait », donc aucun n'a de sens. (Même idée que le vecteur nul, qui n'a pas de direction.)

{% hint style="danger" %}
**Piège classique** : la calculatrice donne $$\arctan\left(\frac{b}{a}\right)$$, toujours entre $$-\frac{\pi}{2}$$ et $$\frac{\pi}{2}$$. Pour $$-2 - 2j$$, elle donne $$\arctan(1) = \frac{\pi}{4}$$ : c'est la direction **opposée** ! Le croquis évite cette erreur.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Changer de forme dans les deux sens

&#x20;

On utilise le module r et l'argument φ du point précédent :

$$\Large a + bj = r(\cos\varphi + j\sin\varphi) = r\,e^{j\varphi}$$

&#x20;

### Exercice 6 : de la forme algébrique aux autres formes

&#x20;

| z | r | Argument principal | Forme trigonométrique | Forme exponentielle |
| - | - | ------------------ | --------------------- | ------------------- |
| $$1 + \sqrt{3}\,j$$ | 2 | $$\frac{\pi}{3}$$ (quadrant I) | $$2\left(\cos\frac{\pi}{3} + j\sin\frac{\pi}{3}\right)$$ | $$2e^{j\frac{\pi}{3}}$$ |
| $$-3 + 3j$$ | $$3\sqrt{2}$$ | $$\frac{3\pi}{4}$$ (II, α = π/4) | $$3\sqrt{2}\left(\cos\frac{3\pi}{4} + j\sin\frac{3\pi}{4}\right)$$ | $$3\sqrt{2}\,e^{j\frac{3\pi}{4}}$$ |
| $$-2\sqrt{3} - 2j$$ | 4 | $$-\frac{5\pi}{6}$$ (III, α = π/6) | $$4\left(\cos\left(-\frac{5\pi}{6}\right) + j\sin\left(-\frac{5\pi}{6}\right)\right)$$ | $$4e^{-j\frac{5\pi}{6}}$$ |
| $$4j$$ | 4 | $$\frac{\pi}{2}$$ (demi-axe) | $$4\left(\cos\frac{\pi}{2} + j\sin\frac{\pi}{2}\right)$$ | $$4e^{j\frac{\pi}{2}}$$ |

&#x20;

**Détail pour $$-2\sqrt{3} - 2j$$** : $$r = \sqrt{12 + 4} = 4$$. Le point est en bas à gauche (quadrant III), et $$\tan\alpha = \frac{2}{2\sqrt{3}} = \frac{1}{\sqrt{3}}$$, donc $$\alpha = \frac{\pi}{6}$$. L'argument principal est $$-\pi + \frac{\pi}{6} = -\frac{5\pi}{6}$$.

&#x20;

### Exercice 7 : revenir à la forme algébrique

&#x20;

On calcule le cosinus et le sinus, puis on multiplie par r.

$$\large 2\left(\cos\frac{\pi}{3} + j\sin\frac{\pi}{3}\right) = 2\left(\frac{1}{2} + \frac{\sqrt{3}}{2}j\right) = \color{#2F9E44}1 + \sqrt{3}\,j$$

$$\large 4\left(\cos\left(-\frac{\pi}{2}\right) + j\sin\left(-\frac{\pi}{2}\right)\right) = 4(0 - j) = \color{#2F9E44}-4j$$

$$\large 3e^{j\pi} = 3(\cos\pi + j\sin\pi) = 3(-1 + 0j) = \color{#2F9E44}-3$$

$$\large 2\sqrt{2}\,e^{j\frac{3\pi}{4}} = 2\sqrt{2}\left(-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}j\right) = \color{#2F9E44}-2 + 2j$$

&#x20;

**Contrôle des modules** : $$|1 + \sqrt{3}\,j| = 2$$, $$|-4j| = 4$$, $$|-3| = 3$$ et $$|-2 + 2j| = \sqrt{8} = 2\sqrt{2}$$. On retrouve bien les modules annoncés : ce contrôle rapide attrape la plupart des erreurs de signe ou de valeur.

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Addition et soustraction : des déplacements

&#x20;

On calcule **composante par composante** : les parties réelles ensemble, les parties imaginaires ensemble.

$$\Large (a + bj) + (c + dj) = (a + c) + (b + d)j \qquad (a + bj) - (c + dj) = (a - c) + (b - d)j$$

&#x20;

**Le sens géométrique.** Un complexe se comporte comme un **vecteur** du plan :

* ajouter w à z, c'est **déplacer** le point z de w (même règle du parallélogramme que pour les vecteurs, voir [9 bis](../vecteurs-et-geometrie-analytique/09b-vecteurs-en-pratique.md)) ;
* $$z - w$$ est le **déplacement qui mène de w à z** (« arrivée moins départ »).

&#x20;

### Exercices 8 et 9 de la série 10

&#x20;

Avec $$z_1 = 3 - 2j$$, $$z_2 = -1 + 5j$$ et $$z_3 = 4 + j$$ :

| Calcul | Parties réelles | Parties imaginaires | Résultat |
| ------ | --------------- | ------------------- | -------- |
| $$z_1 + z_2$$ | 3 − 1 | −2 + 5 | $$2 + 3j$$ |
| $$z_2 + z_3$$ | −1 + 4 | 5 + 1 | $$3 + 6j$$ |
| $$z_1 + z_2 + z_3$$ | 3 − 1 + 4 | −2 + 5 + 1 | $$6 + 4j$$ |
| $$2z_1 + z_3$$ | 6 + 4 | −4 + 1 | $$10 - 3j$$ |
| $$z_1 - z_2$$ | 3 + 1 | −2 − 5 | $$4 - 7j$$ |
| $$z_2 - z_3$$ | −1 − 4 | 5 − 1 | $$-5 + 4j$$ |
| $$z_1 - (z_2 + z_3)$$ | 3 − 3 | −2 − 6 | $$-8j$$ |

&#x20;

**$$z_1 - z_2 = z_1 + (-z_2)$$** : $$-z_2 = 1 - 5j$$, et $$(3 - 2j) + (1 - 5j) = 4 - 7j$$. Soustraire, c'est ajouter l'opposé.

**$$z_2 - z_1$$** vaut $$-4 + 7j = -(z_1 - z_2)$$ : c'est le même déplacement **parcouru dans l'autre sens**. La soustraction n'est pas commutative.

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Application : piloter une navette (exercice 10)

&#x20;

En graphisme 2D, une position est un complexe et un déplacement aussi. La navette part de $$p_0 = -2 + j$$ et reçoit les commandes $$d_1 = 3 + 2j$$ puis $$d_2 = -1 + 3j$$. La station est en $$s = 4 + 5j$$, l'astéroïde en $$a = 2 + 3j$$.

&#x20;

<figure><img src="../../../.gitbook/assets/alg07b-navette.png" alt="Trajectoire de la navette" width="520"><figcaption><p>Chaque commande est un déplacement ; la position suivante est la somme.</p></figcaption></figure>

&#x20;

**a) Positions successives** (position + déplacement) :

$$\large p_1 = p_0 + d_1 = (-2 + 3) + (1 + 2)j = \color{#2F9E44}1 + 3j \qquad p_2 = p_1 + d_2 = (1 - 1) + (3 + 3)j = \color{#2F9E44}6j$$

&#x20;

**c) Déplacement direct vers la station** (arrivée moins départ) :

$$\large s - p_2 = 4 + 5j - 6j = \color{#2F9E44}4 - j$$

4 unités vers la droite et 1 vers le bas.

&#x20;

**d) Vers l'astéroïde** :

$$\large a - p_2 = 2 + 3j - 6j = 2 - 3j \qquad |a - p_2| = \sqrt{4 + 9} = \color{#2F9E44}\sqrt{13} \approx 3{,}61$$

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · Exercices

&#x20;

### Exercice 1 — Puissances et égalité

a) Calculer $$j^{2026}$$ et $$j^{15} + j^{16} + j^{17}$$.
b) Trouver les réels x et y tels que $$(x + 2y) + (3x - y)j = 5 + j$$.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) Restes de la division par 4 : 2026 = 4 · 506 + 2. b) Deux équations réelles, puis substitution.

</details>

<details>

<summary>Solution détaillée</summary>

<mark style="color:orange;">a)</mark> Reste 2 : $$j^{2026} = j^2 = -1$$. Ensuite $$j^{15} = j^3 = -j$$, $$j^{16} = 1$$, $$j^{17} = j$$, donc la somme vaut $$-j + 1 + j = 1$$.

<mark style="color:orange;">b)</mark> $$x + 2y = 5$$ et $$3x - y = 1$$. La seconde donne $$y = 3x - 1$$, donc $$x + 6x - 2 = 5$$, $$x = 1$$ et $$y = 2$$. Contrôle : $$1 + 4 = 5$$ et $$3 - 2 = 1$$.

</details>

&#x20;

### Exercice 2 — Argument, conversion et distance

On pose $$z = -\sqrt{3} + j$$ et $$w = 1 + j$$.

a) Donner l'argument principal de z, puis sa forme exponentielle.
b) Calculer la distance entre les images de z et w.

<details>

<summary>Cliquez pour voir l'indice</summary>

a) Le point est dans le quadrant II, avec $$\tan\alpha = \frac{1}{\sqrt{3}}$$. b) Calculer $$z - w$$, puis son module.

</details>

<details>

<summary>Solution détaillée</summary>

<mark style="color:orange;">a)</mark> $$r = \sqrt{3 + 1} = 2$$. Quadrant II et $$\alpha = \frac{\pi}{6}$$, donc l'argument principal vaut $$\pi - \frac{\pi}{6} = \frac{5\pi}{6}$$ et $$z = 2e^{j\frac{5\pi}{6}}$$.

<mark style="color:orange;">b)</mark> $$z - w = (-\sqrt{3} - 1) + 0j$$. Sa longueur est $$|z - w| = \sqrt{3} + 1 \approx 2{,}73$$ : les deux points sont à la même hauteur, la distance se lit à l'horizontale.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">10</mark> · À retenir

&#x20;

{% hint style="success" %}
* $$j^n$$ ne dépend que du reste de n par 4 : 1, j, −1, −j.
* $$a + bj = c + dj \iff a = c$$ et $$b = d$$ (avec a, b, c, d réels).
* Symétrique par rapport à l'axe réel = conjugué $$\bar{z}$$.
* $$|z - w|$$ = distance entre les points ; $$|z - w| = R$$ est un cercle de centre w.
* Argument principal dans $$]-\pi\,;\,\pi]$$ : angle de référence + quadrant, **toujours avec un croquis**. 0 n'a pas d'argument.
* Addition et soustraction en forme algébrique ; $$z_2 - z_1$$ = déplacement de $$z_1$$ vers $$z_2$$.
{% endhint %}

&#x20;

**Suite** → [7. Nombres complexes : formes et opérations](07-nombres-complexes.md) (produits, quotients, puissances).
