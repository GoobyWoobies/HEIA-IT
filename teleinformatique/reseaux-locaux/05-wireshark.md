---
description: Démarrer une capture Wireshark, lire ses trois panneaux, filtrer (capture filter vs display filter) et exporter une mesure.
icon: magnifying-glass
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Wireshark
coverY: 0
---

# 5. Wireshark

<mark style="color:blue;">**Voir chaque octet qui passe sur le câble.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**Wireshark** est un analyseur de paquets libre et gratuit (un « sniffer »). On capture, on **filtre** pour ne garder que l'utile, puis on lit chaque trame couche par couche. Lance-le **en administrateur**, sinon il ne voit pas les interfaces.
{% endhint %}

&#x20;

Wireshark sert au dépannage et à l'analyse de réseaux, au développement de protocoles, à l'enseignement et à la rétro-ingénierie. La plupart des équipements réseau savent produire des captures au format Wireshark (`.pcap`).

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Faire une capture

&#x20;

{% stepper %}
{% step %}
### Lancer en administrateur

Clic droit sur Wireshark → **Exécuter en tant qu'administrateur**.
{% endstep %}

{% step %}
### Choisir l'interface

Bouton **options de capture** (roue dentée) : la liste montre les interfaces vues par le pilote **WinPCap / Npcap**. Choisis la carte Ethernet reliée au hub.
{% endstep %}

{% step %}
### Démarrer, puis arrêter

**Start** (aileron bleu), puis **Stop** (carré rouge) ou `Ctrl+E` après quelques secondes.
{% endstep %}

{% step %}
### Sauvegarder

`File → Save As` pour garder la mesure (format `.pcapng`, rechargeable plus tard).
{% endstep %}
{% endstepper %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les trois panneaux

&#x20;

| Panneau | Contenu | Forme |
| ------- | ------- | ----- |
| <mark style="color:blue;">**1. Liste des paquets**</mark> (haut) | Une ligne par trame : n°, temps, source, destination, protocole, longueur, résumé (Info) | Texte résumé |
| <mark style="color:blue;">**2. Détails**</mark> (milieu) | L'arbre des couches de la trame sélectionnée : Frame, Ethernet II, IP, TCP, HTTP… dépliables | Champs décodés, en clair |
| <mark style="color:blue;">**3. Octets**</mark> (bas) | Les octets bruts : décalage, **hexadécimal**, et **ASCII** à droite | Hexa ; clic droit → affichage en **binaire** |

&#x20;

{% hint style="success" %}
**Astuce** : clique sur un champ dans le panneau 2, les octets correspondants s'éclairent dans le panneau 3. C'est la façon la plus rapide de trouver **où** se trouve une information dans la trame (P9 du TP).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Filtrer

&#x20;

Il existe **deux sortes** de filtres, à ne pas confondre :

&#x20;

{% columns %}
{% column %}
### Capture filter

Appliqué **avant** la capture : ce qui ne passe pas le filtre n'est **jamais enregistré**.

Syntaxe **BPF** (celle de tcpdump) :

```
host 160.98.30.21 and tcp port 80
arp or tcp
```

<mark style="color:orange;">Irréversible</mark> : si tu filtres trop, l'info est perdue.
{% endcolumn %}

{% column %}
### Display filter

Appliqué **après** : tout est capturé, on **masque** seulement ce qui n'intéresse pas.

Syntaxe **Wireshark** (barre « Apply a display filter ») :

```
arp or tcp
ip.addr == 160.98.30.21
http
ip.dst==160.98.30.12 && icmp
```

<mark style="color:green;">Réversible</mark> : on efface le filtre, tout réapparaît.
{% endcolumn %}
{% endcolumns %}

&#x20;

| Filtre d'affichage utile | Montre |
| ------------------------ | ------ |
| `arp` | Les requêtes et réponses ARP |
| `tcp` | Tout TCP (handshake, données, ACK) |
| `http` | Seulement les messages HTTP |
| `ip.addr == X` | Tout ce qui vient de **ou** va vers X |
| `ip.src == X` / `ip.dst == X` | Source / destination X |
| `eth.addr == 00:03:47:9b:7a:2d` | Une adresse MAC |
| `tcp.port == 80` | Le trafic web |
| `frame contains "Welcome"` | Les trames qui contiennent ce texte |

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Exporter pour le rapport

&#x20;

* **Format natif** (`File → Save` / `Save As`, format tcpdump / libpcap) : pour **recharger** et continuer l'analyse.
* **Texte** (`File → Export Packet Dissections → As Plain Text…`) : pour **documenter** (extraits dans le rapport, annexes).

&#x20;

{% hint style="warning" %}
**Avant d'exporter**, choisis **quelles trames** (toutes, affichées, sélectionnée, plage) et le **niveau de détail** : ligne de résumé, détails repliés / dépliés (« All expanded »), octets. Pour documenter **une** trame en entier : sélectionne-la, « Selected packet », « All expanded ».
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Pour aller plus loin

&#x20;

* Chaîne YouTube de **Chris Greer** (analyse de paquets) : [youtube.com/c/ChrisGreer](https://www.youtube.com/c/ChrisGreer)
* Profils Wireshark prêts à l'emploi : [cellstream.com](https://www.cellstream.com/resources/wireshark-profiles-repository) et [github.com/amwalding/wireshark_profiles](https://github.com/amwalding/wireshark_profiles)

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* Lancer en **admin**, choisir l'interface, Start / Stop.
* 3 panneaux : liste, détails décodés, octets (hexa / ASCII / binaire).
* Capture filter (BPF, avant, définitif) ≠ display filter (Wireshark, après, réversible).
* Sauvegarde native pour analyser, export texte pour documenter.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [6. Échange web : ARP, TCP, HTTP](06-echange-web.md)
