---
icon: shapes
---

# Algèbre linéaire 1

Ce cours reconstruit, chapitre par chapitre, <mark style="color:blue;">toute la matière évaluée</mark> dans les tests et travaux écrits d'Algèbre linéaire 1 (ISC, HEIA-FR) : les tests courts de 15 minutes « sans calculatrice, ni résumé, ni livres », et les TE F-1 / F-2 de 90 minutes.

## Plan du cours

| #   | Chapitre                                                                                   | Évalué dans                                                        |
| --- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| 1   | [Angles, triangles et mouvements circulaires](trigonometrie/01-angles-et-triangles.md)                   | Test 1 Pb 1, TE F-1 « Triangle & Co », « Vous avez dit crétins ? » |
| 1 bis | [Triangles et angles en situation](trigonometrie/01b-triangles-en-situation.md)                        | Séries 1 et 2 : triangulation, ombres, caps, visées, cordes        |
| 2   | [Le cercle trigonométrique](trigonometrie/02-cercle-trigonometrique.md)                                  | Test 1 Pb 1, TE F-1 « Comparaison d'angles »                       |
| 3   | [Fonctions trigonométriques réciproques](trigonometrie/03-fonctions-trigonometriques-reciproques.md)     | Test 1 Pb 2                                                        |
| 4   | [Identités trigonométriques et simplifications](trigonometrie/04-identites-trigonometriques.md)          | Test 1 Pb 3                                                        |
| 4 bis | [Décalages, valeurs exactes, somme → produit](trigonometrie/04b-complements-identites.md)              | Série 2 ex. 1, 2, 4, 9 ; outils de la série 4                      |
| 5   | [Équations trigonométriques](trigonometrie/05-equations-trigonometriques.md)                             | Test 1 Pb 4, TE F-1                                                |
| 5 bis | [Inéquations trigonométriques](trigonometrie/05b-inequations-trigonometriques.md)                      | Complément : arcs, intervalles et tableaux de signes               |
| 6   | [Oscillations harmoniques et phaseurs](trigonometrie/06-oscillations-harmoniques.md)                     | Test 2 Pb 1, TE F-1 « Oscillations »                               |
| 6 bis | [Modéliser des oscillations](trigonometrie/06b-modeliser-des-oscillations.md)                          | Séries 3 et 4 : ressort, pendule, roue, battements                 |
| 7   | [Nombres complexes : formes et opérations](nombres-complexes/07-nombres-complexes.md)                        | Test 2 Pb 2 et Pb 3                                                |
| 7 bis | [Premières notions : puissances de j, distance et déplacements](nombres-complexes/07b-premieres-notions.md) | Série 10 : j, égalité, module, argument, addition |
| 8   | [Racines complexes, équations et polynômes](nombres-complexes/08-racines-et-equations-complexes.md)          | Test 2 Pb 3 et Pb 4                                                |
| 9   | [Vecteurs, combinaisons linéaires et bases](vecteurs-et-geometrie-analytique/09-vecteurs-et-bases.md)                       | Test 3 Pb 1, Test 3A, TE F-2                                       |
| 9 bis | [Vecteurs en pratique : opérations, Chasles et bases](vecteurs-et-geometrie-analytique/09b-vecteurs-en-pratique.md) | Série 5 : Chasles, équations vectorielles, changement de base |
| 10  | [Produit scalaire, angles et projection orthogonale](vecteurs-et-geometrie-analytique/10-produit-scalaire-et-projection.md) | Test 3 Pb 2 et Pb 3                                                |
| 10 bis | [Produit scalaire en pratique](vecteurs-et-geometrie-analytique/10b-produit-scalaire-en-pratique.md) | Série 6 : angles, orthogonalité, décompositions, travail |
| 11  | [Produit vectoriel et produit mixte](vecteurs-et-geometrie-analytique/11-produit-vectoriel-et-mixte.md)                     | Test 3 Pb 4, TE F-2 « Maison des lapins crétins »                  |
| 11 bis | [Produit vectoriel en pratique](vecteurs-et-geometrie-analytique/11b-produit-vectoriel-en-pratique.md) | Série 7 : Sarrus, orientation, moments, normales |
| 12  | [Droites et plans](vecteurs-et-geometrie-analytique/12-droites-et-plans.md)                                                 | TE F-2 « Droites & Co », « Plan »                                  |
| 12 bis | [Droites du plan en pratique](vecteurs-et-geometrie-analytique/12b-droites-du-plan-en-pratique.md) | Série 8 : écritures, positions, projeté, distances |
| 12 ter | [Droites et plans de l'espace en pratique](vecteurs-et-geometrie-analytique/12c-droites-et-plans-de-l-espace.md) | Série 9 : droites gauches, projections, intersections |
| 13  | [Coordonnées polaires et courbes polaires](vecteurs-et-geometrie-analytique/13-coordonnees-polaires.md)                     | TE F-2 « Courbes polaires »                                        |

## Comment les chapitres s'enchaînent

```mermaid
flowchart TD
    A["1. Angles et triangles"] --> B["2. Cercle trigonométrique"]
    A --> A2["1 bis. Triangles en situation"]
    B --> C["3. Réciproques"]
    B --> D["4. Identités"]
    D --> D2["4 bis. Décalages et somme → produit"]
    D --> E["5. Équations trigonométriques"]
    E --> E2["5 bis. Inéquations trigonométriques"]
    B --> F["6. Oscillations et phaseurs"]
    F --> F2["6 bis. Modéliser des oscillations"]
    D2 --> F2
    E2 --> F2
    F --> G["7. Nombres complexes"]
    G2["7 bis. Premières notions"] --> G
    G --> H["8. Racines et équations complexes"]
    G --> M["13. Coordonnées polaires"]
    I["9. Vecteurs et bases"] --> I2["9 bis. Vecteurs en pratique"]
    I --> J["10. Produit scalaire et projection"]
    J --> J2["10 bis. Produit scalaire en pratique"]
    J --> K["11. Produit vectoriel et mixte"]
    K --> K2["11 bis. Produit vectoriel en pratique"]
    K --> L["12. Droites et plans"]
    L --> L2["12 bis. Droites du plan"]
    L --> L3["12 ter. Droites et plans de l'espace"]
```

## Structure de chaque chapitre

1. <mark style="color:blue;">Introduction & définitions</mark> : la théorie, avec schémas et formules clés encadrées.
2. <mark style="color:blue;">Méthodes de résolution</mark> : une « recette » pour chaque type de question d'examen.
3. <mark style="color:blue;">Exemples détaillés</mark> : tirés des tests, avec le pourquoi de chaque étape, illustrés par des graphiques.
4. <mark style="color:blue;">Visualisation</mark> : un schéma de synthèse.
5. <mark style="color:blue;">Exercices pratiques</mark> : indice et solution complète, tous deux repliables.

{% hint style="success" %}
**Conseil** : les tests courts se font <mark style="color:red;">sans calculatrice</mark>. Entraînez-vous à refaire les exemples à la main, en particulier les valeurs du cercle trigonométrique et les conversions de nombres complexes.
{% endhint %}
