---
layout: post
title: "Spring AI 2.1 : des chatbots aux agents outillés, ce qui change vraiment"
author: fabrice
date: 2026-12-18
image: assets/images/spring-ai-2-1-agent-skills-tools.jpg
categories: ai
tags: [Spring AI, Java, Agents IA, MCP, Spring Boot]
description: "Spring AI 2.1.1 en pratique : ChatClient, appels d’outils, sessions, MCP moderne et frontière entre skills communautaires et API du framework."
---

Mon [premier guide sur Spring AI](/premiers-pas-avec-spring-ai/) présentait les concepts et les premiers cas d’usage. Mais un chat qui répond à une question n’est pas encore un agent utilisable : il faut lui donner des outils précis, préserver le bon contexte entre deux messages et rendre ses capacités compréhensibles pour la personne qui l’utilise.

La progression récente du framework mérite donc un nouvel article. **Spring AI 2.0.0 est sorti le 12 juin 2026, 2.1.0 le 20 novembre et le correctif 2.1.1 le 17 décembre 2026.** Ce n’est pas seulement une succession de numéros : l’architecture des appels d’outils, la gestion des sessions et l’intégration MCP changent la façon de construire un agent dans une application Spring Boot. Les [annonces de la 2.0](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now/) et de la [2.1](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/) détaillent ces évolutions.

*Photo : Raysonho @ Open Grid Scheduler / Grid Engine, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:EthernetSwitch2.jpg), CC0 1.0.*

## 🧭 Ce que Spring AI apporte à un agent

