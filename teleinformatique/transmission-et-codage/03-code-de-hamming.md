---
description: Le code de Hamming — position des bits de parité, calcul avec la matrice G en comptant en binaire, rendement, correction par syndrome et matrice de codage H ; exercice 2.5-bis corrigé.
icon: shield-halved
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Code+de+Hamming
coverY: 0
---

# 3. Code de Hamming

<mark style="color:blue;">**Quelques bits de parité bien placés, et l'erreur se dénonce toute seule.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

On place des **bits de parité** aux positions **1, 2, 4, 8, 16…** (les puissances de 2). Chaque parité surveille les positions dont l'écriture **binaire** contient son bit. À la réception, on recalcule : les parités fausses, lues en binaire, donnent **directement la position** du bit erroné (le **syndrome**). Hamming corrige **une** erreur.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Combien de bits de parité ?

&#x20;

Avec k bits de données et r bits de parité, le mot codé fait n = k + r bits. Le syndrome (r bits) doit pouvoir désigner **chacune** des n positions, **plus** le cas « pas d'erreur » :

&#x20;

$$\Large 2^r \geq k + r + 1$$

&#x20;

| Données k | Parités r | Mot n | Rendement k/n |
| --------- | --------- | ----- | ------------- |
| 4 | 3 | 7 | 57 % (Hamming (7,4)) |
| 8 | 4 | 12 | 67 % |
| 11 | 4 | 15 | 73 % |
| 16 | 5 | 21 | 76 % |
| 26 | 5 | 31 | 84 % |

&#x20;

$$\Large \eta = \frac{k}{n} = \frac{\text{bits utiles}}{\text{bits transmis}}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le TRUC : compter en binaire

&#x20;

On numérote les positions 1, 2, 3… et on les écrit **en binaire**. La matrice **G** a une ligne par position : sa ligne i est **l'écriture binaire de i**.

&#x20;

| Position | Binaire (ligne de G) | Rôle |
| -------- | -------------------- | ---- |
| 1 | 0 0 0 0 1 | <mark style="color:green;">**P1**</mark> |
| 2 | 0 0 0 1 0 | <mark style="color:green;">**P2**</mark> |
| 3 | 0 0 0 1 1 | D1 |
| 4 | 0 0 1 0 0 | <mark style="color:green;">**P3**</mark> |
| 5 | 0 0 1 0 1 | D2 |
| 6 | 0 0 1 1 0 | D3 |
| 7 | 0 0 1 1 1 | D4 |
| 8 | 0 1 0 0 0 | <mark style="color:green;">**P4**</mark> |
| 9 | 0 1 0 0 1 | D5 |
| … | … | … |
| 16 | 1 0 0 0 0 | <mark style="color:green;">**P5**</mark> |

&#x20;

* Les positions avec **un seul 1** en binaire (1, 2, 4, 8, 16) sont les **parités**.
* Les autres sont les **données**, dans l'ordre.
* La **colonne j** de G (un 1 aux positions dont le bit j vaut 1) dit **quelles positions** la parité de cette colonne surveille.

&#x20;

{% hint style="success" %}
**Règle de calcul (parité paire)** : chaque bit de parité est choisi pour que la **somme modulo 2** de toutes les positions qu'il surveille (lui compris) soit **0**. Autrement dit : $$y \cdot G = 0$$ (calcul modulo 2) pour un mot sans erreur.
{% endhint %}

&#x20;

| Parité | Position | Surveille les positions dont le bit… vaut 1 | Positions |
| ------ | -------- | ------------------------------------------- | --------- |
| P1 | 1 | bit de poids 1 | 1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21 |
| P2 | 2 | bit de poids 2 | 2, 3, 6, 7, 10, 11, 14, 15, 18, 19 |
| P3 | 4 | bit de poids 4 | 4, 5, 6, 7, 12, 13, 14, 15, 20, 21 |
| P4 | 8 | bit de poids 8 | 8 à 15 |
| P5 | 16 | bit de poids 16 | 16 à 21 |

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Corriger une erreur

&#x20;

{% stepper %}
{% step %}
### Recalculer les parités

À la réception, on calcule $$s = y' \cdot G$$ (modulo 2) : pour chaque parité, la somme des positions qu'elle surveille.
{% endstep %}

{% step %}
### Lire le syndrome

Si s = 0, pas d'erreur. Sinon, s **écrit en binaire** est la **position** du bit faux (c'est le TRUC : la ligne i de G est justement i en binaire).
{% endstep %}

{% step %}
### Inverser ce bit

On corrige en inversant le bit à cette position, puis on retire les parités pour retrouver les données.
{% endstep %}
{% endstepper %}

&#x20;

{% hint style="warning" %}
Hamming **corrige une** erreur. Avec **deux** erreurs, le syndrome désigne une **mauvaise** position : on « corrige » un bit juste. Pour détecter les doubles erreurs, on ajoute un bit de parité globale (Hamming étendu, SECDED).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Exercice 2.5-bis corrigé

&#x20;

{% hint style="info" %}
**Énoncé** : protéger par un code de Hamming le vecteur de données

$$\Large x^T = [\,0\,1\,1\,0\,1\,\mathbf{0}\,1\,1\,1\,1\,1\,0\,0\,1\,0\,1\,]$$

(16 bits ; le bit en gras est le 6ᵉ, D6).
{% endhint %}

&#x20;

<details>

<summary>a) Quel est le vecteur obtenu après codage ?</summary>

&#x20;

**Nombre de parités** : k = 16 ; r = 4 donne 2⁴ = 16 < 21, trop peu ; r = **5** donne 32 ≥ 22. Donc **n = 21**.

**Placement** des données (D1 à D16) dans les positions qui ne sont pas des puissances de 2 :

