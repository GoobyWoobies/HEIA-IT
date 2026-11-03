---
description: Les trois mesures du TP03 — analyseur de spectre optique MTS 6000A avec splitter de mesure, OTDR sur 50 km et OTDR en boucle n × 50 km.
icon: ruler
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Mesures+optiques
coverY: 0
---

# 6. Mesures optiques

<mark style="color:blue;">**Voir les couleurs d'un réseau, puis mesurer sa longueur avec un écho.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

L'**analyseur de spectre optique** montre la puissance en fonction de la **longueur d'onde** : on y voit les lasers upstream et downstream. L'**OTDR** envoie une impulsion et écoute la lumière qui **revient** : il en déduit l'atténuation et la position des connecteurs en fonction de la **distance**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · L'analyseur de spectre optique

&#x20;

Le **VIAVI MTS 6000A** est une plateforme modulaire de test réseau et fibre (batterie ou secteur, faite pour le terrain), équipée ici d'un module **OSA 100m** (*Optical Spectrum Analyzer*).

&#x20;

### Le montage

&#x20;

```mermaid
flowchart LR
    OLT["Central (OLT)<br/>MileGate, armoire C10-16"] -- "fibre monomode<br/>LC/APC - SC/APC" --> SP["Splitter de mesure<br/>50/50"]
    SP <--> ONT["Routeur Genexis<br/>FTTH (ou GPON)"]
    SP -- "port M" --> OSA["MTS 6000A<br/>(OSA)"]

    style OLT fill:#dcfce7,stroke:#22c55e,color:#14532d
    style SP fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style OSA fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
```

&#x20;

Le **splitter de mesure** est inséré entre la prise de la table (OLT) et l'ONT. Il prélève une partie des **deux** sens et l'envoie vers le port **Mesure** : on voit **upstream et downstream en même temps**. Sa troisième boîte contient un **atténuateur** (−3 dB).

&#x20;

### La mesure

{% stepper %}
{% step %}
### Configurer

Setup : mode **WDM / OSNR**, **moyennage faible**, **balayage monocoup** (une seule acquisition). Puis **Start**.
{% endstep %}

{% step %}
### Lire

