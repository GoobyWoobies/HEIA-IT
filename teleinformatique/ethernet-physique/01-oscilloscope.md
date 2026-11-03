---
description: Utiliser l'oscilloscope Tektronix MSO44 du labo — sondes et masse, Autoset, trigger, curseurs, mesures automatiques, zoom et Spectrum View.
icon: chart-line
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=L%27oscilloscope
coverY: 0
---

# 1. L'oscilloscope

<mark style="color:blue;">**Le bon réglage avant la bonne mesure.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

Branche la sonde, fais **Default Setup** puis **Autoset**. Règle le **trigger** pour figer le signal, mesure avec les **curseurs A et B** ou les **mesures automatiques**, zoome pour lire les détails. La vue **Spectrum View** donne le spectre.
{% endhint %}

&#x20;

L'appareil du labo C10.22 est un **Tektronix 4 Series MSO (MSO44)**, avec 2 sondes **10X**, bande passante **500 MHz** (modèle TPP0500B).

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Sécurité : la masse de la sonde

&#x20;

{% hint style="danger" %}
**Risque de court-circuit.** La pince de masse (crocodile noir) de la sonde est reliée à la **terre** par le câble secteur de l'oscilloscope. Si tu la poses sur un point qui n'est **pas** à la masse (par exemple le « + » d'un circuit alimenté par le secteur), tu crées un court-circuit à travers l'oscilloscope. La masse de la sonde va **uniquement** sur la masse du circuit.
{% endhint %}

&#x20;

{% hint style="warning" %}
**Matériel** : le câble antivol limite les mouvements. En déplaçant le rack, veille à ne pas faire tomber l'oscilloscope. Au rangement : câble secteur attaché au velcro, oscilloscope et trousse des sondes sur le tablard du bas.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Premier signal : le signal de calibration

&#x20;

L'oscilloscope génère lui-même un **signal carré** de référence (connecteurs *Probe Comp* en face avant : signal et masse).

&#x20;

{% stepper %}
{% step %}
### Brancher

Sonde sur le **canal 1**, pointe sur le connecteur signal, crocodile sur la masse.
{% endstep %}

{% step %}
### Default Setup

Remet tous les réglages à zéro : on part d'un état connu.
{% endstep %}

{% step %}
### Autoset

Ajuste automatiquement la **base de temps** (horizontal) et l'**amplitude** (vertical) pour afficher le signal. Bouton en face avant ou `File → Autoset`.
{% endstep %}

{% step %}
### Lire

On obtient un carré d'environ **0 V à 2,5 V** et de **1 kHz** (période 1 ms).
{% endstep %}
{% endstepper %}

&#x20;

* **Double-tap** sur l'étiquette « Ch 1 » en bas : menu du canal (échelle V/div, offset, couplage DC/AC, limite de bande passante, sonde…).
* Avec un 2ᵉ canal, un **appui long** au milieu de l'écran permet de passer de *Stacked* (canaux empilés) à *Overlay* (superposés).

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Le trigger (déclenchement)

&#x20;

Sans trigger, chaque balayage commence n'importe où : l'image « défile ». Le trigger dit **quand** commencer l'acquisition.

&#x20;

| Réglage | Signification |
| ------- | ------------- |
| <mark style="color:blue;">Type</mark> | **Edge** (front) le plus courant ; aussi Pulse Width, Bus… |
| <mark style="color:blue;">Source</mark> | Le canal surveillé (Ch 1) |
| <mark style="color:blue;">Level</mark> | Le seuil en volts (bouton jaune, « Push : Set to 50 % ») |
| <mark style="color:blue;">Slope</mark> | Front **montant**, **descendant** ou les deux |
| <mark style="color:blue;">Mode</mark> | **Auto** : affiche même sans trigger ; **Normal** : n'affiche que s'il y a trigger |
| <mark style="color:blue;">Single / Seq</mark> | Une **seule** acquisition puis arrêt : idéal pour figer **une** trame Ethernet |

&#x20;

Accès : **tap** sur la zone « Trigger » en bas de l'écran. La position du trigger dans l'écran se déplace par un simple glisser (*drag*) du marqueur orange.

&#x20;

{% hint style="success" %}
**Pour capturer une trame Ethernet** : trigger **Edge**, front montant, niveau vers **0,5 à 1 V**, mode **Normal**, puis **Single**. Lance un `ping -t` pour générer du trafic : la première trame qui passe fige l'écran.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les curseurs

&#x20;

Bouton **Cursors** (face avant ou écran). Deux curseurs **A** et **B**, déplacés avec les boutons rotatifs A et B ou au doigt.

&#x20;

* L'oscilloscope affiche directement **Δt** (écart de temps), **1/Δt** (la fréquence correspondante) et **Δv** (écart de tension).
* **Double-tap** sur un curseur : type **Waveform**, **V Bars** (verticaux, pour le temps), **H Bars** (horizontaux, pour la tension) ou **V&H Bars**. *Display Off* pour les masquer.

&#x20;

{% hint style="info" %}
Exemple du manuel : curseurs sur deux fronts montants successifs → **Δt = 1,016 ms** et **1/Δt = 984,6 Hz** : c'est la période et la fréquence du signal de calibration (≈ 1 kHz).
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Mesures automatiques

&#x20;

Bouton **Measure** → choisir une mesure → **Add**.

&#x20;

* **Time Measurements** : Period, **Frequency**, Rise / Fall Time, Positive / Negative Pulse Width, Duty Cycle, Delay, Phase…
* **Amplitude Measurements** : Amplitude, Max, Min, Peak-to-peak, Mean, RMS…

Le résultat s'affiche à droite (« Meas 1 : Frequency 997,3 Hz »). **Double-tap** pour les statistiques (moyenne, écart-type, min, max) ; appui long → *Delete Meas* pour l'effacer.

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Le zoom

&#x20;

* Activer avec le bouton **loupe** (face avant, zone *Horizontal*) ou l'icône loupe à l'écran.
* L'écran se partage : en haut la **vue d'ensemble** avec un cadre, en bas le **zoom**.
* **Glisser** le cadre pour se déplacer ; **gros bouton** pour élargir / rétrécir la zone ; **petit bouton** (ou flèches *Navigate*) pour parcourir.
* L'outil de sélection permet aussi de dessiner directement la zone à zoomer.
* Fin : appui long → *Reset Zoom*, ou re-clic sur la loupe.

&#x20;

{% hint style="success" %}
**Au TP** : capture **toute** la trame (quelques centaines de µs à 1,2 ms), puis zoome sur le **préambule**, le **SFD** et le **début de l'adresse MAC**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Spectrum View (FFT)

&#x20;

Tektronix sépare le traitement en deux voies : une pour le **domaine temporel**, une (*digital down-converter*) pour le **domaine fréquentiel**. On peut donc régler le spectre **indépendamment** de la base de temps.

&#x20;

{% stepper %}
{% step %}
### Activer

Double-tap sur « Ch 1 » → **Spectrum View** → *Display On*. Une fenêtre spectre s'ajoute au-dessus.
{% endstep %}

{% step %}
### Center Frequency

Double-tap sur la zone « Spectrum » en bas. Mettre une valeur **cohérente** avec le signal : **10 kHz** pour le signal de calibration.
{% endstep %}

{% step %}
### Span

La largeur de la plage affichée. Un bon choix : **2 × la fréquence centrale**, donc **20 kHz**. On voit alors de 0 à 20 kHz.
{% endstep %}
{% endstepper %}

&#x20;

Autres réglages : **RBW** (Resolution Bandwidth : finesse en fréquence, Auto par défaut), **Window** (Blackman-Harris par défaut), traces *Max Hold*, *Min Hold*, *Average*. Unités : **dBm** (sur 50 Ω).

&#x20;

{% hint style="info" %}
Une **fenêtre** se déplace par appui long puis glisser : on peut mettre le spectre à gauche et le signal temporel à droite.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">08</mark> · Projeter l'écran

&#x20;

La sortie HDMI de ces modèles ne fonctionne pas. Solution : relier la prise **LAN** de l'oscilloscope au réseau du labo, lire son IP dans `Utility → I/O…`, puis ouvrir cette IP dans un navigateur → **Instrument Control (e\*Scope)**. L'écran de l'oscilloscope apparaît dans le navigateur, qu'on projette.

&#x20;

***

&#x20;

## <mark style="color:purple;">09</mark> · En résumé

&#x20;

{% hint style="success" %}
* Masse de la sonde **seulement** sur la masse du circuit.
* Default Setup → Autoset → trigger (Edge, niveau, Normal, Single).
* Curseurs : Δt, 1/Δt, Δv. Measure : mesures automatiques avec statistiques.
* Zoom pour lire une partie de la trame ; Spectrum View : CF + Span (≈ 2 × CF).
{% endhint %}

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [2. Temps et fréquence](02-temps-et-frequence.md)
