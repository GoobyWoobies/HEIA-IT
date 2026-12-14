---
description: Chapitre 3 — définir la communication, distinguer informer et communiquer, et le schéma de la communication de Shannon et Wiener (émetteur, codage, canal, décodage, récepteur, feedback, bruit, filtres).
icon: diagram-project
cover: https://placehold.co/1600x500/0f172a/3b82f6?text=3+%C2%B7+Communiquer+et+sch%C3%A9ma
coverY: 0
---

# 3. Communiquer : définition et schéma

<mark style="color:blue;">**Ce qui compte, ce n'est pas ce que tu dis : c'est ce que l'autre comprend.**</mark>

&#x20;

{% hint style="info" %}
**En bref**

* **Communiquer**, c'est **établir une relation** entre des personnes au moyen d'échanges de messages **verbaux et/ou non verbaux**.
* **Informer** = processus **linéaire** (de moi vers les autres). **Communiquer** = processus **dialectique** (dans les deux sens, avec un retour).
* Le **schéma de la communication** (inspiré de **Shannon et Wiener**) : un **émetteur** **code** un **message**, l'envoie par un **canal** ; le **récepteur** le **décode** et renvoie un **feedback**. Le tout est perturbé par du **bruit** et des **filtres**, dans un **contexte**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">01</mark> · Communiquer, c'est mettre en relation

&#x20;

{% hint style="success" %}
**Définition à connaître par cœur**

**Communiquer**, c'est **établir une relation entre des personnes au moyen d'échanges de messages verbaux et/ou non verbaux**.
{% endhint %}

&#x20;

Le mot important est **relation**. On ne communique pas « à » quelqu'un, on communique **avec** quelqu'un.

&#x20;

***

&#x20;

## <mark style="color:purple;">02</mark> · Informer ou communiquer ?

&#x20;

Les deux mots sont souvent confondus, mais ils sont différents.

&#x20;

```mermaid
flowchart LR
    subgraph INF["Logique d'information : processus LINÉAIRE"]
        direction LR
        V1(["Vous"]) --> A1(["Les autres"])
    end
    subgraph COM["Logique de communication : processus DIALECTIQUE"]
        direction LR
        V2(["Vous"]) <--> A2(["Les autres"])
    end

    style INF fill:#f1f5f9,stroke:#64748b,color:#0f172a
    style COM fill:#dcfce7,stroke:#22c55e,color:#14532d
```

&#x20;

|                  | **Informer**                                              | **Communiquer**                                                   |
| ---------------- | --------------------------------------------------------- | ----------------------------------------------------------------- |
| **Objectif**     | **transmettre** des faits, des données, des connaissances | **établir un échange**, créer du **lien**, partager idées et émotions |
| **Sens**         | **unidirectionnel** (émetteur → récepteur)                | **bidirectionnel** (dialogue, interaction, **feedback**)          |
| **Contenu**      | **neutre, objectif**, précis, vérifiable, factuel         | peut contenir des **opinions**, des **émotions**, des interprétations |
| **Exemples**     | rapports, notices techniques, articles d'actualité        | discussions, réunions, débats                                     |
| **Phrase type**  | « Le train pour Paris part à 18 h 30, voie 5. »           | « Qu'en penses-tu ? J'aimerais connaître ton avis. »              |

&#x20;

{% hint style="info" %}
**Pour un ingénieur, il faut les deux.**

* **Informer** est une compétence **technique** : spécifications, rapports, documentation. *« La limite maximale du prototype est de 200 kg. »*
* **Communiquer** est une compétence **relationnelle** : adapter son discours aux non-techniciens, écoute active, reformulation, gestion des objections. *« Je comprends vos craintes sur le coût. Voici comment optimiser le budget sans perdre en qualité. »*
{% endhint %}

&#x20;

### Pour passer de l'information à la communication, il faut :

&#x20;

1. **Adapter** son message au **public cible**.
2. **Contextualiser** et **donner du sens**.
3. S'assurer de la **clarté** et de la **compréhension**.
4. **Encourager l'interaction** et le dialogue.
5. **Écouter activement**.
6. Utiliser des **formats engageants** : vidéo, diaporama, objets physiques, infographie…

&#x20;

***

&#x20;

## <mark style="color:purple;">03</mark> · Le schéma de la communication

&#x20;

Les « pères » du schéma sont deux mathématiciens américains :

* **Claude Shannon** (1916-2001), père de la théorie de l'information ;
* **Norbert Wiener** (1894-1964), père de la cybernétique (c'est lui qui apporte l'idée de **feedback**, la boucle de retour).

&#x20;

Le schéma vu en cours est **inspiré** de leur modèle, puis **complété** (filtres, contexte) :

&#x20;

