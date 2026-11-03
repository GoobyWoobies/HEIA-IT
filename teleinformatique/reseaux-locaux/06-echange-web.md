---
description: Les 8 trames d'une requête web sur un LAN (ARP, poignée de main TCP, HTTP, ACK) et comment les dessiner en diagramme en flèche.
icon: arrow-right-arrow-left
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=ARP+%C2%B7+TCP+%C2%B7+HTTP
coverY: 0
---

# 6. Échange web : ARP, TCP, HTTP

<mark style="color:blue;">**Ce qui se passe vraiment quand tu tapes une adresse dans le navigateur.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Avant de parler HTTP, le client doit (1) trouver l'**adresse MAC** du serveur avec **ARP**, puis (2) ouvrir une **connexion TCP** en trois temps. Ensuite seulement viennent la **requête** et la **réponse** HTTP, puis un **acquittement**. Au total : 8 trames.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · La mesure du TP

&#x20;

{% stepper %}
{% step %}
### Configurer le PC

`ipconfig` pour noter la config de départ, puis adresse **fixe** : `160.98.30.xx` (salle C10-22) ou `160.98.31.xx` (C10-12), `xx` = numéro de table, masque `255.255.254.0`, le reste vide. **Désactiver le pare-feu et IPv6.**
{% endstep %}

{% step %}
### Brancher en bus

Câbler les PC sur les hubs en cascade (plus besoin de la prise LAN1).
{% endstep %}

{% step %}
### Vider les caches

Un **seul** groupe fait la requête, mais tous capturent (filtre `arp or tcp`). Avant :

```bat
arp -d
```

(cmd en administrateur) et effacer l'historique / cache de Firefox.
{% endstep %}

{% step %}
### Charger la page

`http://160.98.30.21/` (C10-22) ou `http://160.98.31.9/` (C10-12).
{% endstep %}
{% endstepper %}

&#x20;

{% hint style="warning" %}
**Pourquoi vider les caches ?** Si le PC connaît déjà la MAC du serveur (cache ARP), il n'envoie **pas** d'ARP. Si Firefox a déjà la page, il ne la redemande pas (ou reçoit un `304 Not Modified`). Les favicons sont désactivés dans `about:config` (`browser.chrome.favicons` et `browser.chrome.site_icons` à `false`) pour éviter une requête `GET /favicon.ico` en plus.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les 8 trames

&#x20;

```mermaid
sequenceDiagram
    autonumber
    participant C as Client<br/>160.98.30.12
    participant S as Serveur web<br/>160.98.30.21

    C->>S: ARP request (broadcast) : qui a 160.98.30.21 ?
    S-->>C: ARP reply : 160.98.30.21 est à MAC_S
    C->>S: TCP SYN (port 80)
    S-->>C: TCP SYN, ACK
    C->>S: TCP ACK
    C->>S: HTTP GET / HTTP/1.1
    S-->>C: HTTP/1.1 200 OK + index.html
    C->>S: TCP ACK
```

&#x20;

| # | Trame | Couches | Rôle |
| - | ----- | ------- | ---- |
| 1 | <mark style="color:blue;">ARP request</mark> | ARP / Ethernet | MAC destination `FF-FF-FF-FF-FF-FF` (**broadcast**) : tout le monde la reçoit |
| 2 | <mark style="color:blue;">ARP reply</mark> | ARP / Ethernet | Le serveur répond **directement** au client avec sa MAC |
| 3 | <mark style="color:purple;">SYN</mark> | TCP / IP / Ethernet | « Je veux ouvrir une connexion », numéro de séquence initial |
| 4 | <mark style="color:purple;">SYN-ACK</mark> | TCP / IP / Ethernet | « D'accord, et voici mon numéro » |
| 5 | <mark style="color:purple;">ACK</mark> | TCP / IP / Ethernet | « Bien reçu » : connexion ouverte (*three-way handshake*) |
| 6 | <mark style="color:green;">HTTP GET</mark> | HTTP / TCP / IP / Ethernet | La requête du navigateur |
| 7 | <mark style="color:green;">HTTP 200 OK</mark> | HTTP / TCP / IP / Ethernet | La réponse avec le fichier (« Welcome to this first Lab! ») |
| 8 | <mark style="color:purple;">ACK</mark> | TCP / IP / Ethernet | Le client acquitte la réponse |

