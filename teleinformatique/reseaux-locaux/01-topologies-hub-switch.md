---
description: Les topologies de réseau, la différence entre topologie physique et logique, et ce qui distingue un hub d'un switch.
icon: diagram-project
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Topologies+%C2%B7+Hub+%C2%B7+Switch
coverY: 0
---

# 1. Topologies, hub et switch

<mark style="color:blue;">**Comment on relie les machines, et qui reçoit quoi.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Un **hub** recopie chaque trame sur **tous** ses ports : tout le monde entend tout (topologie logique en **bus**). Un **switch** apprend où se trouve chaque adresse MAC et n'envoie la trame **que** sur le bon port.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les topologies

&#x20;

La **topologie** décrit la forme du réseau : qui est relié à qui.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-topologies.png" alt="Topologies bus, étoile, anneau et maillée"><figcaption><p>Les quatre topologies de base. Il existe aussi la topologie linéaire (chaîne), en arbre (étoiles en cascade) et hybride (mélange).</p></figcaption></figure>

&#x20;

| Topologie | Principe | Avantage | Inconvénient |
| --------- | -------- | -------- | ------------ |
| <mark style="color:blue;">Bus</mark> | Un câble commun, tout le monde dessus | Simple, peu de câble | Un seul parle à la fois, une coupure bloque tout |
| <mark style="color:blue;">Étoile</mark> | Chaque machine a son câble vers un point central | Une panne de câble ne touche qu'une machine | Le point central est critique |
| <mark style="color:blue;">Anneau</mark> | Chaque machine passe le message à la suivante | Accès équitable | Une coupure casse l'anneau |
| <mark style="color:blue;">Maillée</mark> | Plusieurs chemins entre les machines | Très robuste | Beaucoup de liens, cher |
| <mark style="color:blue;">Arbre</mark> | Des étoiles reliées entre elles | Se prête à l'extension | Dépend des nœuds du haut |

&#x20;

{% hint style="warning" %}
**Physique ≠ logique.** Avec un hub, les câbles forment une **étoile** (physique), mais le hub recopie tout à tout le monde : le réseau se comporte comme un **bus** (logique).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · D'où vient le hub

&#x20;

Les premiers LAN utilisaient un <mark style="color:blue;">**câble coaxial**</mark> principal sur lequel toutes les machines étaient branchées. Un coax a deux conducteurs (un central, un externe) et transmet dans les deux sens, mais <mark style="color:orange;">**pas en même temps**</mark>.

Les câbles Ethernet à 8 fils (le « câblage universel ») ont remplacé le coax parce qu'ils coûtent moins cher. Le **hub** joue alors le rôle de l'ancien câble principal.

&#x20;

{% hint style="info" %}
**Hub** ≈ « moyeu » en anglais : le centre de la roue, d'où partent les rayons (les câbles).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Hub vs switch

&#x20;

```mermaid
flowchart TB
    subgraph HUB["Hub : couche 1"]
        direction LR
        A1["PC A"] -- trame pour C --> H(("hub"))
        H --> B1["PC B (reçoit aussi)"]
        H --> C1["PC C"]
        H --> D1["PC D (reçoit aussi)"]
    end
    subgraph SW["Switch : couche 2"]
        direction LR
        A2["PC A"] -- trame pour C --> S(("switch"))
        S --> C2["PC C seulement"]
        S -.-> B2["PC B"]
        S -.-> D2["PC D"]
    end

    style H fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style S fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

| | Hub | Switch |
| - | --- | ------ |
| Couche OSI | <mark style="color:blue;">1 (physique)</mark> : il répète des bits | <mark style="color:blue;">2 (liaison)</mark> : il lit l'adresse MAC |
| Où va une trame ? | Sur **tous** les autres ports | Sur le **seul** port du destinataire |
| Collisions | Oui : un seul domaine de collision, half-duplex | Non : chaque port est isolé, full-duplex possible |
| Espionnage | Tout le monde voit tout | On ne voit que son trafic (et les broadcasts) |
| Usage aujourd'hui | Obsolète, utile en labo | Partout |

&#x20;

{% hint style="success" %}
**Pourquoi un hub au TP ?** Justement parce qu'il recopie tout : **tous les groupes peuvent capturer les trames de tous les autres** avec Wireshark. Avec un switch, chacun ne verrait que son propre trafic.
{% endhint %}

&#x20;

### Comment le switch apprend

&#x20;

Le switch tient une **table MAC** (adresse → port) :

{% stepper %}
{% step %}
### Il lit l'adresse **source**

Une trame arrive sur le port 3 avec la source `00-03-47-9B-7A-2D` : il note « cette MAC est derrière le port 3 ».
{% endstep %}

{% step %}
### Il cherche l'adresse **destination**

Si elle est dans la table, il envoie sur ce port. Sinon (ou si c'est un broadcast `FF-FF-FF-FF-FF-FF`), il envoie **partout**, comme un hub.
{% endstep %}
{% endstepper %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Hubs en cascade

&#x20;

Les hubs du labo n'ont pas 10 ports. On en relie donc **2 ou 3 en cascade**, avec 3 ou 4 PC par hub. Le résultat reste **un seul bus logique** : une trame émise par un PC traverse tous les hubs.

&#x20;

```mermaid
flowchart LR
    H1(("Hub 1")) <-- "port uplink" --> H2(("Hub 2"))
    P1["PC 1"] --- H1
    P2["PC 2"] --- H1
    P3["PC 3 (serveur web)"] --- H1
    P4["PC 4"] --- H2
    P5["PC 5"] --- H2
    P6["PC 6"] --- H2

    style H1 fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style H2 fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style P3 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

Le port spécial qui sert à cascader s'appelle **uplink** : il est expliqué à la page suivante.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* Topologie **physique** = forme des câbles ; topologie **logique** = qui reçoit les données.
* Hub : couche 1, recopie tout sur tous les ports, étoile physique mais **bus logique**.
* Switch : couche 2, apprend les MAC sources et n'envoie qu'au bon port.
* Au TP, le hub permet à tout le monde de capturer tout le trafic.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [2. Câblage RJ45](02-cablage-rj45.md)
