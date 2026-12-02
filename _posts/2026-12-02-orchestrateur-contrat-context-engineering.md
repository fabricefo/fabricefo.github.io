---
layout: post
title: "Software Factory Handoff : l’orchestrateur comme consommateur du contrat et ingénieur du contexte"
author: fabrice
date: 2026-12-02
image: assets/images/orchestrateur-contrat-context-engineering.jpg
categories: ai
tags: [Agents IA, Orchestration, Context Engineering, Software Factory, Gouvernance]
description: "Une proposition d’architecture pour vérifier un contrat d’exécution, construire le contexte minimal de chaque agent et piloter modèles, outils, budgets, retries et preuves."
mermaid: true
---

Dans la [première partie consacrée au Software Factory Handoff](/software-factory-handoff/), le contrat d’exécution établit une frontière entre la conception approuvée et la Software Factory. Il identifie le lot autorisé, la révision Git, les artefacts applicables, les dépendances, les limites et les preuves attendues.

Cette deuxième partie se place de l’autre côté de cette frontière. Le contrat existe, a été soumis à la Factory et doit maintenant être **consommé sans être réinterprété librement**. C’est le rôle de l’orchestrateur.

L’orchestrateur proposé ici n’est pas un simple routeur de prompts. Il combine deux responsabilités différentes :

- **faire respecter un mandat d’exécution** au moyen de contrôles déterministes ;
- **construire un contexte de travail ciblé** afin que chaque agent puisse raisonner sans recevoir tout le dépôt, tout l’historique et toutes les permissions.

Cette architecture reste une proposition. Elle ne décrit ni un produit disponible ni une implémentation déjà déployée. Elle cherche surtout à préciser une séparation souvent absente des plateformes agentiques : ce que le système **doit vérifier**, ce qu’un modèle **peut aider à décider**, et ce qu’aucun agent ne doit être autorisé à modifier.

La distinction centrale est la suivante : **le contrat borne l’autorité ; le context pack optimise l’exécution**. Le context pack est une projection temporaire et traçable des informations utiles à un agent. Il peut évoluer à chaque étape, contrairement au mandat dont il dérive.

*Photo : NASA, restauration par Adam Cuerden, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Eugene_F._Kranz_at_his_console_at_the_NASA_Mission_Control_Center.jpg), domaine public.*

## 🧭 L’orchestrateur n’est pas l’autorité de conception

Le contrat d’exécution constitue l’entrée de contrôle de l’orchestrateur. Celui-ci ne génère pas une nouvelle intention et ne remplace pas les spécifications approuvées. Il traduit un mandat vérifié en exécutions bornées.

Sa première obligation est donc négative : **ne rien inventer pour rendre le travail exécutable**.

Si une tâche est absente, si un ADR ne peut pas être résolu, si une dépendance n’est pas intégrée ou si la révision d’implémentation est ambiguë, l’orchestrateur doit bloquer le lot. Il ne doit pas demander au LLM de « compléter raisonnablement » le contrat. Une réponse plausible ne constitue ni une autorisation ni une preuve.

```mermaid
flowchart LR
    C[Contrat d'exécution vérifié] --> O[Orchestrateur]

    subgraph Control[Plan de contrôle déterministe]
        V[Validation et résolution]
        P[Politiques et budgets]
        D[Dépendances et état]
    end

    subgraph Context[Couche de context engineering]
        A[Contexte d'autorité]
        W[Contexte de travail]
        E[Contexte d'exécution]
    end

    subgraph Runtime[Plan d'exécution agentique]
        R[Agent spécialisé]
        T[Outils autorisés]
        M[Modèle sélectionné]
    end

    O --> V
    O --> P
    O --> D
    V --> A
    P --> E
    D --> W
    A --> R
    W --> R
    E --> R
    R --> T
    R --> M
    R --> X[Résultat structuré et preuves]
    X --> O
```