&#x20;

{% hint style="info" %}
L'ACK de la trame 5 peut être **fusionné** avec le GET (le navigateur envoie directement un segment avec ACK + données). Tu peux donc mesurer 7 trames au lieu de 8 : c'est normal, explique-le dans le rapport.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · ARP en détail

&#x20;

ARP (Address Resolution Protocol) traduit une **adresse IP** (logique) en **adresse MAC** (physique). IP sait **à qui** parler, Ethernet a besoin de savoir **sur quelle carte** déposer la trame.

&#x20;

```
------------ ETHER Header ------------
ETHER: Destination: Broadcast (FF-FF-FF-FF-FF-FF)
ETHER: Source: 00-03-47-9B-7A-2D
ETHER: Protocol: ARP
------------ ARP Header ------------
ARP: Hardware address format = 1 (Ethernet)
ARP: Protocol address format = 2048 (IP)
ARP: Operation = ARP Request
ARP: Source protocol address = 160.98.30.24
ARP: Target protocol address = 160.98.30.23
```

&#x20;

La réponse est gardée dans le **cache ARP** (`arp -a` pour le voir) quelques minutes.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Dessiner un diagramme en flèche

&#x20;

C'est la tâche P12 du TP. Les règles de l'annexe :

&#x20;

{% hint style="success" %}
* **Toutes** les trames dans **un seul** diagramme.
* Une **ligne verticale** par machine, avec en haut son nom, son **IP** et sa **MAC** (« ? » si inconnue, « Broadcast » pour FF-FF-…).
* Une **flèche oblique** par trame (le temps descend), avec la **pile de protocoles** écrite sur la flèche, de la plus haute à la plus basse.
* Ne noter que l'**important** : adresses source / destination par couche, type de message (requête, réponse, statut), **taille des données**.
{% endhint %}

&#x20;

Exemple de l'annexe (une trame RTP sur UDP) :

&#x20;

```
        PCLTE04                                  ?
   IP=160.98.30.24                         IP=160.98.30.22
  MAC=00-03-47-9B-7A-2D                  MAC=00-03-47-C0-CB-1F
          |                                      |
          |   RTP (24 Bytes)                     |
          |   UDP (49596->49594)                 |
          |   IP                                 |
          |   ETHER                              |
          |------------------------------------->|
          |                                      |
```

&#x20;

Pour le TP, la trame 7 donnerait par exemple :

```
          |   HTTP 200 OK (xx Bytes de données)  |
          |   TCP (80 -> 49xxx) SEQ=… ACK=…      |
          |   IP (160.98.30.21 -> 160.98.30.12)  |
          |   ETHER (MAC_S -> MAC_C)             |
          |<-------------------------------------|
```

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Où est le « W » ?

&#x20;

Le premier caractère du message, **W**, a le code ASCII `0x57` = `01010111`. Dans la trame, il vient **juste après** tous les en-têtes :

&#x20;

| Ethernet | IP | TCP | HTTP | `Welcome to this …` | FCS |
| -------- | -- | --- | ---- | ------------------- | --- |
| 14 octets | 20 octets | 20 octets (souvent) | variable | les données | 4 octets |

&#x20;

$$\Large \text{position du W} = 14 + 20 + 20 + \text{taille de l'en-tête HTTP}$$

&#x20;

Dans Wireshark, cherche `57` dans le panneau des octets, ou utilise `frame contains "Welcome"`.

&#x20;

{% hint style="warning" %}
Wireshark **n'affiche pas** le FCS par défaut (la carte réseau le retire souvent avant de passer la trame). Il existe quand même sur le câble : 4 octets.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* ARP request (broadcast) + ARP reply : trouver la MAC du serveur.
* SYN, SYN-ACK, ACK : ouvrir la connexion TCP.
* GET + 200 OK : la page ; un ACK final.
* Diagramme en flèche : une ligne par machine, une flèche par trame, la pile écrite sur la flèche.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [7. TP01 corrigé](07-tp01-corrige.md)
