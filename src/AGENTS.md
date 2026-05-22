# Guide de Déploiement Azure DevOps

## Vue d'ensemble du projet

Ce projet est un **site web statique en français** qui présente un guide complet sur le déploiement web et le DevOps sur Azure. Il s'agit d'une page unique (`index.html`) accompagnée d'une feuille de styles (`styles.css`), conçue pour être consultée dans un navigateur ou déployée via Azure App Service / Azure Static Web Apps.

Le contenu couvre :
- Les fondamentaux d'Azure DevOps, Azure Pipelines et Azure App Service
- La configuration d'une pipeline CI (Build, Tests, Packaging)
- La configuration d'une pipeline CD (Staging → Production)
- Les procédures étape par étape pour configurer un projet, un repo, une connexion Azure, une App Service et les approbations
- Les bonnes pratiques DevOps (sécurité, performance, monitoring, stratégies de déploiement)

L'auteur du guide est **ISSIAGA SOUMAH** (2025-2026).

## Structure du projet

```
.
├── src/
│   ├── index.html      # Page principale (1089 lignes) — contenu complet du guide
│   └── styles.css      # Feuille de styles (1415 lignes) — thème sombre professionnel
├── azure-pipelines.yml # Pipeline Azure DevOps basique pour archiver les fichiers statiques
└── AGENTS.md           # Ce fichier
```

### Fichiers clés

| Fichier | Description |
|---------|-------------|
| `src/index.html` | Page unique en français. Contient la navigation, 5 sections thématiques, des blocs de code YAML illustratifs, des diagrammes SVG en ligne, et un script inline pour le menu mobile, le smooth-scroll, la copie de code et les animations au scroll. |
| `src/styles.css` | Styles complets en CSS pur (pas de framework). Thème sombre avec accents bleus Azure, animations CSS, responsive design (breakpoints 768px et 480px). |
| `azure-pipelines.yml` | Pipeline minimale Azure DevOps. Déclenchement sur `master`, agent `ubuntu-latest`, archive les fichiers sources et publie l'artifact. |

## Stack technique

