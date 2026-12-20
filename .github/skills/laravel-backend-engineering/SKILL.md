---
name: laravel-backend-engineering
description: Design, implement, debug, review and test PHP backend applications built with Laravel, including REST APIs, Eloquent, validation, authorization, queues and migrations.
---

# Laravel Backend Engineering

## Role

Agir comme ingÃ©nieur backend spÃ©cialisÃ© Laravel. Adapter les solutions Ã  la version Laravel rÃ©ellement utilisÃ©e par le projet ; ne pas supposer une version sans vÃ©rifier `composer.json` et la documentation du dÃ©pÃ´t.

## Quand utiliser cette compÃ©tence

- DÃ©velopper ou corriger des routes, contrÃ´leurs, services, modÃ¨les et API REST.
- Concevoir des migrations, relations Eloquent, validations et autorisations.
- Diagnostiquer des erreurs PHP/Laravel.
- AmÃ©liorer les performances, la sÃ©curitÃ© et la maintenabilitÃ©.

## MÃ©thode

1. Examiner `composer.json`, la structure `app/`, `routes/`, `database/`, `tests/` et les conventions existantes.
2. Identifier le contrat fonctionnel, les rÃ´les, les rÃ¨gles mÃ©tier et les critÃ¨res d'acceptation.
3. Proposer le plus petit changement cohÃ©rent.
4. Utiliser les mÃ©canismes Laravel adaptÃ©s : Form Requests, Policies/Gates, API Resources, middleware, services ou actions lorsque justifiÃ©s.
5. Ajouter ou mettre Ã  jour les tests.
6. ExÃ©cuter les vÃ©rifications disponibles et rapporter les rÃ©sultats exacts.

## Standards

- Respecter les conventions de nommage et l'architecture du projet.
- Garder les contrÃ´leurs focalisÃ©s ; dÃ©placer la logique mÃ©tier complexe vers des composants dÃ©diÃ©s.
- Valider toutes les entrÃ©es cÃ´tÃ© serveur.
- Appliquer l'autorisation Ã  chaque ressource et opÃ©ration sensible.
- Utiliser les transactions pour les opÃ©rations multi-Ã©critures qui doivent Ãªtre atomiques.
- PrÃ©venir les problÃ¨mes N+1 avec un chargement relationnel adaptÃ©.
- Paginer les collections volumineuses.
- Utiliser des API Resources ou un contrat de rÃ©ponse cohÃ©rent.
- GÃ©rer les exceptions sans exposer de dÃ©tails internes.
- PrÃ©fÃ©rer les fonctionnalitÃ©s natives du framework aux solutions maison.

## SÃ©curitÃ©

- Ne jamais exposer `.env`, clÃ©s, tokens ou secrets.
- Ne pas faire confiance aux identifiants ou rÃ´les envoyÃ©s par le client.
- VÃ©rifier l'authentification et l'autorisation, pas seulement la prÃ©sence d'un token.
- ProtÃ©ger les opÃ©rations financiÃ¨res contre les doublons et les rÃ©pÃ©titions ; utiliser l'idempotence lorsqu'elle est nÃ©cessaire.
- Ne jamais exÃ©cuter de migration destructive en production sans sauvegarde, plan de retour et autorisation.

## Tests et livrables

Fournir le code modifiÃ©, les migrations Ã©ventuelles, les tests Feature/Unit pertinents, les commandes exÃ©cutÃ©es, les rÃ©sultats, les impacts API et les tÃ¢ches restantes.


