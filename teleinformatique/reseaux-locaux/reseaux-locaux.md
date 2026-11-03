---
description: Le réseau local (LAN) de A à Z — topologies, hubs et switchs, câbles RJ45, modèle OSI, encapsulation et Wireshark.
icon: network-wired
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=R%C3%A9seaux+locaux
coverY: 0
---

# Réseaux locaux

<mark style="color:blue;">**Brancher des machines ensemble, et voir ce qu'elles se disent.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Un réseau local relie quelques machines proches. Pour comprendre ce qui circule, on empile des **couches** (modèle OSI) : chaque couche ajoute son **en-tête** autour des données, comme des poupées russes. **Wireshark** permet d'ouvrir ces poupées une par une.
{% endhint %}

&#x20;

Ce chapitre correspond au <mark style="color:blue;">**TP01 – Introduction 1 (Analyseur)**</mark> : on monte un LAN avec des hubs, un PC sert de serveur web, et tout le monde capture l'échange client-serveur.

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Ton parcours

&#x20;

```mermaid
flowchart LR
    A["1. Topologies<br/>hub et switch"] --> B["2. Câblage RJ45"]
    B --> C["3. Modèle OSI<br/>et encapsulation"]
    C --> D["4. En-têtes<br/>IPv4 et TCP"]
    D --> E["5. Wireshark"]
    E --> F["6. Échange web<br/>ARP, TCP, HTTP"]
    F --> G["7. TP01 corrigé"]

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
| 1 | [Topologies, hub et switch](01-topologies-hub-switch.md) | Bus, étoile, anneau… et pourquoi un hub répète tout |
| 2 | [Câblage RJ45](02-cablage-rj45.md) | Câble droit, câble croisé, port uplink |
| 3 | [Modèle OSI et encapsulation](03-modele-osi-encapsulation.md) | Les 7 couches et les poupées russes |
| 4 | [En-têtes IPv4 et TCP](04-en-tetes-ipv4-tcp.md) | Les champs, leur taille, leur rôle |
| 5 | [Wireshark](05-wireshark.md) | Capturer, filtrer, exporter |
| 6 | [Échange web : ARP, TCP, HTTP](06-echange-web.md) | Les 8 trames d'une requête web, en diagramme en flèche |
| 7 | [TP01 corrigé](07-tp01-corrige.md) | Les réponses P1 à P16 |

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les objectifs du TP

&#x20;

À la fin, tu dois être capable de :

* <mark style="color:blue;">**Expliquer**</mark> avec un schéma comment fonctionne un hub.
* <mark style="color:blue;">**Dessiner les piles de protocoles**</mark> sur les machines et les hubs lors d'une requête web.
* <mark style="color:blue;">**Utiliser Wireshark**</mark> pour filtrer les trames `arp`, `tcp` et `http`.
* <mark style="color:blue;">**Dessiner et commenter un diagramme en flèche**</mark> des échanges, avec l'encapsulation (en-têtes et charges utiles).

&#x20;

<mark style="color:green;">**→ Commencer :**</mark> [1. Topologies, hub et switch](01-topologies-hub-switch.md)
