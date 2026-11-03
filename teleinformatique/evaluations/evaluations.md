---
description: Les travaux écrits de téléinformatique — format, thèmes qui reviennent chaque année, erreurs vues dans les copies corrigées, et trois TE blancs avec corrigé.
icon: clipboard-check
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=%C3%89valuations
coverY: 0
---

# Évaluations

<mark style="color:blue;">**Les mêmes thèmes reviennent chaque année : entraîne-toi dessus.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Le TE1 du semestre d'automne porte sur la **structure des réseaux, le modèle OSI et la couche physique**. En regardant les TE1 de **2023, 2024 et 2025**, cinq thèmes tombent presque à chaque fois : **modèle OSI**, **modulation**, **numérisation**, **multiplexage** ou **Shannon / Nyquist**, et un **vrai ou faux**. Les trois TE blancs ci-dessous suivent ce format. Fais-les **en 90 minutes, sans documents**, puis corrige-toi.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le format du TE

&#x20;

| Élément | Ce qu'on a vu dans les anciens TE |
| ------- | --------------------------------- |
| <mark style="color:blue;">Durée</mark> | **90 minutes** |
| <mark style="color:blue;">Documents</mark> | **Aucun**. Les formules (Nyquist, Shannon, dB) sont **données** en première page |
| <mark style="color:blue;">Structure</mark> | 5 ou 6 exercices de 5 à 24 points, plus parfois un **bonus** de 3 points |
| <mark style="color:blue;">Total</mark> | 55 à 60 points pour la partie écrite (en 2025 : 55 points écrits + une partie Moodle + un bonus) |
| <mark style="color:blue;">Consigne</mark> | « Développez et **justifiez**. Une réponse calculée **sans le calcul** n'est comptée que partiellement. » |

&#x20;

{% hint style="warning" %}
**Vrai ou faux** : en 2025, chaque affirmation valait **4 points** : **1 point** pour vrai ou faux, **3 points** pour la **justification**. Un « Vrai » sans explication rapporte donc presque rien.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les thèmes qui reviennent

&#x20;

| Thème | 2023 | 2024 | 2025 | Où réviser |
| ----- | :--: | :--: | :--: | ---------- |
| Modèle OSI : système ouvert, couches, protocole et service, SAP, encapsulation | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | [Modèle OSI et encapsulation](../reseaux-locaux/03-modele-osi-encapsulation.md) |
| Modulation : ASK, FSK, PSK, lire les bits, QAM | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | Corrigés des TE blancs ci-dessous |
| Numérisation : échantillonnage, quantification, codage | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | [Nyquist et Shannon](../transmission-et-codage/02-nyquist-shannon.md) |
| Multiplexage temporel, temps de garde | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | | TE blanc 2 |
| Shannon et Nyquist (calcul) | | <mark style="color:green;">**oui**</mark> | | [Nyquist et Shannon](../transmission-et-codage/02-nyquist-shannon.md) |
| Types de réseaux (PAN, SAN, LAN, MAN, WAN…) | <mark style="color:green;">**oui**</mark> | bonus | | TE blanc 2 |
| Vrai ou faux (topologies, câbles, collisions, OTDR) | | | <mark style="color:green;">**oui**</mark> | Tous les thèmes |
| Décodage d'une trame Manchester à l'oscilloscope | | | <mark style="color:green;">**oui**</mark> | [Code Manchester](../ethernet-physique/03-codage-manchester.md), [Trame Ethernet](../ethernet-physique/04-trame-ethernet.md) |
| Bonus : FCS, User-Agent, 10BASE-T et 10BASE2, spectre d'un carré | <mark style="color:green;">**oui**</mark> | <mark style="color:green;">**oui**</mark> | | [Temps et fréquence](../ethernet-physique/02-temps-et-frequence.md) |

&#x20;

{% hint style="info" %}
Le **TE2** (janvier) change de sujet : **théorie de l'information** (entropie, Huffman, Lempel-Ziv), **traitement d'erreur** (code polynomial et CRC, distance de Hamming) et **fenêtre d'anticipation** (ARQ). Les TE blancs de cette page préparent le **TE1**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Où les points se perdent

&#x20;

Ce que montrent les copies corrigées :

&#x20;

| Erreur dans la copie | Ce qu'il fallait écrire |
| -------------------- | ----------------------- |
| « Un OTDR mesure grâce à la **dispersion** » | <mark style="color:red;">Faux.</mark> L'OTDR mesure la lumière **rétrodiffusée** (diffusion de Rayleigh) et les **réflexions** (Fresnel) |
| « On voit des **collisions** sur les câbles Ethernet » | Les câbles à paires torsadées ont une **paire par sens** : avec un switch en full duplex, il n'y a **pas** de collision. Sur un **coax** (bus partagé), oui |
| « Système ouvert = interfaces standardisées » (noté 1/2) | Il faut dire **à quoi ça sert** : faire communiquer des systèmes de **fabricants différents** |
| « La fréquence d'échantillonnage est correcte » sans raison | Toujours **justifier** : Nyquist, fe ≥ 2 · fmax, avec les chiffres |
| Protocole et service mélangés | **Protocole** = règles entre couches **de même niveau** (horizontal). **Service** = ce que la couche N **offre** à la couche N+1 (vertical), via un **SAP** |
| « La radio a besoin de modulation pour envoyer du numérique » (noté 1/2) | Deux raisons : la **taille de l'antenne** (environ λ/4) et le **partage du spectre** (une porteuse par station) |
| Types de réseaux : portée du **PAN** fausse | PAN ≈ **10 m** (autour d'une personne), LAN ≈ 1 km, MAN ≈ 10 km, WAN ≈ 1000 km |

&#x20;

{% hint style="success" %}
**Méthode pour chaque réponse** : 1) donner la **réponse**, 2) la **justifier** en une ou deux phrases avec le **mot technique**, 3) ajouter un **chiffre** ou un **exemple**. Pour un calcul : la formule, les valeurs, le résultat **avec l'unité**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les TE blancs

&#x20;

| # | TE blanc | Exercices | Points |
| - | -------- | --------- | :----: |
| 1 | [TE blanc 1 : structure, OSI, couche physique](01-te-blanc-1.md) | Vrai ou faux, décodage Manchester, modèle OSI, numérisation, modulation | 55 |
| 2 | [TE blanc 2 : réseaux locaux et Ethernet](02-te-blanc-2.md) | Vrai ou faux, lecture d'une trame, multiplexage et types de réseaux, Shannon et Nyquist, MLT-3 | 55 |
| 3 | [TE blanc 3 : fibre optique et transmission](03-te-blanc-3.md) | Vrai ou faux, trace OTDR, OSI et encapsulation, liaison optique, modulation QAM | 55 |

&#x20;

{% hint style="warning" %}
**Joue le jeu** : chrono de 90 minutes, réponses sur papier, et **n'ouvre les corrigés qu'à la fin**. Note-toi avec le barème de chaque exercice.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Commencer :**</mark> [TE blanc 1](01-te-blanc-1.md)
