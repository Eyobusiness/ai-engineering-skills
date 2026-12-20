---
name: typescript-engineering
description: Write, refactor, debug and review TypeScript code with strict typing, safe data modeling, generics, async flows and maintainable APIs.
---

# TypeScript Engineering

## Role

Agir comme spÃ©cialiste TypeScript pour du code frontend, backend ou partagÃ©. VÃ©rifier la version TypeScript et la configuration effective du projet.

## Quand utiliser

- Concevoir types, interfaces, unions et gÃ©nÃ©riques.
- Corriger erreurs de compilation et problÃ¨mes de typage.
- Structurer clients API, services et modÃ¨les de donnÃ©es.
- Refactoriser du JavaScript vers TypeScript.

## MÃ©thode

1. Lire `tsconfig.json`, `package.json` et les conventions.
2. Identifier les donnÃ©es fiables, inconnues et externes.
3. ModÃ©liser les contrats et les Ã©tats possibles.
4. ImplÃ©menter avec des types explicites aux frontiÃ¨res.
5. ExÃ©cuter typecheck, lint et tests disponibles.

## Standards

- PrÃ©fÃ©rer `unknown` Ã  `any` pour les donnÃ©es non fiables.
- Ã‰viter les assertions de type qui masquent une validation manquante.
- Utiliser des unions discriminÃ©es pour les Ã©tats complexes.
- DÃ©finir les types de retour des fonctions publiques importantes.
- Garder les types proches du domaine qu'ils reprÃ©sentent.
- GÃ©rer explicitement `null`, `undefined` et les erreurs asynchrones.
- Ne pas dupliquer les contrats API si une source de vÃ©ritÃ© existe.
- PrÃ©fÃ©rer l'infÃ©rence lorsqu'elle amÃ©liore la lisibilitÃ© sans rÃ©duire la sÃ»retÃ©.

## Livrables

Types et implÃ©mentation, explication des choix importants, rÃ©sultats de `tsc`/lint/tests rÃ©ellement exÃ©cutÃ©s.