| Pos. | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 |
| ---- | - | - | - | - | - | - | - | - | - | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Rôle | P1 | P2 | D1 | P3 | D2 | D3 | D4 | P4 | D5 | D6 | D7 | D8 | D9 | D10 | D11 | P5 | D12 | D13 | D14 | D15 | D16 |
| Bit | ? | ? | 0 | ? | 1 | 1 | 0 | ? | 1 | **0** | 1 | 1 | 1 | 1 | 1 | ? | 0 | 0 | 1 | 0 | 1 |

&#x20;

**Calcul des parités** (somme modulo 2 des données surveillées) :

$$\large P1 = \text{pos } 3,5,7,9,11,13,15,17,19,21 = 0+1+0+1+1+1+1+0+1+1 = 7 \Rightarrow \color{#2F9E44}1$$

$$\large P2 = \text{pos } 3,6,7,10,11,14,15,18,19 = 0+1+0+0+1+1+1+0+1 = 5 \Rightarrow \color{#2F9E44}1$$

$$\large P3 = \text{pos } 5,6,7,12,13,14,15,20,21 = 1+1+0+1+1+1+1+0+1 = 7 \Rightarrow \color{#2F9E44}1$$

$$\large P4 = \text{pos } 9 \ldots 15 = 1+0+1+1+1+1+1 = 6 \Rightarrow \color{#2F9E44}0$$

$$\large P5 = \text{pos } 17 \ldots 21 = 0+0+1+0+1 = 2 \Rightarrow \color{#2F9E44}0$$

&#x20;

**Mot codé** (parités en vert) :

$$\Large y^T = [\,\color{#2F9E44}1\,1\,\color{black}0\,\color{#2F9E44}1\,\color{black}1\,1\,0\,\color{#2F9E44}0\,\color{black}1\,0\,1\,1\,1\,1\,1\,\color{#2F9E44}0\,\color{black}0\,0\,1\,0\,1\,]$$

&#x20;

soit `110111001011111000101`.

&#x20;

</details>

<details>

<summary>b) Quel est le rendement du code ?</summary>

&#x20;

$$\Large \eta = \frac{k}{n} = \frac{16}{21} \approx 0{,}762 = \color{#2F9E44}76{,}2\ \%$$

&#x20;

</details>

<details>

<summary>c) Le bit en gras (D6) est inversé pendant la transmission. Comment le corriger ?</summary>

&#x20;

D6 est à la **position 10**. Le récepteur multiplie le mot reçu par G (modulo 2), c'est-à-dire recalcule les 5 parités :

* P1 (positions impaires) : la position 10 n'en fait pas partie → **0** (juste) ;
* P2 : contient 10 → **1** (faux) ;
* P3 : ne contient pas 10 → **0** ;
* P4 : contient 10 → **1** (faux) ;
* P5 : ne contient pas 10 → **0**.

$$\Large s = (P5\,P4\,P3\,P2\,P1) = (0\,1\,0\,1\,0)_2 = 10$$

Le syndrome vaut **10** : on **inverse le bit 10** et le mot est corrigé. En une phrase : *on multiplie le mot reçu par G modulo 2 ; le résultat, lu en binaire, est la position de l'erreur (0 = pas d'erreur), qu'il suffit d'inverser.*

&#x20;

</details>

<details>

<summary>d) Matrice de codage H telle que yᵀ = xᵀH pour un x quelconque de 8 bits</summary>

&#x20;

k = 8 → r = **4** (2⁴ = 16 ≥ 13), n = **12**. Données aux positions 3, 5, 6, 7, 9, 10, 11, 12 ; parités aux positions 1, 2, 4, 8.

H a **8 lignes** (une par bit de donnée) et **12 colonnes** (une par position du mot codé). La **ligne i** de H est le mot codé obtenu quand **seul** Dᵢ vaut 1 : un **1** à la position de Dᵢ, et un **1** dans chaque colonne de parité qui surveille cette position.

&#x20;

| | P1 | P2 | D1 | P3 | D2 | D3 | D4 | P4 | D5 | D6 | D7 | D8 |
| - | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **Pos.** | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| D1 (pos 3 = 0011) | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| D2 (pos 5 = 0101) | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| D3 (pos 6 = 0110) | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| D4 (pos 7 = 0111) | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| D5 (pos 9 = 1001) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 |
| D6 (pos 10 = 1010) | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 |
| D7 (pos 11 = 1011) | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| D8 (pos 12 = 1100) | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |

&#x20;

$$\Large y^T_{(1\times 12)} = x^T_{(1\times 8)} \cdot H_{(8\times 12)} \pmod 2$$

&#x20;

**Les pièges** :

* Les colonnes de données forment une **matrice identité** dispersée (un seul 1 par colonne de donnée) : les données sont recopiées telles quelles.
* Les colonnes de parité reprennent les bits **binaires de la position** (pas de l'indice Dᵢ) : D1 est en position **3** = 0011, donc P1 et P2.
* Tous les calculs sont **modulo 2** (1 + 1 = 0).
* Vérifier : $$H \cdot G = 0$$ (modulo 2) : chaque ligne de H est un mot codé valide.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* 2ʳ ≥ k + r + 1 ; parités aux positions 1, 2, 4, 8, 16…
* G : ligne i = i en binaire ; chaque parité surveille les positions dont son bit vaut 1.
* Syndrome s = y'G (mod 2) = position de l'erreur ; inverser ce bit.
* Ex. 2.5-bis : 16 + 5 = 21 bits, rendement 76,2 %, y = 110111001011111000101 ; erreur en D6 → syndrome 10.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Chapitre suivant :**</mark> [Évaluations](../evaluations/evaluations.md)
