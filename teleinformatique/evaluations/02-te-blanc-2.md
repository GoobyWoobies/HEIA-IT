---
description: TE blanc 2 (55 points, 90 minutes) — vrai ou faux sur Ethernet, lecture d'une trame en hexadécimal, multiplexage et types de réseaux, Shannon et Nyquist, décodage MLT-3 et 4B5B, avec corrigé détaillé.
icon: file-pen
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TE+blanc+2
coverY: 0
---

# TE blanc 2 : réseaux locaux et Ethernet

<mark style="color:blue;">**Les thèmes du TE1 version 2023-2024, plus les TP01 et TP02.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**90 minutes, 55 points, aucun document.** Cinq exercices : vrai ou faux (24), lecture d'une trame (10), multiplexage et types de réseaux (8), Shannon et Nyquist (8), MLT-3 (5). Pour chaque calcul, écris la **formule**, les **valeurs** et le **résultat avec l'unité**.
{% endhint %}

&#x20;

{% hint style="success" %}
**Formules données**

* Débit binaire : $$D\ [\text{bit/s}] = M \cdot \log_2(m)$$
* Nyquist : $$D = 2B \cdot \log_2(m)$$
* Shannon : $$C = B \cdot \log_2\left(1 + \frac{S}{N}\right)$$
* $$SN_{\text{dB}} = 10 \cdot \log_{10}\left(\frac{S}{N}\right)$$
* Table 4B5B : voir [100BASE-TX](../ethernet-physique/06-100base-tx.md) (elle serait fournie à l'examen)
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Vrai ou faux (24 pts)

&#x20;

Les affirmations suivantes sont-elles vraies ou fausses ? **Justifiez vos réponses.** (1 pt + 3 pts chacune)

&#x20;

1. Un hub travaille à la couche 2 et ne transmet une trame que sur le port du destinataire.
2. Avec un switch et des liens en full duplex, le mécanisme CSMA/CD n'est plus utile.
3. Pour relier directement deux PC sans auto-MDIX, il faut un câble croisé.
4. En 10BASE-T, quand aucune trame n'est envoyée, la ligne est totalement silencieuse : le récepteur ne peut pas savoir si le câble est branché.
5. Le champ TTL de l'en-tête IPv4 est décrémenté par chaque switch traversé.
6. Le codage 4B5B augmente de 25 % le débit sur la ligne par rapport au débit utile.

&#x20;

<details>

<summary>Corrigé de l'exercice 1</summary>

**1. Faux.** Le hub travaille à la couche **1** : il recopie les bits reçus sur **tous** les autres ports, sans lire les adresses. Tous les PC branchés partagent le même **domaine de collision**. C'est le **switch** (couche 2) qui lit l'adresse MAC et n'envoie que sur le bon port.

**2. Vrai.** En full duplex, chaque sens a sa **propre paire** et chaque port de switch est un lien point à point : deux stations ne peuvent **jamais** émettre en même temps sur le même fil. Il n'y a plus de collision, donc plus besoin de les détecter. CSMA/CD ne sert qu'en **half duplex** (hub, coax).

**3. Vrai.** Un PC émet sur les broches 1-2 et reçoit sur 3-6 (MDI). Pour que l'émission de l'un arrive sur la réception de l'autre, il faut **croiser** les paires (T568A d'un côté, T568B de l'autre). Entre un PC et un switch (MDI-X), le croisement est fait dans le switch : câble droit. Avec l'auto-MDIX, la carte détecte et croise toute seule.

**4. Faux.** Au repos, la carte envoie des **impulsions de lien** (*link pulses*, NLP) toutes les **16 ms ± 8 ms**. Le récepteur sait ainsi que le lien est actif, c'est ce qui allume la LED « link ». Si les impulsions disparaissent, le lien est déclaré coupé.

**5. Faux.** Le TTL (*Time To Live*) est un champ de la couche **3**. Il est décrémenté de 1 par chaque **routeur**. Un switch travaille à la couche 2 et ne touche pas à l'en-tête IP. Quand le TTL arrive à 0, le routeur jette le paquet (et renvoie un message ICMP) : ça évite qu'un paquet tourne en boucle à l'infini.

**6. Vrai.** Chaque groupe de 4 bits devient un mot de 5 bits : $$\frac{5}{4} = 1{,}25$$. Pour 100 Mbit/s utiles, la ligne transporte **125 Mbaud**. Le prix de ces 25 % : jamais plus de 3 zéros de suite, donc le récepteur garde son horloge, et des mots de contrôle en plus (IDLE, J/K, T/R).

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Lecture d'une trame (10 pts)

&#x20;

Voici une trame capturée avec Wireshark (affichage hexadécimal, sans préambule ni FCS) :

&#x20;

```
0000   00 1b 21 3c 9d 7e 08 00 11 2a 4b 01 08 00 45 00
0010   00 34 1c 46 40 00 80 06 5d 52 c0 a8 01 17 a0 62
0020   1f 0a c2 9f 00 50 3a 1f 4c 00 00 00 00 00 80 02
0030   fa f0 a9 e4 00 00 02 04 05 b4 01 03 03 08 01 01
0040   04 02
```

&#x20;

1. Donnez les adresses **MAC** de destination et de source. La destination est-elle en unicast ? À quel fabricant appartient l'OUI de la source (voir cours) ? (2 pts)
2. Quel protocole la trame transporte-t-elle ? Comment le savez-vous ? (1 pt)
3. Dans l'en-tête **IPv4**, donnez : la version, la longueur d'en-tête, la longueur totale, le TTL, le protocole transporté, les adresses IP source et destination. (3 pts)
4. Dans l'en-tête **TCP**, donnez : les ports source et destination, le service visé, les drapeaux actifs, la longueur d'en-tête. À quelle étape de la connexion est-on ? (2 pts)
5. La trame a-t-elle besoin de **bourrage** (padding) ? Combien d'octets occupe-t-elle **sur le câble**, préambule et FCS compris, et combien de temps dure-t-elle à **100 Mbit/s** ? (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 2</summary>

**Découpage de la trame :**

| Octets | Valeur | Champ |
| ------ | ------ | ----- |
| 0-5 | `00 1b 21 3c 9d 7e` | MAC destination |
| 6-11 | `08 00 11 2a 4b 01` | MAC source |
| 12-13 | `08 00` | EtherType : **IPv4** |
| 14 | `45` | Version **4**, IHL **5** (× 4 = 20 octets) |
| 16-17 | `00 34` | Longueur totale **52** octets |
| 18-21 | `1c 46 40 00` | Identification, drapeau **DF** (ne pas fragmenter) |
| 22 | `80` | TTL **128** |
| 23 | `06` | Protocole **6 = TCP** |
| 26-29 | `c0 a8 01 17` | IP source **192.168.1.23** |
| 30-33 | `a0 62 1f 0a` | IP destination **160.98.31.10** |
| 34-35 | `c2 9f` | Port source **49823** |
| 36-37 | `00 50` | Port destination **80** |
| 46 | `80` | Longueur d'en-tête TCP : 8 × 4 = **32** octets |
| 47 | `02` | Drapeaux : **SYN** |
| 54-65 | `02 04 05 b4 …` | Options : MSS 1460, window scale, SACK permis |

**1.** Destination `00:1b:21:3c:9d:7e`, source `08:00:11:2a:4b:01`. Le premier octet de la destination est `0x00` : son bit de poids faible (I/G) vaut **0**, donc **unicast**. L'OUI `08-00-11` est celui de **Tektronix**.

**2. IPv4**, car l'EtherType vaut `0x0800` (valeur > 1500, c'est donc un **type** et pas une longueur).

