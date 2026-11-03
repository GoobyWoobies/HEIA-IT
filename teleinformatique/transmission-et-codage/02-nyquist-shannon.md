---
description: Débit, rapidité de modulation et nombre de niveaux ; théorème de Nyquist pour un canal sans bruit et loi de Shannon avec bruit ; exercice 3-01 corrigé.
icon: signal
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Nyquist+%26+Shannon
coverY: 0
---

# 2. Nyquist et Shannon

<mark style="color:blue;">**Deux formules, deux questions différentes.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**Nyquist** : un canal de bande B transporte au plus **2B symboles/s** ; avec M niveaux par symbole, le débit est $$2B\log_2 M$$. Il suppose un canal **sans bruit**. **Shannon** : avec du bruit, la capacité maximale est $$B\log_2(1 + S/N)$$, quel que soit le codage.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Débit et rapidité de modulation

&#x20;

| Grandeur | Symbole | Unité | Signification |
| -------- | ------- | ----- | ------------- |
| <mark style="color:blue;">Débit binaire</mark> | D (ou C) | bit/s | Nombre de **bits** par seconde |
| <mark style="color:blue;">Rapidité de modulation</mark> | R | **baud** | Nombre de **symboles** (moments, changements d'état) par seconde |
| <mark style="color:blue;">Valence</mark> | M | – | Nombre de **niveaux** (valeurs) possibles par symbole |

&#x20;

$$\Large D = R\cdot\log_2 M$$

&#x20;

<figure><img src="../../.gitbook/assets/tinf-niveaux-signal.png" alt="Signal à 2 niveaux et à 4 niveaux"><figcaption><p>À rapidité égale, 4 niveaux transportent 2 bits par symbole au lieu de 1 : le débit double.</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le théorème de Nyquist

&#x20;

Un canal de **bande passante B** (en Hz) ne peut pas transmettre plus de **2B** symboles indépendants par seconde :

&#x20;

$$\Large R_{\max} = 2B \qquad \Longrightarrow \qquad C_{\text{Nyquist}} = 2B\log_2 M$$

&#x20;

* **Prérequis** : canal **idéal**, **sans bruit**, bande limitée à B.
* **Ce qu'il dit** : en augmentant M, le débit augmente **sans limite**.
* **Ce qu'il ne dit pas** : en pratique, le **bruit** empêche de distinguer des niveaux trop proches.

&#x20;

{% hint style="info" %}
Le même Nyquist donne aussi la règle d'**échantillonnage** : pour reconstruire un signal de fréquence max $$f_{\max}$$, il faut échantillonner à au moins $$2f_{\max}$$.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · La loi de Shannon

&#x20;

Avec un **bruit** blanc gaussien et un rapport signal / bruit S/N (en **valeur linéaire**, pas en dB) :

&#x20;

$$\Large C_{\text{Shannon}} = B\log_2\!\left(1 + \frac{S}{N}\right) \qquad \frac{S}{N} = 10^{\text{SNR}_{\text{dB}}/10}$$

&#x20;

* **Prérequis** : canal de bande B avec bruit **connu** (S/N).
* **Ce qu'elle dit** : c'est la **limite théorique absolue**. Aucun codage, aucune modulation ne permet de dépasser C sans erreurs.
* **Ce qu'elle ne dit pas** : **comment** atteindre C (quelle modulation, combien de niveaux).

&#x20;

{% hint style="danger" %}
**Piège classique** : mettre le SNR **en dB** dans la formule. Il faut d'abord le convertir : 25 dB → 316, et non 25.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les relier : combien de niveaux ?

&#x20;

On égale les deux formules : quel M faut-il pour atteindre la capacité de Shannon ?

&#x20;

$$\Large 2B\log_2 M = B\log_2\!\left(1 + \frac{S}{N}\right) \;\Longrightarrow\; \log_2 M^2 = \log_2\!\left(1+\frac{S}{N}\right)$$

&#x20;

$$\Large \boxed{M = \sqrt{1 + \frac{S}{N}} = \sqrt{1 + 10^{\text{SNR}_{\text{dB}}/10}}}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Exercice 3-01 corrigé

&#x20;

{% hint style="info" %}
**Énoncé** : on veut transmettre un signal de **bande 3100 Hz** (une ligne téléphonique, 300 à 3400 Hz) sur un support avec un **rapport signal / bruit de 25 dB**.
{% endhint %}

&#x20;

<details>

<summary>a) Différences entre Nyquist et Shannon (prérequis et champ d'application)</summary>

&#x20;

| | Nyquist | Shannon |
| - | ------- | ------- |
| Prérequis | Canal **sans bruit**, bande B | Canal **avec bruit** (S/N connu), bande B |
| Donne | Le débit pour un **nombre de niveaux M** donné | La **capacité maximale** absolue, indépendante du codage |
| Paramètres | B et M | B et S/N |
| Usage | Dimensionner une **modulation** (combien de niveaux, quelle rapidité) | Savoir **jusqu'où** on peut aller sur un canal réel |

Nyquist dit « plus de niveaux = plus de débit » ; Shannon fixe la limite où le bruit empêche d'aller plus loin.

&#x20;

</details>

<details>

<summary>b) Débit maximum selon Shannon</summary>

