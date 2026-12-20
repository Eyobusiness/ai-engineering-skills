# AI Engineering Skills Library

**Bibliothèque portable d'agents IA, de compétences et de workflows pour l'ingénierie logicielle.**

## 1. Présentation

AI Engineering Skills Library est un environnement modulaire conçu pour organiser, standardiser et coordonner le travail d'assistants et d'agents IA spécialisés dans le développement logiciel.

Le projet vise à constituer une équipe d'agents capables de collaborer sur des missions techniques : analyse, conception, développement, intégration API, gestion des bases de données, tests, supervision et documentation.

L'environnement d'exécution actuel est **Visual Studio Code avec GitHub Copilot**.

L'architecture est conçue pour favoriser la portabilité et permettre, à terme, l'adaptation à d'autres environnements IA.

## 2. Objectifs du projet

- Centraliser les compétences techniques dans une bibliothèque réutilisable.
- Organiser une équipe d'agents IA spécialisés.
- Coordonner les interventions avec un Orchestrator.
- Contrôler les résultats avec un QA Engineer et un Supervisor.
- Standardiser les processus de développement.
- Produire des livrables structurés et vérifiables.
- Faciliter la maintenance et l'évolution des compétences.
- Rendre l'environnement réutilisable sur plusieurs projets.

## 3. Principes d'architecture

### Portabilité

Les compétences et les processus sont documentés principalement en Markdown avec YAML frontmatter lorsque nécessaire.

### Modularité

Chaque compétence possède son propre dossier et son fichier `SKILL.md`.

### Spécialisation

Chaque agent possède un domaine d'expertise et des responsabilités définies.

### Orchestration

L'Orchestrator analyse les demandes, sélectionne les spécialistes et coordonne les interventions.

### Supervision indépendante

Le Supervisor examine les livrables et formule une décision de contrôle.

### Traçabilité

Les agents doivent distinguer les faits observés, les hypothèses, les actions réalisées et les résultats vérifiés.

### Sécurité

Aucun secret ne doit être enregistré dans Git. Les opérations sensibles et destructives nécessitent une autorisation explicite.

### Validation humaine

Les décisions importantes restent soumises à l'autorisation humaine lorsque cela est nécessaire.

## 4. Architecture générale

Le système comprend deux niveaux complémentaires.

### A. Bibliothèque portable

Les répertoires racine contiennent les ressources de référence :

- `agents/` : définitions générales des agents.
- `skills/` : bibliothèque de compétences techniques.
- `workflows/` : processus de travail.
- `templates/` : modèles de livrables.

### B. Intégration GitHub Copilot

Le répertoire `.github/` contient les ressources destinées à VS Code :

- `agents/` : agents personnalisés Copilot.
- `skills/` : compétences accessibles aux agents.
- `prompts/` : commandes et processus réutilisables.
- `copilot-instructions.md` : instructions globales du dépôt.

## 5. Équipe des agents IA

Le système comprend dix agents spécialisés.

| Agent | Responsabilité principale |
|---|---|
| Orchestrator | Analyse, planification et coordination. |
| Supervisor | Contrôle technique et validation des livrables. |
| Laravel Specialist | Backend Laravel et PHP. |
| Angular Specialist | Frontend Angular. |
| MySQL Specialist | Conception et optimisation SQL. |
| TypeScript Specialist | Qualité et architecture TypeScript. |
| API Specialist | API REST, authentification et intégrations. |
| QA Engineer | Tests et assurance qualité. |
| UI/UX Designer | Conception des interfaces et expérience utilisateur. |
| Marketing Specialist | Stratégie marketing et commercialisation. |

Les agents spécialisés sont mobilisés selon les besoins de chaque mission.

## 6. Bibliothèque des compétences

Neuf compétences techniques et fonctionnelles sont actuellement intégrées :

| Domaine | Compétence |
|---|---|
| Backend | Laravel |
| Frontend | Angular |
| Base de données | MySQL |
| Langage | TypeScript |
| Intégration | API Integration |
| Qualité | Functional Testing |
| Design | UI/UX Design |
| Business | Digital Marketing |
| Opérations | Project Supervision |

Chaque compétence est organisée autour d'un fichier `SKILL.md`.

Les agents doivent charger uniquement les compétences pertinentes pour leur mission.

## 7. Workflows disponibles

Trois processus de travail sont définis.

### Feature Development

`workflows/feature-development.md`

Processus de développement d'une nouvelle fonctionnalité : cadrage, inspection, conception, implémentation, tests et supervision.

### Bug Fix

`workflows/bug-fix.md`

