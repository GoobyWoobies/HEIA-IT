---
description: Structure d'une fibre (cœur, gaine), réflexion totale, fibres monomode et multimode, et les trois fenêtres optiques 850, 1310 et 1550 nm.
icon: bars-staggered
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Fibres+%26+fen%C3%AAtres
coverY: 0
---

# 2. Fibres et fenêtres

<mark style="color:blue;">**Un cœur, une gaine, et trois couleurs privilégiées.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

La lumière reste dans le **cœur** grâce à la **réflexion totale** sur la **gaine**. Cœur **large** = **multimode** (plusieurs chemins, courtes distances). Cœur **fin** = **monomode** (un seul chemin, longues distances). On transmet dans trois **fenêtres** : **850 nm**, **1310 nm** et **1550 nm**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Comment la lumière reste dans la fibre

&#x20;

Une fibre est faite de deux verres :

* le **cœur** (*core*), au centre, d'indice de réfraction **n₁** ;
* la **gaine** optique (*cladding*), autour, d'indice **n₂ légèrement plus petit** ;
* puis un **revêtement** plastique de protection (et la gaine colorée du câble).

&#x20;

Quand la lumière arrive sur la frontière cœur / gaine avec un angle assez rasant, elle est **entièrement réfléchie** (**réflexion totale interne**) : elle rebondit et avance sans sortir.

&#x20;

$$\Large \sin\theta_c = \frac{n_2}{n_1} \qquad n_1 > n_2$$

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Monomode ou multimode

&#x20;

{% columns %}
{% column %}
### Multimode (MM)

* Cœur **50 µm** ou **62,5 µm**, gaine 125 µm.
* La lumière suit **plusieurs chemins** (modes).
* **Dispersion modale** → débit × distance limité : quelques **centaines de mètres** à quelques km.
* Sources bon marché (LED, VCSEL) à **850 nm** (ou 1300 nm).
* Gaine de câble souvent **orange** ou **turquoise (aqua)**.
* Usage : LAN, datacenters, bâtiments.
{% endcolumn %}

{% column %}
### Monomode (SM, *single mode*)

* Cœur **≈ 9 µm**, gaine 125 µm.
* Un **seul** mode se propage, dans l'axe.
* **Pas de dispersion modale** → seule la dispersion chromatique compte : **dizaines à milliers de km**.
* Lasers précis à **1310 / 1490 / 1550 nm**.
* Gaine de câble **jaune**.
* Usage : réseaux national, métro, **FTTH**, GPON.
{% endcolumn %}
{% endcolumns %}

&#x20;

```mermaid
flowchart LR
    subgraph MM["Multimode : cœur large"]
        direction LR
        a1(("source")) --> a2["chemin direct"] --> a3(("arrive tôt"))
        a1 --> a4["chemin en zigzag"] --> a5(("arrive tard"))
    end
    subgraph SM["Monomode : cœur fin"]
        direction LR
        b1(("laser")) --> b2["un seul chemin"] --> b3(("arrive<br/>en même temps"))
    end

    style a5 fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    style b3 fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

{% hint style="success" %}
**Au labo** : les prises des tables offrent trois connexions fibrées : **Multimode**, **Single mode pour GPON** et **Single mode pour FTTH p2p**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Les trois fenêtres optiques

&#x20;

On combine les deux courbes : **atténuation** (page précédente) et **dispersion chromatique**. Les « bonnes » longueurs d'onde sont celles où l'une ou l'autre est minimale.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-attenuation-fenetres.png" alt="Les trois fenêtres optiques sur la courbe d'atténuation"><figcaption><p>Fenêtre I à 850 nm, fenêtre II à 1310 nm, fenêtre III (bandes C et L) vers 1550 nm.</p></figcaption></figure>

&#x20;

| Fenêtre | λ | Atténuation | Dispersion chromatique | Usage |
| ------- | - | ----------- | ---------------------- | ----- |
| <mark style="color:blue;">**I**</mark> | **850 nm** | élevée (≈ 2,5 dB/km) | forte | **Multimode, courtes distances** (LAN, datacenter) : sources et détecteurs bon marché (silicium) |
| <mark style="color:green;">**II**</mark> | **1310 nm** | faible (≈ 0,35 dB/km) | **≈ 0** (minimum) | **Moyennes distances**, liens métro, **upstream** FTTH/GPON |
| <mark style="color:purple;">**III**</mark> | **1550 nm** (bande C 1530-1565, bande L 1565-1625) | **minimale** (≈ 0,2 dB/km) | ≈ 17 ps/(nm·km) | **Longues distances**, backbone national, amplification optique (EDFA), multiplexage en longueur d'onde (WDM), **downstream** |

&#x20;

{% hint style="info" %}
**Pourquoi 1550 nm pour la longue distance** malgré la dispersion ? Parce que l'atténuation y est minimale **et** qu'on sait amplifier optiquement dans cette bande. La dispersion se compense (laser DFB étroit, fibres à dispersion décalée, compensateurs).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · En résumé

&#x20;

{% hint style="success" %}
* Cœur d'indice plus grand que la gaine → réflexion totale.
* Multimode : cœur 50/62,5 µm, 850 nm, courtes distances. Monomode : cœur 9 µm, gaine jaune, longues distances.
* Fenêtres : I 850 nm (MM, LAN) ; II 1310 nm (dispersion nulle) ; III 1550 nm (atténuation minimale, longue distance).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [3. Connecteurs et polissage](03-connecteurs-polissage.md)
