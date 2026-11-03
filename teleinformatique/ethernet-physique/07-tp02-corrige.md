---
description: Les questions P1 à P11 du TP02 (Introduction 2 – Oscilloscope) avec les calculs et les valeurs attendues.
icon: graduation-cap
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TP02+%C2%B7+Corrig%C3%A9
coverY: 0
---

# 7. TP02 corrigé

<mark style="color:blue;">**Calibration, spectre, puis une vraie trame Ethernet.**</mark>

&#x20;

{% hint style="info" %}
**Mode d'emploi** — les valeurs mesurées varient un peu d'un oscilloscope à l'autre. Les réponses donnent les valeurs **théoriques** et la **méthode** pour les retrouver sur ta capture.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Expérience 1 : signal de référence

&#x20;

<details>

<summary>P1. Mesurer les tensions max et min, et documenter les axes</summary>

&#x20;

Le signal de calibration est un **carré** :

* **min ≈ 0 V**, **max ≈ 2,5 V** (amplitude crête-à-crête ≈ 2,5 V) ;
* **période T ≈ 1 ms** (curseurs A et B sur deux fronts montants : Δt ≈ 1,0 ms) ;
* **inverse de la période** : 1/Δt ≈ **1 kHz** (le manuel mesure 997 Hz).

Sur la capture annotée : axe horizontal = **temps** [s] avec l'échelle en s/div (ex. 400 µs/div), axe vertical = **tension** [V] avec l'échelle en V/div (ex. 500 mV/div), marquer le 0 V (flèche du canal à gauche).

&#x20;

</details>

<details>

<summary>P2. Axes du spectre, fréquence fondamentale f1, et fréquence d'un signal continu</summary>

&#x20;

Réglages FFT : **Center Frequency 10 kHz**, **Span 20 kHz** → axe horizontal de **0 à 20 kHz** (2 kHz/div), axe vertical en **dBm** (10 dB/div).

Le premier pic (curseurs dessus) est à **f1 ≈ 1 kHz** = 1/T : la **fréquence fondamentale**.

Fréquence d'un signal **continu** : **0 Hz**.

&#x20;

</details>

<details>

<summary>P3. Interpréter le spectre</summary>

&#x20;

On voit une raie à **0 Hz** (la valeur moyenne ≈ 1,25 V du carré), puis des raies à **1, 3, 5, 7, 9… kHz** : uniquement les **harmoniques impaires**, d'amplitude décroissante en **1/n** (en dB : la 3ᵉ est ≈ 9,5 dB sous la fondamentale, la 5ᵉ ≈ 14 dB sous). C'est la série de Fourier d'un carré à rapport cyclique 50 %. Le pic à 1 kHz correspond bien à la période mesurée en P1.

$$\Large 20\log_{10}\!\left(\frac{1}{3}\right) \approx -9{,}5\ \text{dB} \qquad 20\log_{10}\!\left(\frac{1}{5}\right) \approx -14\ \text{dB}$$

Voir [Temps et fréquence](02-temps-et-frequence.md).

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Expérience 2 : Ethernet 10BASE-T

&#x20;

<details>

<summary>Après Default Setup + Autoset : que voit-on ? Qu'attendait-on ?</summary>

&#x20;

On s'attend à voir des trames (des rafales de bits). En réalité, l'Autoset se cale souvent sur les **link pulses** (une impulsion positive isolée toutes les 16 ± 8 ms) ou montre un signal peu lisible. Il faut régler soi-même la base de temps et le trigger. Le `ping -t` envoie une requête **ICMP Echo Request** par seconde vers www.switch.ch (précédée d'une résolution DNS et d'un ARP vers la passerelle), et reçoit les **Echo Reply**.

&#x20;

</details>

<details>

<summary>P5. Décrire le trigger</summary>

&#x20;

