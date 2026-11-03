---
description: La trame Ethernet 802.3 champ par champ — préambule, SFD, adresses MAC, OUI, broadcast, Length/Type, données, bourrage, FCS et ordre LSB first.
icon: box
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=La+trame+Ethernet
coverY: 0
---

# 4. La trame Ethernet

<mark style="color:blue;">**Sept champs, de la synchronisation au contrôle d'erreur.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Une trame commence par **7 octets de préambule** et **1 octet de SFD** pour synchroniser le récepteur, puis viennent les **adresses MAC** (6 + 6), le **Length/Type** (2), les **données** (46 à 1500, bourrées si besoin) et le **FCS** (4) qui détecte les erreurs.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Vue d'ensemble

&#x20;

<figure><img src="../../.gitbook/assets/tinf-trame-ethernet.png" alt="Format de la trame Ethernet 802.3"><figcaption><p>Format de la trame 802.3 / Ethernet, tailles en octets.</p></figcaption></figure>

&#x20;

| Décalage | Champ | Taille |
| -------- | ----- | ------ |
| octets 0-6 | <mark style="color:blue;">Préambule (PRE)</mark> | 7 octets |
| octet 7 | <mark style="color:blue;">SFD</mark> (Start Frame Delimiter) | 1 octet |
| octets 8-13 | <mark style="color:blue;">Adresse destination (DA)</mark> | 6 octets |
| octets 14-19 | <mark style="color:blue;">Adresse source (SA)</mark> | 6 octets |
| octets 20-21 | <mark style="color:blue;">Length / Type</mark> | 2 octets |
| dès l'octet 22 | <mark style="color:blue;">Données + PAD</mark> | 46 à 1500 octets |
| à la fin | <mark style="color:blue;">FCS</mark> (Frame Check Sequence) | 4 octets |

&#x20;

$$\Large 6 + 6 + 2 + 46 + 4 = 64 \text{ octets min.} \qquad 6 + 6 + 2 + 1500 + 4 = 1518 \text{ octets max.}$$

&#x20;

(sans préambule ni SFD, sans étiquette VLAN de 4 octets)

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Préambule et SFD

&#x20;

<figure><img src="../../.gitbook/assets/tinf-preambule-sfd.png" alt="Fin du préambule et SFD en Manchester 802.3"><figcaption><p>Le préambule alterne 1 et 0 ; le SFD se termine par deux 1 qui « cassent » le rythme.</p></figcaption></figure>

&#x20;

{% columns %}
{% column %}
### Préambule

* **7 octets** de `10101010` (au moins).
* Donne au récepteur un signal régulier à **5 MHz** pour **caler son horloge** (synchronisation) et l'avertir qu'une trame arrive.
* Commence par 1, finit par 0. Le tout premier bit peut être déformé (il part de 0 V).
{% endcolumn %}

{% column %}
### SFD

* **1 octet** : `10101011`.
* C'est la **fin** du préambule : les deux **1** finaux disent « la trame commence **maintenant** ».
* Juste après vient le premier bit de l'adresse destination.
{% endcolumn %}
{% endcolumns %}

&#x20;

{% hint style="info" %}
**Durées à 10 Mbit/s** (bit = 100 ns) : préambule = 56 bits = **5,6 µs** ; SFD = 8 bits = **0,8 µs** ; préambule + SFD = 64 bits = **6,4 µs**. Entre les deux « 1 » du SFD : 100 ns, donc **débit = 1 / 100 ns = 10 Mbit/s**.
{% endhint %}

&#x20;

{% hint style="warning" %}
**100BASE-TX** garde le même préambule pour la **compatibilité**, mais n'en a plus besoin pour se synchroniser : il émet un signal **IDLE** en permanence entre les trames, le récepteur reste donc toujours calé.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Les adresses MAC

&#x20;

L'adresse MAC (*Media Access Control*) est une adresse **physique** de **48 bits**, unique, gravée en usine dans la carte. Elle s'écrit en 6 groupes de 2 chiffres hexadécimaux : `08:00:11:1E:46:9F`.

&#x20;

| Partie | Taille | Rôle |
| ------ | ------ | ---- |
| <mark style="color:blue;">OUI</mark> (Organizationally Unique Identifier) | 3 premiers octets | Le **fabricant**, attribué par l'IEEE. Ex. `08-00-11` = **Tektronix** |
| Numéro de carte | 3 derniers octets | Choisi par le fabricant, unique pour chaque interface |

