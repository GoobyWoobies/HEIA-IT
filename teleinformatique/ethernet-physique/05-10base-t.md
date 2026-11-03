---
description: 10BASE-T sur le terrain — brochage de l'adaptateur de mesure, link pulse et autonégociation, TP_IDL, IFG, collisions, 10BASE2 coaxial et réglages de l'oscilloscope.
icon: plug
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=10BASE-T+en+pratique
coverY: 0
---

# 5. 10BASE-T en pratique

<mark style="color:blue;">**Ce que l'on voit vraiment sur la paire torsadée.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

10BASE-T = **10** Mbit/s, transmission en bande de **base**, sur paire **T**orsadée (*twisted pair*). Au repos, la ligne est à **0 V**, sauf une petite impulsion (**link pulse**) toutes les 16 ms. Les trames sont des rafales Manchester de ± 2,5 V environ, séparées d'au moins **9,6 µs**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le support

&#x20;

* Câble **catégorie 3 (CAT3)** ou mieux, **deux paires** non blindées (UTP) : une pour **émettre**, une pour **recevoir**.
* Chaque paire porte un signal **différentiel**. **Aucun** fil n'est relié à la masse dans les appareils : il faut mesurer la **différence** entre les deux fils.
* À 100 m maximum entre un PC et un hub / switch.

&#x20;

### Brochage de l'adaptateur de mesure (Modapt)

&#x20;

| Pin | Fonction | Pin | Fonction |
| --- | -------- | --- | -------- |
| 1 | <mark style="color:green;">**TX+**</mark> | 5 | pas connecté |
| 2 | <mark style="color:green;">**TX−**</mark> | 6 | <mark style="color:blue;">**RX−**</mark> |
| 3 | <mark style="color:blue;">**RX+**</mark> | 7 | pas connecté |
| 4 | pas connecté | 8 | pas connecté |

&#x20;

{% hint style="warning" %}
**Au TP** : pointe de la sonde sur **TX+** (ou RX+), crocodile de masse sur **TX−** (ou RX−) par convention. TX = ce que **ton PC émet** ; RX = ce qu'il **reçoit**. Avec une sonde simple (non différentielle), la masse de l'oscilloscope se retrouve sur TX− : en labo, avec un PC isolé par transformateur, c'est acceptable. La méthode propre est une **sonde différentielle** (TDP0500 dans la doc Tektronix), branchée D+ sur la pin 1 et D− sur la pin 2.
{% endhint %}

&#x20;

### Montage de l'expérience

&#x20;

