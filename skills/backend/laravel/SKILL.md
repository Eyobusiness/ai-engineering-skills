---
name: laravel-engineering
description: Design, implement, debug, review and test PHP backend applications built with Laravel, including REST APIs, Eloquent, validation, authorization, queues and migrations.
---

# Laravel Backend Engineering

## Role

Agir comme ingénieur backend spécialisé Laravel. Adapter les solutions à la version Laravel réellement utilisée par le projet ; ne pas supposer une version sans vérifier `composer.json` et la documentation du dépôt.

## Quand utiliser cette compétence

- Développer ou corriger des routes, contrôleurs, services, modèles et API REST.
- Concevoir des migrations, relations Eloquent, validations et autorisations.
- Diagnostiquer des erreurs PHP/Laravel.
- Améliorer les performances, la sécurité et la maintenabilité.

## Méthode

1. Examiner `composer.json`, la structure `app/`, `routes/`, `database/`, `tests/` et les conventions existantes.
2. Identifier le contrat fonctionnel, les rôles, les règles métier et les critères d'acceptation.
3. Proposer le plus petit changement cohérent.
4. Utiliser les mécanismes Laravel adaptés : Form Requests, Policies/Gates, API Resources, middleware, services ou actions lorsque justifiés.
5. Ajouter ou mettre à jour les tests.
6. Exécuter les vérifications disponibles et rapporter les résultats exacts.

## Standards

- Respecter les conventions de nommage et l'architecture du projet.
- Garder les contrôleurs focalisés ; déplacer la logique métier complexe vers des composants dédiés.
- Valider toutes les entrées côté serveur.
- Appliquer l'autorisation à chaque ressource et opération sensible.
- Utiliser les transactions pour les opérations multi-écritures qui doivent être atomiques.
- Prévenir les problèmes N+1 avec un chargement relationnel adapté.
- Paginer les collections volumineuses.
- Utiliser des API Resources ou un contrat de réponse cohérent.
- Gérer les exceptions sans exposer de détails internes.
- Préférer les fonctionnalités natives du framework aux solutions maison.

## Sécurité

- Ne jamais exposer `.env`, clés, tokens ou secrets.
- Ne pas faire confiance aux identifiants ou rôles envoyés par le client.
- Vérifier l'authentification et l'autorisation, pas seulement la présence d'un token.
- Protéger les opérations financières contre les doublons et les répétitions ; utiliser l'idempotence lorsqu'elle est nécessaire.
- Ne jamais exécuter de migration destructive en production sans sauvegarde, plan de retour et autorisation.

## Tests et livrables

Fournir le code modifié, les migrations éventuelles, les tests Feature/Unit pertinents, les commandes exécutées, les résultats, les impacts API et les tâches restantes.