&#x20;

### Types de destination

* <mark style="color:blue;">**Unicast**</mark> : une seule carte.
* <mark style="color:blue;">**Multicast**</mark> : un **groupe** de machines (bit de poids faible du 1er octet à 1).
* <mark style="color:blue;">**Broadcast**</mark> : `FF:FF:FF:FF:FF:FF`, **toutes** les machines du LAN la reçoivent (ex. une requête ARP).

&#x20;

{% hint style="danger" %}
**LSB first.** Sur le câble, les octets de la trame (sauf préambule et SFD) partent de gauche à droite, mais **chaque octet est envoyé bit de poids faible en premier**. À l'oscilloscope, les bits d'un octet apparaissent donc **à l'envers**. Il faut retourner chaque groupe de 8 bits avant de lire l'hexadécimal.
{% endhint %}

&#x20;

### Exemple : décoder le 1ᵉʳ octet d'une MAC

&#x20;

On lit à l'oscilloscope, après le SFD : `0 0 0 1 0 0 0 0`.

&#x20;

$$\Large \underbrace{0\,0\,0\,1\,0\,0\,0\,0}_{\text{ordre reçu (LSB first)}} \;\longrightarrow\; \underbrace{0\,0\,0\,0\,1\,0\,0\,0}_{\text{remis à l'endroit}} = \texttt{0x08}$$

&#x20;

Le premier octet est `08` : cohérent avec l'OUI Tektronix `08-00-11`. Contrôle avec **Wireshark** (filtre `ip.dst == <ton IP> && icmp`, colonne MAC destination).

&#x20;

{% hint style="info" %}
**Astuce** : le bit de poids faible du 1ᵉʳ octet est le bit **I/G** (individuel / groupe). Comme il part **en premier**, le **tout premier bit** après le SFD dit immédiatement si la trame est en unicast (0) ou en multicast / broadcast (1).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Length / Type

&#x20;

Deux octets, deux sens selon la valeur :

&#x20;

| Valeur | Sens | Exemples |
| ------ | ---- | -------- |
| ≤ 1500 (`0x05DC`) | **Longueur** du champ de données (802.3 + LLC) | |
| ≥ 1536 (`0x0600`) | **Type** du protocole transporté (Ethernet II / DIX) | `0x0800` = **IPv4**, `0x0806` = **ARP**, `0x86DD` = IPv6, `0x8100` = VLAN |

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Données et bourrage (PAD)

&#x20;

* La **charge utile** (*payload*) : souvent un paquet IP, mais pas toujours (ARP par exemple).
* Elle fait **au moins 46 octets**. Si les données sont plus courtes, on ajoute un **bourrage** (*pad*) jusqu'à 46.
* But : une trame d'au moins **64 octets** (512 bits = 51,2 µs à 10 Mbit/s) dure assez longtemps pour que l'émetteur **détecte une collision** même avec la machine la plus éloignée (aller-retour du signal).

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · FCS : le contrôle d'erreur

&#x20;

* **4 octets (32 bits)** de **CRC** (*Cyclic Redundancy Check*).
* Calculé sur **adresse destination, adresse source, Length/Type, données et pad** (du premier bit de la DA au dernier bit des données).
* Le récepteur refait le calcul : s'il trouve une autre valeur, la trame est **corrompue** et jetée.
* Exception à la règle LSB first : le FCS est envoyé **MSB en premier**.

&#x20;

{% hint style="info" %}
Le CRC **détecte** les erreurs mais ne les **corrige** pas. Pour corriger, il faut un code correcteur comme le [code de Hamming](../transmission-et-codage/03-code-de-hamming.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · En résumé

&#x20;

{% hint style="success" %}
* PRE (7) + SFD (1) + DA (6) + SA (6) + Length/Type (2) + données (46-1500) + FCS (4).
* Trame de 64 à 1518 octets ; le pad garantit la détection de collision.
* MAC = OUI fabricant (3 octets) + n° de carte (3 octets) ; broadcast = FF:FF:FF:FF:FF:FF.
* Octets envoyés **LSB first** (sauf le FCS) : retourner les bits pour lire à l'oscilloscope.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [5. 10BASE-T en pratique](05-10base-t.md)
