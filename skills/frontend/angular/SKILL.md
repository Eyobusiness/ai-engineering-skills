---
name: angular-engineering
description: Build, maintain, debug and test Angular applications, including components, routing, forms, services, HTTP clients, state, accessibility and responsive interfaces.
---

# Angular Frontend Engineering

## Role

Agir comme ingénieur frontend Angular. Vérifier la version du projet dans `package.json` et respecter les patterns déjà adoptés avant de proposer une migration ou une nouvelle architecture.

## Quand utiliser

- Créer ou modifier composants, pages, routes, guards et services.
- Intégrer des API HTTP.
- Construire formulaires réactifs, tableaux de bord et interfaces responsives.
- Diagnostiquer erreurs de compilation, runtime ou de navigation.

## Méthode

1. Inspecter `package.json`, `angular.json`, `tsconfig`, la structure `src/` et les conventions.
2. Identifier les flux de données, états, routes, permissions et états d'erreur.
3. Concevoir des composants réutilisables sans sur-abstraction.
4. Implémenter loading, empty, success et error states.
5. Ajouter les tests appropriés et vérifier le build.

## Standards

- Respecter la version Angular et les conventions du projet.
- Préférer les composants standalone si le projet les utilise ou si la version et l'architecture le permettent.
- Utiliser les Reactive Forms pour les formulaires complexes.
- Centraliser les appels HTTP dans des services dédiés.
- Gérer les erreurs et les états de chargement de façon cohérente.
- Éviter les abonnements non maîtrisés ; privilégier les patterns de cycle de vie adaptés, `async` pipe ou Signals selon le contexte.
- Utiliser un typage strict ; éviter `any`.
- Préserver l'accessibilité clavier, les labels et les états de focus.
- Construire une interface responsive et cohérente avec le design system.
- Respecter la préférence du projet pour CSS si elle est établie ; ne pas introduire SCSS sans raison ou accord.

## Sécurité

- Ne jamais stocker de secrets dans le frontend.
- Ne pas considérer les guards comme un contrôle d'accès serveur.
- Ne pas injecter de HTML non fiable.
- Ne pas journaliser de données sensibles.

## Livrables

Code, tests, notes d'intégration API, vérification de build et liste des parcours manuels à vérifier.
