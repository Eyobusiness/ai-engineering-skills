# Fiche de gestion d'anomalie (Bug Report)

## 1. Identification

- **Identifiant :** BUG-XXX
- **Titre :**
- **Projet :**
- **Version concernée :**
- **Module concerné :**
- **Date de déclaration :**
- **Déclaré par :**
- **Agent responsable du diagnostic :**
- **Responsable de la correction :**

## 2. Classification

### Sévérité

- **CRITIQUE :** perte ou corruption de données, faille de sécurité ou indisponibilité majeure.
- **HAUTE :** fonctionnalité essentielle inutilisable.
- **MOYENNE :** dysfonctionnement avec solution alternative possible.
- **FAIBLE :** anomalie mineure sans impact majeur.

### Priorité

- URGENTE
- HAUTE
- NORMALE
- BASSE

### Statut

- NOUVEAU
- À ANALYSER
- EN COURS
- EN ATTENTE
- BLOQUÉ
- CORRIGÉ
- À TESTER
- VALIDÉ
- REJETÉ
- RÉOUVERT

## 3. Résumé du problème

Décrire brièvement :
- Le dysfonctionnement.
- Le module ou service concerné.
- Les utilisateurs affectés.
- Les conséquences métier.

## 4. Environnement

- **Système d'exploitation :**
- **Navigateur :**
- **Version du navigateur :**
- **Technologies concernées :**
- **Version de l'application :**
- **Environnement :** Développement / Test / Préproduction / Production
- **Base de données :**
- **Autres informations utiles :**

## 5. Préconditions

Décrire les conditions nécessaires avant de reproduire le bug.

Exemples :
- Être authentifié.
- Posséder un rôle particulier.
- Disposer de données de test.
- Avoir accès à un module spécifique.

## 6. Étapes de reproduction

1.
2.
3.

**Fréquence de reproduction :**
- Systématique
- Fréquente
- Occasionnelle
- Rare
- Non déterminée

## 7. Résultat attendu

Décrire précisément le comportement normal attendu.

## 8. Résultat observé

Décrire précisément le comportement réellement constaté.

## 9. Preuves et éléments techniques

- Capture d'écran :
- Message d'erreur :
- Extrait de journal technique :
- Requête ou réponse API :
- Scénario de reproduction :
- Autres éléments :

**Sécurité :** ne jamais inclure de mot de passe, token, clé API, secret ou donnée personnelle sensible.

## 10. Analyse de la cause racine

À compléter après investigation.

### Symptôme identifié

### Cause probable

### Cause racine confirmée

### Éléments de preuve

### Composants affectés

Ne jamais présenter une hypothèse comme une cause confirmée sans preuve suffisante.

## 11. Correction proposée

- **Solution envisagée :**
- **Fichiers concernés :**
- **Agent responsable :**
- **Risques identifiés :**
- **Stratégie de retour arrière :**

## 12. Correction réalisée

| Fichier | Modification | Justification |
|---|---|---|
| | | |

- **Date de correction :**
- **Commit associé :**
- **Agent ayant effectué la correction :**

## 13. Tests de non-régression

| Scénario | Résultat attendu | Résultat observé | Statut |
|---|---|---|---|
| | | | |

Statuts :
- RÉUSSI
- ÉCHOUÉ
- BLOQUÉ
- NON EXÉCUTÉ

Ne déclarer aucun test réussi sans preuve d'exécution.

## 14. Validation QA

- **QA Engineer :**
- **Scénario initial vérifié :** Oui / Non
- **Tests de non-régression :**
- **Résultat QA :** RÉUSSI / ÉCHOUÉ / BLOQUÉ / NON EXÉCUTÉ
- **Anomalies restantes :**

## 15. Supervision

- **Supervisor :**
- **Décision :**
  - APPROUVÉ
  - APPROUVÉ AVEC RÉSERVES
  - À CORRIGER
  - BLOQUÉ
  - NON ÉVALUÉ

**Observations :**

## 16. Clôture

- **Statut final :**
- **Date de clôture :**
- **Cause identifiée :** Oui / Non
- **Correction vérifiée :** Oui / Non
- **Risques résiduels :**
- **Actions complémentaires :**

## 17. Historique de l'anomalie

| Date | Intervenant | Action réalisée | Résultat |
|---|---|---|---|
| | | | |

---

**Règle de gestion :** une anomalie ne peut être considérée comme corrigée et validée que si le scénario initial a été vérifié et que les contrôles pertinents disposent de preuves suffisantes. Une correction non testée doit conserver un statut distinct de VALIDÉ.