```mermaid
flowchart LR
    E["MOI<br/>Émetteur"] -->|"codage<br/>(mise en forme)"| M(["MESSAGE<br/>via un CANAL"])
    M -->|"décodage<br/>(interprétation)"| R["VOTRE PUBLIC<br/>Récepteur"]
    R -.->|"FEEDBACK"| E
    B{{"BRUIT<br/>les perturbateurs"}} -.-> M
    FE["filtres"] -.- E
    FR["filtres"] -.- R

    style E fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    style M fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style R fill:#dcfce7,stroke:#22c55e,color:#14532d
    style B fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style FE fill:#fef3c7,stroke:#f59e0b,color:#78350f
    style FR fill:#fef3c7,stroke:#f59e0b,color:#78350f
```

&#x20;

Le tout se passe **dans un contexte** : le **contexte de l'échange** (lieu, moment, relation entre les personnes, enjeu).

&#x20;

### Les éléments, un par un

&#x20;

| Élément         | Définition simple                                                                                   | Exemple (un prof qui donne un cours)              |
| --------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **Émetteur**    | celui qui **envoie** le message                                                                     | le prof                                           |
| **Codage**      | la **mise en forme** du message : mots, images, ton, gestes                                         | il choisit des mots simples, un schéma            |
| **Message**     | le **contenu** à transmettre                                                                        | « le schéma de la communication »                 |
| **Canal**       | le **moyen** par lequel le message passe                                                            | la voix, le diaporama                             |
| **Décodage**    | l'**interprétation** du message par le récepteur                                                    | les étudiants essaient de comprendre              |
| **Récepteur**   | celui qui **reçoit** le message : le **public**                                                     | les étudiants                                     |
| **Feedback**    | le **retour** du récepteur vers l'émetteur : il montre ce qui a été compris                         | une question, un regard perdu, un hochement de tête |
| **Bruit**       | tout ce qui **perturbe** la transmission                                                            | travaux dans la rue, téléphone qui vibre, fatigue |
| **Filtres**     | ce qui **déforme** le message chez l'émetteur et le récepteur : valeurs, culture, vécu, émotions    | un étudiant qui pense « je suis nul en com »      |
| **Contexte**    | la **situation** dans laquelle l'échange a lieu                                                     | un cours du vendredi à 17 h                       |

&#x20;

{% hint style="info" %}
**Les 3 rôles de l'émetteur** (notes de cours) :

1. il est l'**initiateur** de la communication ;
2. il **choisit la mise en forme** (le codage) ;
3. il **crédibilise** le message (par son statut, son attitude, sa compétence).
{% endhint %}

&#x20;

{% hint style="warning" %}
**Le feedback fait toute la différence** — sans feedback, on est dans une logique d'**information** (linéaire). Avec feedback, on entre dans une logique de **communication** (dialectique) : l'émetteur peut **vérifier** et **ajuster** son message.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">04</mark> · Les filtres : 9 occasions de mal se comprendre

&#x20;

Entre ce qu'on pense et ce que l'autre comprend, il y a beaucoup d'étapes. À chaque étape, une partie du message peut se perdre ou se déformer :

&#x20;

```mermaid
flowchart TB
    subgraph EM["Côté émetteur"]
        direction TB
        A1["1 · Ce que je pense"] --> A2["2 · Ce que je veux dire"]
        A2 --> A3["3 · Ce que je crois dire"]
        A3 --> A4["4 · Ce que je dis"]
    end
    subgraph RE["Côté récepteur"]
        direction TB
        B1["5 · Ce que vous avez envie d'entendre"] --> B2["6 · Ce que vous croyez entendre"]
        B2 --> B3["7 · Ce que vous entendez"]
        B3 --> B4["8 · Ce que vous avez envie de comprendre"]
        B4 --> B5["9 · Ce que vous comprenez"]
    end
    A4 --> B1

    style EM fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a
    style RE fill:#f0fdf4,stroke:#22c55e,color:#14532d
```

&#x20;

> « Il y a neuf possibilités qu'on ait des difficultés à communiquer… mais essayons quand même. »

&#x20;

Une version plus courte (vue avec le public cible) va jusqu'à l'action :

&#x20;

**Ce que l'on veut dire** → **ce que l'on dit** → **ce que l'on entend** → **ce que l'on comprend** → **ce que l'on retient** → **ce que l'on utilise**.

&#x20;

{% hint style="danger" %}
**La règle d'or du chapitre**

**La communication, c'est ce que le récepteur comprend et retient de ce que lui transmet l'émetteur.**

Donc : **il faut adapter son message au récepteur.** Si l'autre n'a pas compris, ce n'est pas « sa faute » : c'est à l'émetteur d'ajuster.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">05</mark> · Exemple : la communication de Renault

&#x20;

Une entreprise est un émetteur **multiple** : elle communique à travers **ses produits**, **sa marque** et **ses dirigeants**.

&#x20;

| Source : Renault | **Le produit**                         | **La marque**                              | **Les hommes**                                 |
| ---------------- | -------------------------------------- | ------------------------------------------ | ---------------------------------------------- |
| **Messages**     | beau, original, confortable            | « Renault, créateur d'automobiles »        | déclarations du président, résultats financiers |
| **Canaux**       | la rue (on voit les voitures rouler)   | TV, presse, affichage…                     | mass media, conférences, entretiens…           |
| **Récepteurs**   | les audiences des canaux utilisés      | les audiences des canaux utilisés          | les audiences des canaux utilisés              |

