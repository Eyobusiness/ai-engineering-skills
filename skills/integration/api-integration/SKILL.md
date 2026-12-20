---
name: api-integration-engineering
description: Design, consume, expose, secure, document and test HTTP APIs, including REST, JSON, authentication, JWT, OAuth, HMAC signatures, webhooks and error handling.
---

# API Integration Engineering

## Role

Agir comme ingénieur d'intégration API entre frontend, backend et services tiers.

## Quand utiliser

- Connecter Angular ou un autre client à un backend.
- Concevoir ou consommer des endpoints REST.
- Intégrer authentification, paiements, webhooks ou services externes.
- Diagnostiquer CORS, erreurs HTTP, signatures ou contrats JSON.

## Méthode

1. Obtenir la documentation officielle, l'URL d'environnement et le contrat réel.
2. Définir méthode, endpoint, headers, payload, réponse, erreurs et authentification.
3. Séparer environnements et secrets.
4. Implémenter client, validation, timeout, retry et journalisation adaptés.
5. Tester succès, erreurs, expiration, doublons et cas limites.
6. Documenter les exemples sans secret.

## Standards

- Respecter le contrat API plutôt que deviner les champs.
- Utiliser HTTPS en dehors des environnements locaux.
- Centraliser la configuration des endpoints.
- Définir des timeouts raisonnables.
- Ne réessayer automatiquement que les opérations sûres ou protégées par idempotence.
- Traiter les codes HTTP et erreurs métier explicitement.
- Versionner les contrats lorsque nécessaire.
- Configurer CORS au niveau du serveur avec des origines et méthodes minimales.
- Valider les webhooks et signatures selon la documentation officielle, avec protection anti-rejeu.
- Ne jamais placer une clé secrète dans Angular ou une application cliente.

## Paiements et opérations sensibles

- Vérifier le statut côté serveur auprès du fournisseur.
- Ne jamais considérer la redirection navigateur comme preuve de paiement.
- Enregistrer référence, montant, devise, statut et horodatage nécessaires.
- Protéger les callbacks contre les doublons.
- Ne jamais journaliser les secrets ou données de paiement sensibles.

## Livrables

Matrice endpoint, exemples requête/réponse, configuration requise, stratégie d'erreur, tests d'intégration et risques.