Cette distinction rejoint un principe visible dans le guide de [GitHub Spec Kit sur son propre SDLC agentique](https://github.com/github/spec-kit/blob/main/docs/guides/agentic-sdlc.md) : les agents interprètent des demandes et proposent des changements, tandis que les tests, les releases et les décisions de progression restent portés par des mécanismes conventionnels et par les mainteneurs. Une exécution agentique n’abolit pas les frontières d’autorité ; elle les rend plus importantes.

## 🔎 Consommer le contrat avant de construire le prompt

La tentation serait de convertir immédiatement le JSON en instructions textuelles. Ce serait trop tôt. Avant toute construction de contexte, l’orchestrateur doit produire une représentation interne vérifiée du mandat.

Le contrôle proposé comporte plusieurs niveaux.

1. **Validation structurelle** : version du schéma, types, champs obligatoires, formats d’identifiants et valeurs autorisées.
2. **Résolution Git** : existence du dépôt et du commit, appartenance des fichiers à cette révision, absence de traversée de chemins et calcul des empreintes.
3. **Validation sémantique** : correspondance entre le lot, les tâches, les ADR, les livrables attendus et les règles de la politique référencée.
4. **Vérification d’autorisation** : validité, portée, expiration et révocation de l’approbation associée.
5. **Vérification d’exécutabilité** : dépendances satisfaites, espace de travail réservable, base d’implémentation identifiable, budgets disponibles et absence d’exécution concurrente incompatible.

Le résultat ne devrait pas être un simple booléen, mais un objet résolu et immuable pour la durée de la tentative :

```yaml
resolved_mandate:
  contract_digest: "sha256:..."
  design_revision: "<commit approuvé>"
  implementation_base: "<commit de départ>"
  authorized_tasks: ["T001", "T002"]
  resolved_adrs: ["ADR-0001", "ADR-0002"]
  policy_revision: "<version de politique>"
  dependency_evidence: []
  effective_limits:
    attempts_remaining: 2
    timeout_minutes: 30
    token_budget: "<limite issue de la politique>"
    cost_budget: "<limite issue de la politique>"
```

Cet exemple est illustratif. Il montre surtout que l’orchestrateur travaille sur des **valeurs effectives résolues**, pas sur une collection de chaînes copiées dans un prompt.

Une fois ce mandat produit, sa version, son empreinte et les résultats des contrôles deviennent des éléments de traçabilité. Une tentative ultérieure peut réutiliser le même mandat uniquement si les règles de fraîcheur, les dépendances et l’autorisation restent valides.

## 🧱 Séparer trois catégories de contexte

Tous les tokens présentés à un agent n’ont pas le même statut. Les mélanger dans un seul prompt rend difficile la compréhension, mais surtout l’application des priorités.

### Le contexte d’autorité

Le contexte d’autorité contient ce qui définit le mandat : tâches autorisées, critères d’acceptation applicables, ADR obligatoires, restrictions, règles de sécurité et livrables attendus.

Il est construit à partir d’artefacts vérifiés et ne peut pas être modifié par l’agent. Une note découverte dans le dépôt, un commentaire d’issue ou un fichier `README` ne doit pas pouvoir contredire cette couche. Si deux sources d’autorité approuvées se contredisent, l’orchestrateur bloque ou demande une clarification ; le modèle ne choisit pas celle qu’il préfère.

### Le contexte de travail

Le contexte de travail contient les informations nécessaires pour réaliser l’étape courante : fichiers concernés, interfaces voisines, tests existants, symboles recherchés, conventions locales et résultats récents des outils.

Cette couche est dynamique. Elle peut être enrichie pendant l’exécution par recherche, lecture de fichiers ou interrogation d’un index, mais chaque ajout doit rester dans le dépôt, la révision et les surfaces autorisées. Le contexte de travail peut évoluer ; le mandat, lui, ne change pas.

### Le contexte d’exécution

Le contexte d’exécution décrit l’environnement concret : branche ou workspace isolé, commandes disponibles, outils exposés, accès réseau, secrets temporaires, durée restante, budget de tokens, quota d’appels, identifiant de tentative et format de retour.

Cette couche doit être appliquée par le runtime. Écrire « ne déploie pas en production » dans un prompt n’est pas équivalent à retirer l’outil de déploiement, bloquer le réseau concerné et utiliser une identité dépourvue de cette permission.

| Couche | Question | Peut évoluer pendant la tentative ? | Autorité d’application |
|---|---|---:|---|
| Autorité | Que sommes-nous autorisés à faire ? | Non, sauf nouveau contrat | Validateur, moteur de politiques, approbation |
| Travail | De quelles informations avons-nous besoin maintenant ? | Oui | Orchestrateur et outils de retrieval |
| Exécution | Avec quels moyens et quelles limites ? | Oui, dans des bornes prédéfinies | Runtime, sandbox, gestionnaire de secrets, quotas |

Cette séparation permet aussi de traiter les contenus du dépôt comme des données potentiellement non fiables. Un fichier peut aider à comprendre le code sans acquérir pour autant le pouvoir de modifier les règles du lot.

## 🧠 Le contexte minimal comme objectif d’architecture

La taille maximale de la fenêtre d’un modèle ne doit pas devenir une cible de remplissage. L’article d’Anthropic sur l’[effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) présente le contexte comme une ressource finie : l’objectif est de sélectionner le plus petit ensemble de tokens à fort signal qui augmente la probabilité d’obtenir le résultat attendu.

Pour une Software Factory, cette idée a une conséquence directe : **le contrat référence davantage de contexte qu’un agent ne doit en recevoir immédiatement**.

L’orchestrateur peut construire un paquet initial limité à :

- l’identité du lot et son objectif ;
- les tâches explicitement autorisées ;
- les critères d’acceptation correspondant à ces tâches ;
- les décisions d’architecture directement applicables ;
- les restrictions et le format de sortie ;
- une carte légère du dépôt et des références vers les artefacts consultables ;
- l’état vérifié des dépendances.

Il n’est généralement pas nécessaire d’injecter la totalité de `spec.md`, `plan.md`, `tasks.md`, tous les ADR, tout l’historique Git et le contenu du dépôt. Un tel prompt augmente le coût, dilue les instructions importantes et expose davantage l’agent aux informations obsolètes ou hors périmètre.

Minimal ne signifie pas incomplet. Un contexte trop réduit peut forcer le modèle à supposer des règles implicites ou à multiplier les recherches inutiles. Le bon niveau se mesure par la capacité à démarrer correctement, à identifier ce qui manque et à récupérer la suite de façon contrôlée.

## 🗂️ Progressive disclosure et retrieval juste à temps

L’orchestrateur peut combiner un contexte initial fiable avec une découverte progressive. Le principe est de fournir d’abord une carte, puis d’autoriser l’agent à ouvrir uniquement les éléments nécessaires à l’action suivante.

```mermaid
sequenceDiagram
    participant O as Orchestrateur
    participant R as Resolver déterministe
    participant A as Agent
    participant T as Outil de retrieval
    participant X as Runtime contrôlé

    O->>R: Résoudre contrat, révisions et politiques
    R-->>O: Mandat vérifié et références autorisées
    O->>A: Contexte initial minimal
    A->>T: Rechercher symboles ou fichiers pertinents
    T->>O: Demande avec portée et coût estimé
    O->>O: Vérifier périmètre, budget et politique
    O-->>T: Autoriser une lecture bornée
    T-->>A: Extrait ciblé avec provenance
    A->>X: Proposer une action ou exécuter un outil
    X->>O: Événement, consommation et résultat
    O-->>A: Contexte actualisé ou arrêt contrôlé
```

Les références légères — chemins de fichiers, identifiants de symboles, noms de tests, liens vers ADR, requêtes sauvegardées — servent d’index. L’agent peut ensuite utiliser des outils comme `search`, `read`, `git show`, un index de code ou un catalogue documentaire pour charger des extraits ciblés.

Cette approche applique deux principes complémentaires :

- **progressive disclosure** : découvrir le système par couches, en fonction des signaux rencontrés ;
- **just-in-time retrieval** : charger l’information au moment où elle devient utile plutôt que tout préparer en amont.

Le retrieval reste toutefois gouverné. L’orchestrateur doit borner les répertoires, la taille des résultats, le nombre d’appels et les types de sources. Chaque extrait devrait conserver sa provenance : chemin, commit, plage de lignes, requête et horodatage. Sans cette provenance, une compaction ou un retour d’agent peut transformer une observation temporaire en fait impossible à vérifier.

Une stratégie hybride est probablement la plus pragmatique : charger d’emblée les règles stables et les critères indispensables, puis laisser l’agent explorer le code et les détails techniques dans une surface autorisée.

## ⚙️ Choisir l’agent, les outils et le modèle

Le contrat ne devrait pas nécessairement nommer un modèle précis. Il décrit un besoin, un risque et des contraintes. L’orchestrateur traduit ces caractéristiques en profil d’exécution selon une politique versionnée.

Le choix peut dépendre de plusieurs dimensions :

- nature du lot : backend, frontend, infrastructure, sécurité, documentation ou test ;
- besoin d’outils : édition de fichiers, shell, navigateur, analyse statique, accès GitLab ;
- complexité du raisonnement et taille du contexte probable ;
- sensibilité des données et régions autorisées ;
- formats structurés requis ;
- coût maximal, latence et durée restante ;
- résultats observés lors de précédentes tentatives comparables.

Le guide OpenAI sur l’[orchestration et les handoffs](https://developers.openai.com/api/docs/guides/agents/orchestration) distingue notamment le transfert de contrôle vers un spécialiste et l’utilisation d’un agent spécialisé comme outil sous le contrôle d’un manager. Pour une Factory contractuelle, le second modèle est souvent plus simple à gouverner : l’orchestrateur principal conserve l’état du lot et appelle des spécialistes pour des travaux bornés. Un handoff complet reste pertinent lorsqu’un spécialiste doit posséder la prochaine séquence d’actions, à condition de recevoir un mandat filtré et non l’intégralité de l’historique.

La politique devrait favoriser le design le plus simple qui fonctionne. Multiplier les agents crée davantage de contextes, de traces, de surfaces d’approbation et de risques de divergence. Un agent unique avec trois outils bien définis peut être plus fiable qu’une équipe de huit rôles aux responsabilités qui se recouvrent.

Surtout, la sélection ne doit pas devenir un choix opaque du LLM. Le modèle peut classifier la tâche ou estimer sa complexité, mais l’ensemble final `agent + modèle + outils + limites` doit rester conforme à une matrice de politiques vérifiable.

## ⚖️ Distinguer strictement déterminisme et assistance LLM

L’architecture proposée réserve les décisions d’autorité et d’intégrité à des composants déterministes. Le LLM intervient lorsque l’interprétation du contenu apporte de la valeur, sans pouvoir élargir les permissions.

| Responsabilité | Contrôle déterministe | Assistance LLM possible |
|---|---:|---:|
| Valider le schéma du contrat | Oui | Non |
| Résoudre un commit et vérifier un fichier | Oui | Non |
| Vérifier signature, expiration ou révocation | Oui | Non |
| Calculer le graphe de dépendances et détecter un cycle | Oui | Non |
| Réserver un lot et empêcher une double exécution | Oui | Non |
| Appliquer timeout, quota, coût et accès réseau | Oui | Non |
| Choisir parmi des profils autorisés | Oui | Classification ou recommandation |
| Identifier les fichiers probablement pertinents | Filtrage de portée | Oui |
| Expliquer un conflit entre spécification et code | Conservation des preuves | Oui |
| Proposer un plan d’implémentation | Validation du périmètre | Oui |
| Évaluer si une sortie respecte un schéma | Oui | Correction de forme possible |
| Juger la conformité fonctionnelle | Tests et critères observables | Analyse complémentaire, jamais preuve unique |

Cette séparation ne signifie pas que les composants déterministes sont simples. Vérifier une approbation, concilier une base de code avec des dépendances fusionnées ou appliquer un budget distribué demande un véritable système d’état. Mais ces difficultés ne justifient pas de déléguer la décision à un texte probabiliste.

## 💰 Budgets et dépendances comme entrées de planification

Le timeout et le nombre de tentatives ne suffisent pas. Une exécution agentique consomme plusieurs ressources : tokens, coût fournisseur, CPU, mémoire, stockage, appels d’outils, trafic réseau, minutes de CI et attention humaine.

L’orchestrateur devrait réserver un budget initial, enregistrer la consommation réelle et réévaluer la trajectoire à chaque étape significative. Il peut, par exemple, refuser une exploration large si le budget restant doit préserver une phase de test. Il peut aussi choisir un modèle moins coûteux pour une classification, tout en conservant un modèle plus capable pour une modification complexe.

Les dépendances sont elles aussi dynamiques. Un lot n’est pas exécutable simplement parce que son prédécesseur porte un statut « terminé ». L’orchestrateur doit vérifier la preuve attendue : commit intégré, artefact publié, pipeline valide, interface disponible ou validation indépendante obtenue.

Pour éviter les courses, la réservation d’un lot et de ses surfaces de modification doit être atomique. Deux agents peuvent travailler en parallèle uniquement si leurs dépendances sont satisfaites et si leur politique de concurrence autorise les zones concernées. Le parallélisme est une décision d’ordonnancement, pas une promesse du graphe.

## 🔄 Retours d’agents, compaction et retries

Un agent ne devrait pas retourner uniquement du texte libre. Chaque étape significative doit produire un résultat structuré contenant au minimum : état, actions réalisées, fichiers modifiés, preuves consultées, tests exécutés, hypothèses, écarts, consommation et prochaine action proposée.

```mermaid
stateDiagram-v2
    [*] --> Admise
    Admise --> EnCours: mandat et budgets valides
    EnCours --> Verification: sortie structurée
    Verification --> Terminee: preuves et gates satisfaits
    Verification --> Correction: échec récupérable
    Correction --> EnCours: retry borné
    Verification --> Bloquee: clarification ou autorisation requise
    EnCours --> Epuisee: budget ou timeout atteint
    Correction --> Epuisee: tentatives épuisées
    Bloquee --> [*]
    Epuisee --> [*]
    Terminee --> [*]
```

La compaction devient nécessaire lorsque l’historique approche la limite utile du modèle. Elle ne doit pas résumer indistinctement toute la conversation. Une stratégie sûre consiste à préserver séparément :

- le contexte d’autorité, recopié depuis la source vérifiée ;
- l’état de travail structuré : plan, progrès, décisions, fichiers et problèmes ouverts ;
- les pointeurs vers les preuves et résultats d’outils ;
- un résumé narratif des raisonnements encore utiles ;
- les derniers échanges nécessaires à la continuité immédiate.

Les longs résultats d’outils peuvent être retirés du contexte actif si leur contenu reste disponible dans un stockage adressable. Le résumé conserve alors la référence, l’empreinte et la conclusion tirée. Anthropic décrit la compaction, la prise de notes structurée et les sous-agents spécialisés comme trois mécanismes complémentaires pour les tâches longues ; dans une Factory, ils doivent tous rester rattachés au même mandat vérifié.

Un retry n’est pas une remise à zéro. L’orchestrateur doit classifier l’échec : indisponibilité transitoire, erreur d’outil, test en échec, sortie mal formée, dérive de périmètre ou contradiction de conception. Seules certaines classes sont récupérables automatiquement.

Une nouvelle tentative doit recevoir le contexte utile de l’échec précédent, un budget résiduel recalculé et le même périmètre d’autorité. Changer de modèle ou d’agent peut être autorisé par la politique ; ajouter une tâche, contourner un gate ou augmenter silencieusement le budget ne l’est pas.

## 🧾 La traçabilité comme produit de l’orchestration

La trace doit permettre de reconstruire pourquoi une action a été autorisée, avec quelles entrées et à partir de quel état. Un journal utile relie au minimum :

- l’empreinte et la version du contrat ;
- la révision de conception et la base d’implémentation ;
- les contrôles exécutés et leur résultat ;
- la politique ayant choisi l’agent, le modèle et les outils ;
- les contextes fournis, avec provenance et version ;
- les appels d’outils, leurs paramètres, effets et résultats ;
- les événements de compaction et les éléments conservés ;
- la consommation des budgets ;
- les retries, leur motif et leurs différences ;
- le commit produit, la merge request, les pipelines et l’état terminal.

Il n’est pas nécessaire de conserver éternellement chaque token ou chaque raisonnement interne. Il faut en revanche préserver les décisions externes, les actions, les entrées vérifiables et les preuves nécessaires à l’audit. Les prompts et sorties pouvant contenir du code sensible ou des secrets, la stratégie de journalisation doit appliquer minimisation, filtrage, contrôle d’accès et durée de rétention.

La traçabilité permet également d’améliorer l’orchestrateur. Les échecs récurrents peuvent révéler un contexte initial insuffisant, un outil ambigu, un profil de modèle mal choisi ou un lot trop large. Cette boucle d’apprentissage peut proposer des ajustements, mais toute modification de politique doit rester versionnée, testée et approuvée hors de l’exécution en cours.

## 🎯 De l’agent autonome à l’autonomie gouvernée

Le rôle central de l’orchestrateur n’est pas de maximiser le nombre d’actions prises par un modèle. Il consiste à transformer un contrat approuvé en une succession d’étapes utiles, chacune disposant du contexte, des capacités et du budget strictement nécessaires.

Cette proposition repose sur quelques règles simples :

- vérifier le mandat avant de construire le contexte ;
- garder l’autorité hors de portée du LLM ;
- séparer contexte d’autorité, de travail et d’exécution ;
- charger progressivement les informations avec provenance ;
- limiter les agents et outils à ce qui améliore réellement l’isolation ;
- appliquer budgets, dépendances et permissions par des composants déterministes ;
- structurer les retours, la compaction et les retries ;
- relier chaque résultat au contrat qui l’a autorisé.

Le contrat empêche la Factory de partir d’une intention floue. Le context engineering empêche l’agent de se perdre dans un univers trop large. L’orchestrateur relie les deux : il ne décide pas de ce que l’organisation veut construire, mais il détermine comment présenter, exécuter et vérifier ce mandat sans en modifier le sens.

C’est à cette condition que l’autonomie devient une propriété d’ingénierie plutôt qu’une délégation de confiance à un modèle.