# Agent Task Registry — Registre de suivi des missions

**Version :** 1.0  
**Statut :** Standard de suivi  
**Responsable :** Orchestrator

## 1. Objectif

Le registre de suivi des missions permet de centraliser les informations relatives aux tâches confiées aux agents IA.

Il permet de suivre :
- Les missions créées.
- Les agents responsables.
- Les délégations.
- Les dépendances.
- Les résultats reçus.
- Les blocages.
- Les validations QA.
- Les décisions du Supervisor.
- Les clôtures.

Ce document définit un modèle de suivi. Il ne constitue pas automatiquement une base de données ni un mécanisme de persistance.

## 2. Règles de gestion

1. Chaque mission importante doit posséder un identifiant unique.
2. Chaque mission doit avoir un objectif précis.
3. Chaque mission doit avoir un responsable identifié.
4. Chaque délégation doit être traçable.
5. Les dépendances doivent être documentées.
6. Les résultats doivent être vérifiés avant clôture.
7. Les blocages doivent être signalés.
8. Les validations doivent être explicites.
9. Les informations non confirmées doivent être identifiées comme telles.
10. Les missions terminées doivent conserver leur historique.

## 3. Convention des identifiants

Format recommandé :

| Type | Format | Exemple |
|---|---|---|
| Tâche | TASK-YYYYMMDD-XXX | TASK-20261220-001 |
| Bug | BUG-YYYYMMDD-XXX | BUG-20261220-001 |
| Livraison | REL-YYYYMMDD-XXX | REL-20261220-001 |

Les identifiants doivent être uniques dans le périmètre de suivi.

Ne jamais supposer qu'un identifiant est enregistré durablement sans mécanisme de stockage approprié.

## 4. Cycle de vie d'une mission

| Statut | Description |
|---|---|
| À FAIRE | Mission créée mais non commencée. |
| PLANIFIÉE | Mission intégrée au plan de travail. |
| EN COURS | Travail effectivement commencé. |
| EN ATTENTE | Dépendance ou information attendue. |
| BLOQUÉE | Progression impossible. |
| PARTIELLEMENT RÉALISÉE | Une partie du travail est effectuée. |
| TERMINÉE | Travail réalisé et compte rendu transmis. |
| VALIDÉE | Résultat accepté après les contrôles requis. |
| REJETÉE | Résultat non accepté. |
| ANNULÉE | Mission abandonnée avec justification. |

Une mission TERMINÉE n'est pas automatiquement VALIDÉE.

## 5. Registre principal des missions

| ID | Mission | Agent responsable | Priorité | Statut | Date de création | Échéance |
|---|---|---|---|---|---|---|
| | | | | | | |

Ce tableau constitue la vue générale des missions.

## 6. Registre des délégations

| ID mission | Agent destinataire | Objectif délégué | Date d'envoi | Résultat reçu | Statut |
|---|---|---|---|---|---|
| | | | | | |

Une délégation doit être considérée comme reçue uniquement lorsqu'une confirmation est disponible.

Un résultat doit être examiné avant d'être considéré comme exploitable.

## 7. Gestion des dépendances

| ID mission | Dépend de | Type de dépendance | Statut |
|---|---|---|---|
| | | | |

Types possibles :
- Technique.
- Fonctionnelle.
- Validation.
- Autorisation.
- Ressource externe.

Une tâche dépendante ne doit pas commencer avant la satisfaction de ses prérequis.

## 8. Registre des blocages

| ID | Mission concernée | Description du blocage | Impact | Responsable | Action proposée | Statut |
|---|---|---|---|---|---|---|
| | | | | | | |

Tout blocage doit être accompagné d'une description et d'une action proposée.

## 9. Suivi QA

| ID mission | QA mobilisé | Tests exécutés | Résultat QA | Preuve |
|---|---|---|---|---|
| | | | | |

Statuts QA :
- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Ne jamais renseigner RÉUSSI sans preuve d'exécution.

## 10. Suivi de supervision

| ID mission | Supervisor mobilisé | Décision | Réserves | Date |
|---|---|---|---|---|
| | | | | |

Décisions :
- APPROUVÉ
- APPROUVÉ AVEC RÉSERVES
- À CORRIGER
- BLOQUÉ
- NON ÉVALUÉ

## 11. Historique des événements

| Date | ID mission | Intervenant | Événement | Résultat |
|---|---|---|---|---|
| | | | | |

Exemples :
- Création d'une mission.
- Attribution à un spécialiste.
- Réception d'un résultat.
- Début des tests.
- Détection d'un blocage.
- Décision du Supervisor.
- Clôture.

L'historique doit être mis à jour au fil des événements réellement observés.

## 12. Clôture d'une mission

Avant de clôturer une mission, vérifier :

- [ ] L'objectif a été traité.
- [ ] Les critères d'acceptation ont été examinés.
- [ ] Les livrables ont été transmis.
- [ ] Les résultats QA sont documentés.
- [ ] La supervision a été effectuée lorsque nécessaire.
- [ ] Les réserves sont documentées.
- [ ] Le rapport final est disponible.
- [ ] Les tâches restantes sont identifiées.

## 13. Rapport de synthèse

À la fin d'une période ou d'une mission, l'Orchestrator peut produire :

- Nombre de missions créées.
- Nombre de missions terminées.
- Nombre de missions validées.
- Nombre de missions bloquées.
- Nombre de missions en attente.
- Nombre de corrections demandées.
- Principaux risques.
- Actions prioritaires.

Les indicateurs doivent être calculés à partir de données réellement enregistrées.

## 14. Persistance et limites

Ce registre peut être utilisé comme document Markdown pour un suivi manuel ou comme spécification pour un futur système de gestion des missions.

Il ne garantit pas :
- Une synchronisation automatique entre agents.
- Une conservation automatique des événements.
- Une gestion transactionnelle des tâches.
- Une attribution automatique des missions.
- Une mise à jour en temps réel.

Ces capacités nécessiteront une intégration technique avec un système de stockage ou un outil de gestion de tâches.

## 15. Documents associés

- `AGENTS.md` : gouvernance générale.
- `docs/agent-communication-protocol.md` : protocole de communication.
- `templates/task.md` : fiche de mission.
- `templates/agent-report.md` : rapport d'intervention.
- `templates/bug-report.md` : fiche de gestion des anomalies.

---

**AI Engineering Skills Library — Registre de suivi et de traçabilité des missions multi-agents.**