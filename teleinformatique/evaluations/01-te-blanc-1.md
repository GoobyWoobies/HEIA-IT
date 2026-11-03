---
description: TE blanc 1 (55 points, 90 minutes) — vrai ou faux, décodage d'une trame Manchester, modèle OSI, numérisation d'un signal et techniques de modulation, avec corrigé détaillé.
icon: file-pen
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TE+blanc+1
coverY: 0
---

# TE blanc 1 : structure, OSI, couche physique

<mark style="color:blue;">**Le même format que le TE1 de novembre 2025, avec d'autres valeurs.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**90 minutes, 55 points, aucun document.** Cinq exercices : vrai ou faux (24), décodage de trame (10), modèle OSI (8), numérisation (8), modulation (5). Justifie **chaque** réponse. Les corrigés sont repliés sous chaque exercice.
{% endhint %}

&#x20;

{% hint style="success" %}
**Formules données**

* Débit binaire : $$D\ [\text{bit/s}] = M \cdot \log_2(m)$$, avec M la rapidité de modulation en bauds et m la valence (nombre d'états du signal)
* Nyquist (canal sans bruit de bande B) : $$D = 2B \cdot \log_2(m)$$
* Shannon : $$C = B \cdot \log_2\left(1 + \frac{S}{N}\right)$$
* Rapport signal sur bruit : $$SN_{\text{dB}} = 10 \cdot \log_{10}\left(\frac{S}{N}\right)$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Vrai ou faux (24 pts)

&#x20;

Les affirmations suivantes sont-elles vraies ou fausses ? **Justifiez vos réponses.** (1 pt pour vrai ou faux, 3 pts pour la justification)

&#x20;

1. Dans une topologie en étoile, la panne d'une seule station bloque tout le réseau.
2. Le code Manchester n'a pas de composante continue et permet au récepteur de récupérer l'horloge.
3. Un câble à paires torsadées blindées (STP) est moins sensible à la diaphonie et aux perturbations extérieures qu'un câble UTP.
4. En 10BASE-T (Manchester, 10 Mbit/s), la fréquence fondamentale la plus élevée du signal vaut 10 MHz.
5. Le débit binaire en bit/s est toujours égal à la rapidité de modulation en bauds.
6. La fibre optique est insensible aux perturbations électromagnétiques.

&#x20;

<details>

<summary>Corrigé de l'exercice 1</summary>

**1. Faux.** En étoile, chaque station a son **propre lien** vers le nœud central (hub ou switch). Si une station tombe, seul son lien est perdu, les autres continuent. Le **point faible** de l'étoile est le **nœud central** : s'il tombe, tout le réseau tombe.

**2. Vrai.** Chaque bit a une transition **au milieu** : le récepteur s'en sert pour **resynchroniser son horloge** (code auto-synchronisant). Chaque bit passe la **moitié du temps en haut et la moitié en bas** : la moyenne est nulle, donc **pas de composante continue**. Le signal passe à travers les transformateurs d'isolation des cartes réseau.

**3. Vrai.** La **torsade** compense déjà les perturbations (les deux fils reçoivent le même bruit, qui s'annule en différentiel). Le **blindage** ajoute un écran métallique relié à la masse, qui arrête les champs extérieurs et limite le **couplage entre paires** (diaphonie). Inconvénient : plus cher, plus rigide.

**4. Vrai.** Un bit dure $$T = 1/10\ \text{MHz} = 100\ \text{ns}$$. Avec une **suite de bits identiques** (1111…), il y a **deux transitions par bit** (milieu et limite) : le signal fait une période complète en 100 ns, soit **10 MHz**. Avec **1010…** (préambule), il n'y a qu'une transition par bit : 200 ns de période, soit **5 MHz**. Le maximum est donc bien 10 MHz.

**5. Faux.** $$D = M \cdot \log_2(m)$$. Les deux ne sont égaux que si $$m = 2$$ (signal binaire, $$\log_2 2 = 1$$). Avec 4 niveaux (ou QAM-4), chaque symbole porte 2 bits : **D = 2 M**. Exemple : 1200 bauds en QAM-16 donnent 4800 bit/s.

**6. Vrai.** L'information est portée par de la **lumière** dans un **verre** (diélectrique, non conducteur). Un champ électromagnétique extérieur (moteur, ligne haute tension, foudre) n'y induit **aucun courant**. C'est aussi pour ça qu'on l'utilise dans les usines et entre bâtiments (pas de problème de potentiel de terre).

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Décodage de trame (10 pts)

&#x20;

La trame suivante a été mesurée par oscilloscope sur un lien **10BASE-T**. On voit la fin du préambule, le SFD et le début de l'adresse MAC de destination.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval1-manchester.png" alt="Trace oscilloscope d'une trame Manchester"><figcaption><p>Échelle horizontale : 200 ns par division. Le premier bit visible commence à t = 0.</p></figcaption></figure>

&#x20;

1. A-t-on un codage Manchester selon **G.E. Thomas** ou selon **IEEE 802.3** ? Justifiez. (1 pt)
2. Délimitez **tous les bits du SFD** avec leur valeur 1 ou 0. (3 pts)
3. Décodez le **premier octet** de l'adresse MAC de destination : indiquez les bits sur le signal (2 pts), puis notez sa valeur en binaire et en hexadécimal (2 pts).
4. Cette trame est-elle envoyée en **unicast** ou en **multicast** ? Justifiez. (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 2</summary>

<figure><img src="../../.gitbook/assets/tinf-eval1-manchester-corrige.png" alt="Corrigé du décodage Manchester"><figcaption><p>Les flèches orange marquent le front au milieu de chaque bit.</p></figcaption></figure>

**Méthode.** À 10 Mbit/s, un bit dure **100 ns**, soit une demi-division. On cherche les fronts qui tombent **au milieu** des bits (à 50 ns, 150 ns, 250 ns…) : ce sont eux qui portent l'information. Les autres fronts (en limite de bit) ne servent qu'à revenir au bon niveau.

**1. IEEE 802.3.** Le préambule 1010… donne un signal carré régulier à 5 MHz, qui ne permet pas de trancher. Le **SFD**, lui, se termine par **11** : on voit deux fronts **montants** au milieu de deux bits consécutifs (vers 1,05 et 1,15 µs), séparés par un front descendant en limite de bit, d'où les **impulsions plus étroites**. Avec la convention 802.3 (front montant = 1), on lit bien **10101011**. Avec la convention Thomas, on lirait 01010100, qui n'est pas un SFD.

**2. SFD** : de **0,4 µs à 1,2 µs**, les bits **1 0 1 0 1 0 1 1**. Les 4 bits avant (0 à 0,4 µs) sont la fin du préambule (1 0 1 0).

**3. Premier octet MAC** : de 1,2 µs à 2,0 µs, on lit dans l'ordre de réception **1 1 0 0 1 1 0 0**.

Les octets sont envoyés **LSB en premier** : il faut **retourner** les 8 bits.

$$\Large \underbrace{1\,1\,0\,0\,1\,1\,0\,0}_{\text{ordre reçu}} \;\longrightarrow\; \underbrace{0\,0\,1\,1\,0\,0\,1\,1}_{\text{MSB à gauche}} = \texttt{0x33}$$

**4. Multicast.** Le **premier bit reçu** après le SFD est le bit de poids faible du premier octet : c'est le bit **I/G** (individuel ou groupe). Il vaut **1**, donc l'adresse est une adresse de **groupe** (multicast). Pour info, `33-33-xx-xx-xx-xx` est le préfixe du multicast **IPv6**.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Modèle OSI (8 pts)

&#x20;

Répondez de manière succincte et précise.

&#x20;

1. Que signifie « système **ouvert** » dans *Open Systems Interconnection* ? (1 pt)
2. Donnez le nom des **7 couches** OSI et **une fonction principale** pour chacune. (3 pts)
3. Expliquez les termes **protocole** et **service**, et leur relation. Faites un petit schéma avec deux systèmes et les couches N et N+1. (2 pts)
4. À quelle couche travaillent un **hub**, un **switch** et un **routeur** ? Justifiez en une phrase chacun. (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 3</summary>

**1. Système ouvert** : un système qui respecte des **normes publiques** (interfaces et protocoles standardisés) et peut donc **communiquer avec n'importe quel autre système** qui les respecte, **quel que soit le fabricant**, le matériel ou le système d'exploitation. C'est le contraire d'un système propriétaire fermé.

**2. Les couches :**

| N° | Couche | Fonction principale |
| -- | ------ | ------------------- |
| 7 | Application | Services pour l'utilisateur (HTTP, e-mail, transfert de fichiers) |
| 6 | Présentation | Représentation des données : encodage, compression, chiffrement |
| 5 | Session | Ouvrir, maintenir et fermer un dialogue entre applications |
| 4 | Transport | Transport de bout en bout : segmentation, contrôle de flux, fiabilité (TCP, UDP), ports |
| 3 | Réseau | Adressage logique (IP) et **routage** entre réseaux |
| 2 | Liaison | Trames, adressage **MAC**, détection d'erreur (FCS), accès au support |
| 1 | Physique | Transmission des **bits** sur le support : signal, codage (Manchester), connecteurs |

**3. Protocole et service :**

* Un **protocole** est l'ensemble des **règles** (format des messages, ordre, réactions) entre deux entités de **même couche N** sur deux systèmes différents. C'est une relation **horizontale**.
* Un **service** est ce que la couche **N fournit** à la couche **N+1** du **même** système. C'est une relation **verticale**. La couche N+1 est l'**utilisateur** du service, elle y accède par un **SAP** (point d'accès au service).
* **Relation** : la couche N **réalise** son service **grâce à** son protocole (et au service de la couche N−1).

```mermaid
flowchart LR
    subgraph A["Système A"]
        A2["Couche N+1"] -- "service (SAP)" --> A1["Couche N"]
    end
    subgraph B["Système B"]
        B2["Couche N+1"] -- "service (SAP)" --> B1["Couche N"]
    end
    A1 <-. "protocole de couche N" .-> B1
    A2 <-. "protocole de couche N+1" .-> B2
```

**4. Les équipements :**

* **Hub** : couche **1**. Il recopie électriquement les bits reçus sur **tous** les ports, sans rien lire.
* **Switch** : couche **2**. Il lit l'**adresse MAC** de destination et n'envoie la trame que sur le bon port (table MAC).
* **Routeur** : couche **3**. Il lit l'**adresse IP** de destination et choisit le prochain saut grâce à sa table de routage, entre réseaux différents.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Numérisation d'un signal analogique (8 pts)

&#x20;

Appliquez les **3 phases** d'une numérisation (linéaire, uniforme) au signal ci-dessous, en respectant les contraintes.

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval1-numerisation.png" alt="Signal sinusoïdal à numériser"><figcaption><p>Signal entre −2 V et +2 V, découpé en 8 intervalles de 0,5 V.</p></figcaption></figure>

&#x20;

**Contraintes :**

* Fréquence d'échantillonnage : **8 kHz**
* Débit binaire maximal : **26 kbit/s**
* Le signal affiché représente la fréquence maximale de la source
* Minimiser le bruit de quantification
* Définir un codage approprié pour les intervalles

&#x20;

1. Visualisez les différentes étapes de la numérisation sur le graphique. (2 pts)
2. Quelles sont les données (les **12 premiers bits**) résultant de la numérisation ? (4 pts)
3. La fréquence d'échantillonnage est-elle correcte pour ce signal ? Justifiez. (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 4</summary>

<figure><img src="../../.gitbook/assets/tinf-eval1-numerisation-corrige.png" alt="Corrigé de la numérisation"><figcaption><p>Un échantillon toutes les 0,125 ms, ramené au milieu de son intervalle, puis codé sur 3 bits.</p></figcaption></figure>

**1. Les trois phases :**

{% stepper %}
{% step %}
### Échantillonnage

On prend la valeur du signal à intervalles réguliers $$T_e = \frac{1}{f_e} = \frac{1}{8\ \text{kHz}} = 0{,}125\ \text{ms}$$. On obtient des points **discrets dans le temps**.
{% endstep %}

{% step %}
### Quantification

Chaque échantillon est **arrondi** à l'un des niveaux autorisés. Pour **minimiser le bruit de quantification**, on prend **le plus de bits possible** sans dépasser le débit :

$$\Large n = \left\lfloor \frac{26\ \text{kbit/s}}{8\ \text{kHz}} \right\rfloor = \lfloor 3{,}25 \rfloor = 3\ \text{bits} \;\Rightarrow\; 2^3 = 8\ \text{intervalles}$$

Débit obtenu : $$8\ \text{kHz} \times 3 = 24\ \text{kbit/s} \le 26\ \text{kbit/s}$$. Avec 4 bits, on aurait 32 kbit/s, trop.
{% endstep %}

{% step %}
### Codage

Chaque intervalle reçoit un code binaire de 3 bits, du plus bas (**000**, de −2 V à −1,5 V) au plus haut (**111**, de 1,5 V à 2 V).
{% endstep %}
{% endstepper %}

**2. Les 12 premiers bits** (4 échantillons de 3 bits) :

| Instant | 0 ms | 0,125 ms | 0,25 ms | 0,375 ms |
| ------- | ---- | -------- | ------- | -------- |
| Valeur lue | ≈ 1,1 V | ≈ 1,7 V | ≈ 1,3 V | ≈ 0,15 V |
| Intervalle | 1 à 1,5 V | 1,5 à 2 V | 1 à 1,5 V | 0 à 0,5 V |
| Code | **110** | **111** | **110** | **100** |

$$\Large \texttt{110 111 110 100}$$

**3. Oui.** Le signal fait **une période en 1 ms**, donc $$f_{\max} = 1\ \text{kHz}$$. Nyquist demande $$f_e \ge 2 f_{\max} = 2\ \text{kHz}$$. Avec $$f_e = 8\ \text{kHz}$$, on a **8 échantillons par période**, largement assez pour reconstruire le signal. Le débit (24 kbit/s) respecte aussi la contrainte.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Modulation (5 pts)

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval1-modulation.png" alt="Trois signaux modulés"><figcaption><p>Les traits pointillés séparent les bits.</p></figcaption></figure>

&#x20;

1. Pour chaque signal a), b) et c), indiquez la **technique de modulation** utilisée. Justifiez. (3 pts)
2. Indiquez la **suite de bits** représentée par le signal **c)**. Le premier bit est un « 1 ». (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 5</summary>

**1. Les techniques :**

* **a) ASK** (*Amplitude Shift Keying*, modulation d'**amplitude**) : la fréquence et la phase restent les mêmes, seule la **hauteur** de la sinusoïde change (grande ou petite).
* **b) FSK** (*Frequency Shift Keying*, modulation de **fréquence**) : l'amplitude est constante, mais le nombre d'oscillations par bit change (4 ou 2) : la sinusoïde se « resserre » ou « s'étire ».
* **c) PSK** (*Phase Shift Keying*, modulation de **phase**) : amplitude et fréquence constantes, mais à certaines limites de bit la sinusoïde fait un **saut** (forme en « W » ou en « M ») : la phase change de 180°.

**2. Suite de bits de c).** Le premier bit est un 1 : il sert de **référence** de phase. Chaque bit qui a **la même phase** que le premier vaut 1, chaque bit en **opposition** vaut 0. Un saut de phase à une limite de bit veut dire que la valeur **change**.

Sauts visibles aux limites 2-3, 3-4, 4-5, 6-7 et 9-10 :

$$\Large \texttt{1 1 0 1 0 0 1 1 1 0}$$

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Barème

&#x20;

| Exercice | Points | Mon score |
| -------- | :----: | :-------: |
| 1. Vrai ou faux | 24 | |
| 2. Décodage de trame | 10 | |
| 3. Modèle OSI | 8 | |
| 4. Numérisation | 8 | |
| 5. Modulation | 5 | |
| **Total** | **55** | |

&#x20;

<mark style="color:green;">**→ Suite :**</mark> [TE blanc 2 : réseaux locaux et Ethernet](02-te-blanc-2.md)
