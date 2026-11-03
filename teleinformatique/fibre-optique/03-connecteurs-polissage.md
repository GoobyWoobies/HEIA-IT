---
description: Les connecteurs optiques SC, LC, ST, FC, MU et E2000, et les polissages PC, UPC et APC avec leur couleur, leur réflexion et leurs avantages.
icon: plug-circle-check
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=Connecteurs+%26+polissage
coverY: 0
---

# 3. Connecteurs et polissage

<mark style="color:blue;">**Bleu ou vert : la couleur dit comment la face est polie.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Un connecteur aligne deux cœurs de 9 µm face à face. Sa face est **polie** : droite (**PC / UPC**, connecteur **bleu**) ou inclinée de **8°** (**APC**, connecteur **vert**). L'APC renvoie beaucoup moins de lumière en arrière, même débranché. On ne mélange **jamais** UPC et APC.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Les types de connecteurs

&#x20;

| Connecteur | Nom | Fixation | Particularités |
| ---------- | --- | -------- | -------------- |
| <mark style="color:blue;">**SC**</mark> | Subscriber / Standard Connector | **Clip** (push-pull), boîtier carré | Férule 2,5 mm, très répandu (FTTH, GPON) |
| <mark style="color:blue;">**LC**</mark> | Lucent Connector | **Clip** à languette, comme un RJ45 | **Petit** (férule 1,25 mm), haute densité : switchs, modules SFP |
| <mark style="color:blue;">**ST**</mark> | Straight Tip | **Baïonnette** (quart de tour) | Ancien, surtout en **multimode** |
| <mark style="color:blue;">**FC**</mark> | Ferrule Connector | **Vissé** (écrou métal) | Robuste aux vibrations, appareils de mesure |
| <mark style="color:blue;">**MU**</mark> | Miniature Unit | Clip | Version miniature du SC |
| <mark style="color:blue;">**E2000**</mark> | (Diamond / R&M) | Clip avec **clapet** | **Volet de protection** à ressort qui se ferme seul : protège des poussières et du faisceau laser. Très utilisé en **Suisse** (Swisscom) |

&#x20;

{% hint style="info" %}
Tous les connecteurs ont une **férule** (petit cylindre en céramique) au centre de laquelle la fibre est collée et polie. Deux férules poussées l'une contre l'autre par un **ressort** alignent les cœurs.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Le polissage de l'embout

&#x20;

Au passage verre → air, environ **4 %** de la lumière est réfléchie (réflexion de Fresnel). Cette lumière qui **revient** vers le laser le perturbe. Le polissage sert à la réduire.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-upc-apc.png" alt="Réflexion sur une face UPC droite et une face APC inclinée"><figcaption><p>UPC : la réflexion repart dans le cœur. APC : la face inclinée envoie la réflexion hors du cœur, où elle est perdue.</p></figcaption></figure>

&#x20;

| Polissage | Face | Réflexion **connecté** | Réflexion **non connecté** | Couleur |
| --------- | ---- | ---------------------- | -------------------------- | ------- |
| <mark style="color:blue;">PC</mark> (Physical Contact) | légèrement bombée | faible, **−40 dB** | <mark style="color:red;">≈ 4 %, −14 dB</mark> | (beige / bleu) |
| <mark style="color:blue;">UPC</mark> (Ultra PC) | bombée, polie plus finement | très faible, **−55 dB** | <mark style="color:red;">≈ 4 %, −14 dB</mark> | **bleu** |
| <mark style="color:green;">APC</mark> (Angled PC) | **inclinée de 8°** | très faible, **−70 dB** | <mark style="color:green;">**très faible**</mark> | **vert** |

&#x20;

$$\Large R_{\text{dB}} = 10\log_{10}(R) \qquad 10\log_{10}(0{,}04) \approx -14\ \text{dB}$$

&#x20;

### Avantages et inconvénients

{% columns %}
{% column %}
### UPC (bleu)

* <mark style="color:green;">Perte d'insertion un peu plus faible</mark>, moins cher, polissage plus simple.
* <mark style="color:red;">Réflexion forte quand il est débranché</mark> (4 %).
* Usage : réseaux de données, Ethernet, où la réflexion gêne peu.
{% endcolumn %}

{% column %}
### APC (vert)

* <mark style="color:green;">Réflexion minimale</mark>, connecté **ou non**.
* <mark style="color:orange;">Un peu plus cher</mark>, doit être orienté (détrompeur).
* Usage : **FTTH, GPON**, vidéo RF sur fibre, tout ce qui est sensible aux retours de lumière.
{% endcolumn %}
{% endcolumns %}

&#x20;

{% hint style="danger" %}
**Ne jamais brancher un UPC dans un APC.** Les faces ne se touchent pas (l'une est droite, l'autre inclinée) : énorme perte et risque d'**abîmer** les deux férules.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · La propreté des connecteurs

&#x20;

Un cœur fait **9 µm** : une poussière ou une trace de doigt suffit à bloquer ou diffuser la lumière.

&#x20;

{% stepper %}
{% step %}
### Inspecter

Microscope **JDSU P5000i** avec le logiciel **FiberCheck Pro** : l'embout (vert pour APC) doit avoir la **même couleur** que le connecteur. Bouton *QuickCapture* : capture et analyse automatique **Pass / Fail** par zones (cœur, gaine…).
{% endstep %}

{% step %}
### Nettoyer

**Stylo de nettoyage** (type One-Click) : on l'enfonce sur le connecteur, il fait tourner un ruban propre sur la face.
{% endstep %}

{% step %}
### Réinspecter

Refaire un test **avant** de brancher. Règle des pros : *inspect before you connect*.
{% endstep %}
{% endstepper %}

&#x20;

{% hint style="danger" %}
**Ne jamais regarder** dans une fibre ou un connecteur actif : le laser (souvent infrarouge, donc **invisible**) peut abîmer la rétine. Le microscope sert justement à regarder sans danger.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · En résumé

&#x20;

{% hint style="success" %}
* SC (clip carré), LC (petit, SFP), ST (baïonnette), FC (vissé), E2000 (clapet de protection).
* UPC bleu : face droite, −55 dB connecté mais 4 % débranché. APC vert : 8°, −70 dB, faible même débranché.
* Jamais UPC ↔ APC. Toujours inspecter et nettoyer avant de brancher.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [4. Les lasers](04-lasers.md)
