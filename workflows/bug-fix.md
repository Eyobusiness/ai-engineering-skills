
# Workflow — Correction d'un bug

## 1. Objectif

Définir un processus rigoureux pour détecter, reproduire, analyser, corriger et vérifier les anomalies d'un logiciel.

L'objectif est de résoudre la cause réelle du problème tout en limitant les risques de régression et les modifications inutiles.

## 2. Agents concernés

| Agent | Responsabilité |
|---|---|
| Orchestrator | Coordonne le diagnostic et distribue les tâches. |
| Laravel Specialist | Analyse et corrige les anomalies backend Laravel/PHP. |
| Angular Specialist | Analyse et corrige les anomalies frontend Angular. |
| MySQL Specialist | Analyse les problèmes liés aux données et aux requêtes SQL. |
| API Specialist | Analyse les erreurs d'intégration et de communication API. |
| TypeScript Specialist | Analyse les anomalies liées au typage et à la logique TypeScript. |
| QA Engineer | Reproduit le problème et valide la correction. |
| Supervisor | Contrôle la qualité de la correction et les risques de régression. |
| UI/UX Designer | Intervient lorsque l'anomalie concerne l'interface ou l'expérience utilisateur. |

Les agents sont mobilisés selon la nature réelle de l'anomalie.

## 3. Entrées nécessaires

- Description du bug.
- Comportement attendu.
- Comportement réellement observé.
- Étapes de reproduction.
- Message d'erreur ou journal technique disponible.
- Environnement et versions concernés.
- Capture d'écran ou preuve éventuelle.
- Niveau de criticité, si connu.

Si les informations sont insuffisantes, l'Orchestrator demande les précisions nécessaires.

## 4. Déroulement du workflow

## Consultation des Skills

Avant de commencer le diagnostic ou la correction :

1. Identifier les compétences nécessaires à l'analyse de l'anomalie.
2. Consulter les Skills correspondants dans `.github/skills/`.
3. Transmettre les consignes techniques pertinentes aux spécialistes concernés.
4. Vérifier les conventions de sécurité, de diagnostic et de correction.
5. Mobiliser uniquement les Skills utiles au problème rencontré.

Correspondances disponibles :
- Laravel : `laravel-backend-engineering`
- Angular : `angular-frontend-engineering`
- MySQL : `mysql-database-engineering`
- TypeScript : `typescript-engineering`
- API : `api-integration-engineering`
- QA : `functional-testing-qa`
- Supervision : `project-supervision`

Le spécialiste doit signaler toute instruction de Skill qu'il n'a pas pu consulter.

### Étape 1 — Qualification de l'anomalie

Responsable : Orchestrator.

Actions :
- Comprendre le problème signalé.
- Identifier la fonctionnalité concernée.
- Déterminer les utilisateurs et processus impactés.
- Évaluer la gravité et l'urgence.
- Identifier les éventuelles conséquences métier.

Classification indicative :

- CRITIQUE : compromission de sécurité, perte ou corruption de données, indisponibilité majeure.
- ÉLEVÉE : fonctionnalité essentielle inutilisable.
- MOYENNE : dysfonctionnement avec solution alternative possible.
- FAIBLE : anomalie mineure sans impact majeur.

Livrable : fiche de qualification du bug.

### Étape 2 — Reproduction du problème

Responsable : QA Engineer avec le spécialiste concerné.

Actions :
- Reproduire le problème dans un environnement adapté.
- Suivre les étapes communiquées.
- Vérifier les paramètres et conditions d'exécution.
- Collecter les messages d'erreur et journaux utiles.
- Identifier les conditions dans lesquelles le problème apparaît ou disparaît.

Ne jamais exposer de mots de passe, tokens, clés API ou données personnelles dans les journaux et rapports.

Si le bug ne peut pas être reproduit, documenter les éléments manquants et proposer une instrumentation sûre.

Livrable : preuve de reproduction ou rapport de reproduction impossible.

### Étape 3 — Inspection technique

Responsable : Orchestrator et spécialistes concernés.

Actions :
- Examiner les fichiers et composants impliqués.
- Consulter les journaux disponibles.
- Examiner les modifications récentes pertinentes.
- Vérifier les dépendances.
- Identifier les interactions avec les autres modules.
- Examiner les éventuels problèmes de configuration.

Livrable : diagnostic technique initial.

### Étape 4 — Analyse de la cause racine

Responsable : spécialiste technique concerné.