**3.** Version **4**, en-tête de **20 octets** (IHL = 5 mots de 32 bits), longueur totale **52 octets** (20 IP + 32 TCP, pas de données), TTL **128** (valeur typique de Windows), protocole **TCP**, de **192.168.1.23** (adresse privée) vers **160.98.31.10**.

**4.** Port source **49823** (port éphémère du client), port destination **80** : **HTTP**. Drapeau **SYN** seul, en-tête de **32 octets** (20 + 12 d'options). C'est le **premier segment de la poignée de main en trois temps** : le client demande l'ouverture d'une connexion. Suivront **SYN-ACK** (serveur) puis **ACK** (client), et ensuite la requête HTTP GET.

**Remarque** : l'IP destination n'est pas dans le réseau local 192.168.1.0/24. La MAC de destination est donc celle de la **passerelle** (routeur), pas celle du serveur web. Avant cette trame, le client a dû faire une requête **ARP** pour la passerelle s'il ne la connaissait pas.

**5. Pas de bourrage** : la trame fait 66 octets sans FCS, plus que le minimum de **60** (64 avec FCS). Sur le câble :

$$\Large 7_{\text{préambule}} + 1_{\text{SFD}} + 66 + 4_{\text{FCS}} = 78\ \text{octets} = 624\ \text{bits}$$

$$\Large t = \frac{624\ \text{bits}}{100\ \text{Mbit/s}} = 6{,}24\ \mu\text{s}$$

Suivi d'au moins **96 bits** de silence (IFG, 0,96 µs à 100 Mbit/s).

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Multiplexage et types de réseaux (8 pts)

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval2-multiplexage.png" alt="Schéma de multiplexage"><figcaption><p>Trois voies logiques (1, 2, 3) partagent le même canal.</p></figcaption></figure>

&#x20;

1. Quelle technique de multiplexage est illustrée ? Synchrone ou asynchrone ? Justifiez. (1 pt)
2. Que représentent les zones **bleues** (claires et foncées) ? (1 pt)
3. Que représentent les zones **rouges** ? Pourquoi sont-elles nécessaires ? (2 pts)
4. Complétez le tableau : **type de réseau** (nom et sigle) et **portée** typique. (4 pts)

&#x20;

| Type de réseau | Utilisation | Portée |
| -------------- | ----------- | ------ |
| Interconnexion dans une machine | Circuit intégré, circuit imprimé, câblage | ? |
| ? | Autour d'une personne (téléphone, montre, casque) | ? |
| ? | Communication entre machines et stockage | ? |
| ? | Réseau d'une entreprise, d'un bâtiment | ? |
| ? | Ville, canton | ? |
| ? | Pays, continent | ? |
| ? | Toute la Terre | ? |
| ? | Communication sécurisée point à point à travers un autre réseau | ? |

&#x20;

<details>

<summary>Corrigé de l'exercice 3</summary>

**1. Multiplexage temporel (TDM) asynchrone** (ou statistique). Toute la **bande de fréquence** est donnée à une voie pendant une **durée**. Les tranches n'ont **pas la même durée** et l'**ordre** des voies ne se répète pas (1, 2, 1, 3, 3, 2) : le temps est attribué **à la demande**. En TDM **synchrone**, chaque voie aurait une tranche **fixe**, toujours à la même place (1, 2, 3, 1, 2, 3…), même si elle n'a rien à envoyer.

**2. Zones bleues** : les **voies logiques**, c'est-à-dire le temps de parole de chaque source sur le canal physique. Les deux tons ne servent qu'à distinguer deux tranches qui se suivent.

**3. Zones rouges** : les **temps de garde**. Ils séparent deux tranches pour que la fin de l'une ne **déborde pas** sur le début de la suivante (temps de propagation, petites erreurs d'horloge, temps de commutation). En TDM asynchrone, comme une tranche ne dit pas à qui elle appartient par sa position, chaque tranche doit aussi porter un **identifiant** de voie : c'est le coût du multiplexage à la demande.

