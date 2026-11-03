---
description: Le câble Ethernet à 8 fils, la norme T568B, câble droit vs câble croisé, ports MDI / MDI-X et uplink.
icon: ethernet
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=C%C3%A2blage+RJ45
coverY: 0
---

# 2. Câblage RJ45

<mark style="color:blue;">**Le fil qui émet doit arriver sur le fil qui écoute.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

En 10 et 100 Mbit/s, seuls **4 fils sur 8** servent : une paire pour **émettre (TX)**, une paire pour **recevoir (RX)**. Entre deux appareils, le TX de l'un doit arriver sur le RX de l'autre : soit le **câble** croise, soit le **port** croise.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le brochage T568B

&#x20;

Un connecteur RJ45 a 8 broches (pins), reliées à 4 paires torsadées. En 10BASE-T :

&#x20;

| Pin | Couleur (T568B) | Rôle 10/100 Mbit/s |
| --- | --------------- | ------------------ |
| 1 | Blanc-orange | <mark style="color:green;">**TX+**</mark> |
| 2 | Orange | <mark style="color:green;">**TX−**</mark> |
| 3 | Blanc-vert | <mark style="color:blue;">**RX+**</mark> |
| 4 | Bleu | pas connecté |
| 5 | Blanc-bleu | pas connecté |
| 6 | Vert | <mark style="color:blue;">**RX−**</mark> |
| 7 | Blanc-marron | pas connecté |
| 8 | Marron | pas connecté |

&#x20;

{% hint style="info" %}
**Pourquoi des paires « + » et « − » ?** C'est un signal **différentiel** : le récepteur regarde la **différence** entre les deux fils. Un parasite touche les deux fils de la même façon, donc il disparaît dans la différence. La torsion aide aussi à annuler les perturbations.
{% endhint %}

&#x20;

{% hint style="warning" %}
En Gigabit Ethernet (1000BASE-T), les **4 paires** sont utilisées, dans les deux sens à la fois. Le tableau ci-dessus ne vaut que pour 10 et 100 Mbit/s.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Câble droit et câble croisé

&#x20;

{% columns %}
{% column %}
### Câble droit (straight)

Pin 1 → pin 1, pin 2 → pin 2… Les deux bouts sont câblés **pareil** (T568B des deux côtés).

&#x20;

Usage : **PC ↔ hub/switch**. Le croisement est fait **dans le port** du hub.
{% endcolumn %}

{% column %}
### Câble croisé (crossover)

Les paires 2 et 3 sont échangées : **1 ↔ 3** et **2 ↔ 6**.

&#x20;

Usage historique : **PC ↔ PC** ou **hub ↔ hub**, quand aucun des deux ports ne croise.
{% endcolumn %}
{% endcolumns %}

&#x20;

```mermaid
flowchart LR
    subgraph A["Appareil A"]
        TXA["TX 1-2"]
        RXA["RX 3-6"]
    end
    subgraph B["Appareil B"]
        RXB["RX 3-6"]
        TXB["TX 1-2"]
    end
    TXA -- "câble croisé" --> RXB
    TXB -- "câble croisé" --> RXA

    style TXA fill:#dcfce7,stroke:#22c55e,color:#14532d
    style TXB fill:#dcfce7,stroke:#22c55e,color:#14532d
    style RXA fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style RXB fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · MDI, MDI-X et uplink

&#x20;

| Type de port | Câblage interne | On le trouve sur |
| ------------ | --------------- | ---------------- |
| <mark style="color:blue;">MDI</mark> | TX sur 1-2, RX sur 3-6 (non croisé) | Cartes réseau des PC, port **uplink** d'un hub |
| <mark style="color:blue;">MDI-X</mark> | TX sur 3-6, RX sur 1-2 (croisé, « X ») | Ports normaux d'un hub / switch |

&#x20;

La règle est simple : il faut **un nombre impair de croisements** entre deux appareils.

&#x20;

| Liaison | Ports | Câble à utiliser |
| ------- | ----- | ---------------- |
| PC ↔ hub | MDI ↔ MDI-X | <mark style="color:green;">droit</mark> (1 croisement : le port) |
| PC ↔ PC | MDI ↔ MDI | <mark style="color:orange;">croisé</mark> |
| Hub ↔ hub, ports normaux | MDI-X ↔ MDI-X | <mark style="color:orange;">croisé</mark> (sinon 2 croisements = pas de lien) |
| Hub (uplink) ↔ hub (normal) | MDI ↔ MDI-X | <mark style="color:green;">droit</mark> |

&#x20;

{% hint style="success" %}
**Aujourd'hui** : presque tous les équipements font de l'**Auto-MDIX**. Ils détectent le câble et croisent tout seuls si besoin. Le câble croisé est devenu rare.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Au TP (P7)** : en reliant deux hubs **normal ↔ normal** avec un câble droit, la LED de lien reste éteinte (deux croisements = TX sur TX). Avec le port **uplink** d'un côté, le lien s'allume.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · En résumé

&#x20;

{% hint style="success" %}
* 10/100 Mbit/s : pins **1-2 = TX**, **3-6 = RX**, le reste est libre.
* Câble **droit** : PC ↔ hub/switch. Câble **croisé** : appareils de même type.
* Port **MDI-X** = croise en interne ; port **uplink** = MDI, pour cascader les hubs.
* Auto-MDIX rend tout cela automatique sur le matériel moderne.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [3. Modèle OSI et encapsulation](03-modele-osi-encapsulation.md)