&#x20;

$$\Large \frac{S}{N} = 10^{25/10} = 10^{2{,}5} \approx 316{,}2$$

&#x20;

$$\Large C = 3100\cdot\log_2(1 + 316{,}2) = 3100\cdot\log_2(317{,}2) \approx 3100 \times 8{,}31 \approx \color{#2F9E44}25{,}8\ \text{kbit/s}$$

&#x20;

(rappel : $$\log_2 x = \dfrac{\ln x}{\ln 2} = \dfrac{\log_{10} x}{\log_{10} 2}$$)

&#x20;

</details>

<details>

<summary>c) Combien de valeurs de signal par moment (baud) faut-il ?</summary>

&#x20;

Rapidité max selon Nyquist : $$R = 2B = 6200$$ baud. Pour atteindre 25,8 kbit/s :

$$\Large \log_2 M = \frac{C}{2B} = \frac{25\,759}{6200} \approx 4{,}15 \;\Longrightarrow\; M = 2^{4{,}15} \approx 17{,}8$$

&#x20;

Il faut donc **au moins 18 niveaux** par symbole. Avec un nombre de niveaux en puissance de 2 (pour coder des bits entiers) : **16 niveaux** (4 bits) donnent 24,8 kbit/s, juste sous la limite ; **32 niveaux** dépasseraient ce que le bruit permet de distinguer.

&#x20;

</details>

<details>

<summary>d) Formule du nombre de niveaux à partir du rapport signal / bruit</summary>

&#x20;

$$\Large M = \sqrt{1 + \frac{S}{N}} = \sqrt{1 + 10^{\text{SNR}_{\text{dB}}/10}}$$

&#x20;

Vérification : $$\sqrt{1 + 316{,}2} \approx 17{,}8$$.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Exercice de plus

&#x20;

<details>

<summary>Un canal de 1 MHz a un SNR de 30 dB. Capacité ? Nombre de niveaux ?</summary>

&#x20;

$$\Large \frac{S}{N} = 1000 \qquad C = 10^6\log_2(1001) \approx 9{,}97\ \text{Mbit/s} \qquad M = \sqrt{1001} \approx 31{,}6$$

Environ 32 niveaux (5 bits par symbole), à 2 Mbaud.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · En résumé

&#x20;

{% hint style="success" %}
* D = R · log₂ M ; Nyquist : R ≤ 2B, donc C = 2B log₂ M (sans bruit).
* Shannon : C = B log₂(1 + S/N), S/N **linéaire** ; c'est la limite absolue.
* Nombre de niveaux nécessaire : M = √(1 + S/N).
* Ex. 3-01 : 3100 Hz, 25 dB → C ≈ 25,8 kbit/s, M ≈ 17,8.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [3. Code de Hamming](03-code-de-hamming.md)
