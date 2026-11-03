---
description: Fast Ethernet 100BASE-TX — codage 4B5B, symboles de contrôle, brouillage (scrambling) et code MLT-3 à trois niveaux.
icon: gauge-high
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=100BASE-TX
coverY: 0
---

# 6. 100BASE-TX

<mark style="color:blue;">**Dix fois plus vite, donc trois transformations au lieu d'une.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

100BASE-TX (Fast Ethernet, CAT5) transforme les données en trois étapes : **4B5B** (pas de longue suite de zéros), **brouillage** (moins de rayonnement), **MLT-3** (trois niveaux, moins de hautes fréquences). Résultat : 100 Mbit/s utiles avec une fréquence fondamentale max de **31,25 MHz**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le support

&#x20;

* **100 Mbit/s** nominal sur câble **catégorie 5 (CAT5)** ou mieux.
* Une paire pour **émettre**, une paire pour **recevoir** et détecter les collisions.
* Half-duplex ou full-duplex, comme 10BASE-T.
* Norme de codage : ANSI X3.263-1995 (**TP-PMD**).

&#x20;

```mermaid
flowchart LR
    D["Données<br/>100 Mbit/s"] --> A["4B5B<br/>-> 125 Mbaud"]
    A --> B["Brouillage<br/>(scrambler)"]
    B --> C["MLT-3<br/>3 niveaux"]
    C --> L(["paire torsadée<br/>CAT5"])

    style A fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#fce7f3,stroke:#ec4899,color:#831843
```

&#x20;

{% hint style="warning" %}
Ces trois transformations rendent un signal 100BASE-TX **presque impossible à décoder à la main** à l'oscilloscope. Au TP, on reste en 10BASE-T.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le codage 4B5B

&#x20;

Chaque groupe de **4 bits** est remplacé par un mot de **5 bits** choisi pour avoir **au plus un 0 en tête** et **au plus deux 0 en queue**. Il n'y a donc jamais plus de 3 zéros de suite : le récepteur garde son horloge.

&#x20;

$$\Large 100\ \text{Mbit/s} \times \frac{5}{4} = 125\ \text{Mbaud} \qquad T = \frac{1}{125\ \text{MHz}} = 8\ \text{ns}$$

&#x20;

{% columns %}
{% column %}
| Hex | 4 bits | 5 bits |
| --- | ------ | ------ |
| 0 | 0000 | 11110 |
| 1 | 0001 | 01001 |
| 2 | 0010 | 10100 |
| 3 | 0011 | 10101 |
| 4 | 0100 | 01010 |
| 5 | 0101 | 01011 |
| 6 | 0110 | 01110 |
| 7 | 0111 | 01111 |
{% endcolumn %}

{% column %}
| Hex | 4 bits | 5 bits |
| --- | ------ | ------ |
| 8 | 1000 | 10010 |
| 9 | 1001 | 10011 |
| A | 1010 | 10110 |
| B | 1011 | 10111 |
| C | 1100 | 11010 |
| D | 1101 | 11011 |
| E | 1110 | 11100 |
| F | 1111 | 11101 |
{% endcolumn %}
{% endcolumns %}

&#x20;

### Les symboles de contrôle

Avec 5 bits on a 32 mots, les données n'en utilisent que 16. Certains autres servent au **protocole** ; le reste est **invalide**.

&#x20;

| Symbole | Rôle | Code 5 bits |
| ------- | ---- | ----------- |
| <mark style="color:blue;">I</mark> | **IDLE** (repos) | 11111 |
| <mark style="color:blue;">J</mark> | Début n° 1 | 11000 |
| <mark style="color:blue;">K</mark> | Début n° 2 | 10001 |
| <mark style="color:blue;">T</mark> | Fin | 01101 |
| <mark style="color:blue;">R</mark> | Reset | 00111 |
| <mark style="color:blue;">H</mark> | Erreur de transmission | 00100 |

&#x20;

* **SSD** (Start-of-Stream Delimiter) = **J K**, avant le préambule.
* **ESD** (End-of-Stream Delimiter) = **T R**, après le FCS.
* Le symbole **H** propage les erreurs de réception.
* Entre les trames, on envoie **IDLE** en continu : il prouve que le **lien est intègre** et garde l'**horloge** du récepteur calée. Contrairement à 10BASE-T, la ligne **n'est jamais au repos**.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Le brouillage (scrambling)

&#x20;

Après 4B5B, les bits sont **mélangés** par un générateur pseudo-aléatoire connu des deux côtés. Les longues suites répétitives (comme IDLE = 11111…) produiraient des raies d'énergie à des fréquences fixes, donc du **rayonnement électromagnétique**. Brouillé, le spectre est étalé.

Conséquence : les **mêmes données** envoyées à deux moments différents donnent des **formes d'onde différentes**.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Le code MLT-3

&#x20;

**MLT-3** (*Multi-Level Transmit*, 3 niveaux) parcourt en boucle les états **−1, 0, +1, 0, −1, 0, +1…**

&#x20;

* bit **1** → on passe à l'**état suivant** ;
* bit **0** → on **reste** dans le même état.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-mlt3.png" alt="Exemple de codage MLT-3"><figcaption><p>Il faut quatre 1 de suite pour faire une période complète : la fréquence est divisée par 4 par rapport au débit de symboles.</p></figcaption></figure>

&#x20;

$$\Large f_{\max} = \frac{125\ \text{Mbaud}}{4} = 31{,}25\ \text{MHz} \qquad (\text{période} = 4 \times 8\ \text{ns} = 32\ \text{ns})$$

&#x20;

Sur paire non blindée, le signal différentiel MLT-3 fait de **950 mV à 1050 mV** d'amplitude.

&#x20;

{% hint style="success" %}
**Pourquoi tout ça ?** Pour que **100 Mbit/s** tiennent dans la bande d'un câble CAT5 (≈ 100 MHz) : 31,25 MHz de fondamentale seulement, au lieu de 62,5 MHz en NRZ ou 100 MHz en Manchester.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Mesurer du 100BASE-TX

&#x20;

* Même sondage qu'en 10BASE-T, mais **1 GS/s** minimum (bit de 8 ns).
* Record de 20 M points à 2 ms/div → 20 ms capturées.
* Trigger sur le **SFD** ; la fonction de recherche (*Wave Inspector*) marque tous les SFD d'un long enregistrement, car la ligne est toujours active (IDLE) et les trames ne se voient pas à l'œil.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* 4B5B : 4 bits → 5 bits, 100 Mbit/s → 125 Mbaud, pas plus de 3 zéros de suite.
* Symboles de contrôle : I (IDLE), J K (début), T R (fin), H (erreur).
* Brouillage : moins de rayonnement. MLT-3 : 3 niveaux, fondamentale ≤ 31,25 MHz.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [7. TP02 corrigé](07-tp02-corrige.md)