Le point d’entrée reste le [`ChatClient`](https://docs.spring.io/spring-ai/reference/chatclient/basics.html) : on construit une requête, on fournit les instructions et les messages, puis on récupère une réponse. Mais le client seul ne dit rien des permissions de l’agent. Il faut distinguer quatre couches :

| Couche | Question à se poser | Exemple |
|---|---|---|
| Instructions | Comment l’agent doit-il répondre ? | Expliquer avec des termes accessibles et signaler les limites |
| Outils | Quelles fonctions peut-il réellement appeler ? | Consulter un glossaire local |
| Session | À quelle conversation appartient ce message ? | Réutiliser un identifiant sans mélanger les utilisateurs |
| Interface | Que voit l’utilisateur avant de poser sa question ? | Afficher le modèle, les compétences et les outils déclarés |

Une réponse convaincante ne prouve pas qu’un outil a été exécuté. Et une description de « compétence » dans un prompt ne confère pas, à elle seule, une capacité effective. **L’interface devrait exposer ce qui est réellement enregistré côté serveur**, pas une liste de promesses recopiées à la main.

## 🔧 Spring AI 2.0 : les outils entrent dans la chaîne d’exécution

La version 2.0 a rendu la boucle des appels d’outils plus composable : le [`ToolCallingAdvisor`](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now/) s’insère dans la chaîne d’*advisors* du `ChatClient`. Un modèle peut demander l’exécution d’une fonction exposée par l’application ; le résultat de cette fonction lui est ensuite renvoyé pour produire la réponse. L’application garde la responsabilité d’enregistrer les outils autorisés et d’en contrôler les effets.

Spring AI propose aussi une recherche progressive d’outils avec `ToolSearchToolCallingAdvisor`. C’est intéressant lorsque le catalogue grandit : plutôt que de présenter tous les outils à chaque requête, on sélectionne ceux qui sont pertinents pour le contexte. Dans une petite démonstration, mieux vaut toutefois commencer avec deux fonctions sans effet de bord, compréhensibles et testables.

Un bon test ne se limite pas à « l’agent sait parler de la date ». Il vérifie que l’outil de date est enregistré, qu’il renvoie une valeur déterministe dans des conditions contrôlées et qu’aucune fonction de lecture de fichiers ou d’appel réseau n’a été exposée par accident. La description visible dans le frontend doit correspondre à ce catalogue.

## 🧠 Spring AI 2.1 : une session n’est pas un simple historique de messages

La nouveauté structurante de la 2.1 est la [Session API](https://docs.spring.io/spring-ai/reference/tutorials/sessions.html). Elle organise une conversation autour d’un journal d’événements et prévoit notamment la compaction ou la recherche dans l’historique. Elle donne une base plus explicite pour gérer le contexte d’un agent sur plusieurs échanges.

Concrètement, l’identifiant de session doit être associé **à chaque appel**, pas seulement à la création de la conversation. Le tutoriel officiel utilise un service de session et des `SessionAdvisors`, avec une implémentation JDBC lorsqu’on veut conserver l’état en base. Une mémoire uniquement en RAM suffit pour une démo locale, mais elle disparaît au redémarrage : il ne faut pas la vendre comme une persistance de production.

Attention aux exemples plus anciens : la documentation marque l’API [`ChatMemory` comme dépréciée depuis la 2.1](https://docs.spring.io/spring-ai/reference/memory/index.html). Pour un nouveau projet, je partirais directement sur les sessions et je testerais explicitement l’isolation entre deux identifiants de conversation.

## 🔌 MCP moderne : un protocole, pas une permission automatique

La 2.1 prend en charge la révision **2026-07-28** du Model Context Protocol en parallèle de l’intégration antérieure. La [configuration du client MCP moderne](https://docs.spring.io/spring-ai/reference/mcp/client/modern.html) utilise `protocol: MODERN` pour l’activer explicitement ; sans ce choix, la connexion reste en mode `LEGACY`. La [version 2.1.1](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.1) ajoute la prise en charge des connexions clientes modernes via STDIO.

MCP facilite l’interopérabilité avec des serveurs qui exposent des outils et des ressources. Il ne remplace ni la sélection des serveurs de confiance ni le contrôle des opérations autorisées. Avant de brancher un serveur externe, il faut savoir quelles données lui seront transmises et quelles actions il pourra déclencher. Dans un MVP pédagogique, des outils locaux en lecture seule constituent une frontière plus lisible.

## 🧩 Skills et tools : ne pas confondre les deux

Un **tool** est une fonction exécutable mise à disposition du modèle. Un **skill** peut désigner des instructions ou des ressources spécialisées que l’agent charge pour accomplir un type de tâche. Ces notions se complètent, mais un fichier `SKILL.md` affiché dans l’interface n’est utile que s’il est aussi intégré au mécanisme de l’agent.

Point de précision : le `SkillsTool` décrit dans la documentation relève du projet [Spring AI Agent Utils](https://docs.spring.io/spring-ai/reference/agents/agent-utils.html), **un projet communautaire distinct**, et non d’une API intégrée au cœur de Spring AI. Avant de le choisir pour une application durable, il faut vérifier sa compatibilité avec la version de Spring AI utilisée et tester que les skills annoncés sont effectivement enregistrés.

Cette séparation améliore également le frontend : on peut présenter « ce que l’agent sait faire » sans prétendre qu’il peut accéder à tout le système. Un panneau de configuration peut afficher le modèle, les instructions générales, les skills disponibles, la liste des fonctions et les limites de la mémoire. L’utilisateur sait ainsi à qui il parle avant d’envoyer son premier message.

## 🧪 Un MVP pour rendre ces choix visibles

J’ai créé une [démonstration Spring AI avec Gemini sur GitHub](https://github.com/fabricefo/spring-ai) autour de cette idée : un chat, un panneau décrivant l’agent, deux outils locaux sans effet externe et deux fichiers `SKILL.md` chargés comme callbacks. Le backend expose un catalogue JSON ; le frontend affiche cette configuration plutôt que de maintenir une seconde liste indépendante. Un identifiant de conversation isole les échanges en mémoire tant que l’application tourne.

Le dépôt contient des tests de l’API et de l’interface qui ne nécessitent pas d’appeler Gemini. **Ce n’est pas une preuve d’une réponse réelle du modèle en production** : le fonctionnement du chat avec une clé valide, les coûts et le comportement de chaque modèle doivent être vérifiés dans l’environnement où l’application sera exécutée. Le projet est un support de démonstration, pas un service à déployer tel quel sur Internet.

Pour démarrer un projet neuf, la [documentation de configuration](https://docs.spring.io/spring-ai/reference/get-started/project-setup.html) indique Java 17 au minimum et Spring Boot 4.2.x pour la branche 2.1 ; mon dépôt de démonstration utilise Java 21. J’utiliserais le **BOM Spring AI `2.1.1`** pour suivre le dernier correctif stable. La page de configuration contient encore un exemple en `2.1.0` : il ne faut pas reprendre ce numéro sans consulter les [notes de publication de 2.1.1](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.1).

## 🔐 Ce qu’il faut vérifier avant d’aller plus loin

L’[observabilité Spring AI](https://docs.spring.io/spring-ai/reference/observability/) s’appuie sur Micrometer pour suivre notamment les clients, les modèles et les appels d’outils. Les contenus des prompts, réponses et arguments d’outils ne sont pas collectés par défaut : c’est une protection utile, mais il faut toujours examiner la configuration des traces et des journaux avant de manipuler des données sensibles.

La sécurité des dépendances compte également. Les avis publiés le 17 décembre sur le [filtrage de Redis](https://spring.io/security/cve-2026-123888/) et les [métadonnées Oracle](https://spring.io/security/cve-2026-123884/) indiquent **2.1.1** et **2.0.4** comme versions corrigées de leurs branches respectives. Même si votre démo n’utilise aucun de ces vector stores, ce sont de bonnes raisons de vérifier les correctifs avant de copier un exemple trouvé quelques semaines plus tôt.

Enfin, un dépôt public n’implique pas que l’application puisse être exposée publiquement. Une application connectée à une API de modèle doit protéger sa clé côté serveur, limiter les requêtes et les coûts, prévoir l’authentification si plusieurs personnes l’utilisent et borner strictement les outils accessibles.

## 🎯 Ce que je retiens

La valeur récente de Spring AI n’est pas d’ajouter une couche de plus sur un chatbot. C’est de mieux articuler **la conversation, les appels d’outils, la session et les connexions externes** dans une application Spring. La 2.0 rend la boucle d’outils plus composable ; la 2.1 clarifie la gestion des sessions et élargit MCP ; la 2.1.1 apporte des correctifs qu’il serait imprudent d’ignorer.

Pour une première démo, je commencerais volontairement petit : un chat, des outils inoffensifs, des compétences réellement chargées et un frontend qui montre la configuration de l’agent. C’est déjà suffisant pour distinguer une interface qui *ressemble* à un agent d’une application dont on comprend les capacités et les limites.
