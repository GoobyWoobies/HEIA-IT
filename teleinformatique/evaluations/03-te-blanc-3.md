---
description: TE blanc 3 (55 points, 90 minutes) — vrai ou faux sur la fibre, lecture d'une trace OTDR, OSI et encapsulation, liaison optique (laser, dispersion, bilan GPON) et modulation QAM, avec corrigé détaillé.
icon: file-pen
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TE+blanc+3
coverY: 0
---

# TE blanc 3 : fibre optique et transmission

<mark style="color:blue;">**Le TP03 en questions d'examen, plus l'OSI et la modulation qui tombent chaque année.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

**90 minutes, 55 points, aucun document, calculatrice utile.** Cinq exercices : vrai ou faux (24), trace OTDR (10), OSI et encapsulation (8), liaison optique (8), modulation (5).
{% endhint %}

&#x20;

{% hint style="success" %}
**Formules données**

* Débit binaire : $$D\ [\text{bit/s}] = M \cdot \log_2(m)$$
* $$SN_{\text{dB}} = 10 \cdot \log_{10}\left(\frac{S}{N}\right)$$ et $$P_{\text{dBm}} = 10 \cdot \log_{10}\left(\frac{P}{1\ \text{mW}}\right)$$
* Distance OTDR : $$d = \frac{c_0 \cdot t}{2n}$$ avec $$c_0 = 3 \cdot 10^8\ \text{m/s}$$
* Laser Fabry-Perot : $$\Delta\lambda = \frac{\lambda^2}{2\,n\,L}$$
* Dispersion chromatique : $$\Delta t = D \cdot L \cdot \Delta\lambda$$
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Vrai ou faux (24 pts)

&#x20;

Les affirmations suivantes sont-elles vraies ou fausses ? **Justifiez vos réponses.** (1 pt + 3 pts chacune)

&#x20;

1. Dans une fibre monomode, il n'y a pas de dispersion modale.
2. La dispersion chromatique est minimale vers 1550 nm : c'est pour cette raison qu'on utilise cette fenêtre pour les longues distances.
3. Un connecteur APC renvoie moins de lumière vers l'émetteur qu'un connecteur UPC.
4. Dans un réseau GPON, le splitter est un équipement actif, alimenté, qui envoie à chaque client uniquement les données qui lui sont destinées.
5. Pour les longues distances à haut débit, on préfère un laser DFB à un laser Fabry-Perot, car son spectre ne contient qu'une seule raie très fine.
6. Une perte de 20 dB divise la puissance optique par 20.

&#x20;

<details>

<summary>Corrigé de l'exercice 1</summary>

**1. Vrai.** La dispersion modale vient des **différents chemins** (modes) que la lumière peut prendre dans un cœur large : ils n'ont pas la même longueur, les impulsions s'étalent. Une fibre monomode a un cœur de **≈ 9 µm** qui ne laisse passer **qu'un seul mode** : plus de différence de chemin. Il reste la dispersion **chromatique**.

**2. Faux.** La dispersion chromatique est **nulle vers 1310 nm** (fibre standard G.652). À 1550 nm, elle vaut environ **17 ps/(nm·km)**. Si on utilise 1550 nm pour les longues distances, c'est parce que l'**atténuation** y est **minimale** (≈ 0,2 dB/km contre ≈ 0,35 dB/km à 1310 nm).

**3. Vrai.** Dans un APC (*Angled Physical Contact*, connecteur **vert**), la face est polie avec un **angle de 8°** : la lumière réfléchie repart **en biais** et sort du cœur, elle ne revient pas vers le laser. Réflectance ≈ **−70 dB** connecté, contre ≈ **−55 dB** pour un UPC (bleu). Débranché, l'UPC renvoie environ 4 % (−14 dB), l'APC presque rien. Important pour les lasers DFB et la vidéo analogique, sensibles aux réflexions.

**4. Faux.** Le splitter GPON est **passif** : un simple composant optique **sans alimentation**, qui divise la lumière en N parts égales. En **downstream**, **tous** les clients reçoivent **tout** le signal ; chaque ONT ne garde que ce qui lui est destiné (et les données sont chiffrées). En **upstream**, les ONT parlent chacun à leur tour (**TDMA**).

**5. Vrai.** Le DFB a un **réseau de Bragg** gravé dans la couche active qui ne garde **qu'un mode** : largeur spectrale ≈ **0,1 nm**, contre plusieurs nm pour un Fabry-Perot. Comme $$\Delta t = D \cdot L \cdot \Delta\lambda$$, la dispersion est des dizaines de fois plus faible : les impulsions restent séparées sur des dizaines de km. Le FP, moins cher, reste pour les courtes distances ou à 1310 nm.

