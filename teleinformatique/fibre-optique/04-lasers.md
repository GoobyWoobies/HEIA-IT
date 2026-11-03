---
description: Les lasers de télécom — Fabry-Perot multimode et DFB monomode, spectre, longueur de cavité et choix selon la distance.
icon: bolt
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Les+lasers
coverY: 0
---

# 4. Les lasers

<mark style="color:blue;">**Plusieurs raies ou une seule : tout dépend de la cavité.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Un laser **Fabry-Perot** (FP) est une cavité entre deux miroirs : il émet **plusieurs modes** (plusieurs raies), il est **bon marché**. Un laser **DFB** (*Distributed Feedback*) a un **réseau de Bragg** gravé dans la couche active : il n'émet **qu'un seul mode**, très fin, et va beaucoup plus loin. Il est plus **cher**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le laser Fabry-Perot

&#x20;

* Une **zone active** (semi-conducteur qui amplifie la lumière) entre **deux miroirs** (les faces clivées du cristal), à distance L.
* Seules les ondes qui forment une **onde stationnaire** dans la cavité sont amplifiées : celles dont un nombre **entier** de demi-longueurs d'onde tient dans L. Ce sont les **modes longitudinaux**.
* Plusieurs modes tombent dans la **courbe de gain** du matériau : le laser émet **plusieurs raies** séparées de Δλ.

&#x20;

$$\Large m\,\frac{\lambda}{2n} = L \qquad \Rightarrow \qquad \Delta\lambda = \frac{\lambda^2}{2\,n\,L} \qquad \Leftrightarrow \qquad L = \frac{\lambda^2}{2\,n\,\Delta\lambda}$$

&#x20;

avec n l'indice de réfraction du semi-conducteur (≈ 3,5 pour l'InP / InGaAsP).

&#x20;

{% hint style="success" %}
**Exemple (P14 f)** : un FP upstream à λ = 1310 nm, pics espacés de Δλ = 1 nm, n ≈ 3,5 :

$$\Large L = \frac{(1310\cdot 10^{-9})^2}{2 \times 3{,}5 \times 1\cdot 10^{-9}} \approx 2{,}45\cdot 10^{-4}\ \text{m} = 245\ \mu\text{m}$$

Une cavité d'environ **0,25 mm** : c'est l'ordre de grandeur réel d'une puce laser.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le laser DFB

&#x20;

* Au-dessus de la couche active, un **réseau de diffraction** (*grating*, réseau de Bragg) : une ondulation périodique gravée tout le long de la puce.
* Ce réseau réfléchit **une seule** longueur d'onde (celle qui correspond à son pas) : la rétroaction est **distribuée** sur toute la longueur, d'où le nom.
* Résultat : **une seule raie** très étroite. Les autres modes sont écrasés de plus de 30 à 40 dB (SMSR, *Side Mode Suppression Ratio*).

&#x20;

<figure><img src="../../.gitbook/assets/tinf-fp-dfb.png" alt="Spectre d'un laser Fabry-Perot et d'un laser DFB"><figcaption><p>À l'analyseur de spectre, un FP montre un peigne de raies ; un DFB une seule raie qui domine le bruit.</p></figcaption></figure>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Comparaison

&#x20;

| | Fabry-Perot | DFB |
| - | ----------- | --- |
| Modes | <mark style="color:orange;">**plusieurs**</mark> (multimode longitudinal) | <mark style="color:green;">**un seul**</mark> (monomode) |
| Largeur spectrale | quelques nm | < 0,1 nm |
| Dispersion chromatique subie | forte (Δλ grand) | très faible |
| Distance / débit | courtes à moyennes distances | longues distances, hauts débits, WDM |
| Prix | <mark style="color:green;">bas</mark> | <mark style="color:orange;">élevé</mark> |
| Usage typique en accès | **upstream** à 1310 nm (dans l'ONT de chaque maison) | **downstream** à 1490 / 1550 nm (dans l'OLT du central) |

&#x20;

{% hint style="info" %}
**Monomode ou multimode** désigne deux choses différentes : pour une **fibre**, ce sont les modes **transverses** (chemins dans le cœur) ; pour un **laser**, ce sont les modes **longitudinaux** (raies du spectre). Une fibre monomode peut transporter la lumière d'un laser FP multimode.
{% endhint %}

&#x20;

{% hint style="success" %}
**Pourquoi un FP à 1310 nm et un DFB à 1550 nm ?** À 1310 nm, la dispersion chromatique est **nulle** : la largeur spectrale du FP ne gêne presque pas. À 1550 nm, la dispersion vaut 17 ps/(nm·km) : il faut un laser **étroit** (DFB). Et comme il y a **un** OLT pour **beaucoup** d'ONT, on met le laser cher **une seule fois**, au central.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · En résumé

&#x20;

{% hint style="success" %}
* FP : deux miroirs, plusieurs raies espacées de Δλ = λ² / (2nL), bon marché.
* DFB : réseau de Bragg, une seule raie, cher, longue distance.
* En accès : FP upstream 1310 nm (maison), DFB downstream 1490-1550 nm (central).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [5. FTTH et GPON](05-ftth-gpon.md)
