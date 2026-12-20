
# Workflow — Préparation et gestion d'une livraison

## 1. Objectif

Définir un processus standardisé pour préparer, vérifier, autoriser, déployer et contrôler une nouvelle version d'un logiciel.

Ce workflow vise à garantir :
- La stabilité de la version livrée.
- La qualité du code et des fonctionnalités.
- La sécurité des environnements.
- La protection des données.
- La traçabilité des opérations.
- La possibilité de revenir à une version stable en cas d'incident.

## 2. Agents concernés

| Agent | Responsabilité |
|---|---|
| Orchestrator | Coordonne la préparation et la livraison. |
| Laravel Specialist | Vérifie le backend et les migrations Laravel. |
| Angular Specialist | Vérifie le frontend et le build Angular. |
| MySQL Specialist | Contrôle les migrations, données et performances SQL. |
| API Specialist | Vérifie les contrats et intégrations API. |
| TypeScript Specialist | Contrôle la qualité TypeScript. |
| QA Engineer | Exécute les tests et valide les critères de livraison. |
| Supervisor | Contrôle les livrables et rend une décision de supervision. |
| UI/UX Designer | Intervient si la livraison comporte des changements d'interface importants. |
| Marketing Specialist | Intervient si la livraison nécessite une communication commerciale ou marketing. |

Les agents sont mobilisés selon le périmètre de la version.

## 3. Entrées nécessaires

- Nom et numéro de version.
- Branche concernée.
- Commit ou référence de livraison.
- Liste des fonctionnalités et corrections incluses.
- Environnement cible.
- Documentation technique.
- Résultats des tests disponibles.
- Procédure de déploiement.
- Procédure de retour arrière.

## 4. Déroulement du workflow

### Étape 1 — Cadrage de la livraison

Responsable : Orchestrator.

Actions :
- Identifier la version à livrer.
- Confirmer la branche et le commit concernés.
- Définir le périmètre de la livraison.
- Identifier l'environnement cible.
- Recenser les fonctionnalités et corrections incluses.
- Identifier les dépendances et risques connus.

Livrable : fiche de préparation de livraison.

### Étape 2 — Inspection technique

Responsable : Orchestrator et spécialistes concernés.

Actions :
- Examiner les modifications incluses.
- Vérifier la cohérence de la branche.
- Examiner les dépendances.
- Identifier les changements de configuration.
- Identifier les migrations de base de données.
- Vérifier les éventuelles incompatibilités.
- Examiner les risques de régression.

Livrable : rapport d'inspection technique.

## Consultation des Skills

Avant les contrôles techniques et la préparation de la livraison :

1. Identifier les domaines techniques concernés par la release.
2. Consulter les Skills pertinents dans `.github/skills/`.
3. Transmettre les consignes applicables aux spécialistes mobilisés.
4. Vérifier les bonnes pratiques de build, de sécurité, de base de données et d'intégration.
5. Consulter les Skills QA et supervision pour les contrôles correspondants.

Correspondances disponibles :
- Laravel : `laravel-backend-engineering`
- Angular : `angular-frontend-engineering`
- MySQL : `mysql-database-engineering`
- TypeScript : `typescript-engineering`
- API : `api-integration-engineering`
- QA : `functional-testing-qa`
- Supervision : `project-supervision`

Aucun contrôle ne doit être déclaré effectué sans preuve. La consultation d'un Skill ne constitue pas une validation de la release.

### Étape 3 — Contrôle qualité avant livraison

Responsable : QA Engineer.

Actions :
- Exécuter les tests unitaires disponibles.
- Exécuter les tests d'intégration.
- Exécuter les tests fonctionnels pertinents.
- Vérifier les parcours critiques.
- Contrôler les régressions.
- Vérifier les builds.
- Exécuter les contrôles de lint disponibles.
- Effectuer les contrôles de sécurité prévus.

Statuts obligatoires :

- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Chaque résultat doit être associé à une preuve vérifiable.

Livrable : rapport QA de pré-livraison.

### Étape 4 — Vérification de l'environnement

Responsables : spécialistes concernés.

Contrôles :

- Compatibilité des versions de PHP, Node.js et autres dépendances.
- Disponibilité des variables d'environnement nécessaires.
- Configuration des services.
- Configuration des connexions à la base de données.
- Présence des extensions et dépendances requises.
- Disponibilité des ressources nécessaires.
- Compatibilité des migrations.
- Disponibilité des sauvegardes lorsque nécessaires.

Les secrets ne doivent jamais être affichés dans les rapports ou journaux.

Livrable : rapport de conformité de l'environnement.

### Étape 5 — Préparation du déploiement

Responsable : Orchestrator.

Actions :
- Définir les étapes de déploiement.
- Identifier les opérations sensibles.
- Préparer les commandes nécessaires.
- Définir les vérifications après déploiement.
- Préparer la stratégie de retour arrière.
- Identifier les responsables des interventions.
- Définir les critères de santé du service.