**4. Tableau :**

| Type de réseau | Portée |
| -------------- | ------ |
| Interconnexion dans une machine | ≈ 1 m |
| **PAN** (*Personal Area Network*) | ≈ 10 m |
| **SAN** (*Storage Area Network*) | ≈ 100 m |
| **LAN** (*Local Area Network*) | ≈ 1 km |
| **MAN** (*Metropolitan Area Network*) | ≈ 10 km |
| **WAN** (*Wide Area Network*) | ≈ 1000 km |
| **GAN** (*Global Area Network*) | ≈ 50 000 km (toute la Terre) |
| **VPN** (*Virtual Private Network*) | pas de portée propre : il passe par un autre réseau (Internet) |

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Shannon et Nyquist (8 pts)

&#x20;

On transmet une série d'informations binaires dans un canal de **5 kHz** de bande passante, dont le rapport signal sur bruit vaut **24 dB**.

&#x20;

1. Calculez le débit maximal selon **Shannon**. (3 pts)
2. Calculez le débit maximal selon **Nyquist** pour un signal **binaire**. (2 pts)
3. Combien de niveaux faudrait-il pour approcher la limite de Shannon ? Avec un signal à **16 niveaux**, quel débit obtiendrait-on selon Nyquist, et est-ce réaliste dans ce canal ? (3 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 4</summary>

**1. Shannon.** On repasse d'abord en rapport linéaire :

$$\Large \frac{S}{N} = 10^{24/10} = 10^{2{,}4} \approx 251$$

$$\Large C = 5000 \cdot \log_2(1 + 251) = 5000 \cdot 7{,}98 \approx 39\,900\ \text{bit/s} \approx 39{,}9\ \text{kbit/s}$$

Astuce sans calculatrice : $$\log_2(252) \approx \log_2(256) = 8$$, donc C ≈ 40 kbit/s.

**2. Nyquist binaire** ($$m = 2$$, $$\log_2 2 = 1$$) :

$$\Large D = 2 \cdot 5000 \cdot 1 = 10\,000\ \text{bit/s} = 10\ \text{kbit/s}$$

**3. Niveaux.** On égale Nyquist et Shannon :

$$\Large 2B \log_2(m) = B \log_2\!\left(1 + \frac{S}{N}\right) \;\Rightarrow\; m = \sqrt{1 + \frac{S}{N}} = \sqrt{252} \approx 15{,}9$$

Il faudrait **environ 16 niveaux**. Avec 16 niveaux, Nyquist donne :

$$\Large D = 2 \cdot 5000 \cdot \log_2 16 = 10\,000 \cdot 4 = 40\ \text{kbit/s}$$

C'est **juste au-dessus** de la limite de Shannon (39,9 kbit/s) : impossible **sans erreurs** dans ce canal. Avec **8 niveaux**, on obtient 30 kbit/s, ce qui reste sous la limite et laisse une marge.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Décodage MLT-3 (5 pts)

&#x20;

Le signal suivant a été mesuré sur la paire d'émission d'une carte **100BASE-TX** (on suppose le brouillage désactivé). Le niveau avant le premier symbole est affiché en gris.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval2-mlt3.png" alt="Signal MLT-3 à décoder"><figcaption><p>20 symboles de 8 ns, numérotés de 1 à 20.</p></figcaption></figure>

&#x20;

1. Décodez les **20 bits** transmis. Rappelez la règle utilisée. (3 pts)
2. Découpez-les en mots **4B5B** et retrouvez les **4 groupes de données** (en hexadécimal). (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 5</summary>

**1. Règle MLT-3** : un **1** fait passer au **niveau suivant** du cycle −1, 0, +1, 0, −1… ; un **0** garde le **même niveau**. Pour décoder, il suffit donc de regarder chaque case : **le niveau change** par rapport à la case d'avant → **1**, **il ne change pas** → **0**. Pas besoin de connaître le sens du cycle.

| Case | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| ---- | - | - | - | - | - | - | - | - | - | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Niveau | 0 | +1 | +1 | 0 | 0 | 0 | −1 | 0 | +1 | 0 | −1 | 0 | +1 | +1 | +1 | 0 | 0 | 0 | −1 | 0 |
| Bit | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |

La case 1 est à 0, comme le niveau d'avant : bit **0**.

**2. Mots 4B5B :**

| Mot de 5 bits | 01010 | 01111 | 11100 | 10011 |
| ------------- | ----- | ----- | ----- | ----- |
| Données | 0100 | 0111 | 1110 | 1001 |
| Hex | **4** | **7** | **E** | **9** |

**Pour aller plus loin** : en 100BASE-TX, chaque octet est envoyé **demi-octet de poids faible en premier**. Les deux octets sont donc `0x74` et `0x9E`.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Barème

&#x20;

| Exercice | Points | Mon score |
| -------- | :----: | :-------: |
| 1. Vrai ou faux | 24 | |
| 2. Lecture d'une trame | 10 | |
| 3. Multiplexage et types de réseaux | 8 | |
| 4. Shannon et Nyquist | 8 | |
| 5. Décodage MLT-3 | 5 | |
| **Total** | **55** | |

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [TE blanc 3 : fibre optique et transmission](03-te-blanc-3.md)
