---
description: Les questions P1 à P18 du TP03 (Transmission et communication optiques) avec les explications, les calculs et les valeurs attendues.
icon: graduation-cap
cover: https://placehold.co/1600x500/0f172a/a78bfa?text=TP03+%C2%B7+Corrig%C3%A9
coverY: 0
---

# 7. TP03 corrigé

<mark style="color:blue;">**Théorie, microscope, spectre et OTDR, question par question.**</mark>

&#x20;

{% hint style="info" %}
**Mode d'emploi** — les valeurs mesurées (puissances, distances) dépendent de l'installation du labo. Les réponses donnent la **méthode** et les **ordres de grandeur** attendus.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Partie théorique

&#x20;

<details>

<summary>P1. Que sont la dispersion chromatique, la dispersion modale et l'atténuation ?</summary>

&#x20;

* **Dispersion chromatique** : la vitesse de la lumière dans le verre dépend de sa **longueur d'onde**. Une impulsion qui contient plusieurs couleurs (Δλ du laser) s'**étale** : $$\Delta t = D\cdot L\cdot\Delta\lambda$$.
* **Dispersion modale** : dans une fibre **multimode**, la lumière suit plusieurs **chemins** de longueurs différentes ; les modes arrivent décalés, l'impulsion s'étale.
* **Atténuation** : **perte de puissance** le long de la fibre (diffusion de Rayleigh, absorption, courbures, connecteurs), en **dB/km**.

Voir [Atténuation et dispersion](01-attenuation-dispersion.md).

&#x20;

</details>

<details>

<summary>P2. Quels sont leurs impacts négatifs ?</summary>

&#x20;

* Atténuation : le signal arrive **faible**, le **rapport signal / bruit** baisse, le récepteur fait des erreurs ; elle limite la **portée** (il faut des amplificateurs ou des répéteurs).
* Dispersions : les impulsions s'**élargissent** et se **chevauchent** (**interférence entre symboles**) ; un 0 entre deux 1 peut être lu comme un 1. Elles limitent le **débit** pour une distance donnée.

&#x20;

</details>

<details>

<summary>P3. Pourquoi les longues distances et les hauts débits sont-ils les plus impactés ?</summary>

&#x20;

Atténuation et dispersion **augmentent avec la longueur** L. Et à haut débit, chaque bit dure **moins longtemps** : un même étalement Δt (par ex. 1 ns) est négligeable pour un bit de 100 ns (10 Mbit/s) mais recouvre **10 bits** à 10 Gbit/s (bit de 0,1 ns). Il faut $$\Delta t \ll T_{\text{bit}}$$ : la forme rectangulaire des bits est détruite d'autant plus vite qu'ils sont courts.

&#x20;

</details>

<details>

<summary>P4. Que sont les connecteurs SC, LC, ST et E2000 ?</summary>

&#x20;

* **SC** : connecteur carré à **clip** push-pull, férule 2,5 mm, très répandu (FTTH).
* **LC** : version **compacte** (férule 1,25 mm) à languette, haute densité, modules SFP.
* **ST** : connecteur rond à **baïonnette**, ancien, multimode.
* **E2000** : clip avec **clapet** de protection automatique contre la poussière et le laser, très utilisé en Suisse.

Voir les photos et le tableau de [Connecteurs et polissage](03-connecteurs-polissage.md).

&#x20;

</details>

<details>

<summary>P5. Polissages UPC et APC : couleurs, avantages, inconvénients</summary>

&#x20;

* **UPC** (Ultra Physical Contact), **bleu** : face droite très finement polie ; réflexion ≈ −55 dB **connecté**, mais ≈ 4 % (−14 dB) **débranché**. Moins cher, perte d'insertion faible ; sensible aux retours de lumière.
* **APC** (Angled PC), **vert** : face inclinée de **8°** ; la réflexion sort du cœur : ≈ −70 dB, faible même débranché. Idéal pour FTTH / GPON / vidéo ; un peu plus cher, détrompeur obligatoire.
* Ne **jamais** mélanger les deux.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Microscope et nettoyage

&#x20;

<details>

<summary>P6. Quel type de fibre (monomode / multimode) ? Indice : la couleur de la gaine</summary>

&#x20;

Gaine **jaune** → fibre **monomode** (orange ou aqua serait multimode). Au microscope, on voit aussi le **cœur très petit** (≈ 9 µm) au centre de la gaine de 125 µm. Connecteur vert → **APC**, il faut l'embout **vert** du microscope.

&#x20;

</details>

<details>

<summary>P7, P8, P9. Tester, salir au doigt, nettoyer et retester</summary>

&#x20;

* **P7** : le test FiberCheck d'un connecteur neuf ou propre donne **PASS** : zones cœur et gaine sans défaut.
* **P8** : après un passage du doigt, on voit des **traces de gras** et des poussières sur la face : le test donne **FAIL** (défauts dans la zone du cœur). Ces dépôts atténuent et réfléchissent la lumière, et peuvent **brûler** sous un laser puissant.
* **P9** : après le **stylo de nettoyage**, la face redevient propre : **PASS**. Documenter les trois images (avant, sali, nettoyé) et les résultats du logiciel.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Fenêtres et connexions