Une migration doit être examinée pour déterminer sa compatibilité avec les versions précédentes et les conséquences d'un éventuel rollback.

Livrable : plan de déploiement.

### Étape 6 — Supervision et autorisation

Responsable : Supervisor.

Contrôles :
- Conformité du périmètre.
- Résultats QA.
- Sécurité.
- Préparation de l'environnement.
- Gestion des migrations.
- Sauvegardes.
- Procédure de rollback.
- Documentation.

Décision obligatoire :

- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ

**Règle d'autorisation :**

Aucun déploiement en production, changement DNS, migration destructive, rotation de secrets ou opération susceptible d'engendrer un coût ne doit être exécuté sans autorisation explicite.

L'approbation du Supervisor ne remplace pas l'autorisation humaine requise.

Livrable : décision de supervision et autorisation éventuelle.

### Étape 7 — Exécution du déploiement

Responsable : Orchestrator, uniquement après autorisation.

Actions :
- Exécuter les opérations autorisées.
- Respecter l'ordre du plan de déploiement.
- Vérifier chaque étape.
- Surveiller les erreurs.
- Consigner les opérations réalisées.
- Arrêter la procédure en cas de problème critique.

Ne jamais prétendre qu'un déploiement a réussi sans confirmation technique.

Livrable : journal d'exécution du déploiement.

### Étape 8 — Vérifications après livraison

Responsable : QA Engineer avec les spécialistes concernés.

Actions :
- Vérifier le statut du déploiement.
- Vérifier l'accessibilité de l'application.
- Contrôler les parcours critiques.
- Vérifier les connexions aux services.
- Contrôler les logs et erreurs.
- Vérifier les performances essentielles.
- Contrôler les fonctionnalités nouvellement livrées.

Les vérifications doivent respecter les limites de l'environnement et ne pas exposer de données sensibles.

Livrable : rapport de vérification post-déploiement.

### Étape 9 — Gestion des incidents et rollback

Responsables : Orchestrator et spécialistes concernés.

Si les critères de santé ne sont pas satisfaits :

1. Identifier précisément l'anomalie.
2. Évaluer son impact.
3. Suspendre les opérations risquées.
4. Informer l'utilisateur.
5. Examiner les options de correction ou de retour arrière.
6. Préparer la procédure adaptée.
7. Demander l'autorisation explicite avant toute opération de rollback sensible.
8. Vérifier le rétablissement du service.
9. Documenter l'incident.

Le rollback doit prendre en compte les changements de base de données, les fichiers, les configurations et les services concernés.

Un retour à une ancienne version applicative ne garantit pas à lui seul la restauration des données.

Livrable : rapport d'incident et de retour arrière, si applicable.

### Étape 10 — Clôture et documentation

Responsable : Orchestrator.

Actions :
- Enregistrer le numéro de version.
- Identifier le commit livré.
- Documenter l'environnement cible.
- Lister les modifications livrées.
- Présenter les résultats des contrôles.
- Documenter les incidents éventuels.
- Mentionner les réserves et risques restants.
- Mettre à jour la documentation technique.

Utiliser `templates/agent-report.md`.

Le rapport doit distinguer les opérations préparées, autorisées, exécutées et effectivement vérifiées.

## 5. Critères de santé après livraison

Les critères doivent être adaptés au projet.

Exemples :
- Application accessible.
- Authentification opérationnelle.
- Connexion à la base de données fonctionnelle.
- Endpoints critiques disponibles.
- Absence d'erreurs bloquantes.
- Parcours métier essentiels opérationnels.
- Taux d'erreurs conforme aux seuils définis.
- Services externes nécessaires disponibles.

Aucun seuil numérique ne doit être inventé : il doit être défini selon les exigences du projet.

## 6. Conditions de validation de la livraison

Une livraison peut être considérée comme validée lorsque :

- La version et le commit sont identifiés.
- Les contrôles préalables sont effectués.
- Les tests pertinents sont vérifiés.
- Les autorisations nécessaires sont obtenues.
- Le déploiement est confirmé, s'il a été autorisé et exécuté.
- Les critères de santé sont satisfaits.
- Les réserves éventuelles sont documentées.
- Le rapport final est disponible.

Si le déploiement n'a pas été autorisé ou exécuté, le statut doit clairement indiquer que la livraison est préparée, mais non déployée.

## 7. Règles fondamentales

- Ne jamais déployer en production sans autorisation explicite.
- Ne jamais exposer les secrets.
- Ne jamais effectuer de migration destructive sans autorisation.
- Toujours prévoir une stratégie de retour arrière adaptée.
- Ne jamais confondre préparation et exécution.
- Ne jamais inventer des résultats de tests ou de déploiement.
- Toujours documenter les incidents.
- Privilégier les déploiements contrôlés et vérifiables.