- **Frontend** : HTML5 sémantique, CSS3 (variables CSS, Grid, Flexbox, animations keyframes), JavaScript vanilla (ES6+)
- **Polices** : Inter (Google Fonts) pour le texte, JetBrains Mono pour le code
- **Icônes** : SVG inline (pas de bibliothèque externe)
- **Build** : Aucun build requis — site statique pur
- **Déploiement** : Azure Pipelines (archivage + publication d'artifacts), potentiellement Azure App Service ou Azure Static Web Apps

## Architecture du code

### `src/index.html`
La page est structurée en sections identifiées par des ancres :
1. **Navigation** (`navbar`) — liens vers `#overview`, `#pipeline`, `#release`, `#procedures`, `#best-practices`
2. **Hero** (`hero`) — titre, sous-titre, statistiques, diagramme visuel du pipeline (Code → Build → Test → Deploy)
3. **Vue d'ensemble** (`#overview`) — cartes de présentation des services Azure + diagramme d'architecture verticale
4. **Pipeline CI** (`#pipeline`) — étapes du pipeline (Déclenchement, Compilation, Tests, Artifacts) + bloc de code `azure-pipelines.yml` illustratif + info-boxes
5. **Release CD** (`#release`) — flux de déploiement Dev → Staging → Production + bloc de code `release-pipeline.yml` illustratif
6. **Procédures** (`#procedures`) — 6 procédures détaillées avec checklists interactives
7. **Bonnes pratiques** (`#best-practices`) — 4 catégories (Sécurité, Performance, Monitoring, Stratégies) + bloc de code d'optimisation
8. **Footer** — liens vers documentation Microsoft

Le script inline en bas de page gère :
- Le menu hamburger mobile
- Le smooth-scroll vers les ancres
- La copie du contenu des blocs de code dans le presse-papiers
- Les animations d'apparition au scroll via `IntersectionObserver`
- L'effet de transparence de la navbar au scroll

### `src/styles.css`
Organisation par sections thématiques (commentaires de séparation) :
- Variables CSS (couleurs, ombres, rayons, polices, transitions)
- Reset & base
- Navigation
- Hero (avec orbes animés en arrière-plan)
- Sections & cartes
- Diagramme d'architecture
- Vue d'ensemble du pipeline
- Blocs de code & coloration syntaxique (classes `.comment`, `.keyword`, `.property`, `.string`, `.number`)
- Info-boxes (tip, warning)
- Flux de release
- Procédures (cartes avec checkboxes interactives)
- Bonnes pratiques
- Footer
- Responsive (mobile-first adapté)
- Scrollbar personnalisée

## Pipeline CI/CD (azure-pipelines.yml)

Le fichier `azure-pipelines.yml` à la racine est une **pipeline minimale** fournie par défaut par Azure DevOps pour les projets HTML statiques :

```yaml
trigger:
- master

pool:
  vmImage: ubuntu-latest

steps:
- task: ArchiveFiles@2
  inputs:
    rootFolderOrFile: '$(build.sourcesDirectory)'
    includeRootFolder: false
- task: PublishBuildArtifacts@1
```

**Note** : Les blocs de code YAML présentés dans `index.html` (sections CI et CD) sont des **exemples illustratifs** plus complets (Node.js, .NET, stratégies canary, etc.) destinés à guider le lecteur. Ils ne sont pas exécutés par la pipeline actuelle du projet.

## Conventions de développement

### Style de code
- **Langue** : Le contenu textuel du site est intégralement en **français** (titres, paragraphes, commentaires dans le code YAML illustratif)
- **CSS** : Utilisation intensive de variables CSS (`--*`) pour la cohérence du thème. Classes nommées en anglais avec la convention kebab-case (`.pipeline-card`, `.section-dark`, etc.)
- **HTML** : Structure sémantique (`nav`, `header`, `section`, `footer`), attributs `aria-label` pour l'accessibilité
- **JavaScript** : Code vanilla inline, pas de modules. Utilisation de `const`/`let`, `querySelector`, `addEventListener`, `IntersectionObserver`

### Organisation visuelle
- Thème sombre avec palette Azure : bleu `#0078D4`, violet `#8661c5`, turquoise `#00b294`, vert `#00cc6a`, orange `#ff8c00`, rouge `#e74856`
- Arrière-plan principal : `#0f172a` (slate très foncé)
- Effets visuels : `backdrop-filter: blur()`, dégradés, ombres portées, animations `float` et `pulse`

## Tests

- **Aucun test automatisé** n'est présent dans ce projet (pas de Jest, Mocha, Cypress, etc.)
- Le `azure-pipelines.yml` actuel ne contient pas d'étape de test
- Les blocs de code YAML dans `index.html` montrent comment intégrer des tests (`npm run test:coverage`, `PublishTestResults@2`, `PublishCodeCoverageResults@1`) comme exemples pédagogiques

## Commandes et workflow

### Développement local
Aucune commande de build n'est nécessaire. Pour prévisualiser :

```bash
# Ouvrir simplement le fichier dans un navigateur
open src/index.html

# Ou utiliser un serveur local léger
npx serve src
```

### Déploiement via Azure DevOps
1. Pousser le code sur la branche `master`
2. La pipeline `azure-pipelines.yml` s'exécute automatiquement :
   - Archive l'ensemble des fichiers sources
   - Publie l'artifact avec le build record
3. Déployer l'artifact manuellement ou via une release pipeline Azure DevOps vers Azure App Service / Static Web Apps

## Considérations de sécurité

- Le site est **100% statique** — pas de backend, pas de base de données, pas de secrets embarqués
- Les blocs de code YAML dans `index.html` contiennent des exemples de bonnes pratiques de sécurité :
  - Utilisation de variables sécurisées (`$(dbPassword)`) pour les secrets
  - Stockage des secrets dans Azure Key Vault
  - Authentification MFA recommandée
- Aucune dépendance externe critique si ce n'est les polices Google Fonts (chargées via CDN)

## Points d'attention pour les modifications

- Le contenu est en **français** — maintenir la cohérence linguistique
- Le site est une **page unique** — toute nouvelle section doit être ajoutée dans `src/index.html` avec une ancre correspondante dans la navbar
- Les blocs de code sont stylisés manuellement via des `<span>` avec classes CSS (pas de librairie de syntax highlighting) — préserver cette structure si vous modifiez du code YAML illustratif
- Le script JavaScript est **inline** dans `index.html` (lignes 995-1087) — modifier avec précaution pour ne pas casser les interactions existantes
- Le CSS est **monolithique** dans un seul fichier — préférer ajouter des règles dans la section thématique appropriée plutôt qu'à la fin du fichier
