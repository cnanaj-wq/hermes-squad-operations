# Installation du 13 octobre 2026

## État vérifié

Nouveau VPS Hostinger KVM 4, Paris, Ubuntu 24.04.5 LTS. Docker 29.9.0, Compose 5.6.0. Pare-feu UFW actif, entrée SSH 22/tcp autorisée en IPv4 et IPv6.

Hermes Agent v0.21.7 (2026.9.24), upstream 71d34bad, image officielle épinglée par digest dans compose.yaml. Deux conteneurs persistants et deux réseaux séparés. Aucun port publié, aucun socket Docker monté. Limite par conteneur : 6 Go et 2 vCPU.

## Six rôles installés

| Conteneur | Profil Hermes | Rôle |
|---|---|---|
| hermes-coordination | default | Orchestrateur |
| hermes-coordination | reception | Réception |
| hermes-coordination | documents | Documents |
| hermes-operations | default | Contrôle |
| hermes-operations | execution | Exécution |
| hermes-operations | reporting | Reporting |

Le profil natif default de chaque conteneur porte le premier rôle : aucun profil supplémentaire inutile. Les descriptions et SOUL.md sont installés ; agent-roles.json contient les textes de référence. Les quatre nouveaux profils ont reçu chacun 58 skills intégrés. Le modèle par défaut affiché reste anthropic/claude-opus-4.6, sans clé : ce n’est pas une sélection de modèle validée pour la production.

## Mode attente explicite

La commande sleep infinity maintient les environnements disponibles pour le paramétrage et les commandes docker exec. Elle ne lance aucune mission ni gateway. Les gateways sont arrêtées, sans accès modèle ni canal configuré. Ne pas présenter les conteneurs Up comme six agents autonomes actifs.

## Vérifications réalisées

- docker compose config : valide ; création des deux conteneurs réussie.
- Version Hermes lue dans le conteneur.
- Six fichiers SOUL.md comparés aux références par SHA-256 : concordance.
- Redémarrage des deux conteneurs ; les listes de profils contiennent toujours trois profils par instance.
- Docker hello-world réussi lors de la préparation du VPS.

## Activation à terminer

Connecter les fournisseurs de modèles par un canal sécurisé, choisir un modèle adapté à chaque rôle et tester un appel réel. Configurer les budgets côté exécution et les connecteurs. Paramétrer Telegram et le dashboard privé puis adapter la commande de démarrage aux gateways configurées ; vérifier la persistance de leur état après redémarrage.

Browser use, computer use, graphiques et vidéo sont demandés : présence de skills ne prouve pas l’installation de leurs dépendances, de leur environnement graphique ou de leurs API. Tests de bout en bout encore à faire. Coopération entre les deux réseaux à concevoir via connecteur étroit authentifié.

Sécurisation SSH par clé/utilisateur dédié, protections GitHub, sauvegardes chiffrées hors VPS et restauration complète restent à effectuer. Les sauvegardes hebdomadaires Hostinger sont planifiées ; aucune restauration n’a été testée.

## Reconstitution

Sur hôte propre avec Docker/Compose, créer /srv/hermes/data/coordination et /srv/hermes/data/operations avec permissions restrictives, placer compose.yaml dans /srv/hermes et lancer docker compose -f /srv/hermes/compose.yaml up -d. Recréer reception/documents dans coordination et execution/reporting dans operations avec hermes profile create, exécuté comme utilisateur hermes. Réappliquer les SOUL.md du manifeste à chaque chemin dans le conteneur et restaurer les données sauvegardées via une procédure cohérente avant activation. Ne pas injecter de secret dans Git.