**6. Faux.** $$-20\ \text{dB} \Rightarrow \frac{P_s}{P_e} = 10^{-20/10} = 10^{-2} = \frac{1}{100}$$. La puissance est divisée par **100**. Repères : 3 dB → ÷ 2, 10 dB → ÷ 10, 20 dB → ÷ 100, 30 dB → ÷ 1000.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Lecture d'une trace OTDR (10 pts)

&#x20;

Un OTDR est branché sur une liaison de fibre monomode. Il affiche la trace suivante :

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval3-otdr.png" alt="Trace OTDR avec trois événements"><figcaption><p>Trois événements marqués A, B et C. Indice de groupe de la fibre : n = 1,468.</p></figcaption></figure>

&#x20;

1. Déterminez l'**atténuation linéique** de la fibre. À quelle **longueur d'onde** la mesure a-t-elle probablement été faite ? (2 pts)
2. Identifiez la nature des événements **A**, **B** et **C** et estimez leur perte. (4 pts)
3. Quelle est la **longueur** de la liaison et sa **perte totale** ? (2 pts)
4. Combien de temps s'écoule entre l'envoi de l'impulsion et le retour de l'écho de **B** ? (1 pt)
5. Pourquoi la trace commence-t-elle par un grand pic, et pourquoi ne voit-on pas bien les premières centaines de mètres ? (1 pt)

&#x20;

<details>

<summary>Corrigé de l'exercice 2</summary>