&#x20;

{% hint style="success" %}
**À retenir** — même une **voiture garée dans la rue** est un message. Encore une fois : **on ne peut pas ne pas communiquer**.
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">06</mark> · Exercice type : analyser une publicité avec le schéma

&#x20;

En cours, on a analysé une publicité de presse : le **visage souriant d'une jeune fille** en habits traditionnels, avec le titre « *Nous refusons l'idée qu'il y ait encore des personnes dans le monde qui ne bénéficient pas de nos découvertes* » et, en bas, « *L'offre de Sanofi-Synthélabo aux actionnaires d'Aventis — POUR RAISON DE SANTÉ* ».

&#x20;

<details>

<summary>Corrigé proposé : les éléments du schéma</summary>

&#x20;

| Élément                      | Dans la publicité                                                                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Émetteur**                 | **Sanofi-Synthélabo** (entreprise pharmaceutique)                                                                                       |
| **Message (l'idée)**         | « Acceptez notre offre : ensemble, nous apporterons nos médicaments à tout le monde. » Le rachat est présenté comme une mission humaine, pas financière. |
| **Récepteur**                | les **actionnaires d'Aventis** (cible principale), et plus largement les investisseurs et le grand public                               |
| **Codage (signaux envoyés)** | photo d'un **visage souriant** (émotion, espoir), regard face caméra, couleur **bleue** (santé, confiance), titre engagé, slogan à double sens « pour raison de santé », numéro vert |
| **Canal et outil**           | canal : **presse écrite** (média de masse) ; outil : **publicité imprimée** (annonce pleine page)                                       |
| **Décodage**                 | le lecteur comprend : « cette entreprise est humaniste et fiable, son offre est une bonne chose » → il est incité à accepter l'offre    |

&#x20;

</details>

&#x20;

{% hint style="info" %}
**Méthode pour toute publicité** — pose-toi dans l'ordre : **qui** parle ? **à qui** ? **pour dire quoi** ? **avec quels signaux** (image, couleur, mots, ton) ? **par quel canal et quel outil** ? **comment le lecteur va-t-il l'interpréter** ?
{% endhint %}

&#x20;

***

&#x20;

## <mark style="color:purple;">07</mark> · Exercices

&#x20;

<details>

<summary>1. Donne la définition de « communiquer ».</summary>

&#x20;

Établir une **relation** entre des personnes au moyen d'**échanges de messages verbaux et/ou non verbaux**.

&#x20;

</details>

<details>

<summary>2. Quelle est la différence entre informer et communiquer ?</summary>

&#x20;

**Informer** = transmettre des faits de manière **neutre** et **unidirectionnelle** (processus **linéaire**). **Communiquer** = établir un **échange bidirectionnel**, avec **feedback**, qui crée du lien (processus **dialectique**).

&#x20;

</details>

<details>

<summary>3. Cite 4 conditions pour passer de l'information à la communication.</summary>

&#x20;

Au choix parmi les 6 : adapter son message au public cible ; contextualiser et donner du sens ; s'assurer de la clarté et de la compréhension ; encourager l'interaction et le dialogue ; écouter activement ; utiliser des formats engageants.

&#x20;

</details>

<details>

<summary>4. Qui sont les « pères » du schéma de la communication ?</summary>

&#x20;

**Claude Shannon** et **Norbert Wiener**.

&#x20;

</details>

<details>

<summary>5. Dessine le schéma de la communication et nomme tous ses éléments.</summary>

&#x20;

Émetteur → **codage** → **message** (via un **canal**) → **décodage** → récepteur, avec une flèche de **feedback** du récepteur vers l'émetteur. Le **bruit** perturbe le message ; des **filtres** agissent chez l'émetteur et le récepteur ; le tout dans le **contexte de l'échange**.

&#x20;

</details>

<details>

<summary>6. Qu'est-ce que le bruit ? Donne 2 exemples.</summary>

&#x20;

Tout ce qui **perturbe** la transmission du message. Exemples : bruit de travaux, téléphone qui sonne, mauvaise connexion en visio, fatigue, chaleur dans la salle.

&#x20;

</details>

<details>

<summary>7. Quelle est la chose la plus importante dans la communication ?</summary>

&#x20;

**Ce que le récepteur comprend** (et retient). Il faut donc **adapter son message au récepteur**.

&#x20;

</details>

<details>

<summary>8. Pourquoi y a-t-il « neuf possibilités » de mal se comprendre ?</summary>

&#x20;

Parce que le message passe par 9 étapes : ce que je pense, ce que je veux dire, ce que je crois dire, ce que je dis, ce que vous avez envie d'entendre, ce que vous croyez entendre, ce que vous entendez, ce que vous avez envie de comprendre, ce que vous comprenez. À chaque étape, le message peut être déformé.

&#x20;

</details>

&#x20;

{% hint style="info" %}
**Page suivante** → [4. Canaux et outils de communication](04-canaux-et-outils.md)
{% endhint %}
