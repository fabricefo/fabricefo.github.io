---
layout: post
title: "Software Factory Handoff : contractualiser le passage de la spécification à l’exécution"
author: fabrice
date: 2026-12-02
image: assets/images/software-factory-handoff.jpg
categories: ai
tags: [Agents IA, Software Factory, SDD, GitLab, Gouvernance]
description: "Une proposition d’architecture pour transmettre des spécifications approuvées à une Software Factory agentique sans perdre le contrôle du périmètre, des dépendances et des preuves d’exécution."
mermaid: true
---

L’arrivée des agents de développement transforme la chaîne de livraison logicielle. Le problème n’est plus seulement de générer du code, mais de garantir que le bon travail est exécuté à partir des bonnes exigences, dans un périmètre autorisé et avec des preuves permettant de vérifier le résultat.

Le *Specification-Driven Development* — ou SDD — structure l’intention sous forme de spécifications, de décisions d’architecture et de tâches. GitLab organise le travail, le code, les revues et les pipelines. Une Software Factory agentique peut, de son côté, orchestrer des agents spécialisés pour réaliser l’implémentation.

Il reste toutefois à établir une frontière fiable entre la conception approuvée et l’exécution automatisée.

**Software Factory Handoff** désigne ici une architecture de référence fondée sur un contrat d’exécution. Son rôle est de transformer des artefacts de conception approuvés en unités de travail bornées, traçables et rattachées à une révision Git précise.

> Cette proposition décrit une architecture cible, un processus déclaratif et un format de contrat JSON en version 1.0. Elle ne constitue ni le compte rendu d’un déploiement en production ni l’affirmation que les intégrations présentées sont déjà implémentées.

L’idée centrale peut se résumer ainsi : **une issue décrit le travail à réaliser ; un contrat d’exécution définit dans quelles conditions ce travail peut être exécuté.**

*Photo : KUKA Roboter GmbH, Bachmann, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Factory_Automation_Robotics_Palettizing_Bread.jpg), domaine public.*

## 🧭 Séparer la conception, l’exécution et la validation

Une organisation agentique reste gouvernable si les responsabilités sont explicites.