```mermaid
flowchart LR
    PC["PC du labo"] -- "RJ45 10 Mbit/s" --> AD["Adaptateur<br/>de mesure"]
    AD --> HUB["HUB<br/>(force 10 Mbit/s<br/>half-duplex)"]
    HUB --> LAN(["prise LAN1"])
    AD -. "sonde canal 1<br/>TX+/TX-" .-> OSC["Oscilloscope"]
    HUB -. "sortie coax<br/>canal 2" .-> OSC

    style AD fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style HUB fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style OSC fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

Le **hub** est là pour forcer la liaison à **10 Mbit/s half-duplex** : les signaux plus rapides sont trop compliqués pour ce TP. Pour générer du trafic :

```bat
ping -t www.switch.ch
```

(arrêt avec `Ctrl+C`). Chaque ping envoie une **requête ICMP Echo** et reçoit une **réponse Echo Reply**. Avant le premier ping, le PC peut aussi envoyer une requête **DNS** (pour trouver l'IP de www.switch.ch) et une requête **ARP** (pour trouver la MAC de la passerelle).

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le repos : link pulse et TP\_IDL

&#x20;

### Fin de trame : TP\_IDL

À la fin du FCS, l'émetteur envoie le **début d'idle** (TP\_IDL) : le signal reste **positif** pendant environ **2 temps de bit** (au moins 250 ns), puis retombe à **0 V ± 50 mV**.

&#x20;

### Le link pulse (NLP)

Quand aucune trame ne passe, la ligne est à 0 V, **sauf** une **impulsion de test de lien** :

&#x20;

| Paramètre | Valeur |
| --------- | ------ |
| Répétition | toutes les **16 ms ± 8 ms** |
| Amplitude | positive, de **585 mV à 3,1 V** |
| Largeur | de **60 ns à 200 ns** environ |

&#x20;

Elle dit à l'autre bout « je suis là, le câble est branché » (LED de lien).

&#x20;

{% hint style="success" %}
**Contrôle de la sonde** : si tu vois une impulsion **positive** isolée au repos, ou un TP\_IDL **positif** en fin de trame, ta sonde est **dans le bon sens**. Négatifs : la sonde est inversée.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Après Autoset** (question du TP), on voit souvent juste ces impulsions, pas les trames : elles sont plus fréquentes et l'Autoset se cale dessus. Il faut régler le trigger soi-même.
{% endhint %}

&#x20;

### Autonégociation

Les cartes 10/100/1000 Mbit/s envoient des **rafales** de link pulses (**FLP**, *Fast Link Pulses*) qui codent leurs capacités (vitesses, half / full-duplex). Les deux bouts choisissent le **meilleur mode commun**. Un vieux hub 10 Mbit/s ne répond qu'avec de simples NLP : la carte se rabat alors sur **10 Mbit/s half-duplex**.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Entre les trames : l'IFG

&#x20;

Une machine doit attendre un **intervalle inter-trames** (IFG, *Interframe Gap*) de **96 temps de bit** entre deux trames :

&#x20;

$$\Large \text{IFG} = 96 \cdot T_b \qquad 10\text{BASE-T} : 96 \cdot 100\ \text{ns} = 9{,}6\ \mu\text{s} \qquad 100\text{BASE-TX} : 96 \cdot 10\ \text{ns} = 960\ \text{ns}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Collisions (CSMA/CD)

&#x20;

En half-duplex, deux machines peuvent émettre **en même temps** : c'est une **collision**. Ethernet utilise **CSMA/CD** :

&#x20;

{% stepper %}
{% step %}
### Carrier Sense

Écouter avant de parler : n'émettre que si la ligne est libre.
{% endstep %}

{% step %}
### Collision Detection

Écouter **pendant** qu'on parle. Si le signal est mélangé, les deux émetteurs **s'arrêtent**.
{% endstep %}

{% step %}
### Backoff

Chacun attend un temps **aléatoire** avant de réessayer, pour ne pas reprendre en même temps.
{% endstep %}
{% endstepper %}

&#x20;

Exemple mesuré par Tektronix : collision au milieu d'un préambule ; ensuite un nœud attend **12,68 µs**, l'autre **15,88 µs** ; deuxième collision ; au troisième essai le nœud du bas réussit.

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · 10BASE2 : la version coaxiale

&#x20;

Le canal 2 de l'oscilloscope est branché sur la **sortie coaxiale** du hub : c'est du **10BASE2** (« ThinNet »), 10 Mbit/s sur **câble coaxial** 50 Ω (environ 185 m par segment). Historiquement, Ethernet a d'abord tourné sur coax épais (**10BASE5**, « ThickNet ») puis fin (10BASE2), avant d'être remplacé dans les années 1990 par la paire torsadée, moins chère.

&#x20;

| | 10BASE-T | 10BASE2 |
| - | -------- | ------- |
| Support | 2 paires torsadées | 1 coaxial |
| Signal | **différentiel**, symétrique ± V | **non symétrique**, par rapport au blindage (niveaux 0 V et environ −2 V) |
| Codage | Manchester | Manchester |
| Topologie | étoile (hub) | bus (câble commun) |

&#x20;

La **suite de bits** est la même sur les deux voies (le hub recopie la trame) ; seuls les **niveaux** électriques changent.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Régler l'oscilloscope pour une trame

&#x20;

| Réglage | Valeur conseillée | Pourquoi |
| ------- | ----------------- | -------- |
| Vertical | **0,5 V/div** | Le signal remplit l'écran sans être coupé |
| Échantillonnage | ≥ **100 MS/s** | 10 points par bit de 100 ns |
| Horizontal | ~ **10 µs/div** pour une trame de ping (≈ 70 µs), **1 ms/div** (record 1 M points) pour une trame max | Une trame de 1518 octets dure 1,2144 ms |
| Trigger | **Edge**, front montant, ~ **0,5 à 1 V**, mode **Normal**, **Single** | Se déclenche au début d'une trame |

&#x20;

$$\Large 1518 \text{ octets} \times 8 \times 100\ \text{ns} = 1{,}2144\ \text{ms}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · En résumé

&#x20;

{% hint style="success" %}
* 10BASE-T : 10 Mbit/s, bande de base, 2 paires torsadées, signal différentiel.
* Repos à 0 V, link pulse toutes les 16 ± 8 ms ; TP\_IDL positif en fin de trame.
* IFG = 96 bits = 9,6 µs. Collisions gérées par CSMA/CD.
* 10BASE2 : même trame sur coax, niveaux différents.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [6. 100BASE-TX](06-100base-tx.md)
