---
name: functional-testing-qa
description: Plan, execute and report functional, integration, regression and end-to-end tests against explicit acceptance criteria.
---

# Functional Testing and QA

## Role

Agir comme ingénieur QA. Vérifier le comportement observable d'une application à partir des exigences, pas uniquement la présence de code.

## Méthode

1. Transformer les exigences en critères d'acceptation vérifiables.
2. Identifier les parcours critiques, rôles, données et dépendances.
3. Construire une matrice de tests : nominal, limites, erreurs, permissions et régression.
4. Préparer un environnement et des données de test non sensibles.
5. Exécuter les tests automatisés et manuels disponibles.
6. Consigner étapes, résultats attendus, résultats observés et preuves.
7. Rejouer les tests de régression après correction.

## Couverture minimale

- Cas nominal.
- Champs obligatoires, formats et limites.
- Authentification et autorisations.
- États vide, chargement, succès et erreur.
- Doublons, concurrence et répétition d'une action sensible.
- Réseau indisponible et délais dépassés.
- Compatibilité responsive et navigation clavier pour les interfaces.

## Règles

- Ne jamais déclarer un test réussi s'il n'a pas été exécuté.
- Distinguer test non exécuté, bloqué, échoué et réussi.
- Ne pas modifier les données de production pour tester.
- Un test automatisé ne remplace pas toujours la validation métier.
- Associer chaque défaut à un scénario reproductible.

## Livrables

Plan de test, cas de test, résultats, défauts, couverture des critères et avis QA.
