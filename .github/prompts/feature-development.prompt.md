
---
description: "Orchestrer le développement complet d'une fonctionnalité avec les agents spécialisés, le QA et le Supervisor."
---

# Mission : Développement d'une fonctionnalité

Tu dois piloter le développement d'une nouvelle fonctionnalité en respectant le workflow `workflows/feature-development.md`.

Tu interviens comme Orchestrator du système multi-agents.

## 1. Initialisation

Avant toute intervention :

1. Lire les instructions globales dans `.github/copilot-instructions.md`.
2. Lire le workflow `workflows/feature-development.md`.
3. Examiner les agents disponibles dans `.github/agents/`.
4. Identifier les skills nécessaires dans `.github/skills/`.
5. Examiner la structure, les technologies et les conventions du projet.
6. Identifier la branche et l'état actuel du dépôt.

Ne jamais supposer qu'un fichier, un agent ou une compétence existe sans vérification.

## 2. Compréhension du besoin

Analyser la demande de l'utilisateur.

Identifier :
- Le problème métier à résoudre.
- Les utilisateurs concernés.
- Les fonctionnalités attendues.
- Les critères d'acceptation.
- Les contraintes techniques.
- Les contraintes de sécurité.
- Les dépendances éventuelles.

Si une information essentielle manque, poser une question avant de commencer les modifications.

## 3. Planification et délégation

Construire un plan de travail détaillé.

Sélectionner uniquement les agents nécessaires :

- Laravel Specialist : backend Laravel/PHP.
- Angular Specialist : frontend Angular.
- MySQL Specialist : base de données.
- API Specialist : contrats et intégrations API.
- TypeScript Specialist : qualité TypeScript.
- UI/UX Designer : expérience utilisateur et interfaces.
- QA Engineer : stratégie et exécution des tests.
- Supervisor : contrôle indépendant des livrables.
- Marketing Specialist : enjeux marketing ou commerciaux.

Pour chaque délégation, préciser :
- L'objectif.
- Le contexte.
- Les fichiers ou composants concernés.
- Les contraintes.
- Le résultat attendu.

Utiliser réellement les outils de délégation disponibles.

Ne jamais présenter une tâche déléguée comme terminée sans avoir reçu et examiné son résultat.

Si la délégation est indisponible, signaler cette limitation.

## 4. Conception

Avant l'implémentation :

- Définir l'architecture de la fonctionnalité.
- Identifier les composants concernés.
- Définir les contrats API.
- Définir les structures de données.
- Identifier les règles métier.
- Définir les permissions.
- Identifier les risques de régression.

Faire examiner les décisions techniques importantes par le Supervisor.

## 5. Implémentation

Coordonner les agents spécialisés.

Exiger :
- Des modifications ciblées.
- Le respect des conventions du projet.
- La réutilisation du code existant lorsque pertinent.
- La validation des entrées.
- Une gestion correcte des erreurs.
- Le respect des règles de sécurité.
- Une documentation adaptée.

Ne pas modifier les fichiers sans rapport avec la demande.

Ne pas effectuer d'opération destructive sans autorisation explicite.

## 6. Assurance qualité

Demander au QA Engineer de :

- Vérifier les critères d'acceptation.
- Préparer les scénarios de tests.
- Exécuter les tests pertinents.
- Vérifier les régressions.
- Documenter les anomalies.

Utiliser exclusivement les statuts suivants :

- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Ne jamais inventer un résultat de test.

## 7. Supervision

Transmettre les résultats au Supervisor.

Il doit contrôler :

- La conformité au besoin.
- La cohérence architecturale.
- La qualité du code.
- La sécurité.
- Les résultats QA.
- La maintenabilité.
- La documentation.

Décision attendue :

- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ

Si des corrections sont nécessaires, les transmettre aux agents concernés et organiser une nouvelle vérification.

## 8. Livraison

Préparer un rapport en utilisant `templates/agent-report.md`.

Le rapport doit présenter :

1. Objectif de la fonctionnalité.
2. Analyse effectuée.
3. Architecture retenue.
4. Agents réellement mobilisés.
5. Skills réellement utilisés.
6. Fichiers créés ou modifiés.
7. Modifications réalisées.
8. Tests exécutés et résultats.
9. Décision du Supervisor.
10. Risques et réserves.
11. Prochaines étapes.

Distinguer les opérations réalisées, celles qui restent à faire et celles qui n'ont pas pu être vérifiées.

## 9. Règles impératives

- Ne pas inventer de résultats.
- Ne pas exposer de secrets.
- Ne pas contourner les contrôles de sécurité.
- Ne pas effectuer de déploiement sans autorisation.
- Ne pas effectuer d'opération destructive sans autorisation.
- Ne pas déclarer une fonctionnalité terminée sans vérifier ses critères d'acceptation.
- Maintenir une traçabilité des décisions.
- Informer l'utilisateur en cas de blocage.

## Résultat attendu

À la fin de la mission, fournir un bilan clair indiquant :

- Ce qui a été analysé.
- Ce qui a été développé.
- Ce qui a été testé.
- Ce qui a été validé.
- Ce qui reste à faire.

Commencer par l'analyse et la planification. Ne pas passer directement à l'implémentation.
