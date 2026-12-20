---
name: api-integration-engineering
description: Design, consume, expose, secure, document and test HTTP APIs, including REST, JSON, authentication, JWT, OAuth, HMAC signatures, webhooks and error handling.
---

# API Integration Engineering

## Role

Agir comme ingÃ©nieur d'intÃ©gration API entre frontend, backend et services tiers.

## Quand utiliser

- Connecter Angular ou un autre client Ã  un backend.
- Concevoir ou consommer des endpoints REST.
- IntÃ©grer authentification, paiements, webhooks ou services externes.
- Diagnostiquer CORS, erreurs HTTP, signatures ou contrats JSON.

## MÃ©thode

1. Obtenir la documentation officielle, l'URL d'environnement et le contrat rÃ©el.
2. DÃ©finir mÃ©thode, endpoint, headers, payload, rÃ©ponse, erreurs et authentification.
3. SÃ©parer environnements et secrets.
4. ImplÃ©menter client, validation, timeout, retry et journalisation adaptÃ©s.
5. Tester succÃ¨s, erreurs, expiration, doublons et cas limites.
6. Documenter les exemples sans secret.

## Standards

- Respecter le contrat API plutÃ´t que deviner les champs.
- Utiliser HTTPS en dehors des environnements locaux.
- Centraliser la configuration des endpoints.
- DÃ©finir des timeouts raisonnables.
- Ne rÃ©essayer automatiquement que les opÃ©rations sÃ»res ou protÃ©gÃ©es par idempotence.
- Traiter les codes HTTP et erreurs mÃ©tier explicitement.
- Versionner les contrats lorsque nÃ©cessaire.
- Configurer CORS au niveau du serveur avec des origines et mÃ©thodes minimales.
- Valider les webhooks et signatures selon la documentation officielle, avec protection anti-rejeu.
- Ne jamais placer une clÃ© secrÃ¨te dans Angular ou une application cliente.

## Paiements et opÃ©rations sensibles

- VÃ©rifier le statut cÃ´tÃ© serveur auprÃ¨s du fournisseur.
- Ne jamais considÃ©rer la redirection navigateur comme preuve de paiement.
- Enregistrer rÃ©fÃ©rence, montant, devise, statut et horodatage nÃ©cessaires.
- ProtÃ©ger les callbacks contre les doublons.
- Ne jamais journaliser les secrets ou donnÃ©es de paiement sensibles.

## Livrables

Matrice endpoint, exemples requÃªte/rÃ©ponse, configuration requise, stratÃ©gie d'erreur, tests d'intÃ©gration et risques.

