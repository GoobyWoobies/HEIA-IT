---
description: Les champs des en-têtes IPv4 et TCP, l'adresse IPv4 en notation décimale pointée, les ports et le rôle de TCP.
icon: table-list
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=En-t%C3%AAtes+IPv4+%26+TCP
coverY: 0
---

# 4. En-têtes IPv4 et TCP

<mark style="color:blue;">**Ce que contiennent vraiment les en-têtes.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

L'en-tête **IPv4** (20 octets sans options) porte surtout les **adresses IP** et le **protocole** transporté. L'en-tête **TCP** (20 octets sans options) porte les **ports** et les numéros de **séquence / acquittement** qui rendent la livraison fiable.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · HTTP : la couche application

&#x20;

**HTTP** (Hypertext Transfer Protocol) est un des protocoles de base du Web. Le **navigateur** est un **client** : il demande des fichiers (HTML, images, formulaires…) à un **serveur HTTP**. Le serveur peut être un gros site web ou un petit appareil embarqué (caméra, oscilloscope : le MSO44 du labo a son propre serveur web).

&#x20;

```http
GET / HTTP/1.1
Host: 160.98.30.21
User-Agent: Mozilla/5.0 ...
```

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · L'adresse IPv4

&#x20;

Une adresse IPv4 fait **4 octets (32 bits)**, écrits en **décimal pointé** : chaque octet en décimal (0 à 255), séparés par des points.

&#x20;

$$\Large 160.98.30.21 = \underbrace{10100000}_{160}.\underbrace{01100010}_{98}.\underbrace{00011110}_{30}.\underbrace{00010101}_{21}$$

&#x20;

* C'est une adresse **logique**, indépendante du matériel : elle contient un numéro de **réseau** (et de sous-réseau) et un numéro de **machine**.
* Le **masque** dit où s'arrête la partie réseau. Au TP : `255.255.254.0` (= /23), donc `160.98.30.x` et `160.98.31.x` sont sur le même réseau.
* IP **transporte** les paquets de la source à la destination, même à travers plusieurs réseaux, grâce aux **passerelles (routeurs)**.

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · L'en-tête IPv4

&#x20;

| Position | Champ | Taille | À quoi ça sert |
| -------- | ----- | ------ | -------------- |
| bits 0-3 | <mark style="color:blue;">Version</mark> | 4 bits | `4` pour IPv4 |
| bits 4-7 | <mark style="color:blue;">IHL</mark> (Internet Header Length) | 4 bits | Longueur de l'en-tête en mots de 32 bits : `5` = 20 octets |
| bits 8-13 | DSCP | 6 bits | Priorité / qualité de service |
| bits 14-15 | ECN | 2 bits | Signalement de congestion |
| bits 16-31 | <mark style="color:blue;">Total Length</mark> | 16 bits | Taille du paquet entier (en-tête + données) en octets |
| bits 32-47 | Identification | 16 bits | Numéro pour recoller les fragments |
| bits 48-50 | Flags | 3 bits | Don't Fragment, More Fragments |
| bits 51-63 | Fragment Offset | 13 bits | Position du fragment |
| bits 64-71 | <mark style="color:blue;">TTL</mark> (Time To Live) | 8 bits | Décrémenté par chaque routeur ; à 0 le paquet est détruit |
| bits 72-79 | <mark style="color:blue;">Protocol</mark> | 8 bits | Contenu : `6` = TCP, `17` = UDP, `1` = ICMP |
| bits 80-95 | Header Checksum | 16 bits | Contrôle d'erreur de l'en-tête |
| octets 12-15 | <mark style="color:blue;">Adresse IP source</mark> | 32 bits | |
| octets 16-19 | <mark style="color:blue;">Adresse IP destination</mark> | 32 bits | |
| octets 20-23 | Options | 0 ou 4 octets | Rare |
| octet 20 ou 24 | Données | | Le segment TCP, UDP… |