**Principe** : l'OTDR envoie une impulsion et mesure la lumière **rétrodiffusée** (diffusion de Rayleigh) tout au long de la fibre. La **pente** donne l'atténuation ; une **marche** est une perte localisée ; un **pic** est une **réflexion** (saut d'indice : connecteur, fin de fibre).

**1. Atténuation.** On lit deux points sur une partie droite, loin des événements : ≈ −5,0 dB à 5 km et ≈ −6,0 dB à 10 km.

$$\Large \alpha = \frac{6{,}0 - 5{,}0}{10 - 5} = \frac{1\ \text{dB}}{5\ \text{km}} = 0{,}2\ \text{dB/km}$$

C'est la valeur typique à **1550 nm** (à 1310 nm, on aurait ≈ 0,35 dB/km).

**2. Les événements :**

| Événement | Position | Ce qu'on voit | Nature | Perte |
| --------- | -------- | ------------- | ------ | ----- |
| **A** | 12 km | une petite **marche**, **pas de pic** | **Soudure** par fusion (épissure) : pas de saut d'indice, donc pas de réflexion | ≈ 0,15 dB |
| **B** | 25 km | un **pic** puis une **marche** | **Connecteur** : la petite lame d'air renvoie de la lumière (réflexion de Fresnel) et l'alignement imparfait crée une perte | ≈ 0,5 dB |
| **C** | 40 km | un **grand pic**, puis seulement du **bruit** | **Fin de fibre** (connecteur ouvert ou coupure nette) : forte réflexion, puis plus rien ne revient | — |

**3. Longueur et perte totale.** La fibre fait **40 km**. Perte totale :

$$\Large A = 40 \times 0{,}2 + 0{,}15 + 0{,}5 = 8{,}65\ \text{dB}$$

Vérification sur la trace : de ≈ −4 dB au début à ≈ −12,65 dB juste avant C.

**4. Temps aller-retour pour B** (25 km) :

$$\Large t = \frac{2\,n\,d}{c_0} = \frac{2 \times 1{,}468 \times 25\,000}{3 \cdot 10^8} \approx 245\ \mu\text{s}$$

**5. Zone morte.** Le grand pic du début est la **réflexion du connecteur de face avant** de l'OTDR. Elle est si forte qu'elle **sature** le récepteur, qui met un moment à revenir à la normale : c'est la **zone morte**. De plus, une impulsion de 1 µs occupe $$\frac{c_0}{n} \times 1\ \mu\text{s} \approx 204\ \text{m}$$ de fibre : deux événements à moins de ≈ 100 m l'un de l'autre se confondent. Pour mieux voir le début, on prend une impulsion plus courte ou une **bobine amorce**.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · OSI et encapsulation (8 pts)

&#x20;

Répondez de manière succincte et précise.

&#x20;

1. Pour chaque couche OSI, indiquez **où et sous quelle forme** elle est implémentée dans un PC. (3 pts)
2. Que veut dire **point d'accès au service** (SAP) ? Donnez deux exemples concrets de SAP dans la pile TCP/IP. (2 pts)
3. Expliquez le principe d'**encapsulation** avec un schéma, et donnez deux **avantages** et deux **inconvénients** du modèle en couches. (3 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 3</summary>

**1. Implémentation dans un PC :**

| Couches | Où | Exemples |
| ------- | -- | -------- |
| 7, 6, 5 | **Logiciel applicatif** (programme de l'utilisateur, bibliothèques) | Navigateur (HTTP), client mail, TLS pour le chiffrement |
| 4, 3 | **Système d'exploitation** (pile TCP/IP du noyau) | TCP, UDP, IP, ICMP, table de routage |
| 2 | **Pilote + carte réseau** | Trame Ethernet, adresse MAC (dans la carte), calcul du FCS |
| 1 | **Carte réseau (matériel) + câble + connecteur** | Codage Manchester ou MLT-3, prise RJ45, transformateur |

**2. SAP** : c'est l'**interface** entre la couche N et la couche N+1, le point par lequel la couche N+1 **accède au service** de la couche N. Il est identifié par une **adresse** qui dit **à quel utilisateur** remettre les données. Exemples :

* le **numéro de port** TCP ou UDP (80 = HTTP, 443 = HTTPS) : SAP entre le transport et l'application ;
* le champ **Protocole** de l'en-tête IP (6 = TCP, 17 = UDP, 1 = ICMP) : SAP entre IP et le transport ;
* l'**EtherType** de la trame Ethernet (0x0800 = IPv4, 0x0806 = ARP) : SAP entre la liaison et le réseau.

**3. Encapsulation.** En descendant, chaque couche **ajoute son en-tête** (et parfois une queue, comme le FCS) devant les données reçues de la couche du dessus. En réception, chaque couche **lit et retire** son en-tête, puis passe le reste à la couche du dessus.

<figure><img src="../../.gitbook/assets/tinf-encapsulation.png" alt="Encapsulation HTTP dans TCP dans IP dans Ethernet"><figcaption><p>Les poupées russes : chaque couche emballe le paquet de la couche du dessus.</p></figcaption></figure>

| <mark style="color:green;">Avantages</mark> | <mark style="color:orange;">Inconvénients</mark> |
| ------------------------------------------- | ------------------------------------------------ |
| Chaque couche ne connaît que **son** travail : on peut **changer** une couche (Wi-Fi au lieu d'Ethernet) sans toucher aux autres | Chaque en-tête **ajoute des octets** : moins de place pour les données utiles (overhead) |
| **Normes** par couche : des fabricants différents peuvent travailler ensemble | Plus de **traitements** à chaque couche : un peu de **latence** |
| Plus facile à **comprendre**, développer et dépanner couche par couche | Certaines fonctions sont **répétées** (contrôle d'erreur en couche 2 et en couche 4) |

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Liaison optique (8 pts)

&#x20;

Le spectre d'un laser mesuré à l'analyseur de spectre optique (OSA) est le suivant :

&#x20;

<figure><img src="../../.gitbook/assets/tinf-eval3-spectre.png" alt="Spectre d'un laser à plusieurs raies"><figcaption><p>Graduation fine : 0,2 nm.</p></figcaption></figure>

&#x20;

1. De quel **type de laser** s'agit-il ? Mesurez l'**espacement** entre deux raies. (2 pts)
2. Calculez la **longueur de la cavité** sachant que l'indice du semi-conducteur vaut n = 3,5. (2 pts)
3. Ce laser émet sur une fibre de **40 km** avec D = 17 ps/(nm·km). On prend une largeur spectrale Δλ = 5 nm. Calculez l'**élargissement** des impulsions. Peut-on transmettre à **1 Gbit/s** ? (2 pts)
4. Un réseau **GPON** a ces caractéristiques : émetteur OLT **+3 dBm**, fibre de **20 km** à **0,25 dB/km**, splitter **1:32** avec **2 dB** de pertes en excès, **4 connecteurs** de **0,5 dB**, sensibilité de l'ONT **−27 dBm**. Calculez la puissance reçue et la **marge**. (2 pts)

&#x20;

<details>

<summary>Corrigé de l'exercice 4</summary>

**1. Laser Fabry-Perot** : on voit **plusieurs raies** (modes longitudinaux) régulièrement espacées sous une enveloppe. Un DFB n'aurait qu'une seule raie. Pour mesurer l'espacement avec précision, on compte **plusieurs intervalles** : de 1546,0 nm à 1554,0 nm, il y a 10 intervalles.

$$\Large \Delta\lambda = \frac{1554{,}0 - 1546{,}0}{10} = 0{,}8\ \text{nm}$$

**2. Longueur de cavité :**

$$\Large L = \frac{\lambda^2}{2\,n\,\Delta\lambda} = \frac{(1550 \cdot 10^{-9})^2}{2 \times 3{,}5 \times 0{,}8 \cdot 10^{-9}} \approx 429\ \mu\text{m} \approx 0{,}43\ \text{mm}$$

Ordre de grandeur réaliste pour une puce laser.

**3. Dispersion :**

$$\Large \Delta t = 17 \times 40 \times 5 = 3400\ \text{ps} = 3{,}4\ \text{ns}$$

À 1 Gbit/s, un bit dure **1 ns**. L'impulsion s'étale sur plus de **3 bits** : les bits se mélangent (interférence entre symboles). **Non**, ce n'est pas possible. Le débit reste limité à environ $$\frac{1}{3{,}4\ \text{ns}} \approx 300\ \text{Mbit/s}$$. Solutions : un laser **DFB** (Δλ ≈ 0,1 nm → Δt ≈ 68 ps) ou travailler à **1310 nm** (dispersion presque nulle).

**4. Bilan GPON :**

| Élément | Perte |
| ------- | ----- |
| Splitter 1:32 : $$10\log_{10}(32) + 2 = 15{,}05 + 2$$ | 17,05 dB |
| Fibre : 20 × 0,25 | 5 dB |
| Connecteurs : 4 × 0,5 | 2 dB |
| **Total** | **24,05 dB** |

$$\Large P_{\text{reçue}} = 3 - 24{,}05 = -21{,}05\ \text{dBm} \approx 7{,}9\ \mu\text{W}$$

$$\Large \text{Marge} = -21{,}05 - (-27) \approx 6\ \text{dB}$$

La liaison fonctionne, avec une marge confortable (on vise en général au moins 3 dB pour le vieillissement et les réparations).

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Modulation (5 pts)

&#x20;

1. Un modem utilise une modulation **QAM-16** à **2400 bauds**. Combien de bits porte chaque symbole, et quel est le débit binaire ? (2 pts)
2. Expliquez pourquoi la **radiodiffusion** a besoin des techniques de modulation. Donnez deux raisons. (2 pts)
3. En **QAM-4**, quelle(s) grandeur(s) de la porteuse varie(nt) ? (1 pt)

&#x20;

<details>

<summary>Corrigé de l'exercice 5</summary>

**1. QAM-16** : 16 états possibles, donc $$\log_2 16 = 4$$ bits par symbole.

$$\Large D = M \cdot \log_2(m) = 2400 \times 4 = 9600\ \text{bit/s}$$

**2. Deux raisons :**

* **Taille de l'antenne.** Une antenne efficace mesure environ **λ/4**. Pour un signal audio de 3 kHz envoyé tel quel, $$\lambda = \frac{c}{f} = \frac{3 \cdot 10^8}{3000} = 100\ \text{km}$$ : il faudrait une antenne de 25 km. En modulant une **porteuse** haute fréquence (100 MHz en FM → λ = 3 m), l'antenne fait quelques dizaines de cm.
* **Partage du spectre.** Toutes les stations émettent dans le même air. Chacune reçoit sa **propre fréquence porteuse** (multiplexage en fréquence) : le récepteur choisit sa station en se calant sur sa porteuse. Sans modulation, tous les signaux seraient dans la même bande et se mélangeraient.

**3. Seulement la phase.** Les 4 points de la constellation sont à la **même distance** du centre (même amplitude), décalés de 90° : QAM-4 est identique à la **QPSK**. Dès QAM-16, l'amplitude **et** la phase varient.

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Barème

&#x20;

| Exercice | Points | Mon score |
| -------- | :----: | :-------: |
| 1. Vrai ou faux | 24 | |
| 2. Trace OTDR | 10 | |
| 3. OSI et encapsulation | 8 | |
| 4. Liaison optique | 8 | |
| 5. Modulation | 5 | |
| **Total** | **55** | |

&#x20;

<mark style="color:green;">**→ Retour :**</mark> [Évaluations](evaluations.md)
