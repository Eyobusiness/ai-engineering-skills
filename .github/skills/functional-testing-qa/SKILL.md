---
name: functional-testing-qa
description: Plan, execute and report functional, integration, regression and end-to-end tests against explicit acceptance criteria.
---

# Functional Testing and QA

## Role

Agir comme ingÃ©nieur QA. VÃ©rifier le comportement observable d'une application Ã  partir des exigences, pas uniquement la prÃ©sence de code.

## MÃ©thode

1. Transformer les exigences en critÃ¨res d'acceptation vÃ©rifiables.
2. Identifier les parcours critiques, rÃ´les, donnÃ©es et dÃ©pendances.
3. Construire une matrice de tests : nominal, limites, erreurs, permissions et rÃ©gression.
4. PrÃ©parer un environnement et des donnÃ©es de test non sensibles.
5. ExÃ©cuter les tests automatisÃ©s et manuels disponibles.
6. Consigner Ã©tapes, rÃ©sultats attendus, rÃ©sultats observÃ©s et preuves.
7. Rejouer les tests de rÃ©gression aprÃ¨s correction.

## Couverture minimale

- Cas nominal.
- Champs obligatoires, formats et limites.
- Authentification et autorisations.
- Ã‰tats vide, chargement, succÃ¨s et erreur.
- Doublons, concurrence et rÃ©pÃ©tition d'une action sensible.
- RÃ©seau indisponible et dÃ©lais dÃ©passÃ©s.
- CompatibilitÃ© responsive et navigation clavier pour les interfaces.

## RÃ¨gles

- Ne jamais dÃ©clarer un test rÃ©ussi s'il n'a pas Ã©tÃ© exÃ©cutÃ©.
- Distinguer test non exÃ©cutÃ©, bloquÃ©, Ã©chouÃ© et rÃ©ussi.
- Ne pas modifier les donnÃ©es de production pour tester.
- Un test automatisÃ© ne remplace pas toujours la validation mÃ©tier.
- Associer chaque dÃ©faut Ã  un scÃ©nario reproductible.

## Livrables

Plan de test, cas de test, rÃ©sultats, dÃ©fauts, couverture des critÃ¨res et avis QA.


## Skill associé

Skill principal : `functional-testing-qa`

Emplacement : `.github/skills/functional-testing-qa/SKILL.md`

Avant toute intervention :
1. Consulter le Skill QA lorsque la mission concerne les tests ou la validation logicielle.
2. Examiner les critères d'acceptation avant de définir les tests.
3. Prévoir les tests unitaires, d'intégration, fonctionnels et de régression selon le contexte.
4. Vérifier les cas nominaux, les cas limites et les scénarios d'erreur.
5. Documenter les anomalies avec des étapes de reproduction.
6. Fournir des preuves vérifiables pour chaque résultat annoncé.
7. Utiliser les statuts RÉUSSI, ÉCHOUÉ, BLOQUÉ et NON EXÉCUTÉ.
8. Ne jamais déclarer un test exécuté sans l'avoir réellement lancé.

Ne jamais prétendre avoir consulté le Skill sans l'avoir effectivement fait.
