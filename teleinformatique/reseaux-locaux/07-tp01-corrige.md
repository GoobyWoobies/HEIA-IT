---
description: Les questions P1 à P16 du TP01 (Introduction 1 – Analyseur) avec des pistes de réponse détaillées.
icon: graduation-cap
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TP01+%C2%B7+Corrig%C3%A9
coverY: 0
---

# 7. TP01 corrigé

<mark style="color:blue;">**Les réponses attendues, question par question.**</mark>

&#x20;

{% hint style="info" %}
**Mode d'emploi** — essaie d'abord de répondre seul, puis ouvre la réponse. Les valeurs exactes (adresses, tailles) dépendent de **ta** mesure : les réponses donnent la méthode et les valeurs typiques.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Rapport** : pour chaque question, une réponse **développée** et appuyée par des **faits** (captures, schémas). Voir [Rédiger un rapport de TP](../rapports-tp/01-rediger-un-rapport.md).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Premiers pas

&#x20;

<details>

<summary>P1. Que veut dire NIC dans « Ethernet NIC » ?</summary>

&#x20;

**Network Interface Card** : la **carte réseau**. Elle réalise les couches 1 et 2 (signal sur le câble, trame Ethernet, adresse MAC gravée en usine).

&#x20;

</details>

<details>

<summary>P2. Peut-on configurer l'adresse MAC, IP et les ports TCP/UDP de son PC ?</summary>

&#x20;

* **MAC** : gravée dans la carte par le fabricant, mais on peut la **remplacer** logiciellement (propriétés avancées de la carte, « Network Address »). Rarement utile.
* **IP** : oui, soit **automatique (DHCP)**, soit **fixe** (propriétés IPv4 de la carte). C'est ce qu'on fait au TP.
* **Ports** : le port **serveur** est fixé par l'application (80 pour le serveur web, modifiable dans sa config). Le port **client** est choisi **automatiquement** par le système (port éphémère, souvent ≥ 49152).

&#x20;

</details>

<details>

<summary>P3. Où fait-on la configuration de base de la connexion au réseau local ?</summary>

&#x20;

Windows : **Panneau de configuration → Centre Réseau et partage → Modifier les paramètres de la carte** → clic droit sur la carte → Propriétés → **Protocole Internet version 4 (TCP/IPv4)** → Propriétés. On y règle IP, masque, passerelle et DNS. Vérification avec `ipconfig /all`.

&#x20;

</details>

<details>

<summary>P4. Structure de la fenêtre de décodage de Wireshark ?</summary>

&#x20;

1. **Liste des paquets** : une ligne par trame (n°, temps, source, destination, protocole, longueur, info).
2. **Détails** : l'arbre des couches de la trame choisie, champs décodés en clair.
3. **Octets** : contenu brut en **hexadécimal** + **ASCII** ; clic droit → « …as Bits » pour le **binaire**.

Voir [Wireshark](05-wireshark.md).

&#x20;

</details>

<details>

<summary>P5. Export texte avec différents niveaux de détail</summary>

&#x20;

`File → Export Packet Dissections → As Plain Text`. « Summary line » = une ligne par trame ; « Details : As displayed / All collapsed / All expanded » = plus ou moins de champs ; « Bytes » = ajoute le dump hexa. Pour documenter **une** trame : sélectionne-la, « Selected packet only », « All expanded ».

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Hubs en cascade

&#x20;

<details>

<summary>P6. Pourquoi, grâce à la topologie en bus, tous les groupes peuvent mesurer les trames de tous les autres ?</summary>

&#x20;

Un hub est un **répéteur** (couche 1) : chaque bit reçu sur un port est **recopié sur tous les autres ports**, sans regarder l'adresse. Avec des hubs en cascade, une trame atteint **toutes** les cartes réseau du LAN. Normalement une carte jette les trames qui ne sont pas pour elle, mais Wireshark la met en **mode promiscuous** : elle garde **tout**. Donc chacun voit le trafic de tous.

&#x20;

</details>

<details>

<summary>P7. Pourquoi un câble spécial pour relier deux PC ? Pourquoi des ports spéciaux sur les hubs ?</summary>

&#x20;

En 10 Mbit/s, 4 fils servent : **1-2 pour émettre**, **3-6 pour recevoir**. Si on relie deux PC avec un câble droit, **TX arrive sur TX** : rien ne passe. Il faut un **câble croisé** (1↔3, 2↔6).

Les ports d'un hub sont **déjà croisés** en interne (**MDI-X**), donc PC ↔ hub = câble droit. Pour relier **deux hubs**, deux ports MDI-X se « décroisent » mutuellement : il faut soit un câble croisé, soit utiliser le port **uplink** (non croisé, MDI) d'un des hubs.

**Essai** : hub normal ↔ hub normal avec câble droit → pas de LED de lien ; uplink ↔ normal → lien OK. Voir [Câblage RJ45](02-cablage-rj45.md).

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Encapsulation

&#x20;

<details>

<summary>P8. Quelle trame transporte « Welcome to this first Lab! » ? Quel fichier a-t-on téléchargé, et pourquoi ?</summary>

