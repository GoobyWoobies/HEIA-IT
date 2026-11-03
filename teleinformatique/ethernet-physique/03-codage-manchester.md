---
description: Le code Manchester (biphasé) — convention G.E. Thomas et IEEE 802.3, horloge intégrée, absence de composante continue, et comment le lire à l'oscilloscope.
icon: wave-square
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Code+Manchester
coverY: 0
---

# 3. Code Manchester

<mark style="color:blue;">**Un front au milieu de chaque bit : c'est lui qui dit 0 ou 1.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

En Manchester, l'information n'est **pas** le niveau mais le **sens du front** au **milieu** du bit. En Ethernet (**IEEE 802.3**) : front **montant** = **1**, front **descendant** = **0**. La convention **G.E. Thomas** fait l'inverse.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Le problème du code NRZ

&#x20;

Le code le plus simple (**NRZ**, *Non Return to Zero*) met +V pour 1 et −V pour 0. Deux défauts :

&#x20;

<figure><img src="../../.gitbook/assets/tinf-nrz-vs-manchester.png" alt="NRZ comparé à Manchester"><figcaption><p>En NRZ, une suite de bits identiques ne produit aucun front. En Manchester, il y a un front à chaque bit.</p></figcaption></figure>

&#x20;

* <mark style="color:red;">**Perte d'horloge**</mark> : une longue suite de 1 (ou de 0) = un niveau constant. Le récepteur ne sait plus où commence chaque bit.
* <mark style="color:red;">**Composante continue**</mark> : beaucoup de 1 = une moyenne non nulle. Elle ne passe pas à travers les transformateurs d'isolation des cartes réseau.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le principe Manchester

&#x20;

Chaque bit est coupé en **deux moitiés** de niveaux opposés : il y a **toujours** une transition au milieu du bit.

&#x20;

* La **première moitié** est le **complément** de la seconde.
* La transition au milieu **porte l'horloge** : le code est **auto-synchronisant** (données et horloge dans un seul signal).
* Chaque bit passe autant de temps en haut qu'en bas : **pas de composante continue**.
* Entre deux bits identiques, il faut une transition **supplémentaire** en limite de bit pour revenir au bon niveau.

&#x20;

{% hint style="info" %}
On l'appelle aussi code **biphasé** : un mode binaire **antipolaire** (deux niveaux opposés +V et −V).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Deux conventions opposées

&#x20;

<figure><img src="../../.gitbook/assets/tinf-manchester.png" alt="Manchester G.E. Thomas et IEEE 802.3 pour la même suite de bits"><figcaption><p>La suite 0110 0100 0001 1010 dans les deux conventions. Les points orange marquent le milieu de chaque bit.</p></figcaption></figure>

&#x20;

| Bit | **G.E. Thomas** (« Manchester normal ») | **IEEE 802.3** (« Manchester inverse », Ethernet) |
| --- | ------------------------------------- | ----------------------------------------------- |
| 0 | front <mark style="color:green;">**montant**</mark> (−V → +V) | front <mark style="color:red;">**descendant**</mark> (+V → −V) |
| 1 | front <mark style="color:red;">**descendant**</mark> (+V → −V) | front <mark style="color:green;">**montant**</mark> (−V → +V) |

&#x20;

{% hint style="success" %}
**Moyen mnémotechnique pour Ethernet** : en IEEE 802.3, le niveau de la **2ᵉ moitié** du bit **est** la valeur du bit. Haut à la fin = 1, bas à la fin = 0.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Sonde inversée = convention inversée.** Si tu branches la sonde avec + et − inversés (TX− sur la pointe), tous les fronts s'inversent et un signal 802.3 ressemble à du G.E. Thomas. Pour trancher (P10 du TP), sers-toi d'un motif **connu** : le **SFD** se termine par **11**. Voir la page suivante.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les fréquences d'un signal Manchester à 10 Mbit/s

&#x20;

Un bit dure $$T_b = \dfrac{1}{10\ \text{Mbit/s}} = 100\ \text{ns}$$.

&#x20;

| Suite de bits | Forme du signal | Fréquence |
| ------------- | --------------- | --------- |
| `1111…` ou `0000…` | un front au milieu **et** un en limite de bit : une période par bit | <mark style="color:blue;">**10 MHz**</mark> |
| `1010…` (préambule) | un seul front par bit : une période pour deux bits | <mark style="color:blue;">**5 MHz**</mark> |

&#x20;

{% hint style="info" %}
« Tout à 1 » et « tout à 0 » donnent la **même** sinusoïde carrée de 10 MHz, seulement **déphasée**. Au milieu d'une trame, impossible de les distinguer à l'œil sans repère : c'est pourquoi on se cale sur le préambule et le SFD (l'oscilloscope Tektronix avec module DPO4ENET le décode automatiquement).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Lire des bits à l'oscilloscope

&#x20;

{% stepper %}
{% step %}
### Repérer la grille des bits

Dans le préambule, mesure la distance entre deux fronts **dans le même sens** : 200 ns = 2 bits. Tu sais alors où tombent les milieux de bits.
{% endstep %}

{% step %}
### Regarder le milieu de chaque bit

Front montant → 1, front descendant → 0 (802.3). Ignore les fronts en limite de bit : ils servent juste à revenir au bon niveau.
{% endstep %}

{% step %}
### Regrouper en octets

8 bits par octet. **Attention** : en Ethernet, chaque octet est envoyé **LSB en premier** (bit de poids faible d'abord). Il faut **retourner** chaque groupe de 8 avant de le convertir en hexadécimal.
{% endstep %}
{% endstepper %}

&#x20;

Exemple de la doc Tektronix : l'octet `0x0D` = `0000 1101` est envoyé dans l'ordre `1 0 1 1 0 0 0 0` (LSB d'abord).

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · En résumé

&#x20;

{% hint style="success" %}
* Manchester : une transition **au milieu** de chaque bit, horloge intégrée, pas de DC.
* IEEE 802.3 (Ethernet) : montant = 1, descendant = 0. G.E. Thomas : l'inverse.
* À 10 Mbit/s : bit = 100 ns ; 1111 ou 0000 → 10 MHz ; 1010 → 5 MHz.
* Lecture : grille de bits, fronts du milieu, octets **retournés** (LSB first).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [4. La trame Ethernet](04-trame-ethernet.md)