Processus de diagnostic, reproduction, analyse de la cause racine, correction et validation des anomalies.

### Release

`workflows/release.md`

Processus de préparation, contrôle, autorisation, déploiement et vérification des livraisons.

## 8. Prompts GitHub Copilot

Les prompts exécutables sont disponibles dans `.github/prompts/`.

| Prompt | Utilisation |
|---|---|
| `feature-development.prompt.md` | Piloter le développement d'une fonctionnalité. |
| `bug-fix.prompt.md` | Piloter la correction d'un bug. |
| `release.prompt.md` | Préparer et encadrer une livraison. |

Ils constituent des points d'entrée réutilisables depuis Copilot Chat dans VS Code.

Leur fonctionnement dépend des capacités disponibles dans l'environnement Copilot et de la configuration des agents.

## 9. Templates disponibles

Le dossier `templates/` contient trois modèles de référence.

| Template | Fonction |
|---|---|
| `agent-report.md` | Rapport d'intervention d'un agent. |
| `bug-report.md` | Fiche de gestion des anomalies. |
| `task.md` | Fiche de mission et suivi des tâches. |

Ces modèles permettent d'uniformiser les livrables et de conserver une trace des interventions.

## 10. Installation et environnement

### Prérequis

- Windows, Linux ou macOS.
- Visual Studio Code.
- Git.
- GitHub Copilot avec prise en charge des agents personnalisés et des prompts.

### Récupération du projet

```bash
git clone https://github.com/Eyobusiness/ai-engineering-skills.git
```

Ouvrir ensuite le dossier du projet dans VS Code.

### Configuration

1. Ouvrir le dépôt dans VS Code.
2. Vérifier le dossier `.github/`.
3. Examiner `copilot-instructions.md`.
4. Vérifier les agents personnalisés.
5. Vérifier les skills.
6. Configurer les outils de délégation disponibles.
7. Ouvrir Copilot Chat.
8. Vérifier la disponibilité des prompts.

Les fonctionnalités de délégation dépendent de la version de VS Code, de GitHub Copilot et des outils activés.

## 11. Utilisation

Le processus général recommandé est le suivant :

1. Formuler une demande.
2. Lancer le prompt adapté.
3. Laisser l'Orchestrator analyser le besoin.
4. Identifier les agents et compétences nécessaires.
5. Organiser les délégations.
6. Examiner les résultats des spécialistes.
7. Effectuer les tests avec le QA Engineer.
8. Soumettre les livrables au Supervisor.
9. Produire le rapport final.

Une délégation ne signifie pas automatiquement que le travail a été exécuté. Les résultats doivent être effectivement reçus et vérifiés.

## 12. Sécurité et gouvernance

Les règles suivantes sont obligatoires :

- Ne jamais exposer les secrets.
- Ne jamais inventer les résultats des tests.
- Ne jamais prétendre qu'une délégation a réussi sans preuve.
- Ne jamais effectuer une opération destructive sans autorisation.
- Ne jamais déployer en production sans autorisation explicite.
- Préserver les modifications préexistantes de l'utilisateur.
- Documenter les risques et les blocages.
- Distinguer les faits des hypothèses.

## 13. État actuel du projet

Le socle initial comprend :

- 10 agents personnalisés.
- 9 compétences.
- 3 workflows documentés.
- 3 prompts GitHub Copilot.
- 3 templates de livrables.
- Instructions globales pour Copilot.

**État de maturité :** structure initiale construite. La validation opérationnelle de la collaboration entre agents, des délégations et des processus complets reste à effectuer.

## 14. Évolutions envisagées

Les prochaines évolutions pourront inclure :

- Documentation technique complète.
- Protocole de communication entre agents.
- Système de suivi des missions.
- Gestion avancée des dépendances.
- Tests automatisés des agents.
- Contrôle de cohérence des skills.
- Nouveaux agents spécialisés.
- Adaptation à d'autres environnements IA.
- Intégration de workflows DevOps et CI/CD.

## 15. Contribution

Toute nouvelle compétence, tout nouvel agent ou workflow doit respecter :

- Les conventions du dépôt.
- Les principes de modularité.
- Les règles de sécurité.
- Les responsabilités définies.
- Les exigences de traçabilité.
- La documentation des changements.

Chaque évolution doit être vérifiable avant d'être considérée comme intégrée.

## 16. Licence

À définir selon les conditions de distribution et de réutilisation retenues pour le projet.

---

**AI Engineering Skills Library — Construire une équipe d'agents IA spécialisés, coordonnés et contrôlables pour l'ingénierie logicielle.**