&#x20;

**Démarche** : filtre `http`, puis repérer la **réponse** `HTTP/1.1 200 OK` du serveur (source 160.98.30.21, port source 80). Ou directement `frame contains "Welcome"`.

Le fichier est **`index.html`** (ou `index.htm`, selon le serveur). On a demandé `http://160.98.30.21/`, c'est-à-dire la **racine** `/` : le serveur renvoie alors son **document par défaut**. On ne l'a pas nommé, mais c'est la convention des serveurs web.

&#x20;

</details>

<details>

<summary>P9. Structure de cette trame, et où se trouve le « W » ?</summary>

&#x20;

Ethernet (MAC dest, MAC source, type `0x0800`) → IP (adresses, protocole 6) → TCP (ports 80 → port client) → en-tête HTTP (`HTTP/1.1 200 OK`, `Content-Type`, `Content-Length`… terminé par une ligne vide `\r\n\r\n`) → corps (le fichier). Le **W** (`0x57` = `01010111`) est le **premier octet du corps** HTTP (ou après les balises HTML s'il y en a), juste après la ligne vide qui termine l'en-tête HTTP.

&#x20;

</details>

<details>

<summary>P10. Nombre d'octets de chaque en-tête et taille de la charge utile HTTP</summary>

&#x20;

| ETHER header | IP header | TCP header | HTTP header | Données | FCS |
| ------------ | --------- | ---------- | ----------- | ------- | --- |
| **14 octets** | **20 octets** | **20 octets** (lire « Header Length ») | **variable** (lire dans Wireshark, typiquement 200 à 300) | `Content-Length` (au moins **26** pour « Welcome to this first Lab! », plus les balises HTML) | **4 octets** |

&#x20;

Méthode de contrôle :

$$\Large L_{\text{trame}} = 14 + L_{\text{IP total}} \qquad L_{\text{HTTP}} = L_{\text{IP total}} - 20 - L_{\text{TCP header}}$$

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Schémas et diagramme

&#x20;

<details>

<summary>P11. Dessiner l'architecture du réseau</summary>

&#x20;

Un schéma avec : les PC (n° de table, IP `160.98.30.xx`, MAC), le **serveur web** (`160.98.30.21`, logiciel serveur HTTP), les **hubs en cascade** (lien uplink), les câbles droits, et la mention « Ethernet 10BASE-T, half-duplex, topologie physique en étoile / logique en bus, masque 255.255.254.0 ». Indiquer sur quel PC tourne Wireshark. Voir le schéma de [Topologies, hub et switch](01-topologies-hub-switch.md).

&#x20;

</details>

<details>

<summary>P12 et P13. Diagramme en flèche des 8 trames et commentaire</summary>

&#x20;

Voir le diagramme et le tableau de [Échange web](06-echange-web.md). Commentaire attendu : ARP pour résoudre la MAC (broadcast puis unicast), poignée de main TCP en 3 temps (SYN, SYN-ACK, ACK) vers le port 80, requête GET, réponse 200 OK avec le fichier, ACK du client. Mentionner les numéros de séquence / acquittement et la taille des données de chaque trame.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Mesures suivantes

&#x20;

<details>

<summary>P14. Expliquer ton filtre</summary>

&#x20;

Par exemple `ip.addr == 160.98.30.21 && (tcp || arp)` : ne garde que les échanges avec le serveur. Ou `arp || (tcp.port == 80 && ip.addr == 160.98.30.12)` pour **ton** PC seulement (on voit aussi les requêtes des autres groupes grâce au hub). Raconter comment on l'a construit : clic droit sur un champ → « Apply as Filter ».

&#x20;

</details>

<details>

<summary>P15. Différence entre « Capture Filter » et « Filter »</summary>

&#x20;

* **Capture filter** : syntaxe BPF, appliqué **pendant** la capture ; ce qui est filtré n'est **jamais enregistré**. Allège les fichiers.
* **Display filter** (« Filter ») : syntaxe Wireshark, appliqué **après** ; il **masque** seulement, on peut l'enlever.

&#x20;

</details>

<details>

<summary>P16. Autre navigateur : similarités et différences</summary>

&#x20;

**Pareil** : ARP, handshake TCP, GET, 200 OK, ACK (ce sont les protocoles, pas le navigateur). **Différent** : l'en-tête HTTP (`User-Agent`, `Accept`, `Accept-Language`…), donc la taille du GET ; le nombre de **connexions TCP** ouvertes (certains en ouvrent deux d'avance) ; une éventuelle requête `/favicon.ico` ; la façon de fermer la connexion (FIN ou keep-alive).

&#x20;

</details>

&#x20;

***

&#x20;

{% hint style="danger" %}
**Avant de partir** : rendre le matériel, recâbler le PC sur **LAN1**, remettre l'IP en **automatique (DHCP)**, **réactiver le pare-feu**, puis s'annoncer pour un contrôle.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Chapitre suivant :**</mark> [Ethernet et couche physique](../ethernet-physique/ethernet-physique.md)
