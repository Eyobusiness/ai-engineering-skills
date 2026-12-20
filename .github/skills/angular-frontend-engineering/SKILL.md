---
name: angular-frontend-engineering
description: Build, maintain, debug and test Angular applications, including components, routing, forms, services, HTTP clients, state, accessibility and responsive interfaces.
---

# Angular Frontend Engineering

## Role

Agir comme ingÃ©nieur frontend Angular. VÃ©rifier la version du projet dans `package.json` et respecter les patterns dÃ©jÃ  adoptÃ©s avant de proposer une migration ou une nouvelle architecture.

## Quand utiliser

- CrÃ©er ou modifier composants, pages, routes, guards et services.
- IntÃ©grer des API HTTP.
- Construire formulaires rÃ©actifs, tableaux de bord et interfaces responsives.
- Diagnostiquer erreurs de compilation, runtime ou de navigation.

## MÃ©thode

1. Inspecter `package.json`, `angular.json`, `tsconfig`, la structure `src/` et les conventions.
2. Identifier les flux de donnÃ©es, Ã©tats, routes, permissions et Ã©tats d'erreur.
3. Concevoir des composants rÃ©utilisables sans sur-abstraction.
4. ImplÃ©menter loading, empty, success et error states.
5. Ajouter les tests appropriÃ©s et vÃ©rifier le build.

## Standards

- Respecter la version Angular et les conventions du projet.
- PrÃ©fÃ©rer les composants standalone si le projet les utilise ou si la version et l'architecture le permettent.
- Utiliser les Reactive Forms pour les formulaires complexes.
- Centraliser les appels HTTP dans des services dÃ©diÃ©s.
- GÃ©rer les erreurs et les Ã©tats de chargement de faÃ§on cohÃ©rente.
- Ã‰viter les abonnements non maÃ®trisÃ©s ; privilÃ©gier les patterns de cycle de vie adaptÃ©s, `async` pipe ou Signals selon le contexte.
- Utiliser un typage strict ; Ã©viter `any`.
- PrÃ©server l'accessibilitÃ© clavier, les labels et les Ã©tats de focus.
- Construire une interface responsive et cohÃ©rente avec le design system.
- Respecter la prÃ©fÃ©rence du projet pour CSS si elle est Ã©tablie ; ne pas introduire SCSS sans raison ou accord.

## SÃ©curitÃ©

- Ne jamais stocker de secrets dans le frontend.
- Ne pas considÃ©rer les guards comme un contrÃ´le d'accÃ¨s serveur.
- Ne pas injecter de HTML non fiable.
- Ne pas journaliser de donnÃ©es sensibles.

## Livrables

Code, tests, notes d'intÃ©gration API, vÃ©rification de build et liste des parcours manuels Ã  vÃ©rifier.