&#x20;

{% hint style="info" %}
**Exemple décodé à l'oscilloscope** (doc Tektronix) : `Ver: 4`, `IHL: 5`, `Diff Services: 00`, `Total Length: 760`… puis `Protocol: 06` (TCP), `Header Checksum: 468A`, `Source Addr: 134.62.69.180`.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · TCP : la livraison fiable

&#x20;

**TCP** (Transmission Control Protocol) est responsable de :

* <mark style="color:green;">**garantir la livraison**</mark> des paquets (retransmission si perte) ;
* les remettre <mark style="color:green;">**dans l'ordre**</mark> (numéros de séquence) ;
* les <mark style="color:green;">**acquitter**</mark> (ACK) ;
* éviter les <mark style="color:green;">**doublons**</mark> ;
* vérifier leur <mark style="color:green;">**intégrité**</mark> (checksum).

&#x20;

Le **port** permet à plusieurs applications de travailler en même temps entre deux machines : **80** = HTTP, **20/21** = FTP, **443** = HTTPS…

&#x20;

```mermaid
flowchart TB
    HTTP["Navigateur<br/>HTTP"] -- "port 80" --> TCP["TCP"]
    FTP["Client FTP"] -- "port 20" --> TCP
    TCP --> IP["IPv4"] --> ETH["Ethernet 10BASE-T"]

    style HTTP fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style FTP fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style TCP fill:#fce7f3,stroke:#ec4899,color:#831843
    style IP fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style ETH fill:#fef3c7,stroke:#f59e0b,color:#78350f
```

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · L'en-tête TCP

&#x20;

| Position | Champ | Taille |
| -------- | ----- | ------ |
| bits 0-15 | <mark style="color:blue;">Port source</mark> | 2 octets |
| bits 16-31 | <mark style="color:blue;">Port destination</mark> | 2 octets |
| bits 32-63 | <mark style="color:blue;">Numéro de séquence</mark> | 4 octets |
| bits 64-95 | <mark style="color:blue;">Numéro d'acquittement</mark> | 4 octets |
| bits 96-99 | Data offset (taille de l'en-tête en mots de 32 bits) | 4 bits |
| bits 100-103 | Réservé | 4 bits |
| bits 104-111 | <mark style="color:blue;">8 flags</mark> : CWR, ECE, URG, **ACK**, PSH, RST, **SYN**, **FIN** | 8 bits |
| bits 112-127 | Fenêtre (window) | 2 octets |
| bits 128-143 | Checksum | 2 octets |
| bits 144-159 | Pointeur urgent | 2 octets |
| bits 160-… | Options | variable |

&#x20;

{% hint style="warning" %}
**20 octets ou plus ?** Sans options, l'en-tête TCP fait **20 octets**. Le premier paquet d'une connexion (SYN) contient souvent des options (MSS, SACK…) : l'en-tête monte alors à 28 ou 32 octets. Regarde le champ **Header Length** dans Wireshark plutôt que de supposer 20.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Les tailles d'en-tête à retenir

&#x20;

| En-tête | Taille typique |
| ------- | -------------- |
| Ethernet (MAC dest + MAC source + type) | <mark style="color:blue;">**14 octets**</mark> (+ 4 octets de FCS à la fin) |
| IPv4 sans options | <mark style="color:blue;">**20 octets**</mark> |
| TCP sans options | <mark style="color:blue;">**20 octets**</mark> |
| HTTP | variable (quelques centaines d'octets) |

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · En résumé

&#x20;

{% hint style="success" %}
* IPv4 : 32 bits en décimal pointé, en-tête de 20 octets, champ **Protocol** (6 = TCP).
* TCP : ports, séquence, acquittement, flags SYN / ACK / FIN, en-tête de 20 octets minimum.
* Le port 80 identifie le serveur HTTP.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [5. Wireshark](05-wireshark.md)