Trigger **Edge** sur le canal 1, front **montant**, niveau ≈ **0,5 à 1 V** (au-dessus du bruit, sous l'amplitude des bits), mode **Normal**, acquisition **Single**. Le premier front d'une trame (début du préambule) déclenche la capture. Problème possible : un **link pulse** peut aussi déclencher ; on le reconnaît (impulsion seule) et on relance, ou on utilise un trigger **Pulse Width** (largeur < 200 ns exclue).

&#x20;

</details>

<details>

<summary>P6. Caractéristiques du signal d'une trame</summary>

&#x20;

* Tension max ≈ **+2,5 V**, min ≈ **−2,5 V** (10BASE-T : 2,2 à 2,8 V crête).
* Entre deux trames : **0 V** (± 50 mV), à part les link pulses.
* Durée d'un bit : **100 ns**. Durée d'une trame ping Windows (32 octets de données ICMP : 78 octets de trame avec FCS, + 8 de préambule/SFD) ≈ **69 µs**.
* Fin de trame : TP\_IDL positif ≈ 250 ns, puis retour à 0 V.

$$\Large (8 + 78)\ \text{octets} \times 8\ \text{bits} \times 100\ \text{ns} = 68{,}8\ \mu\text{s}$$

&#x20;

</details>

<details>

<summary>P7. Indiquer le préambule et le passage au début de la trame</summary>

&#x20;

Sur la capture zoomée : le **préambule** est la zone régulière à **5 MHz** (un front par bit, période 200 ns). Le **SFD** se repère aux deux bits **11** à la fin : le rythme passe brièvement à 10 MHz. Juste après commence l'**adresse MAC de destination**. Voir la figure de [La trame Ethernet](04-trame-ethernet.md).

&#x20;

</details>

<details>

<summary>P8. À quoi sert le préambule ? Durée ? Combien de Tbit ? Quelle distance ?</summary>

&#x20;

Il sert à **annoncer** au récepteur qu'une trame arrive et à lui permettre de **synchroniser son horloge** sur l'émetteur.

$$\Large 7 \text{ octets} = 56 \text{ bits} = 56\,T_{\text{bit}} \qquad t = 56 \times 100\ \text{ns} = 5{,}6\ \mu\text{s}$$

Avec une vitesse de propagation $$v = \frac{2}{3}c_0 = 2\cdot 10^8\ \text{m/s}$$ :

$$\Large d = v \cdot t = 2\cdot 10^8 \times 5{,}6\cdot 10^{-6} = 1120\ \text{m}$$

Le préambule occupe donc plus d'un kilomètre de câble pendant qu'il est transmis.

&#x20;

</details>

<details>

<summary>P9. Utilité du SFD ? Nombre de bits ? Durée ?</summary>

&#x20;

Le SFD (`10101011`) **délimite le début** de la trame : les deux **1** finaux disent au récepteur que le bit suivant est le **premier bit de l'adresse destination**. Il fait **8 bits**, soit $$8 \times 100\ \text{ns} = 0{,}8\ \mu\text{s}$$.

**Débit binaire** avec les marqueurs sur les deux « 1 » du SFD : $$\Delta t = 100\ \text{ns} \Rightarrow D = \dfrac{1}{\Delta t} = 10\ \text{Mbit/s}$$.

&#x20;

</details>

<details>

<summary>P10. Manchester G.E. Thomas ou IEEE 802.3 ?</summary>

&#x20;

On regarde le **SFD**, dont on connaît la valeur : il finit par **11**. Si ces deux derniers bits ont un front **montant** au milieu, c'est **IEEE 802.3** (1 = montant). Avec une sonde dans le bon sens (pointe sur TX+, link pulse positif), on trouve bien **Manchester IEEE 802.3** : c'est le codage normalisé d'Ethernet. Voir [Code Manchester](03-codage-manchester.md).

&#x20;

</details>

<details>

<summary>Déchiffrer le premier octet de l'adresse MAC de destination</summary>

&#x20;

1. Lire les 8 bits qui suivent le SFD (front montant = 1).
2. Les **retourner** (LSB first).
3. Convertir en hexadécimal et comparer avec Wireshark (filtre `ip.dst==<ton IP> && icmp`, MAC destination des réponses… ou source/destination des requêtes vers la passerelle).

Exemple : bits reçus `0 0 0 1 0 0 0 0` → à l'endroit `0000 1000` = **0x08**.

&#x20;

</details>

<details>

<summary>P11. Peut-on décoder la trame avec la doc « Décodage Ethernet » de Tektronix ?</summary>

&#x20;

Oui pour l'**en-tête** : préambule, SFD, MAC destination et source (octet par octet, LSB first), Length/Type (`0x0800` = IPv4 pour un ping), puis l'en-tête IP (version 4, IHL 5, protocole 1 = ICMP). Le décodage à la main est **long** : un oscilloscope avec module de décodage série (DPO4ENET) le fait automatiquement et affiche les champs en couleur (en-tête Ethernet jaune, IP blanc, TCP marron, données cyan, FCS violet).

&#x20;

</details>

&#x20;

***

&#x20;

{% hint style="danger" %}
**Avant de partir** : ranger les câbles ; si l'IP a été changée, remettre **DHCP** ; recâbler le PC avec le câble gris sur **LAN 1** ; ranger l'oscilloscope. **Vérifier** que le PC a bien pris les modifications.
{% endhint %}

&#x20;

<mark style="color:green;">**→ Chapitre suivant :**</mark> [Fibre optique](../fibre-optique/fibre-optique.md)
