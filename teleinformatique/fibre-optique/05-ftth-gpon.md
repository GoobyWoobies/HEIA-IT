---
description: Les réseaux d'accès fibrés — FTTH point à point et GPON avec splitter passif, OLT et ONT, longueurs d'onde upstream et downstream.
icon: house-signal
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=FTTH+%26+GPON
coverY: 0
---

# 5. FTTH et GPON

<mark style="color:blue;">**Une fibre par maison, ou une fibre partagée.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**FTTH** (*Fiber To The Home*) = la fibre arrive jusque dans le logement. Deux architectures : **point à point (p2p)**, une fibre dédiée du central à chaque maison ; ou **GPON**, une seule fibre du central jusqu'à un **splitter passif** qui la partage entre jusqu'à 32 ou 64 maisons.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le vocabulaire

&#x20;

| Terme | Signification |
| ----- | ------------- |
| <mark style="color:blue;">**OLT**</mark> | *Optical Line Terminator* : l'équipement de l'opérateur, au **central** |
| <mark style="color:blue;">**ONT**</mark> | *Optical Network Terminator* : le **routeur optique** de la maison (ex. Genexis) |
| <mark style="color:blue;">**PON**</mark> | *Passive Optical Network* : réseau sans électronique entre OLT et ONT |
| <mark style="color:blue;">**Splitter**</mark> | Coupleur **passif** qui divise la lumière d'une fibre vers N fibres |
| <mark style="color:blue;">**Downstream / upstream**</mark> | Sens central → maison / maison → central |

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les deux topologies

&#x20;

```mermaid
flowchart LR
    subgraph P2P["FTTH point à point"]
        direction LR
        O1["OLT<br/>(central)"] --> M1["maison 1"]
        O1 --> M2["maison 2"]
        O1 --> M3["maison 3"]
        O1 --> M4["maison …"]
    end
    subgraph GP["GPON"]
        direction LR
        O2["OLT<br/>(central)"] -- "1 fibre" --> S{{"splitter<br/>passif 1:N"}}
        S --> N1["maison 1"]
        S --> N2["maison 2"]
        S --> N3["maison 3"]
        S --> N4["maison …"]
    end

    style O1 fill:#dcfce7,stroke:#22c55e,color:#14532d
    style O2 fill:#dcfce7,stroke:#22c55e,color:#14532d
    style S fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

{% columns %}
{% column %}
### FTTH p2p

* **Une fibre dédiée** (souvent 2 ou 4 en Suisse) par logement, du central à la maison.
* Le débit de la fibre est pour **un seul** client ; facile à faire évoluer, à dégrouper entre opérateurs.
* <mark style="color:orange;">Beaucoup de fibres</mark> et un port d'OLT par client.
* Typiquement Ethernet point à point : 1310 nm upstream, 1490 / 1550 nm downstream sur **une** fibre (bidirectionnel en longueur d'onde).
{% endcolumn %}

{% column %}
### GPON

* **Gigabit PON** (ITU-T G.984) : **2,488 Gbit/s** descendant, **1,244 Gbit/s** montant, **partagés**.
* Une fibre du central, un **splitter passif** (1:32, 1:64) près des maisons.
* **Downstream** : **diffusion** à tous (chaque ONT ne garde que ses données, chiffrées). **Upstream** : **TDMA**, chaque ONT parle dans son créneau de temps attribué par l'OLT.
* <mark style="color:green;">Peu de fibres</mark>, rien d'actif sur le terrain ; <mark style="color:orange;">débit partagé</mark>, pertes du splitter (≈ 3 dB par division par 2 : 1:32 ≈ 15-17 dB).
{% endcolumn %}
{% endcolumns %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Les longueurs d'onde

&#x20;

On fait passer les deux sens sur **une même fibre**, chacun avec sa couleur (multiplexage en longueur d'onde) :

&#x20;

| Sens | λ | Laser | Où |
| ---- | - | ----- | -- |
| <mark style="color:blue;">Upstream</mark> (maison → central) | **1310 nm** (fenêtre II) | souvent **Fabry-Perot** (bon marché) | ONT |
| <mark style="color:purple;">Downstream</mark> données | **1490 nm** (GPON) / ≈ 1550 nm | **DFB** | OLT |
| Downstream vidéo (option RF overlay) | 1550 nm | DFB | tête de réseau |

&#x20;

$$\Large \text{pertes splitter } 1{:}N \approx 10\log_{10}(N) + \text{pertes en excès} \qquad 1{:}32 \;\Rightarrow\; 15\ \text{dB} + \approx 1\text{-}2\ \text{dB}$$

&#x20;

{% hint style="success" %}
**Question du TP (P15 b)** : le laser le plus **cher** est celui de l'**OLT** (DFB, puissant, précis, stable). Il y a **un** OLT pour **des dizaines** de maisons : on met la qualité là où elle ne coûte qu'une fois. Les ONT, achetés par millions, utilisent des lasers **FP** bon marché, suffisants grâce à la dispersion nulle à 1310 nm.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Au labo

&#x20;

Le **central** et le **splitter PON** sont dans une armoire de la salle **C10-16** ; les **maisons** sont les tables de la salle **C10-22**. Chaque table a une prise **FTTH** et une prise **GPON**, avec un routeur **Genexis** (FTTH 1) ou un routeur GPON.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* OLT au central, ONT à la maison.
* FTTH p2p : une fibre par client. GPON : une fibre partagée par un splitter passif, débit partagé, TDMA en upstream.
* Upstream 1310 nm (FP, ONT), downstream 1490-1550 nm (DFB, OLT).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [6. Mesures optiques](06-mesures-optiques.md)
