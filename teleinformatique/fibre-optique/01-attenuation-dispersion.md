---
description: Atténuation (perte en dB/km), dispersion chromatique et dispersion modale, leurs effets sur les bits, et pourquoi longue distance et haut débit sont les plus touchés.
icon: arrow-trend-down
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Att%C3%A9nuation+%26+dispersion
coverY: 0
---

# 1. Atténuation et dispersion

<mark style="color:blue;">**Le signal devient plus faible et plus flou.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

L'**atténuation** diminue la **hauteur** des impulsions : à la fin, le récepteur ne les distingue plus du bruit. La **dispersion** (chromatique ou modale) **élargit** les impulsions : elles finissent par se chevaucher. Plus la fibre est **longue** et le débit **élevé**, plus c'est grave.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · L'atténuation

&#x20;

C'est la **perte de puissance** le long de la fibre, donnée en **dB/km**.

&#x20;

$$\Large A_{\text{dB}} = \alpha \cdot L \qquad P_{\text{sortie,dBm}} = P_{\text{entrée,dBm}} - \alpha L - \text{pertes connecteurs}$$

&#x20;

<figure><img src="../../.gitbook/assets/tinf-attenuation-fenetres.png" alt="Atténuation d'une fibre en fonction de la longueur d'onde"><figcaption><p>L'atténuation dépend de la longueur d'onde. Les creux de la courbe sont les fenêtres de transmission.</p></figcaption></figure>

&#x20;

D'où vient-elle ?

* <mark style="color:blue;">**Diffusion de Rayleigh**</mark> : de minuscules irrégularités du verre diffusent la lumière, d'autant plus que λ est **courte** (en 1/λ⁴). C'est aussi elle que mesure l'OTDR (rétrodiffusion).
* <mark style="color:blue;">**Absorption**</mark> : par les impuretés, surtout les ions **OH⁻** (eau), d'où le pic vers **1383 nm** sur les fibres anciennes, et par le verre lui-même dans l'infrarouge (> 1600 nm).
* <mark style="color:blue;">**Courbures**</mark>, **soudures**, **connecteurs** (sales ou mal alignés).

&#x20;

| Fenêtre | Atténuation typique |
| ------- | ------------------- |
| 850 nm | ≈ 2,5 à 3 dB/km |
| 1310 nm | ≈ 0,35 dB/km |
| 1550 nm | <mark style="color:green;">**≈ 0,2 dB/km**</mark> (le minimum) |

&#x20;

{% hint style="success" %}
**Calcul rapide** : 50 km à 1550 nm → 50 × 0,2 = **10 dB** de perte, la puissance est divisée par 10. À 1310 nm → 50 × 0,35 ≈ **17,5 dB**, divisée par ≈ 56. Rappel des dB : [Décibels et dBm](../transmission-et-codage/01-decibels.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · La dispersion chromatique

&#x20;

Un laser n'émet jamais **une seule** longueur d'onde : il a une petite **largeur spectrale** Δλ. Or dans le verre, chaque couleur va à une **vitesse différente**. Une impulsion qui contient plusieurs couleurs **s'étale** dans le temps.

&#x20;

$$\Large \Delta t = D \cdot L \cdot \Delta\lambda \qquad [D] = \frac{\text{ps}}{\text{nm}\cdot\text{km}}$$

&#x20;

<figure><img src="../../.gitbook/assets/tinf-dispersion.png" alt="Dispersion chromatique en fonction de la longueur d'onde"><figcaption><p>La dispersion chromatique s'annule vers 1310 nm et vaut environ 17 ps/(nm·km) à 1550 nm.</p></figcaption></figure>

&#x20;

{% hint style="info" %}
**Exemple** : laser Fabry-Perot de Δλ = 5 nm à 1550 nm, sur 50 km :

$$\Large \Delta t = 17 \times 50 \times 5 = 4250\ \text{ps} \approx 4{,}3\ \text{ns}$$

À 10 Gbit/s un bit dure 0,1 ns : les bits se mélangent complètement. Avec un laser DFB (Δλ ≈ 0,1 nm), Δt ≈ 85 ps : ça passe encore.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · La dispersion modale

&#x20;

Dans une fibre **multimode** (cœur large, 50 ou 62,5 µm), la lumière suit **plusieurs chemins** (modes) : droit dans l'axe, ou en zigzag par réflexions. Les chemins en zigzag sont **plus longs** : leurs photons arrivent **en retard**. Une impulsion s'étale aussi, même avec une seule couleur.

&#x20;

{% hint style="success" %}
La fibre **monomode** (cœur de ≈ 9 µm) ne laisse passer **qu'un seul mode** : **pas de dispersion modale**. C'est pour ça qu'on l'utilise sur les longues distances. Voir [Fibres et fenêtres](02-fibres-et-fenetres.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les effets sur les bits

&#x20;

<figure><img src="../../.gitbook/assets/tinf-dispersion-bits.png" alt="Impulsions élargies par la dispersion"><figcaption><p>Après une longue distance, les impulsions sont plus basses (atténuation) et plus larges (dispersion) : c'est l'interférence entre symboles.</p></figcaption></figure>

&#x20;

| Paramètre | Effet sur le signal | Conséquence |
| --------- | ------------------- | ----------- |
| <mark style="color:blue;">Atténuation</mark> | Impulsions plus **basses** | Le **rapport signal / bruit** baisse, le récepteur se trompe ; portée limitée |
| <mark style="color:blue;">Dispersion chromatique</mark> | Impulsions plus **larges** (selon Δλ du laser) | **Interférence entre symboles** : un 1 déborde sur le 0 voisin |
| <mark style="color:blue;">Dispersion modale</mark> | Impulsions plus **larges** (selon les chemins) | Idem ; limite le produit **débit × distance** en multimode |

&#x20;

### Pourquoi longue distance et haut débit souffrent le plus

* L'atténuation et la dispersion sont **proportionnelles à la longueur** L : plus c'est long, plus les impulsions sont basses et larges.
* À **haut débit**, un bit dure **peu de temps** : un étalement de quelques ns, négligeable pour un bit de 1 µs, recouvre **plusieurs** bits de 0,1 ns.

$$\Large \text{il faut} \quad \Delta t \ll T_{\text{bit}} = \frac{1}{\text{débit}}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* Atténuation : perte en dB/km, minimum ≈ 0,2 dB/km à 1550 nm.
* Dispersion chromatique : Δt = D · L · Δλ, nulle vers 1310 nm, ≈ 17 ps/(nm·km) à 1550 nm.
* Dispersion modale : seulement en multimode (plusieurs chemins).
* Les deux limitent la distance ; la dispersion limite surtout le **débit**.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [2. Fibres et fenêtres](02-fibres-et-fenetres.md)
