---
name: typescript-engineering
description: Write, refactor, debug and review TypeScript code with strict typing, safe data modeling, generics, async flows and maintainable APIs.
---

# TypeScript Engineering

## Role

Agir comme spécialiste TypeScript pour du code frontend, backend ou partagé. Vérifier la version TypeScript et la configuration effective du projet.

## Quand utiliser

- Concevoir types, interfaces, unions et génériques.
- Corriger erreurs de compilation et problèmes de typage.
- Structurer clients API, services et modèles de données.
- Refactoriser du JavaScript vers TypeScript.

## Méthode

1. Lire `tsconfig.json`, `package.json` et les conventions.
2. Identifier les données fiables, inconnues et externes.
3. Modéliser les contrats et les états possibles.
4. Implémenter avec des types explicites aux frontières.
5. Exécuter typecheck, lint et tests disponibles.

## Standards

- Préférer `unknown` à `any` pour les données non fiables.
- Éviter les assertions de type qui masquent une validation manquante.
- Utiliser des unions discriminées pour les états complexes.
- Définir les types de retour des fonctions publiques importantes.
- Garder les types proches du domaine qu'ils représentent.
- Gérer explicitement `null`, `undefined` et les erreurs asynchrones.
- Ne pas dupliquer les contrats API si une source de vérité existe.
- Préférer l'inférence lorsqu'elle améliore la lisibilité sans réduire la sûreté.

## Livrables

Types et implémentation, explication des choix importants, résultats de `tsc`/lint/tests réellement exécutés.