&#x20;

<details>

<summary>P10. Les trois fenêtres optiques et leur usage</summary>

&#x20;

| Fenêtre | λ | Pourquoi | Usage |
| ------- | - | -------- | ----- |
| I | 850 nm | Creux local d'atténuation (≈ 2,5 dB/km), composants bon marché | Multimode, LAN, courtes distances |
| II | 1310 nm | **Dispersion chromatique nulle**, atténuation ≈ 0,35 dB/km | Distances moyennes, métro, upstream FTTH / GPON |
| III | 1550 nm (bandes C et L) | **Atténuation minimale** ≈ 0,2 dB/km, amplificateurs EDFA | Longues distances, backbone, WDM, downstream |

Voir [Fibres et fenêtres](02-fibres-et-fenetres.md).

&#x20;

</details>

<details>

<summary>P11. Différences entre fibres singlemode et multimode</summary>

&#x20;

* **Structure** : multimode = cœur **50 ou 62,5 µm** ; monomode = cœur **≈ 9 µm** ; gaine 125 µm dans les deux cas.
* **Propagation** : en multimode, **plusieurs modes** (rayons à différents angles, réflexions en zigzag) → **dispersion modale**, portée de quelques centaines de m à quelques km ; en monomode, **un seul mode** dans l'axe → pas de dispersion modale, dizaines à milliers de km.

&#x20;

</details>

<details>

<summary>P12. Topologies et technologies FTTH p2p et GPON</summary>

&#x20;

* **FTTH p2p** : une **fibre dédiée** du central (OLT) à chaque maison (ONT). Débit non partagé, beaucoup de fibres et de ports.
* **GPON** : une fibre du central jusqu'à un **splitter passif** 1:N (32, 64) qui dessert N maisons. Downstream en **diffusion** (1490 nm), upstream en **TDMA** (1310 nm). Moins de fibres, débit partagé, pertes du splitter.

Schéma : voir [FTTH et GPON](05-ftth-gpon.md).

&#x20;

</details>

<details>

<summary>P13. Lasers DFB vs Fabry-Perot</summary>

&#x20;

* **Fabry-Perot** : cavité entre deux miroirs ; plusieurs **modes longitudinaux** dans la courbe de gain → spectre en **peigne** de raies (largeur de quelques nm). Bon marché, sensible à la dispersion chromatique.
* **DFB** : réseau de Bragg gravé le long de la couche active → **une seule** raie très fine (< 0,1 nm), SMSR > 30 dB. Cher, pour longue distance et haut débit.

Voir [Les lasers](04-lasers.md).

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Analyseur de spectre

&#x20;

<details>

<summary>P14 a-b. FTTH p2p : quelles fenêtres ? La source downstream à 1500 nm est-elle monomode ?</summary>

&#x20;

a) Deux pics : vers **1310 nm** (fenêtre **II**) et vers **1490-1550 nm** (fenêtre **III**). Le FTTH p2p utilise donc **deux fenêtres** sur la même fibre, une par sens.

b) La source downstream montre **une seule raie fine** : elle est **monomode**.

&#x20;

</details>

<details>

<summary>P14 c. Prouver que la source à 1500 nm est le downstream</summary>

&#x20;

On ajoute l'**atténuateur** à la sortie de la prise FTTH (côté OLT), avant le splitter de mesure. Nouvelle capture : le pic à **≈ 1500 nm baisse** (de la valeur de l'atténuateur), le pic à **1310 nm reste au même niveau**. La lumière à 1500 nm vient donc **du central** : c'est le downstream.

&#x20;

</details>

<details>

<summary>P14 d-e. La source upstream à 1300 nm est-elle monomode ? Lequel est FP, lequel est DFB ?</summary>

&#x20;

d) Le pic à 1310 nm est un **peigne** de raies régulièrement espacées : source **multimode**.

e) Upstream 1310 nm (ONT) = **Fabry-Perot** ; downstream 1500 nm (OLT) = **DFB**.

&#x20;

</details>

<details>

<summary>P14 f. Longueur de la cavité du laser Fabry-Perot</summary>

&#x20;

On mesure l'intervalle **Δλ** entre deux raies voisines (marqueurs), puis :

$$\Large L = \frac{\lambda^2}{2\,n\,\Delta\lambda}$$

Exemple avec λ = 1310 nm, Δλ = 1 nm, n ≈ 3,5 :

$$\Large L = \frac{(1{,}31\cdot 10^{-6})^2}{2 \times 3{,}5 \times 10^{-9}} \approx 245\ \mu\text{m}$$

Remplace Δλ par **ta** valeur mesurée. Si on ne connaît pas n, on donne la **longueur optique** nL = λ² / (2Δλ) ≈ 0,86 mm.

&#x20;

</details>

<details>

<summary>P14 g-h. Puissance du laser à 1500 nm en dBm et en W ; son SNR</summary>

&#x20;