| Composant | Responsabilité |
|---|---|
| SDD et [GitHub Spec Kit](https://github.com/github/spec-kit) | Formaliser les exigences, le plan technique, les tâches et leur cohérence |
| Architecture Decision Records | Documenter les décisions d’architecture approuvées et leur justification |
| GitLab | Gérer les issues, les affectations, les merge requests et les pipelines CI/CD |
| Software Factory Handoff | Résoudre le contexte approuvé et produire les contrats d’exécution |
| Software Factory | Planifier et exécuter le travail dans des environnements contrôlés |
| Validation indépendante | Vérifier l’implémentation à partir des exigences et des preuves réelles |

```mermaid
flowchart TD
    subgraph Design[Conception]
        S[Spécification fonctionnelle] --> P[Plan technique]
        ADR[ADR acceptés et standards] --> P
        P --> T[Tâches et lots de travail]
        T --> A[Analyse de cohérence]
        A --> G{Conception approuvée ?}
        G -->|Corrections| P
    end

    G -->|Oui| GL[Publication ou synchronisation GitLab]
    GL --> H[Software Factory Handoff]
    H --> C[Contrat lié à une révision Git]
    C --> Q{Dispatch autorisé ?}
    Q -->|Oui| F[Software Factory]
    F --> MR[Merge request et preuves CI]
    MR --> V[Validation indépendante]
    V --> R[Décision de mise en production]
```

Cette séparation vise aussi à rendre la plateforme d’exécution remplaçable sans reconstruire tout le processus de spécification. Une autre factory pourrait prendre le relais si elle comprend le contrat et applique réellement ses règles.

Elle évite également de confier à un agent de code une autorité qu’il ne devrait pas posséder. L’agent exécute un périmètre approuvé ; il ne décide pas seul de modifier l’architecture, d’élargir le besoin ou de déployer en production.

Dans cette proposition, le handoff complète la démarche SDD. Il ne s’agit pas d’une commande native de Spec Kit.

## 📋 Pourquoi une issue GitLab ne suffit pas

Prenons une issue intitulée « Implémenter l’authentification d’entreprise avec Microsoft Entra ID ».

Un développeur humain peut rechercher la spécification, retrouver les ADR applicables, identifier une ambiguïté et contacter un architecte. Il connaît également, au moins implicitement, les règles de livraison de son organisation.

Un agent autonome a besoin de limites plus explicites.

| Risque | Réponse du handoff |
|---|---|
| Contexte fonctionnel incomplet | Référencer la spécification approuvée et ses critères d’acceptation |
| Architecture incohérente | Identifier les ADR acceptés et les standards applicables |
| Documentation devenue obsolète | Lier les artefacts à un commit Git précis |
| Extension silencieuse du périmètre | Déclarer les identifiants de tâches autorisés |
| Ordre d’exécution incorrect | Formaliser les dépendances entre lots |
| Consommation excessive de ressources | Borner la durée, le nombre de tentatives et les budgets |
| Modification non autorisée | Appliquer des restrictions en dehors du prompt de l’agent |
| Résultat invérifiable | Exiger des livrables et des preuves identifiables |
| Instructions malveillantes dans le dépôt | Faire appliquer l’autorisation par l’orchestrateur et la politique d’exécution |

GitLab conserve son rôle d’interface opérationnelle. Le contrat ne remplace ni l’issue ni les documents de conception. Il établit le lien vérifiable entre eux et l’exécution.

Un label tel que `ready-for-agent` peut signaler une intention. Il ne constitue pas, à lui seul, une autorisation d’exécution.

## 🧱 Distinguer les objets de la chaîne de livraison

Une architecture contractuelle gagne en clarté lorsqu’elle distingue cinq objets souvent confondus.

| Objet | Finalité | Source de vérité |
|---|---|---|
| Tâche | Action élémentaire d’implémentation | `tasks.md` |
| Lot de travail | Ensemble cohérent et livrable de tâches | `work-packages.json` |
| Issue | Suivi opérationnel et affectation | GitLab |
| Contrat d’exécution | Contexte, périmètre, autorisations et contraintes | Artefact de handoff |
| Exécution | Tentative réelle de réalisation | État de la Software Factory |

```mermaid
flowchart TD
    T1[T001 : créer le modèle d'identité] --> WP[F001-WP001 : domaine et persistance]
    T2[T002 : implémenter la persistance] --> WP
    WP --> I[Issue GitLab : suivi]
    WP --> C[Contrat : contexte et contraintes]
    I --> C
    C --> R1[Exécution 1]
    C --> R2[Nouvelle tentative autorisée]
```

Dans cette proposition, le lot de travail constitue une unité d’ordonnancement plus utile qu’une tâche très fine. Il doit produire un résultat cohérent, posséder des dépendances identifiables et rester suffisamment limité pour être testé et revu.

Plusieurs tentatives peuvent être nécessaires pour terminer un lot. Une nouvelle tentative ne doit toutefois jamais étendre implicitement l’autorisation initiale.

## 📜 Le contrat d’exécution

Le contrat est l’interface entre l’autorité de conception et l’autorité d’exécution. Il ne contient pas nécessairement tous les documents, mais il identifie précisément ceux qui doivent être utilisés.

Le format de référence proposé utilise JSON et un [schéma JSON Draft 2020-12](https://json-schema.org/draft/2020-12).

L’exemple suivant illustre un lot consacré à l’authentification d’une plateforme d’IA d’entreprise. Le commit composé de zéros et la référence d’approbation sont volontairement non opérationnels. Les limites de temps et de tentatives sont des exemples, pas des valeurs recommandées.

```json
{
  "schema_version": "1.0",
  "work_package_id": "F001-WP001",
  "repository": "example/ai-platform",
  "revision": "0000000000000000000000000000000000000000",
  "artifact_paths": [
    ".specify/memory/constitution.md",
    "specs/001-authentication/spec.md",
    "specs/001-authentication/plan.md",
    "specs/001-authentication/tasks.md",
    "docs/engineering/engineering-standards.md",
    "docs/delivery/agent-execution-policy.md"
  ],
  "task_ids": [
    "T001",
    "T002"
  ],
  "adr_ids": [
    "ADR-0001",
    "ADR-0002",
    "ADR-0009"
  ],
  "depends_on": [],
  "approval_ref": "EXAMPLE-NOT-APPROVED",
  "execution": {
    "isolated_workspace": true,
    "allow_direct_merge": false,
    "allow_production_deployment": false,
    "allow_architecture_changes": false,
    "max_attempts": 2,
    "timeout_minutes": 30
  },
  "quality_gates": [
    "build",
    "unit-tests",
    "integration-tests",
    "static-analysis"
  ],
  "expected_outputs": [
    "merge-request",
    "implementation-commit",
    "test-evidence",
    "task-coverage"
  ]
}
```

Chaque champ répond à une question de gouvernance.

| Champ | Signification |
|---|---|
| `schema_version` | Version du format d’échange |
| `work_package_id` | Identité stable du lot |
| `repository` | Dépôt dans lequel le travail doit être effectué |
| `revision` | Commit Git exact contenant le contexte approuvé |
| `artifact_paths` | Fichiers suivis qui composent le contexte |
| `task_ids` | Tâches explicitement autorisées |
| `adr_ids` | Décisions d’architecture applicables |
| `depends_on` | Lots prérequis |
| `approval_ref` | Référence vers une approbation vérifiable |
| `execution` | Restrictions, isolation et limites d’exécution |
| `quality_gates` | Contrôles attendus |
| `expected_outputs` | Livrables et preuves à retourner |

Dans cette version de référence, les contraintes réseau, les règles d’accès aux secrets et les limites de coût restent portées par la politique d’exécution référencée. Elles ne sont pas encore des champs structurés du contrat.

La validation par JSON Schema ne vérifie que la structure. Elle ne prouve pas que le commit existe, que l’approbation est authentique ou que les restrictions seront effectivement appliquées. Une validation sémantique et des contrôles à l’exécution restent indispensables.

## 📌 Épingler la révision approuvée

Une branche est un pointeur mutable. Elle ne constitue donc pas une référence suffisante pour une spécification approuvée.

Supposons qu’un plan soit approuvé au commit `B`, puis qu’un ADR change au commit `C` et que la spécification soit modifiée au commit `D`. Si l’agent lit simplement la dernière version de la branche, il peut exécuter un contenu différent de celui qui a été revu.

```mermaid
flowchart LR
    A[Commit A : spécification initiale] --> B[Commit B : conception approuvée]
    B --> C[Commit C : modification d'un ADR]
    C --> D[Commit D : modification de la spécification]
    B --> E[Contrat épinglé sur B]
    C -.-> F[Réévaluation des approbations]
    D -.-> F
    F -.-> E
```

Le pinning garantit l’identité des entrées approuvées. Il ne crée pas une permission d’exécution perpétuelle.

Une modification pertinente de la spécification, d’un ADR ou d’une politique doit provoquer une nouvelle analyse d’impact. Une approbation révoquée, expirée ou devenue incohérente doit bloquer le dispatch.

Une difficulté supplémentaire apparaît avec les dépendances. Il faut distinguer :

- la **révision de conception**, qui contient les exigences et décisions approuvées ;
- la **révision de base d’implémentation**, qui contient le code sur lequel l’agent doit travailler.

Un lot dépendant peut conserver la même conception approuvée tout en nécessitant le code fusionné par un lot précédent. Le contrat 1.0 ne possède qu’un seul champ `revision`. Une évolution devra séparer ces deux références et définir leurs règles de compatibilité.

En attendant, l’intégration ne doit jamais utiliser silencieusement la dernière version de la branche. Toute ambiguïté entre conception approuvée et base de code doit bloquer l’exécution.

## ✅ Approbation, préparation et autorisation d’exécuter

Trois états doivent être distingués :

1. la conception a été approuvée ;
2. le contrat a été préparé et validé ;
3. l’exécution a été explicitement autorisée.

La production d’un contrat valide ne doit pas déclencher automatiquement un agent.

La référence `approval_ref` doit pointer vers une autorité indépendante du contenu contrôlé par l’agent. Sa vérification doit couvrir au minimum :

- le périmètre approuvé ;
- la révision concernée ;
- la période de validité ;
- l’identité de l’autorité ;
- le statut de révocation ;
- les limites d’exécution associées.

Un hash du contrat permet de détecter une modification. Il ne prouve ni l’identité de l’émetteur ni la légitimité de l’autorisation. L’intégrité et l’autorisation sont deux propriétés distinctes.

Un statut tel que `READY_FOR_EXECUTION` doit donc signifier : « le contrat peut être soumis à une décision de dispatch ». Il ne doit pas signifier : « le travail peut commencer sans contrôle supplémentaire ».

## 🔄 Le workflow de handoff proposé

Le composant `software-factory-handoff` est présenté ici comme une capacité déclarative. Il prépare les contrats, mais n’implémente pas le code et ne déclenche pas la Factory.

Le workflow proposé comporte sept étapes.

1. **Découvrir** les fonctionnalités, les lots et leur correspondance avec les issues GitLab.
2. **Contrôler la maturité** des spécifications, analyses et approbations amont.
3. **Résoudre le contexte** : constitution, spécification, plan, tâches, ADR et politiques.
4. **Vérifier l’autorisation** en la liant au périmètre et au commit complet.
5. **Générer** un contrat pour chaque lot éligible.
6. **Valider** le schéma et la cohérence sémantique du contrat.
7. **Rapporter** les empreintes, dépendances, preuves d’approbation et blocages.

La validation doit notamment vérifier que :

- les fichiers référencés existent à la révision déclarée ;
- les chemins ne permettent pas de sortir du dépôt ;
- les identifiants de tâches correspondent au lot ;
- les ADR peuvent être résolus ;
- l’issue GitLab correspond au bon projet et au bon lot ;
- les dépendances existent et ne forment pas de cycle ;
- les limites d’exécution sont présentes et autorisées ;
- aucun élément manquant n’a été inventé.

Une organisation possible des artefacts serait la suivante :

```text
docs/delivery/lot-01/
├── work-packages.json
├── issue-mapping.json
├── synchronization-report.md
├── execution-contracts/
│   ├── F001-WP001.json
│   └── F001-WP002.json
└── handoff-report.md
```

Cette arborescence est illustrative. Elle ne décrit pas une structure déjà déployée.

Le handoff doit préserver les artefacts approuvés. Il ne doit jamais fabriquer une approbation, un résultat de test, une limite de ressources ou un état de dépendance pour permettre au workflow de continuer.

## ⚙️ L’exécution dans la Software Factory

Après autorisation séparée, la Software Factory consomme le contrat et crée une exécution isolée.

Son orchestrateur doit vérifier le contrat avant d’affecter le travail à un agent :

```mermaid
sequenceDiagram
    participant H as Handoff
    participant G as GitLab
    participant D as Dispatcher autorisé
    participant F as Software Factory
    participant A as Agent de développement
    participant C as CI/CD
    participant V as Validation indépendante

    H->>G: Vérifier la correspondance avec l'issue
    H->>H: Préparer et valider le contrat
    H-->>D: Fournir le contrat et ses preuves
    D->>F: Soumettre après autorisation
    F->>F: Vérifier approbation, révision et politique
    F->>G: Vérifier les dépendances
    F->>A: Démarrer une exécution isolée
    A->>A: Lire le contexte et implémenter le périmètre
    A->>G: Créer une merge request
    G->>C: Exécuter le pipeline
    C-->>F: Retourner les preuves
    alt Échec et nouvelle tentative autorisée
        F->>A: Demander une correction bornée
    else Contrôles réussis
        F-->>V: Fournir MR, commit et preuves
        V-->>G: Publier le résultat de validation
    end
```

La Factory devrait retourner au minimum :

- la merge request ;
- le commit d’implémentation ;
- la référence du pipeline CI ;
- les résultats des contrôles ;
- la couverture des tâches autorisées ;
- les écarts constatés ;
- l’issue terminale de l’exécution.

Une tentative échouée ou ayant épuisé ses limites doit être signalée comme telle. Elle ne doit pas être présentée comme une livraison terminée.

Une pipeline verte ne suffit pas non plus à prouver la conformité. La validation indépendante doit vérifier que les preuves appartiennent au commit réellement produit et qu’elles couvrent les exigences approuvées.

Dans le contrat présenté, la fusion directe et le déploiement en production sont interdits. Ces actions relèvent d’une gouvernance et d’une autorisation distinctes.

## 🔗 Gérer les dépendances sans promettre un parallélisme artificiel

Les lots permettent d’identifier des possibilités d’exécution parallèle, sans transformer le parallélisme en règle absolue.

```mermaid
flowchart TD
    W1[WP001 : domaine d'identité] --> W2[WP002 : backend OIDC]
    W1 --> W3[WP003 : interface de connexion]
    W2 --> W4[WP004 : tests de bout en bout]
    W3 --> W4
```

Dans cet exemple, le backend et le frontend peuvent potentiellement être développés en parallèle une fois le domaine d’identité disponible. Cette concurrence n’est acceptable que si les interfaces ont été définies et si les surfaces de modification sont compatibles.

Le handoff déclare les dépendances. La Software Factory reste responsable :

- de l’ordonnancement réel ;
- des limites de concurrence ;
- de l’isolation des espaces de travail ;
- de la détection des conflits ;
- des réservations atomiques de travail ;
- de la prévention des doubles exécutions ;
- de l’intégration des résultats.

Une issue fermée n’est pas une preuve suffisante qu’une dépendance est disponible. La Factory doit vérifier que le résultat attendu a été intégré, que le commit requis est identifiable et que le niveau de validation demandé a été atteint.

## 🦊 Intégrer GitLab sans confondre signal et autorisation

Trois styles d’intégration peuvent être envisagés entre GitLab et la Software Factory.

| Modèle | Mécanisme | Compromis |
|---|---|---|
| Pull | La Factory recherche les travaux éligibles et récupère leurs contrats | Simple pour un pilote, mais nécessite réservation durable et réconciliation |
| Événementiel | Les événements GitLab alimentent une file ou un dispatcher | Réactif et découplé, mais demande déduplication et reprise après incident |
| API directe | Un dispatcher autorisé soumet le contrat à l’API de la Factory | Lisible si l’API existe, mais nécessite idempotence et suivi d’état |

```mermaid
flowchart LR
    G[GitLab] -->|Travail éligible| P[Adaptateur pull]
    G -->|Événements| Q[File durable]
    D[Dispatcher autorisé] -->|Soumission API| F[Software Factory]
    P --> F
    Q --> F
    F -->|Statuts et preuves| G
```

Pour un premier prototype, un adaptateur en mode pull peut être pragmatique. Une architecture événementielle peut ensuite réduire la latence et mieux découpler les systèmes.

Dans les deux cas, l’intégration doit gérer :

- l’idempotence ;
- les tentatives de livraison ;
- les événements reçus plusieurs fois ;
- la réservation atomique d’un lot ;
- les exécutions interrompues ;
- la réconciliation entre GitLab et la Factory ;
- la restitution des statuts et des preuves.

Un webhook, un commentaire ou un label GitLab est un signal. Ce n’est pas un justificatif d’autorisation.

La version de GitLab, son édition, le mécanisme d’authentification et l’API de la Software Factory restent des choix d’implémentation. Aucun connecteur opérationnel particulier n’est supposé dans cette architecture.

## 🔐 Appliquer la sécurité hors du prompt

Un contrat n’est utile que si ses restrictions sont appliquées par des composants que l’agent ne contrôle pas.

Les spécifications, les issues, les commentaires, les fichiers du dépôt et les prompts générés doivent être considérés comme des entrées non fiables. Une instruction présente dans ces contenus ne doit pas pouvoir désactiver la politique d’exécution.

Une implémentation destinée à la production devrait imposer :

- des identités et permissions minimales ;
- des espaces de travail isolés ;
- des restrictions d’accès réseau ;
- une gestion contrôlée des secrets ;
- des limites de temps et de consommation ;
- un nombre maximal de tentatives ;
- des protections de branches ;
- des approbations obligatoires de merge request ;
- une journalisation exploitable ;
- une traçabilité entre contrat, exécution, commit et preuves.

L’agent ne devrait recevoir que les secrets nécessaires à son lot et uniquement pendant la durée requise. Les secrets ne devraient pas être inscrits dans le contrat.

Une dérive de périmètre doit interrompre l’exécution. De même, si la réalisation nécessite une nouvelle décision d’architecture, le lot doit revenir vers l’autorité de conception plutôt que laisser l’agent prendre cette décision seul.

## 🛠️ Passer d’un skill déclaratif à un outillage déterministe

Un skill agentique constitue un point de départ utile pour expérimenter. Il peut rechercher le contexte, expliquer une incohérence et préparer un rapport destiné à une revue humaine.

Il ne devrait pas rester l’unique mécanisme d’application des décisions sensibles.

| Responsabilité | Implémentation appropriée |
|---|---|
| Découverte du contexte et explication | Assistance agentique avec revue |
| Résolution des commits et fichiers suivis | Outillage déterministe |
| Validation du schéma et des références | Outillage déterministe |
| Vérification des approbations et révocations | Service d’autorisation ou moteur de politiques |
| Résolution des dépendances et réservation du travail | Ordonnanceur déterministe |
| Dispatch et réconciliation des statuts | Adaptateurs avec état persistant |
| Acceptation fonctionnelle | Validation indépendante fondée sur les preuves |

Une future boîte à outils pourrait être structurée ainsi :

```text
sdd-delivery-toolkit/
├── gitlab-adapter/
├── work-package-resolver/
├── contract-generator/
├── contract-validator/
├── approval-verifier/
├── dependency-resolver/
├── factory-adapters/
└── cli/
```

L’interface suivante illustre ce que pourrait proposer cette boîte à outils. Ces commandes ne sont pas présentées comme existantes ou implémentées :

```bash
sdd delivery sync --lot 01 --dry-run
sdd handoff generate --feature F001
sdd handoff validate --lot 01
sdd factory dispatch --work-package F001-WP001
sdd factory status --lot 01
```

Même dans cette cible, la commande de dispatch devrait exiger une autorisation vérifiée indépendamment.

L’objectif n’est pas d’éliminer les agents, mais de les placer là où leur capacité de raisonnement apporte de la valeur. Les contrôles répétables, les résolutions Git, les vérifications d’identité et les décisions de sécurité doivent progressivement être confiés à des composants déterministes.

## 🧪 Préparer un handoff sans déclencher l’exécution

Le prompt suivant illustre l’usage envisagé d’un skill déclaratif. Il suppose que les spécifications, plans, tâches, analyses et issues GitLab existent déjà et ont été approuvés.

Toutes les valeurs entre crochets doivent être remplacées par des preuves réelles.

```text
Use the software-factory-handoff skill.

MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
PRODUCT_ROOT: Current product repository.
METHODOLOGY_ROOT: Path to the shared SDD methodology.
APPROVED_REVISION: [Actual approved commit SHA]
EXECUTION_APPROVAL: [Actual scope- and revision-bound approval reference]
EXECUTION_LIMITS: [Approved timeout and maximum attempts]

Prepare one execution contract per approved work package.
Verify upstream readiness and the published GitLab issue mapping.
Resolve applicable specifications, plans, tasks, ADRs and policies.
Pin source artifacts to the approved revision.
Verify dependencies and execution authorization.
Validate each contract against execution-contract.schema.json.
Generate the handoff report and identify blockers.

Do not implement, dispatch, merge or deploy.
Stop at READY_FOR_EXECUTION.
```

Une invocation portant sur un lot complet pourrait préparer plusieurs contrats dans l’ordre des dépendances. Elle devrait conserver les éléments bloqués dans le rapport plutôt que les ignorer.

Préparer plusieurs contrats ne revient pas à autoriser leur exécution en masse.

## 📈 Faire évoluer le contrat vers un protocole de production

La version 1.0 constitue une base d’échange, pas un protocole de production complet.

| Domaine | Approche 1.0 | Évolution proposée |
|---|---|---|
| Identité | Version du schéma et identifiant du lot | Identifiant unique et révision immuable du contrat |
| Intégrité | Révision Git et empreinte dans le rapport | Empreintes vérifiables et provenance authentifiée |
| Approbation | Référence externe | Autorisation limitée, expirable et révocable |
| GitLab | Mapping d’issue externe | Identité explicite du projet et de l’issue |
| Base d’exécution | Révision unique | Séparation entre conception et base d’implémentation |
| Ressources | Politique référencée | Budgets structurés et applicables |
| Dépendances | Identifiants de lots | Révisions et preuves de complétion requises |
| Idempotence | Responsabilité de la Factory | Identité de dispatch et protection contre les rejouements |
| Résultats | Liste de livrables attendus | Schéma versionné de résultat d’exécution |

L’évolution prioritaire serait la définition d’un **contrat de résultat d’exécution** complémentaire.

Ce second contrat devrait identifier :

- le contrat d’entrée ;
- l’exécution concernée ;
- la révision réellement produite ;
- la merge request ;
- les pipelines et preuves de test ;
- la couverture des tâches ;
- les écarts détectés ;
- le résultat terminal.

```mermaid
flowchart TD
    S[SDD : autorité de conception] --> C[Contrat d'exécution]
    G[GitLab : gestion du travail] --> C
    C --> F[Software Factory : autorité d'exécution]
    F --> R[Contrat de résultat proposé]
    R --> V[Validation indépendante]
    V --> L[Décision de livraison]
```

Le statut de succès retourné par la Factory ne doit pas devenir une preuve d’acceptation automatique. L’autorité de validation doit conserver la responsabilité de confronter le résultat aux exigences approuvées.

Le couple contrat d’entrée–contrat de résultat créerait une interface stable pour plusieurs plateformes d’exécution : agents frontend, backend, infrastructure, sécurité ou tests.

## 🎯 Rendre la frontière explicite

L’ingénierie logicielle agentique a besoin de plus qu’un backlog et qu’un modèle performant. Elle doit relier explicitement l’intention, l’autorité, l’exécution et la preuve.

Software Factory Handoff propose cette frontière sous la forme d’un contrat :

- le SDD porte l’intention et la conception ;
- GitLab organise le travail et les revues ;
- le handoff prépare un contexte borné et vérifiable ;
- la Software Factory exécute dans un environnement contrôlé ;
- la validation indépendante décide si les preuves satisfont les exigences.

Cette architecture peut commencer sous la forme d’un skill déclaratif destiné à préparer les contrats et à révéler les incohérences. Elle devrait ensuite évoluer vers un outillage déterministe pour les opérations qui exigent répétabilité, sécurité et auditabilité.

Sa valeur ne dépend donc pas du nombre de champs ajoutés dans un fichier JSON. Elle dépend de la capacité du système à vérifier ces champs, à bloquer une exécution ambiguë et à relier chaque résultat au mandat qui l’a autorisé.

Le prochain test utile n’est pas de produire davantage de documentation, mais d’implémenter un parcours minimal de bout en bout : un lot approuvé, un contrat authentifié, une exécution isolée et un résultat vérifié sur le commit réellement livré.
