
# Workflow — Développement d'une fonctionnalité

## 1. Objectif

Définir un processus standardisé pour analyser, concevoir, développer, tester et livrer une nouvelle fonctionnalité dans un projet logiciel.

Ce workflow doit garantir :
- La cohérence avec l'architecture existante.
- La collaboration entre les agents spécialisés.
- La qualité et la sécurité du code.
- La validation des critères d'acceptation.
- La traçabilité des décisions et des modifications.

## 2. Agents concernés

| Agent | Responsabilité |
|---|---|
| Orchestrator | Coordonne l'ensemble du processus et distribue les tâches. |
| Laravel Specialist | Développe les fonctionnalités backend Laravel/PHP. |
| Angular Specialist | Développe les interfaces et fonctionnalités Angular. |
| MySQL Specialist | Conçoit et optimise les structures de données. |
| API Specialist | Définit et contrôle les contrats et intégrations API. |
| TypeScript Specialist | Garantit la qualité du code TypeScript. |
| UI/UX Designer | Analyse l'expérience utilisateur et les interfaces. |
| QA Engineer | Définit et exécute les tests. |
| Supervisor | Contrôle la qualité globale et valide les livrables. |
| Marketing Specialist | Intervient uniquement si la fonctionnalité comporte un enjeu marketing ou commercial. |

Les agents spécialisés sont mobilisés selon les besoins réels du projet. Tous ne doivent pas intervenir systématiquement.

## 3. Entrées nécessaires

- Besoin métier et utilisateurs concernés.
- Projet et branche de travail.
- Critères d'acceptation.
- Contraintes techniques et de sécurité.
- Éventuelles maquettes et documentations.
- Dépendances avec les fonctionnalités existantes.

Si des informations essentielles manquent, l'Orchestrator doit demander des précisions avant de lancer l'implémentation.

## 4. Déroulement du workflow

### Étape 1 — Cadrage

Responsable : Orchestrator.

Actions :
- Comprendre le besoin.
- Identifier les utilisateurs concernés.
- Définir les objectifs fonctionnels.
- Formaliser les critères d'acceptation.
- Identifier les contraintes et les risques.

Livrable : description fonctionnelle validée.

### Étape 2 — Inspection technique

Responsable : Orchestrator avec les spécialistes concernés.

Actions :
- Examiner la structure du projet.
- Identifier les technologies et leurs versions.
- Étudier les conventions existantes.
- Identifier les composants et services concernés.
- Repérer les dépendances et risques de régression.
- Consulter la documentation technique disponible.

Livrable : diagnostic technique.

### Étape 3 — Routage et délégation

Responsable : Orchestrator.

Actions :
- Identifier les compétences nécessaires.
- Identifier les Skills pertinents dans `.github/skills/`.
- Consulter leurs instructions avant l'implémentation.
- Transmettre les consignes utiles aux spécialistes concernés.
- Vérifier que les conventions des Skills sont respectées.
- Signaler tout Skill indisponible ou non consulté.
- Sélectionner les agents spécialisés.
- Définir les tâches et leurs responsabilités.
- Préciser les dépendances entre les tâches.
- Définir les livrables attendus.

La délégation doit être explicite et vérifiable. Une tâche ne doit pas être considérée comme exécutée simplement parce qu'elle a été confiée à un agent.

Livrable : plan de travail et répartition des tâches.

### Étape 4 — Conception technique

Responsables : spécialistes concernés.

Actions :
- Définir l'architecture de la fonctionnalité.
- Définir les contrats API.
- Définir les structures de données.
- Identifier les permissions et règles métier.
- Définir les composants frontend.
- Identifier les impacts sur les fonctionnalités existantes.
- Prévoir les stratégies de validation et de gestion des erreurs.

Le Supervisor examine la cohérence de la conception avant les modifications importantes.

Livrable : plan technique validé.

### Étape 5 — Implémentation

Responsables : agents spécialisés.

Actions :
- Développer les composants backend et frontend nécessaires.
- Appliquer les conventions du projet.
- Respecter les principes de sécurité.
- Éviter les modifications sans rapport avec la fonctionnalité.
- Ajouter les validations nécessaires.
- Documenter les changements importants.

L'Orchestrator coordonne les travaux et contrôle leur cohérence.

Aucune opération destructive ou modification risquant de compromettre les données ne doit être effectuée sans autorisation explicite.

Livrable : fonctionnalité implémentée.

### Étape 6 — Assurance qualité et tests

Responsable : QA Engineer.

Actions :
- Définir les scénarios de tests.
- Vérifier les critères d'acceptation.
- Exécuter les tests unitaires.
- Exécuter les tests d'intégration.
- Exécuter les tests fonctionnels.
- Vérifier les éventuelles régressions.
- Contrôler les erreurs et cas limites.
- Documenter les anomalies détectées.

Chaque test doit avoir un statut explicite :

- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Aucun test ne doit être déclaré réussi sans preuve de son exécution.

Livrable : rapport QA.

### Étape 7 — Supervision technique

Responsable : Supervisor.

Contrôles :
- Conformité aux exigences.
- Cohérence architecturale.
- Qualité et maintenabilité du code.
- Sécurité des modifications.
- Résultats des tests.
- Absence de régression connue.
- Qualité de la documentation.

Décision obligatoire :

- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ

En cas de correction, l'Orchestrator renvoie les éléments concernés aux agents compétents.

Livrable : rapport de supervision.

### Étape 8 — Documentation

Responsable : Orchestrator avec les spécialistes concernés.

Actions :
- Mettre à jour la documentation technique.
- Documenter les endpoints et contrats API concernés.
- Documenter les paramètres nécessaires.
- Mettre à jour les instructions d'installation si nécessaire.
- Documenter les changements importants.

Livrable : documentation actualisée.

### Étape 9 — Livraison

Responsable : Orchestrator.

Avant la livraison, vérifier :
- Les critères d'acceptation.
- Les résultats QA.
- La décision du Supervisor.
- La documentation.
- Les fichiers modifiés.
- Les risques et réserves restantes.

Produire un rapport final à partir de `templates/agent-report.md`.

Le rapport doit mentionner uniquement les opérations réellement effectuées et les vérifications réellement réalisées.

## 5. Gestion des blocages

En cas de difficulté :

1. Identifier précisément le blocage.
2. Déterminer l'agent compétent.
3. Transmettre les éléments nécessaires.
4. Proposer une solution argumentée.
5. Demander une décision humaine si une autorisation est nécessaire.

L'Orchestrator ne doit jamais masquer un blocage ou inventer un résultat.

## 6. Conditions de validation

Une fonctionnalité est considérée comme terminée lorsque :

- Les critères d'acceptation sont vérifiés.
- Les tests pertinents sont exécutés.
- Les anomalies bloquantes sont corrigées.
- Le Supervisor a rendu sa décision.
- Les réserves éventuelles sont documentées et acceptées.
- Le rapport final est disponible.

Une fonctionnalité non entièrement vérifiée doit être présentée comme incomplète ou livrée avec réserves, selon la décision obtenue.

## 7. Règles fondamentales

- Ne jamais modifier inutilement l'architecture existante.
- Ne jamais inventer des résultats de tests.
- Ne jamais exposer les secrets et données sensibles.
- Ne jamais effectuer d'opération destructive sans autorisation.
- Ne jamais confondre délégation et exécution effective.
- Conserver la traçabilité des décisions.
- Privilégier les changements ciblés et vérifiables.