Des pics apparaissent aux longueurs d'onde des lasers : vers **1310 nm** (upstream, peigne de raies d'un FP) et vers **1490 / 1550 nm** (downstream, une raie fine d'un DFB).
{% endstep %}

{% step %}
### Sauvegarder

`File` → sélectionner la clé USB → `Results` → **Faire rapport** → **Tout sauver**, choisir le nom.
{% endstep %}
{% endstepper %}

&#x20;

{% hint style="success" %}
**Prouver qu'un pic est le downstream (P14 c)** : ajoute l'**atténuateur** à la sortie de la prise FTTH (côté central). Le pic du **downstream** baisse (il traverse l'atténuateur), celui de l'**upstream** ne bouge pas (il ne le traverse pas avant le splitter de mesure).
{% endhint %}

&#x20;

### Le SNR / OSNR

Le rapport signal / bruit optique se lit comme l'écart en dB entre le **sommet du pic** et le **plancher de bruit** autour :

$$\Large \text{SNR}_{\text{dB}} = P_{\text{signal,dBm}} - P_{\text{bruit,dBm}}$$

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le principe de l'OTDR

&#x20;

Un **OTDR** (*Optical Time Domain Reflectometer*, réflectomètre optique) contient une **diode laser** et une **photodiode**.

&#x20;

```mermaid
flowchart LR
    PG["Générateur<br/>d'impulsions"] --> LD["Diode laser"] --> CP["Coupleur"]
    CP <--> F(["fibre testée"])
    CP --> PD["Photodiode"] --> AMP["Amplificateur"] --> ADC["Échantillonnage<br/>moyennage"] --> SCR["Trace<br/>dB / km"]
    TB["Base de temps"] --> PG
    TB --> ADC

    style LD fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    style PD fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style SCR fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

* Le laser envoie une courte **impulsion** dans la fibre.
* Tout le long, une petite partie de la lumière est **rétrodiffusée** (diffusion de Rayleigh) vers l'OTDR.
* Chaque **changement** dans la fibre renvoie en plus un **pic** : connecteurs, soudures, cassure, fin de fibre, variation d'indice.
* L'**intensité** du retour donne l'**affaiblissement** ; le **temps** de retour donne la **distance** :

&#x20;

$$\Large d = \frac{v \cdot t}{2} = \frac{c_0 \cdot t}{2\,n} \qquad (\text{aller et retour})$$

&#x20;

<figure><img src="../../.gitbook/assets/tinf-otdr-trace.png" alt="Trace OTDR typique"><figcaption><p>La pente donne l'atténuation en dB/km, un pic signale une réflexion, une marche une perte localisée.</p></figcaption></figure>

&#x20;

{% hint style="info" %}
**Réglages** : la **longueur d'impulsion** fixe le compromis portée / précision (impulsion longue = plus d'énergie, plus loin, mais événements proches confondus) ; le **temps d'acquisition** (moyennage) réduit le bruit ; la **plage de distance** doit dépasser la longueur à mesurer.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Mesure sur 50 km

&#x20;

OTDR branché sur une **bobine de 50 km**. Mesure de **15 s**, impulsions de **1 µs**, à **1310 nm** et **1550 nm**, plage ≥ 50 km.

&#x20;

| λ | Atténuation typique (fibre G.652) | Perte totale attendue sur 50 km |
| - | --------------------------------- | ------------------------------- |
| 1310 nm | ≈ 0,32-0,35 dB/km | ≈ 16-17,5 dB |
| 1550 nm | ≈ 0,19-0,22 dB/km | ≈ 10-11 dB |

&#x20;

Compare la **pente** mesurée à ces valeurs (calculateur : [telecom.samm.com/fiber-loss-calculator](https://telecom.samm.com/fiber-loss-calculator)). Proche ou inférieure → fibre de **bonne qualité**.

&#x20;

### Ajouter un connecteur UPC en bout

La bobine finit par un **APC** : presque pas de réflexion en bout. Avec un **UPC** ajouté, un **grand pic** apparaît à 50 km. La table des événements donne sa **réflectance**, par exemple ≈ **−14 dB** :

$$\Large R = 10^{R_{\text{dB}}/10} = 10^{-14/10} \approx 0{,}04 = 4\ \%$$

C'est la réflexion de **Fresnel** verre → air sur une face droite.

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Mesure en boucle n × 50 km

&#x20;

On fait **tourner** l'impulsion plusieurs fois dans la bobine grâce à un **splitter 2×2** :

&#x20;

```mermaid
flowchart LR
    OTDR["OTDR"] --- IN1["In 1"]
    subgraph SP["Splitter 2x2"]
        IN1
        IN2["In 2"]
        OUT1["Out 1"]
        OUT2["Out 2"]
    end
    OUT1 --> BOB(("bobine<br/>50 km")) --> IN2
    OUT2 --- UPC["fibre terminée<br/>par un UPC<br/>(réfléchissant)"]

    style BOB fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style UPC fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
```

&#x20;

* L'impulsion entre par In 1 ; la moitié part dans la bobine, l'autre vers le connecteur UPC.
* L'UPC **réfléchit** une partie : retour vers l'OTDR, **premier pic**.
* La lumière qui fait **un tour** de bobine revient par In 2, se divise de nouveau : une partie frappe l'UPC et revient (pic suivant), une partie refait un tour… À **chaque tour**, un nouveau pic.

&#x20;

{% hint style="warning" %}
**Distances × 2.** L'OTDR divise toujours le temps par 2 (il suppose un aller-retour dans une seule fibre). Dans la boucle, la lumière **ne revient pas** sur ses pas : c'est la bobine qui la ramène. La distance **réelle** parcourue est donc **le double** de celle affichée. Un pic affiché à **24 km** correspond à **48 km** réels, à 26 km à **52 km**.
{% endhint %}

&#x20;

Mesure : **60 s**, impulsions de **20 µs**, **1550 nm**, plage jusqu'à **260 km**. Puis la même à **1310 nm**.

&#x20;

{% hint style="info" %}
**Pourquoi moins de pics à 1310 nm ?** À chaque tour, la lumière perd la bobine (≈ 10 dB à 1550 nm, ≈ 17 dB à 1310 nm) **plus** les pertes du splitter (≈ 3 dB à chaque passage). À 1310 nm, le signal tombe **plus vite** sous le bruit : on voit moins de tours.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · En résumé

&#x20;

{% hint style="success" %}
* OSA + splitter de mesure : on voit upstream (≈ 1310 nm) et downstream (≈ 1490-1550 nm) en même temps.
* OTDR : d = v·t / 2 ; pente = atténuation ; pic = réflexion ; marche = perte.
* UPC en bout : réflectance ≈ −14 dB = 4 %.
* Boucle : un pic par tour, distances affichées × 2 ; moins de tours à 1310 nm.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [7. TP03 corrigé](07-tp03-corrige.md)
