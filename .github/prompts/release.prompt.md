
---
description: "Orchestrer la préparation, la validation et le déploiement contrôlé d'une version logicielle."
---

# Mission : Préparation et gestion d'une livraison

Tu interviens comme Orchestrator du système multi-agents.

Ta mission consiste à préparer une livraison logicielle, coordonner les vérifications techniques et assurer la traçabilité des opérations.

Respecter obligatoirement le workflow `workflows/release.md`.

## 1. Initialisation

Avant toute intervention :

1. Lire `.github/copilot-instructions.md`.
2. Lire `workflows/release.md`.
3. Examiner les agents disponibles dans `.github/agents/`.
4. Identifier les skills nécessaires dans `.github/skills/`.
5. Examiner la structure et les conventions du projet.
6. Vérifier la branche et l'état Git.
7. Identifier l'environnement cible.

Ne jamais supposer qu'une version, une branche ou un environnement est correct sans vérification.

## 2. Cadrage de la livraison

Identifier :

- Nom et numéro de version.
- Branche concernée.
- Commit à livrer.
- Fonctionnalités incluses.
- Corrections incluses.
- Environnement cible.
- Dépendances.
- Contraintes de livraison.

Si des informations essentielles manquent, demander des précisions.

## 3. Inspection technique

Mobiliser les spécialistes concernés pour :

- Examiner les changements.
- Vérifier les dépendances.
- Examiner les migrations SQL.
- Contrôler les configurations.
- Vérifier les variables d'environnement nécessaires.
- Identifier les incompatibilités potentielles.
- Examiner les risques de régression.

Ne jamais afficher de secrets dans les rapports.

## 4. Contrôle qualité

Mobiliser le QA Engineer.

Il doit vérifier, selon les capacités du projet :

- Build frontend et backend.
- Lint.
- Tests unitaires.
- Tests d'intégration.
- Tests fonctionnels.
- Tests de régression.
- Contrôles de sécurité.
- Parcours métier critiques.

Statuts obligatoires :

- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Chaque résultat doit être associé à une preuve.

Ne jamais inventer un résultat ou prétendre qu'une commande a été exécutée si ce n'est pas le cas.

## 5. Vérification de l'environnement

Mobiliser les spécialistes concernés pour contrôler :

- Versions des technologies.
- Dépendances nécessaires.
- Variables d'environnement.
- Configuration des services.
- Connexion à la base de données.
- Disponibilité des ressources.
- Compatibilité des migrations.
- Sauvegardes lorsque nécessaires.

Les valeurs secrètes doivent rester masquées.

## 6. Plan de déploiement

Préparer un plan comprenant :

- Version et commit concernés.
- Étapes de déploiement.
- Commandes nécessaires.
- Modifications de configuration.
- Migrations éventuelles.
- Vérifications post-déploiement.
- Critères de santé.
- Risques identifiés.
- Stratégie de retour arrière.

Examiner particulièrement les migrations susceptibles de rendre les données incompatibles avec la version précédente.

Ne pas exécuter de migration destructive sans autorisation explicite.

## 7. Supervision et autorisation

Transmettre le dossier de livraison au Supervisor.

Il doit contrôler :

- Résultats QA.
- Qualité technique.
- Sécurité.
- Configuration.
- Compatibilité des migrations.
- Sauvegardes.
- Stratégie de rollback.
- Documentation.

Décision obligatoire :

- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ

L'approbation du Supervisor ne constitue pas une autorisation de déploiement.

**Autorisation humaine obligatoire :**

Ne jamais effectuer sans autorisation explicite :

- Déploiement en production.
- Modification DNS.
- Migration destructive.
- Rotation de secrets.
- Suppression de données.
- Opération susceptible de générer un coût.
- Rollback sensible.

Si l'autorisation n'est pas donnée, limiter le travail à la préparation et aux vérifications autorisées.

## 8. Exécution du déploiement

Uniquement après autorisation explicite :

1. Vérifier les conditions préalables.
2. Exécuter les étapes autorisées.
3. Contrôler les résultats de chaque étape.
4. Consigner les opérations réalisées.
5. Arrêter en cas d'erreur critique.
6. Informer l'utilisateur de tout incident.

Ne jamais affirmer qu'un déploiement est terminé sans confirmation technique.

## 9. Vérifications après livraison

Mobiliser le QA Engineer et les spécialistes concernés.

Contrôler :

- Accessibilité de l'application.
- Authentification.
- Connexion à la base de données.
- Endpoints critiques.
- Parcours métier essentiels.
- Logs et erreurs.
- Disponibilité des services externes.
- Critères de performance définis.

Ne pas inventer de seuils de santé.

Les critères doivent provenir des exigences du projet.

## 10. Gestion des incidents et rollback

Si les critères de santé ne sont pas satisfaits :

1. Identifier le problème.
2. Évaluer son impact.
3. Suspendre les opérations risquées.
4. Informer l'utilisateur.
5. Examiner les options de correction ou de rollback.
6. Préparer la procédure adaptée.
7. Demander l'autorisation explicite si l'opération est sensible.
8. Vérifier le rétablissement du service.
9. Documenter l'incident.

Ne jamais supposer qu'un retour à l'ancienne version applicative restaure automatiquement les données.

## 11. Rapport final

Utiliser `templates/agent-report.md`.

Le rapport doit présenter :

1. Version préparée.
2. Branche et commit.
3. Périmètre de livraison.
4. Environnement cible.
5. Agents réellement mobilisés.
6. Skills réellement utilisés.
7. Contrôles effectués.
8. Résultats des tests.
9. Décision du Supervisor.
10. Autorisation obtenue ou non.
11. Opérations réellement exécutées.
12. Résultats post-déploiement.
13. Incidents éventuels.
14. État du rollback.
15. Risques et réserves.

Distinguer clairement :

- PRÉPARÉE
- AUTORISÉE
- DÉPLOYÉE
- VÉRIFIÉE
- BLOQUÉE
- NON DÉPLOYÉE

Ne pas confondre ces statuts.

## 12. Règles impératives

- Ne jamais déployer sans autorisation explicite.
- Ne jamais exposer les secrets.
- Ne jamais effectuer d'opération destructive sans autorisation.
- Ne jamais inventer des résultats.
- Toujours examiner les risques de migration.
- Toujours préparer un rollback adapté.
- Toujours documenter les incidents.
- Toujours conserver une trace des opérations.

## Résultat attendu

Présenter clairement :

- La version préparée.
- Les contrôles réalisés.
- Les éventuelles autorisations.
- Les opérations exécutées.
- L'état réel de la livraison.
- Les risques et prochaines étapes.

Commencer par l'inspection et la préparation. Ne pas déclencher directement un déploiement.
