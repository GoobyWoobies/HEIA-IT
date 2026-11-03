---
description: La transmission optique — atténuation, dispersion, fibres monomode et multimode, connecteurs, lasers, FTTH et GPON, mesures au microscope, à l'analyseur de spectre et à l'OTDR.
icon: lightbulb
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Fibre+optique
coverY: 0
---

# Fibre optique

<mark style="color:blue;">**Faire passer des bits avec de la lumière, sur des dizaines de kilomètres.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

La fibre perd très peu de puissance (≈ **0,2 dB/km** à 1550 nm) et offre une bande énorme. Ses deux ennemis sont l'**atténuation** (le signal faiblit) et la **dispersion** (les impulsions s'étalent). On choisit la **fenêtre** (850, 1310 ou 1550 nm), le **type de fibre** et le **laser** en fonction de la distance et du débit.
{% endhint %}

&#x20;

Ce chapitre correspond au <mark style="color:blue;">**TP03 – Transmission et communication optiques**</mark> (J. Robadey) et à ses slides de théorie.

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les réseaux suisses

&#x20;

La Suisse a **trois niveaux** de réseaux de communication :

&#x20;

```mermaid
flowchart LR
    N["Réseau national<br/>entre les grandes villes<br/>ZH, BE, BS, LU, GE, LS, FR…"] --> M["Réseau métro<br/>du national aux centraux"]
    M --> C["Central<br/>(ex. Schönberg)"]
    C --> A["Réseau d'accès<br/>du central à la maison"]

    style N fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style M fill:#dcfce7,stroke:#22c55e,color:#14532d
    style C fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style A fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
```

&#x20;

| Réseau | Part en fibre (chiffres du cours) |
| ------ | ---------------------------------- |
| <mark style="color:blue;">National</mark> | <mark style="color:green;">**100 % optique**</mark> |
| <mark style="color:green;">Métro</mark> | <mark style="color:green;">**100 % optique**</mark> |
| <mark style="color:red;">Accès</mark> | <mark style="color:orange;">**≈ 30 % optique**</mark> (le reste encore en cuivre), l'accès fribourgeois sera entièrement fibré d'ici quelques années |

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Ton parcours

&#x20;

| # | Page | Ce que tu y apprends |
| - | ---- | -------------------- |
| 1 | [Atténuation et dispersion](01-attenuation-dispersion.md) | Les trois paramètres qui limitent une liaison |
| 2 | [Fibres et fenêtres](02-fibres-et-fenetres.md) | Monomode vs multimode, les fenêtres I, II, III |
| 3 | [Connecteurs et polissage](03-connecteurs-polissage.md) | SC, LC, ST, E2000… PC, UPC, APC |
| 4 | [Les lasers](04-lasers.md) | Fabry-Perot vs DFB, longueur de cavité |
| 5 | [FTTH et GPON](05-ftth-gpon.md) | Point à point ou splitter passif |
| 6 | [Mesures optiques](06-mesures-optiques.md) | Microscope, analyseur de spectre, OTDR, boucle |
| 7 | [TP03 corrigé](07-tp03-corrige.md) | Les réponses P1 à P18 |

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Organisation du TP

&#x20;

{% columns %}
{% column %}
### Partie théorique

* Paramètres de transmission importants
* Connecteurs et polissage
* Lasers utilisés en télécom
* Technologies d'accès
{% endcolumn %}

{% column %}
### Partie pratique

* Propreté d'un connecteur : salir puis nettoyer une fibre
* Spectre d'émission dans le réseau d'accès (FTTH et GPON)
* Transmission à (très) longue distance avec un OTDR
{% endcolumn %}
{% endcolumns %}

&#x20;

{% hint style="warning" %}
**Matériel cher et unique** : un seul analyseur de spectre, un seul OTDR, un seul microscope, qui tournent entre les tables. Si l'appareil n'est pas libre, avance sur la **partie théorique** (P1 à P5, P10 à P13).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Commencer :**</mark> [1. Atténuation et dispersion](01-attenuation-dispersion.md)
