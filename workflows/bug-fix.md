# Workflow — Correction d'un bug

1. Recueillir le comportement attendu et le comportement observé.
2. Obtenir les étapes de reproduction, le message d'erreur et le contexte d'exécution.
3. Reproduire le problème sans exposer de données sensibles.
4. Identifier la cause racine ; ne pas masquer le symptôme par un contournement fragile.
5. Ajouter un test de non-régression lorsque possible.
6. Corriger avec un changement minimal.
7. Exécuter tests ciblés et régressions pertinentes.
8. Faire contrôler les effets de bord.
9. Documenter cause, correction, tests et risques restants.

## Règle

Si le bug ne peut pas être reproduit, indiquer les éléments manquants et proposer une instrumentation sûre. Ne pas déclarer la correction vérifiée sans test ou preuve.
