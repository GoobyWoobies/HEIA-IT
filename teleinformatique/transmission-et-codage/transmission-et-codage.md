---
description: Les outils de calcul de la téléinformatique — décibels et dBm, capacité d'un canal (Nyquist et Shannon) et code correcteur de Hamming, avec exercices corrigés.
icon: calculator
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Transmission+%26+codage
coverY: 0
---

# Transmission et codage

<mark style="color:blue;">**Combien de bits peut-on faire passer, et comment les protéger.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Les **décibels** servent à additionner des gains et des pertes. **Nyquist** donne le débit maximal d'un canal **sans bruit** selon le nombre de niveaux ; **Shannon** donne la **limite absolue** avec du bruit. Le **code de Hamming** ajoute des bits de parité pour **corriger** une erreur.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les pages

&#x20;

```mermaid
flowchart LR
    A["1. Décibels<br/>et dBm"] --> B["2. Nyquist<br/>et Shannon"]
    B --> C["3. Code<br/>de Hamming"]

    style A fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

| # | Page | Exercice corrigé |
| - | ---- | ---------------- |
| 1 | [Décibels et dBm](01-decibels.md) | Conversions et bilans de liaison |
| 2 | [Nyquist et Shannon](02-nyquist-shannon.md) | **Ex. 3-01** : 3100 Hz, 25 dB |
| 3 | [Code de Hamming](03-code-de-hamming.md) | **Ex. 2.5-bis** : 16 bits de données |

&#x20;

{% hint style="success" %}
**Pourquoi ces outils ensemble ?** Le **dB** sert partout (fibre, spectre, SNR). Le SNR en dB entre dans la formule de **Shannon**. Et quand le canal fait quand même des erreurs, on les **détecte** (CRC, voir le [FCS Ethernet](../ethernet-physique/04-trame-ethernet.md)) ou on les **corrige** (Hamming).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Commencer :**</mark> [1. Décibels et dBm](01-decibels.md)
