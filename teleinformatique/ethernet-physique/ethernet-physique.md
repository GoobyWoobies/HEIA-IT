---
description: Mesurer les signaux Ethernet à l'oscilloscope — temps et fréquence, code Manchester, trame Ethernet, 10BASE-T et 100BASE-TX.
icon: wave-square
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Ethernet+%C2%B7+Couche+physique
coverY: 0
---

# Ethernet et couche physique

<mark style="color:blue;">**Regarder les bits passer, en volts.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Sur un câble 10BASE-T, chaque bit dure **100 ns** et est codé en **Manchester** : un front au **milieu** de chaque bit. À l'oscilloscope, on reconnaît le **préambule**, le **SFD**, puis on peut lire l'**adresse MAC** bit par bit (attention : **LSB en premier**).
{% endhint %}

&#x20;

Ce chapitre correspond au <mark style="color:blue;">**TP02 – Introduction 2 (Oscilloscope)**</mark>, à la note d'application Tektronix *TCP/IPv4 and Ethernet 10BASE-T/100BASE-TX Debugging* et au mode d'emploi de l'oscilloscope du labo C10.22.

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Ton parcours

&#x20;

```mermaid
flowchart LR
    A["1. L'oscilloscope"] --> B["2. Temps et<br/>fréquence"]
    B --> C["3. Code<br/>Manchester"]
    C --> D["4. La trame<br/>Ethernet"]
    D --> E["5. 10BASE-T<br/>en pratique"]
    E --> F["6. 100BASE-TX"]
    F --> G["7. TP02 corrigé"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style B fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style E fill:#fce7f3,stroke:#ec4899,color:#831843
    style F fill:#fce7f3,stroke:#ec4899,color:#831843
    style G fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

| # | Page | Ce que tu y apprends |
| - | ---- | -------------------- |
| 1 | [L'oscilloscope](01-oscilloscope.md) | Sondes, Autoset, trigger, curseurs, mesures, zoom |
| 2 | [Temps et fréquence](02-temps-et-frequence.md) | Période, fréquence, FFT, spectre d'un signal carré, dBm |
| 3 | [Code Manchester](03-codage-manchester.md) | Les deux conventions, pourquoi un front par bit |
| 4 | [La trame Ethernet](04-trame-ethernet.md) | Préambule, SFD, MAC, type, données, PAD, FCS, LSB first |
| 5 | [10BASE-T en pratique](05-10base-t.md) | Brochage, link pulse, IFG, collisions, réglages de mesure |
| 6 | [100BASE-TX](06-100base-tx.md) | 4B5B, brouillage, MLT-3 |
| 7 | [TP02 corrigé](07-tp02-corrige.md) | Les réponses P1 à P11 |

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Pourquoi un oscilloscope ?

&#x20;

Pour comprendre la transmission de bits sur un canal physique, il faut connaître deux appareils « classiques » :

&#x20;

{% columns %}
{% column %}
### Oscilloscope

Montre l'**amplitude** (en volts) en fonction du **temps** (en secondes). C'est la vue « domaine **temporel** ».
{% endcolumn %}

{% column %}
### Analyseur de spectre

Montre la **puissance** (en W ou en dBm) en fonction de la **fréquence** (en Hz). C'est la vue « domaine **fréquentiel** » : elle donne la **bande** B occupée par le signal.
{% endcolumn %}
{% endcolumns %}

&#x20;

Les oscilloscopes modernes sont **numériques** : ils échantillonnent et quantifient le signal très finement, l'affichent presque sans retard, peuvent le **stocker** et faire du **traitement numérique** (*digital signal processing*), dont la **FFT** qui les transforme en analyseur de spectre.

&#x20;

<mark style="color:green;">**→ Commencer :**</mark> [1. L'oscilloscope](01-oscilloscope.md)
