---
description: Réseaux, protocoles et communication de données — du câble RJ45 à la fibre optique, en passant par Ethernet, Wireshark et la théorie de la transmission.
icon: tower-broadcast
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=T%C3%A9l%C3%A9informatique
coverY: 0
---

# Téléinformatique

<mark style="color:blue;">**Comment les machines se parlent.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

La téléinformatique (*computer networking*) décrit les principes qui font fonctionner les réseaux entre machines. On part de ce qu'on voit dans **Wireshark** (les protocoles empilés), on descend jusqu'au **signal** sur le câble (oscilloscope, code Manchester), puis on passe à la **lumière** (fibre optique). Les **calculs** (dB, Nyquist, Shannon, Hamming) relient le tout.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Objectifs du cours

&#x20;

* <mark style="color:blue;">**Comprendre l'encapsulation**</mark> : HTTP dans TCP dans IP dans Ethernet.
* <mark style="color:blue;">**Analyser un échange réel**</mark> avec Wireshark et le dessiner en diagramme en flèche.
* <mark style="color:blue;">**Mesurer un signal**</mark> à l'oscilloscope et lire une trame Ethernet bit par bit.
* <mark style="color:blue;">**Connaître la transmission optique**</mark> : atténuation, dispersion, fibres, lasers, FTTH et GPON, OTDR.
* <mark style="color:blue;">**Calculer**</mark> en dB, la capacité d'un canal et un code correcteur.
* <mark style="color:blue;">**Rédiger**</mark> des rapports de TP de niveau ingénieur.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Les thèmes

&#x20;

```mermaid
flowchart LR
    R["Rapports de TP<br/>méthode, références"] --> L["Réseaux locaux<br/>OSI, Wireshark, ARP/TCP/HTTP"]
    L --> E["Ethernet et couche physique<br/>oscilloscope, Manchester, trame"]
    E --> F["Fibre optique<br/>atténuation, lasers, FTTH, OTDR"]
    T["Transmission et codage<br/>dB, Nyquist, Shannon, Hamming"] -.-> E
    T -.-> F
    F --> V["Évaluations<br/>3 TE blancs corrigés"]

    style R fill:#f8fafc,stroke:#94a3b8,color:#475569
    style L fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style E fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style F fill:#fce7f3,stroke:#ec4899,color:#831843
    style T fill:#dcfce7,stroke:#22c55e,color:#14532d
    style V fill:#ffedd5,stroke:#f97316,color:#7c2d12
```

&#x20;

{% columns %}
{% column %}
### [Rapports de TP](rapports-tp/rapports-tp.md)

Délais, notation, structure du rapport, gestion des références dans Word (TP00).

<mark style="color:green;">**2 pages**</mark>

&#x20;

### [Réseaux locaux](reseaux-locaux/reseaux-locaux.md)

Topologies, hub vs switch, câblage RJ45, modèle OSI, en-têtes IPv4 et TCP, Wireshark, échange web (TP01).

<mark style="color:green;">**7 pages · TP01 corrigé**</mark>

&#x20;

### [Ethernet et couche physique](ethernet-physique/ethernet-physique.md)

Oscilloscope, temps et fréquence, code Manchester, trame Ethernet, 10BASE-T, 100BASE-TX (TP02).

<mark style="color:green;">**7 pages · TP02 corrigé**</mark>
{% endcolumn %}

{% column %}
### [Fibre optique](fibre-optique/fibre-optique.md)

Atténuation et dispersion, fibres et fenêtres, connecteurs, lasers FP et DFB, FTTH et GPON, mesures (TP03).

<mark style="color:green;">**7 pages · TP03 corrigé**</mark>

&#x20;

### [Transmission et codage](transmission-et-codage/transmission-et-codage.md)

Décibels et dBm, théorème de Nyquist et loi de Shannon, code de Hamming.

<mark style="color:green;">**3 pages · exercices 3-01 et 2.5-bis corrigés**</mark>

&#x20;

### [Évaluations](evaluations/evaluations.md)

Format du TE1, thèmes qui reviennent chaque année, erreurs fréquentes, et trois TE blancs de 55 points avec corrigé.

<mark style="color:green;">**3 TE blancs**</mark>
{% endcolumn %}
{% endcolumns %}

&#x20;

{% hint style="success" %}
**Dans quel ordre ?** Suis l'ordre des TP : **Réseaux locaux** (TP01), **Ethernet** (TP02), **Fibre optique** (TP03). Consulte **Transmission et codage** dès qu'un calcul en dB ou un exercice apparaît. Lis **Rapports de TP** avant de rendre ton premier rapport. Avant le TE, fais les **TE blancs** en conditions d'examen.
{% endhint %}