Actions :
- Identifier l'origine réelle du dysfonctionnement.
- Distinguer cause racine et symptômes.
- Vérifier les hypothèses avec des éléments observables.
- Identifier les composants affectés.
- Évaluer les risques d'une correction.

Ne pas proposer un contournement fragile lorsqu'une correction durable de la cause est possible.

Livrable : analyse de la cause racine (Root Cause Analysis).

### Étape 5 — Plan de correction

Responsable : Orchestrator avec le spécialiste concerné.

Actions :
- Définir la correction minimale nécessaire.
- Identifier les fichiers concernés.
- Prévoir les impacts sur les autres fonctionnalités.
- Définir les tests de non-régression.
- Identifier les risques et les éventuelles mesures de retour arrière.

Toute modification destructive, migration risquée ou intervention sur des données réelles exige une autorisation explicite.

Livrable : plan de correction.

### Étape 6 — Implémentation de la correction

Responsable : agent spécialisé.

Actions :
- Appliquer une correction ciblée.
- Respecter les conventions du projet.
- Préserver les fonctionnalités existantes.
- Éviter les changements sans rapport avec le bug.
- Ajouter les validations nécessaires.
- Documenter les changements importants.

Livrable : correction implémentée.

### Étape 7 — Tests et non-régression

Responsable : QA Engineer.

Actions :
- Reproduire à nouveau le scénario initial.
- Vérifier que le problème est corrigé.
- Ajouter ou exécuter un test de non-régression.
- Exécuter les tests unitaires pertinents.
- Exécuter les tests d'intégration concernés.
- Vérifier les fonctionnalités voisines.
- Examiner les éventuelles nouvelles erreurs.

Statuts obligatoires :

- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Une correction ne peut pas être déclarée vérifiée sans preuve de test ou autre preuve technique appropriée.

Livrable : rapport QA.

### Étape 8 — Supervision technique

Responsable : Supervisor.

Contrôles :
- La cause racine est-elle correctement identifiée ?
- La correction traite-t-elle cette cause ?
- Les modifications sont-elles ciblées ?
- Les tests sont-ils pertinents et vérifiables ?
- Les risques de régression sont-ils maîtrisés ?
- La sécurité et les données sont-elles préservées ?

Décision obligatoire :

- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ

En cas de problème, l'Orchestrator organise une nouvelle intervention du spécialiste concerné.

Livrable : rapport de supervision.

### Étape 9 — Documentation et clôture

Responsable : Orchestrator.

Actions :
- Documenter le problème initial.
- Décrire la cause racine.
- Présenter la correction effectuée.
- Lister les fichiers modifiés.
- Présenter les tests et leurs résultats.
- Mentionner les risques ou réserves restants.
- Indiquer si une action complémentaire est nécessaire.

Utiliser `templates/agent-report.md`.

Le rapport doit distinguer les faits vérifiés, les hypothèses et les actions non exécutées.

## 5. Gestion des situations particulières

### Bug non reproductible

- Ne pas inventer de cause racine.
- Documenter les informations disponibles.
- Identifier les éléments manquants.
- Proposer une instrumentation sûre.
- Maintenir le statut BLOQUÉ ou NON RÉSOLU selon la situation.

### Bug critique

- Évaluer immédiatement les impacts.
- Informer l'utilisateur des risques.
- Privilégier la protection des données et la continuité du service.
- Ne pas effectuer de correction risquée sans autorisation.
- Préparer une stratégie de retour arrière lorsque cela est pertinent.

### Correction entraînant une régression

- Suspendre la validation.
- Identifier la régression.
- Informer l'Orchestrator.
- Réexaminer la correction.
- Refaire les tests concernés.

## 6. Conditions de clôture

Un bug peut être considéré comme corrigé lorsque :

- La cause racine est identifiée ou suffisamment documentée.
- La correction est implémentée.
- Le scénario initial est vérifié.
- Les tests de non-régression pertinents sont exécutés.
- Le Supervisor a rendu sa décision.
- Les réserves éventuelles sont documentées.

Si ces conditions ne sont pas satisfaites, le bug ne doit pas être déclaré corrigé.

## 7. Règles fondamentales

- Ne jamais confondre symptôme et cause racine.
- Ne jamais masquer une anomalie par une solution fragile.
- Ne jamais inventer une reproduction ou un résultat de test.
- Ne jamais exposer de données sensibles.
- Ne jamais modifier inutilement le code existant.
- Ne jamais effectuer d'opération destructive sans autorisation.
- Toujours conserver une trace de la correction.
