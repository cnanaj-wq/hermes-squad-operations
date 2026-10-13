# Hermes Squad Operations

Dépôt privé de référence pour six agents Hermes sur un VPS Hostinger dédié.

## État au 13 octobre 2026

**Hermes installé : deux conteneurs, trois profils par conteneur.** Version 0.21.7, image épinglée, instructions vérifiées et profils conservés après redémarrage.

**Pas encore opérationnel pour les missions :** gateways arrêtées, fournisseurs de modèles et Telegram non connectés, dashboard non configuré. Le mode attente ne consomme pas de tokens de modèle.

Voir [état détaillé et reprise](DEPLOYMENT.md), [configuration Compose](compose.yaml) et [instructions des six rôles](agent-roles.json).

| Conteneur | Profil | Rôle |
|---|---|---|
| coordination | default | Orchestrateur |
| coordination | reception | Réception |
| coordination | documents | Documents |
| operations | default | Contrôle |
| operations | execution | Exécution |
| operations | reporting | Reporting |

## Références

- [Architecture, sécurité et reprise](architecture-security.md)
- [Missions et responsabilités](mission-contracts.md)
- [Boîte à idées proactive](proactive-ideas.md)
- [Mesure des coûts et bénéfices](economics.md)
- [Analyse des vidéos](video-evidence.md)

Les six portraits originaux finance-femme-1 à 4 et finance-homme-1 à 2 sont sauvegardés à la racine. Leur affectation individuelle aux rôles reste à décider.

## Protection

Aucun secret ni donnée métier dans Git. Le dépôt conserve le socle de référence ; les mémoires, sessions et pièces nécessitent des sauvegardes chiffrées hors VPS. Les profils ne sont pas des barrières fortes de sécurité. Les protections de branche et la restauration complète restent à configurer/tester. Docker ne réduit pas directement les tokens.
