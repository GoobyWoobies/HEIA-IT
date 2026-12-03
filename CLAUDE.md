# CLAUDE.md — Le 2e cerveau d'Illan

Ce dépôt est à la fois :
- le **GitBook** public de mes notes de cours HEIA-FR (filière ISC) — synchronisé via GitBook Git Sync ;
- mon **coffre Obsidian** (le dossier racine du repo = le coffre) ;
- la **base de connaissances de Claude** : avant de répondre à une question de cours, cherche ici d'abord.

## Comment t'en servir (Claude)

1. **Cherche avant de répondre** : `grep -ril "mot-clé" --include=*.md .` — les notes sont en français (sauf `maths-chinois/`).
2. **`SUMMARY.md` est la table des matières** : c'est l'ordre officiel des chapitres et la liste de ce qui est publié sur GitBook.
3. **`_ressources/`** contient les sources brutes (énoncés, anciens examens, séries, slides). Elles ne sont pas publiées sur GitBook, mais servent de matière première pour les révisions.
4. Cite le fichier utilisé (chemin relatif) quand tu t'appuies sur une note.

## Workflow Git (Claude Code desktop)

Ce dossier local est **le même** que le coffre Obsidian : toute modification est visible tout de suite dans Obsidian.

1. **Au début de chaque session** : `git pull --rebase` (des changements peuvent venir d'Obsidian sur un autre appareil ou de l'éditeur GitBook).
2. Modifier / créer les pages en respectant les conventions ci-dessous (et `SUMMARY.md` pour les nouvelles pages).
3. **À la fin** : `git add -A && git commit -m "<matière> : <ce qui a changé>" && git push` → GitHub → GitBook se met à jour automatiquement.
4. En cas de conflit : ne rien écraser, montrer le conflit à Illan.

## Carte du dépôt

| Dossier | Matière | Contenu |
|---|---|---|
| `methodologie-securite-it/` | Méthodologie et sécurité IT | `linux/` (shell, permissions…), `docker/` |
| `programmation/` | Programmation Java (1er sem.) | 15 chapitres, de l'intro aux bonnes pratiques |
| `teleinformatique/` | Téléinformatique | réseaux locaux, Ethernet physique, fibre optique, transmission & codage, rapports de TP, TE blancs |
| `technique-numerique/` | Technique numérique / logique | concepts de base, codage des nombres |
| `maths/` | Algèbre linéaire 1, Analyse 1 | `algebre/`, `analyse/` |
| `maths-chinois/` | Même cours de maths, en chinois | `algebre/`, `analyse/` |
| `economie-droit-it/` | Économie et droit IT | introduction, questions de révision, examen 2022 corrigé |
| `allemand/` | Allemand | conjugaison, grammaire, vocabulaire |
| `anglais/` | Anglais | conjugaison, grammaire |
| `.gitbook/assets/` | Images de toutes les pages | préfixées par matière (`alg01-…`, `tinf-…`) |
| `_ressources/` | Sources brutes | PDF, énoncés, anciens examens (non publiés) |

## Conventions (à respecter si tu écris ou modifies une page)

- **Format de référence** : `template.md` (frontmatter `description` / `icon`, titre H1, phrase d'accroche en `<mark>`, sections numérotées, questions de révision à la fin).
- **Syntaxe GitBook**, pas Obsidian :
  - encadrés : `{% hint style="info|warning|success|danger" %} … {% endhint %}` ;
  - couleurs : `<mark style="color:blue;">texte</mark>` ;
  - liens **Markdown relatifs** `[texte](../dossier/page.md)` — **jamais** de `[[wikilinks]]` (GitBook ne les comprend pas) ;
  - images : `<img src="../../.gitbook/assets/nom.png" alt="…">` (chemin relatif vers `.gitbook/assets/`) ;
  - maths : `$$ … $$` ; schémas : blocs ```` ```mermaid ````.
- **Nouvelle page** = fichier `NN-slug.md` dans le bon dossier **+ ajout dans `SUMMARY.md`**, sinon elle n'apparaît pas sur GitBook.
- Notation HEIA : l'unité imaginaire se note **j** (pas i).
- Langue : français, ton « expliqué simplement » (analogies, exemples, questions de révision).

## Ne pas faire

- Ne pas mettre de notes personnelles ou de données privées ici : **le dépôt est public**.
- Ne pas renommer/déplacer des fichiers sans mettre à jour `SUMMARY.md` et les liens relatifs.
- Ne pas toucher à `.gitbook.yaml` / `gitbook-docs.yaml` (config de la synchro GitBook).
