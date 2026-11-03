---
description: Le TP00 — gérer ses sources dans Word (onglet Références), insérer des citations, générer la bibliographie et référencer les figures.
icon: book-bookmark
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Gestion+des+r%C3%A9f%C3%A9rences
coverY: 0
---

# 2. Gérer les références

<mark style="color:blue;">**Une source ajoutée une fois, citée partout, listée automatiquement.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Dans Word, l'onglet **Références** garde une **bibliothèque de sources**. On y ajoute chaque source une fois, on choisit un **style** (IEEE donne des numéros [1], [2]…), on **insère une citation** là où on s'en sert, et Word génère la **bibliographie** tout seul.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les cinq étapes dans Word

&#x20;

{% stepper %}
{% step %}
### Ouvrir la bibliothèque de sources

**Références → Gérer les sources**. On voit la liste principale (toutes tes sources, réutilisables d'un document à l'autre) et la liste du document courant.
{% endstep %}

{% step %}
### Ajouter une source

**Nouveau** → choisir le **type de source** (site web, livre, article, rapport…) et remplir les champs : auteur, nom de la page, nom du site, année, mois, jour, **URL**. Coche « Afficher tous les champs » pour la date de consultation.
{% endstep %}

{% step %}
### Définir le format

**Références → Style** : choisir **IEEE** (numéros entre crochets, habituel en ingénierie) ou APA (auteur, année).
{% endstep %}

{% step %}
### Insérer une citation

Curseur à l'endroit voulu → **Références → Insérer une citation** → choisir la source. Word écrit `[1]`.
{% endstep %}

{% step %}
### Insérer la bibliographie

À la fin du rapport → **Références → Bibliographie**. Word liste toutes les sources citées, dans le style choisi. Clic droit → **Mettre à jour le champ** après chaque ajout.
{% endstep %}
{% endstepper %}

&#x20;

Exemple de résultat (style IEEE) :

```
BIBLIOGRAPHIE
[1] « Wireshark », 21 09 2021. [En ligne]. Available: https://fr.wikipedia.org/wiki/Wireshark.
```

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Référencer une figure

&#x20;

{% columns %}
{% column %}
### Figure avec référence

La légende cite directement la source :

&#x20;

*Figure 1 : Filtres Wireshark [1]*

&#x20;

Légende : clic droit sur l'image → **Insérer une légende** (numérotation automatique « Figure n »).
{% endcolumn %}

{% column %}
### Figure avec note de bas de page

La légende porte un **appel de note** ; la note explique et renvoie à la référence :

&#x20;

*Figure 2 : Filtre Wireshark¹*

¹ *Wireshark est un analyseur de paquets libre et gratuit. Il est utilisé dans le dépannage et l'analyse de réseaux informatiques, le développement de protocoles, l'éducation et la rétro-ingénierie [1].*

&#x20;

Note : **Références → Insérer une note de bas de page**.
{% endcolumn %}
{% endcolumns %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Bonnes pratiques

&#x20;

{% hint style="success" %}
* Ajoute la source **au moment** où tu l'utilises, pas à la fin.
* Pour un site web, note toujours l'**URL** et la **date de consultation** : les pages changent.
* Privilégie les sources **fiables** : normes (IEEE 802.3, ITU-T), RFC (IETF), documentations de fabricants (Tektronix, VIAVI), cours. Wikipédia est un point de départ, pas une preuve.
* Chaque figure qui ne vient pas de toi a une référence.
{% endhint %}

&#x20;

{% hint style="info" %}
**Sources utiles du cours** : RFC 1122 (exigences des hôtes Internet), RFC 2616 (HTTP/1.1), RFC 793 (TCP), RFC 791 (IPv4), RFC 1180 (tutoriel TCP/IP), IEEE Std 802.3 (Ethernet, CSMA/CD), note d'application Tektronix 55W-26293-0.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Chapitre suivant :**</mark> [Réseaux locaux](../reseaux-locaux/reseaux-locaux.md)