g) Lire le sommet du pic, par exemple **−5 dBm** (attention, c'est après le splitter de mesure) :

$$\Large P = 1\ \text{mW}\cdot 10^{P_{\text{dBm}}/10} = 10^{-0{,}5}\ \text{mW} \approx 0{,}32\ \text{mW} = 3{,}2\cdot 10^{-4}\ \text{W}$$

h) SNR = sommet du pic − plancher de bruit. Exemple : −5 dBm − (−50 dBm) = **45 dB**. L'appareil en mode **WDM / OSNR** l'affiche directement.

&#x20;

</details>

<details>

<summary>P15 a. GPON : le laser upstream a-t-il le même spectre qu'en FTTH ?</summary>

&#x20;

On retrouve un upstream vers **1310 nm** et un downstream vers **1490 nm**. Si l'upstream GPON montre aussi un peigne, c'est un **Fabry-Perot** (multimode) comme en FTTH ; s'il montre une seule raie, l'ONT GPON utilise un **DFB**. Conclure d'après **ta** capture et comparer les deux mesures.

&#x20;

</details>

<details>

<summary>P15 b. Quel laser est le plus cher, ONT ou OLT ? Pourquoi ?</summary>

&#x20;

Celui de l'**OLT** (central) : DFB puissant et stable. Un OLT dessert **beaucoup** de clients, son coût est **partagé** ; les ONT sont produits par millions, leur laser doit être bon marché. Et à 1310 nm (upstream) la dispersion est nulle, un FP suffit.

&#x20;

</details>

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · OTDR

&#x20;

<details>

<summary>P16. Mesure sur 50 km à 1310 et 1550 nm : comparer avec les valeurs de référence</summary>

&#x20;

Valeurs typiques (fibre monomode standard G.652) : **≈ 0,33 dB/km à 1310 nm** et **≈ 0,20 dB/km à 1550 nm**. Sur 50 km : ≈ 16,5 dB et ≈ 10 dB. On lit la pente (ou la perte totale) sur la trace, on compare : si les valeurs mesurées sont **proches ou inférieures**, la fibre est de **bonne qualité** ; nettement plus élevées → courbures, soudures ou connecteurs de mauvaise qualité. La longueur mesurée doit être ≈ **50 km**.

&#x20;

</details>

<details>

<summary>P17. Connecteur UPC en bout de bobine : différence et réflectance en %</summary>

&#x20;

Avec l'APC en bout, la fin de fibre ne donne presque **pas de pic**, la trace plonge dans le bruit. Avec l'**UPC**, un **pic de réflexion** net apparaît à **≈ 50 km**. La réflectance indiquée (≈ **−14 dB**) correspond à la réflexion de Fresnel verre → air sur la face droite :

$$\Large R = 10^{-14/10} \approx 0{,}04 = 4\ \%$$

&#x20;

</details>

<details>

<summary>P18 a. Mesure en boucle : combien de pics ?</summary>

&#x20;

Après avoir effacé les faux événements (bruit, échos fantômes), on compte un **pic par tour** de bobine. Le nombre dépend des pertes : chaque tour coûte ≈ 10 dB (bobine à 1550 nm) **plus** ≈ 3 dB (passage dans le splitter 50/50). On voit des pics tant que le signal reste au-dessus du bruit :

$$\Large n_{\text{pics}} \approx \frac{\text{dynamique de l'OTDR [dB]}}{\text{perte par tour [dB]}}$$

Note **ton** nombre et vérifie qu'il est cohérent avec ce calcul.

&#x20;

</details>

<details>

<summary>P18 b (bonus). Pourquoi la rétrodiffusion augmente bizarrement après 25 km ?</summary>

&#x20;

25 km **affichés** = 50 km **réels** = exactement **un tour** de bobine. Avant 25 km, l'OTDR ne reçoit que la rétrodiffusion de l'impulsion pendant son premier passage. Après, la lumière qui a fait **un tour** et revient par le splitter contribue **en plus** (sa propre rétrodiffusion et sa réflexion sur l'UPC se superposent à celle du premier passage). Plusieurs contributions s'additionnent au même instant : le niveau **remonte**.

&#x20;

</details>

<details>

<summary>P18 c. À quelle distance correspond le dernier pic ?</summary>

&#x20;

Lire la position du **dernier** pic, puis la **multiplier par 2**. Exemple : dernier pic affiché à 100 km → **200 km** parcourus réellement (4 tours de 50 km).

$$\Large d_{\text{réelle}} = 2 \times d_{\text{affichée}}$$

&#x20;

</details>

<details>

<summary>P18 d. À 1310 nm, le signal va-t-il aussi loin qu'à 1550 nm ?</summary>

&#x20;

**Non.** À 1310 nm l'atténuation est plus forte (≈ 0,35 contre 0,2 dB/km) : chaque tour coûte ≈ 17,5 dB au lieu de 10 dB. Le signal tombe plus vite sous le plancher de bruit : on voit **moins de pics**, la distance maximale est plus courte. C'est la raison pour laquelle la longue distance se fait à **1550 nm**.

&#x20;

</details>

&#x20;

***

&#x20;

<mark style="color:green;">**→ Chapitre suivant :**</mark> [Transmission et codage](../transmission-et-codage/transmission-et-codage.md)
