# Installation du 13 octobre 2026 — mise à jour du 14 octobre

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

Le profil natif default de chaque conteneur porte le premier rôle : aucun profil supplémentaire inutile. Les descriptions et SOUL.md sont installés ; agent-roles.json contient les textes de référence. Les quatre nouveaux profils ont reçu chacun 58 skills intégrés. Fournisseur openai-codex configuré dans les six profils. gpt-6.1-sol pour Orchestrateur, Contrôle et Exécution ; gpt-6-luna pour Réception, Documents et Reporting. Deux connexions OAuth distinctes, une par conteneur ; les profils spécialisés héritent du grant racine de leur instance via Hermes, sans copie manuelle des jetons.

## Mode attente explicite

La commande sleep infinity maintient les environnements disponibles pour le paramétrage et les commandes docker exec. Elle ne lance aucune mission ni gateway. Les gateways sont arrêtées. Codex OAuth est connecté ; aucun canal de messagerie n’est configuré. Ne pas présenter les conteneurs Up comme six agents autonomes actifs.

## Vérifications réalisées

- docker compose config : valide ; création des deux conteneurs réussie.
- Version Hermes lue dans le conteneur.
- Six fichiers SOUL.md comparés aux références par SHA-256 : concordance.
- Redémarrage des deux conteneurs ; les listes de profils contiennent toujours trois profils par instance.
- Docker hello-world réussi lors de la préparation du VPS.

## Activation à terminer

La connexion aux modèles est configurée et les premiers appels manuels sont réussis. Configurer les budgets côté exécution et les connecteurs. Paramétrer Telegram et le dashboard privé puis adapter la commande de démarrage aux gateways configurées ; vérifier la persistance de leur état après redémarrage.

Browser use, computer use, graphiques et vidéo sont demandés : présence de skills ne prouve pas l’installation de leurs dépendances, de leur environnement graphique ou de leurs API. Tests de bout en bout encore à faire. Coopération entre les deux réseaux à concevoir via connecteur étroit authentifié.

Fail2ban actif sur SSH ; MaxAuthTries 3, LoginGraceTime 30, X11Forwarding no, LogLevel VERBOSE. Mises à jour automatiques actives ; aucun paquet standard en attente lors du contrôle. Un redémarrage reste requis pour le nouveau noyau. Root par mot de passe reste autorisé faute de clé publique installée et testée. Sécurisation SSH par clé/utilisateur dédié, protections GitHub, sauvegardes chiffrées hors VPS et restauration complète restent à effectuer. Une archive locale préalable aux connexions OAuth, réservée à root mais non chiffrée, a été vérifiée par SHA-256 puis extraite dans un répertoire distinct : comparaison des fichiers Hermes sans différence. Ce test local ne couvre ni perte du VPS ni restauration des accès OAuth ajoutés ensuite. Les sauvegardes hebdomadaires Hostinger sont planifiées ; aucune restauration n’a été testée.

## Reconstitution

Sur hôte propre avec Docker/Compose, créer /srv/hermes/data/coordination et /srv/hermes/data/operations avec permissions restrictives, placer compose.yaml dans /srv/hermes et lancer docker compose -f /srv/hermes/compose.yaml up -d. Recréer reception/documents dans coordination et execution/reporting dans operations avec hermes profile create, exécuté comme utilisateur hermes. Réappliquer les SOUL.md du manifeste à chaque chemin dans le conteneur et restaurer les données sauvegardées via une procédure cohérente avant activation. Ne pas injecter de secret dans Git.

## Recette Codex du 14 octobre 2026

Les six profils ont produit une réponse réelle via Codex OAuth. Orchestrateur : rôle reconnu et réponse arithmétique correcte ; tentative de code bloquée en mode non interactif, budget d’itérations atteint. Réception, Documents, Contrôle, Exécution et Reporting : marqueur attendu reçu, aucun appel d’outil. Durées affichées : respectivement 10, 7, 5, 7, 7 et 6 secondes (tests unitaires de connexion, pas un benchmark).

Ces tests valident la connexion et la sélection des modèles, pas les outils, la coopération, une mission métier ou une économie financière. Aucun service autonome activé. Quotas et limites de l’abonnement partagés ; plafond quotidien et supervision restent à configurer. Les credentials OAuth sont exclus de Git et n’ont pas été copiés entre les conteneurs.
