---
description: Période et fréquence, fréquence fondamentale, spectre d'un signal carré (harmoniques impaires), composante continue et puissance en dBm.
icon: chart-simple
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Temps+%26+fr%C3%A9quence
coverY: 0
---

# 2. Temps et fréquence

<mark style="color:blue;">**Un même signal, deux façons de le regarder.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Un signal périodique de période T a une **fréquence fondamentale** f₁ = 1/T. Un signal **carré** n'est pas une seule fréquence : c'est la somme de sinusoïdes à f₁, 3f₁, 5f₁… (harmoniques **impaires**), plus une **composante continue** (sa moyenne, à 0 Hz).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Période et fréquence

&#x20;

$$\Large f = \frac{1}{T} \qquad [f] = \text{Hz} = \text{s}^{-1}$$

&#x20;

| Période T | Fréquence f |
| --------- | ----------- |
| 1 ms | 1 kHz |
| 1 µs | 1 MHz |
| 100 ns | 10 MHz |
| 8 ns | 125 MHz |

&#x20;

{% hint style="info" %}
**Fréquence d'un signal continu** (tension constante) : **0 Hz**. Il ne se répète pas, il ne varie pas. Dans un spectre, la **moyenne** d'un signal apparaît comme une raie à **f = 0** : la **composante continue** (DC).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le spectre d'un signal carré

&#x20;

<figure><img src="../../.gitbook/assets/tinf-carre-spectre.png" alt="Signal carré de 1 kHz et son spectre"><figcaption><p>Le signal de calibration (0 à 2,5 V, 1 kHz) vu à l'oscilloscope et après FFT.</p></figcaption></figure>

&#x20;

La **série de Fourier** d'un carré d'amplitude crête-à-crête A, centré sur sa moyenne A/2 :

&#x20;

$$\Large u(t) = \frac{A}{2} + \frac{2A}{\pi}\left(\sin(\omega_1 t) + \frac{1}{3}\sin(3\omega_1 t) + \frac{1}{5}\sin(5\omega_1 t) + \dots\right)$$

&#x20;

avec $$\omega_1 = 2\pi f_1$$. On en tire trois choses à **retenir** :

&#x20;

* <mark style="color:blue;">**Raie à 0 Hz**</mark> : la moyenne A/2 (ici 1,25 V).
* <mark style="color:blue;">**Raies à f₁, 3f₁, 5f₁…**</mark> : seulement les **impaires** (rapport cyclique 50 %).
* <mark style="color:blue;">**Amplitude en 1/n**</mark> : la 3ᵉ harmonique vaut 1/3 de la fondamentale, la 5ᵉ 1/5…

&#x20;

{% hint style="success" %}
**Lien avec le TP (P2-P3)** : pour le signal de calibration à 1 kHz, la FFT (CF 10 kHz, Span 20 kHz) montre des pics à **1, 3, 5, 7, 9… kHz**, de plus en plus petits. Le premier pic, mesuré avec les curseurs, est la **fréquence fondamentale** : l'inverse de la période mesurée à l'oscilloscope.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Pourquoi c'est important en télécom ?** Des fronts raides = beaucoup d'harmoniques = une **large bande** de fréquences. Un câble a une bande limitée : il coupe les hautes harmoniques et arrondit les fronts. Plus le débit est haut, plus la bande nécessaire est grande.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Puissance en dBm

&#x20;

L'analyseur de spectre affiche la puissance en **dBm** : des décibels **par rapport à 1 mW**.

&#x20;

$$\Large P_{\text{dBm}} = 10\log_{10}\left(\frac{P}{1\ \text{mW}}\right) \qquad P = 1\ \text{mW}\cdot 10^{P_{\text{dBm}}/10}$$

&#x20;

| dBm | mW |
| --- | -- |
| +20 dBm | 100 mW |
| +10 dBm | 10 mW |
| 0 dBm | 1 mW |
| −10 dBm | 0,1 mW |
| −20 dBm | 0,01 mW = 10 µW |
| −30 dBm | 1 µW |

&#x20;

Tout le détail (dB, dBm, règles de calcul mental) est dans la page [Décibels et dBm](../transmission-et-codage/01-decibels.md).

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Échantillonnage : combien de points par bit ?

&#x20;

Un oscilloscope numérique **échantillonne** le signal. Pour décoder un bus série, il faut au moins **8 à 10 échantillons par bit** :

&#x20;

| Ethernet | Durée d'un bit | Fréquence d'échantillonnage min. | Durée capturée avec 20 M points |
| -------- | -------------- | -------------------------------- | ------------------------------- |
| 10BASE-T | 100 ns | 100 MS/s | 200 ms |
| 100BASE-TX | 8 ns | 1 GS/s | 20 ms |

&#x20;

$$\Large \text{durée capturée} = \frac{\text{nombre de points}}{\text{fréquence d'échantillonnage}} = \frac{20\cdot 10^6}{100\cdot 10^6\ \text{S/s}} = 0{,}2\ \text{s}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* f = 1/T ; un signal continu est à 0 Hz.
* Carré à 50 % : composante DC + harmoniques impaires d'amplitude en 1/n.
* dBm = 10 log(P / 1 mW) ; 0 dBm = 1 mW, chaque −10 dB divise par 10.
* Échantillonner à au moins 8-10 points par bit.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [3. Code Manchester](03-codage-manchester.md)
