---
description: Le décibel pour les rapports de puissance, le dBm pour les puissances absolues, les conversions dans les deux sens et le calcul mental, avec exercices.
icon: volume-high
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=D%C3%A9cibels+%26+dBm
coverY: 0
---

# 1. Décibels et dBm

<mark style="color:blue;">**Multiplier devient additionner.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Le **dB** exprime un **rapport** de puissances sur une échelle logarithmique : +3 dB ≈ ×2, +10 dB = ×10. Le **dBm** exprime une **puissance** par rapport à **1 mW**. Dans une chaîne, on **additionne** les gains et on **soustrait** les pertes en dB.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le décibel (dB) : un rapport

&#x20;

$$\Large G_{\text{dB}} = 10\log_{10}\!\left(\frac{P_2}{P_1}\right) \qquad \frac{P_2}{P_1} = 10^{G_{\text{dB}}/10}$$

&#x20;

| Rapport de puissance | dB |
| -------------------- | -- |
| × 1000 | +30 dB |
| × 100 | +20 dB |
| × 10 | +10 dB |
| × 2 | +3 dB (3,01) |
| × 1 | 0 dB |
| ÷ 2 | −3 dB |
| ÷ 10 | −10 dB |
| ÷ 100 | −20 dB |
| ÷ 25 (4 %) | −14 dB |

&#x20;

{% hint style="warning" %}
**Tensions** : pour un rapport de **tensions** (ou d'amplitudes), le facteur est **20** et non 10, car la puissance est proportionnelle au carré de la tension :

$$\Large G_{\text{dB}} = 20\log_{10}\!\left(\frac{U_2}{U_1}\right)$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le dBm : une puissance

&#x20;

On prend **1 mW** comme référence :

&#x20;

$$\Large P_{\text{dBm}} = 10\log_{10}\!\left(\frac{P}{1\ \text{mW}}\right) \qquad P = 1\ \text{mW}\cdot 10^{P_{\text{dBm}}/10}$$

&#x20;

| dBm | Puissance |
| --- | --------- |
| +20 dBm | 100 mW |
| +10 dBm | 10 mW |
| +3 dBm | 2 mW |
| 0 dBm | 1 mW |
| −3 dBm | 0,5 mW |
| −10 dBm | 0,1 mW |
| −20 dBm | 0,01 mW = 10 µW |
| −30 dBm | 1 µW |

&#x20;

{% hint style="danger" %}
**dBm + dB = dBm**, mais **dBm + dBm n'a pas de sens**. On ajoute un **gain** (dB) à une **puissance** (dBm). Pour additionner deux puissances, il faut repasser en mW.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Le calcul mental

&#x20;

Décompose en **10** et en **3** :

&#x20;

$$\Large 13\ \text{dB} = 10 + 3 \;\Rightarrow\; \times 10 \times 2 = \times 20 \qquad 7\ \text{dB} = 10 - 3 \;\Rightarrow\; \times 10 \div 2 = \times 5$$

&#x20;

$$\Large 25\ \text{dB} = 10 + 10 + 3 + 3 - 1 \;\Rightarrow\; \approx 316 \qquad (10^{2{,}5} = 316{,}2)$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Bilan de liaison

&#x20;

Pour savoir si un signal arrive assez fort :

$$\Large P_{\text{reçue,dBm}} = P_{\text{émise,dBm}} + \sum \text{gains}_{\text{dB}} - \sum \text{pertes}_{\text{dB}}$$

&#x20;

{% hint style="success" %}
**Exemple fibre** : laser à +3 dBm, 40 km à 0,25 dB/km, 2 connecteurs à 0,5 dB, un splitter 1:32 à 17 dB :

$$\Large P = 3 - 40\times 0{,}25 - 2\times 0{,}5 - 17 = 3 - 10 - 1 - 17 = -25\ \text{dBm} \approx 3{,}2\ \mu\text{W}$$

Si le récepteur a une sensibilité de −28 dBm, il reste **3 dB de marge**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Exercices

&#x20;

<details>

<summary>1. Convertir 25 dB, −14 dB et 40 dB en rapports de puissance</summary>

&#x20;

$$\Large 10^{2{,}5} \approx 316 \qquad 10^{-1{,}4} \approx 0{,}040 = 4\ \% \qquad 10^{4} = 10\,000$$

&#x20;

</details>

<details>

<summary>2. Un laser émet 0,32 mW. Combien en dBm ?</summary>

&#x20;

$$\Large 10\log_{10}(0{,}32) \approx -4{,}9\ \text{dBm}$$

&#x20;

</details>

<details>

<summary>3. Une fibre de 50 km à 0,2 dB/km reçoit −2 dBm. Quelle puissance en sortie, en dBm et en µW ?</summary>

&#x20;

Perte = 50 × 0,2 = 10 dB, donc −2 − 10 = **−12 dBm** :

$$\Large P = 10^{-1{,}2}\ \text{mW} \approx 0{,}063\ \text{mW} = 63\ \mu\text{W}$$

&#x20;

</details>

<details>

<summary>4. Une tension passe de 1 V à 0,5 V. Combien de dB ?</summary>

&#x20;

$$\Large 20\log_{10}(0{,}5) \approx -6\ \text{dB}$$

(et non −3 dB : c'est un rapport de **tensions**).

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* dB = 10 log(P₂/P₁) ; 20 log pour des tensions.
* +3 dB ≈ ×2, +10 dB = ×10 ; −14 dB ≈ 4 %.
* dBm = 10 log(P / 1 mW) ; 0 dBm = 1 mW.
* Bilan : P reçue = P émise + gains − pertes (tout en dB).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [2. Nyquist et Shannon](02-nyquist-shannon.md)
