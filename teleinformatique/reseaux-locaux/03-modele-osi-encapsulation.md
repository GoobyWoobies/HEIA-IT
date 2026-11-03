---
description: Les couches OSI et TCP/IP, en-tête et charge utile, et l'encapsulation en poupées russes, avec la pile du PC du labo.
icon: layer-group
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=OSI+%C2%B7+Encapsulation
coverY: 0
---

# 3. Modèle OSI et encapsulation

<mark style="color:blue;">**Chaque couche ajoute son enveloppe.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Pour envoyer un message, chaque couche ajoute un **en-tête** (header) devant les données reçues de la couche du dessus. À l'arrivée, chaque couche retire **son** en-tête et passe le reste au-dessus. C'est l'**encapsulation**, ou « poupées russes ».
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les problèmes à résoudre

&#x20;

Pour qu'un message aille d'un ordinateur à un autre, il faut répondre à plusieurs questions :

* Que se passe-t-il si <mark style="color:orange;">**deux machines émettent en même temps**</mark> ?
* Comment une machine sait-elle qu'un signal <mark style="color:blue;">**lui est destiné**</mark> ?
* Comment sait-elle qu'il a été <mark style="color:blue;">**reçu sans erreur**</mark> ?
* Comment le passer à la bonne <mark style="color:blue;">**application**</mark> (navigateur, serveur web…) ?

&#x20;

La réponse : on ajoute au **message** (données utiles, *payload*) des **en-têtes** (*headers*) : adresses, numéros, taille, type, priorité… Un <mark style="color:blue;">**protocole**</mark> est la description précise de ces en-têtes, de leur usage et de leur traitement.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les couches OSI

&#x20;

| N° | Couche OSI | Rôle | Protocoles du TP | Unité |
| -- | ---------- | ---- | ---------------- | ----- |
| 7-5 | <mark style="color:blue;">Application</mark> (+ présentation, session) | Le service utile à l'utilisateur | HTTP | message |
| 4 | <mark style="color:blue;">Transport</mark> | Livrer à la bonne application (ports), de façon fiable | TCP (UDP) | segment |
| 3 | <mark style="color:blue;">Réseau</mark> | Adresser et router entre réseaux (adresse IP) | IPv4, ARP* | paquet |
| 2 | <mark style="color:blue;">Liaison</mark> | Livrer sur le lien local (adresse MAC), détecter les erreurs | Ethernet | trame |
| 1 | <mark style="color:blue;">Physique</mark> | Transformer les bits en signal électrique / optique | 10BASE-T | bit |

&#x20;

\* ARP fait le lien entre la couche 3 (IP) et la couche 2 (MAC) : on le place souvent « entre les deux ».

&#x20;

{% hint style="info" %}
**Le modèle TCP/IP** (celui d'Internet) n'a que 4 couches : **Application** (OSI 5-7), **Transport** (4), **Internet** (3), **Accès réseau / Link** (1-2). Les protocoles sont les mêmes, seul le découpage change.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Les poupées russes

&#x20;

<figure><img src="../../.gitbook/assets/tinf-encapsulation.png" alt="Encapsulation HTTP dans TCP dans IP dans Ethernet"><figcaption><p>Le message « Welcome to this first Lab! » emballé couche par couche. Seul Ethernet ajoute aussi une queue : le FCS.</p></figcaption></figure>

&#x20;

{% stepper %}
{% step %}
### Application (HTTP)

Le serveur web prépare la réponse : un **en-tête HTTP** (`HTTP/1.1 200 OK`, type, taille…) suivi du fichier.
{% endstep %}

{% step %}
### Transport (TCP)

TCP ajoute son en-tête : **ports** source et destination, numéros de séquence et d'acquittement. Tout le message HTTP devient la **charge utile TCP**.
{% endstep %}

{% step %}
### Réseau (IP)

IP ajoute les **adresses IP** source et destination. Le segment TCP devient la **charge utile IP**.
{% endstep %}

{% step %}
### Liaison (Ethernet)

Ethernet ajoute les **adresses MAC** et le **type** devant, et le **FCS** (contrôle d'erreur) derrière.
{% endstep %}

{% step %}
### Physique

La trame devient une suite de bits, codée en signal sur le câble (code Manchester en 10BASE-T, voir le chapitre [Ethernet et couche physique](../ethernet-physique/ethernet-physique.md)).
{% endstep %}
{% endstepper %}

&#x20;

{% hint style="success" %}
**Vocabulaire à connaître** : *header* = en-tête = **PCI** (Protocol Control Information) ; *payload* = charge utile = **SDU** (Service Data Unit, ce que la couche du dessus lui confie) ; en-tête + charge utile = **PDU** (Protocol Data Unit). La PDU d'une couche est la SDU de la couche du dessous.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · La pile sur le PC du labo

&#x20;

```mermaid
flowchart TB
    subgraph APP["Application (OSI 5-7)"]
        BR["Navigateur<br/>(HTTP)"]
        WS["Wireshark"]
    end
    subgraph DRV["Pilotes réseau (OSI 3-4)"]
        TCP["TCP"] --> IP["IPv4"]
        PCAP["WinPCap / Npcap"]
    end
    subgraph NIC["Carte réseau (OSI 1-2)"]
        ETH["Ethernet NIC"]
    end
    BR --> TCP
    IP --> ETH
    WS --- PCAP
    PCAP --- ETH
    ETH --- LAN(["prise LAN1"])

    style BR fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style WS fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style TCP fill:#fce7f3,stroke:#ec4899,color:#831843
    style IP fill:#fce7f3,stroke:#ec4899,color:#831843
    style PCAP fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style ETH fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

* Le **navigateur** parle HTTP ; TCP et IP sont dans le système d'exploitation ; Ethernet est dans la **carte réseau (NIC)**.
* **Wireshark** ne passe pas par TCP/IP : il utilise **WinPCap** (aujourd'hui Npcap), un pilote qui copie **toutes** les trames reçues par la carte. C'est pour ça qu'il voit aussi les trames destinées aux autres (grâce au hub).

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Qui traverse quoi ?

&#x20;

Lors d'une requête du client vers le serveur à travers deux hubs :

&#x20;

```mermaid
flowchart LR
    subgraph C["Client"]
        C7["HTTP"] --- C4["TCP"] --- C3["IP"] --- C2["Ethernet"] --- C1["Physique"]
    end
    subgraph H1["Hub 1"]
        H1P["Physique"]
    end
    subgraph H2["Hub 2"]
        H2P["Physique"]
    end
    subgraph S["Serveur"]
        S1["Physique"] --- S2["Ethernet"] --- S3["IP"] --- S4["TCP"] --- S7["HTTP"]
    end
    C1 --> H1P --> H2P --> S1

    style H1P fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style H2P fill:#fef3c7,stroke:#f59e0b,color:#78350f
```

&#x20;

Les hubs ne montent qu'à la **couche 1** : ils régénèrent les bits sans lire les adresses. Chaque couche du client « parle » avec la **même couche** du serveur : HTTP avec HTTP, TCP avec TCP…

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* Un protocole définit des en-têtes et la façon de les traiter.
* OSI : 7 couches ; TCP/IP : 4. Au TP : HTTP / TCP / IPv4 / Ethernet / 10BASE-T.
* Encapsulation : chaque couche met un en-tête devant la charge utile reçue d'en haut.
* Un hub travaille en couche 1, un switch en couche 2, un routeur en couche 3.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [4. En-têtes IPv4 et TCP](04-en-tetes-ipv4-tcp.md)
