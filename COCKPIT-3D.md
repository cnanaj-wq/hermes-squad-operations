# Cockpit 3D Hermes — cible validée le 13 octobre 2026

Référence visuelle : capture fournie par Cédric, ville isométrique claire avec bâtiments blancs, accents orange, routes sombres et indicateurs bleus. Créer une réalisation originale inspirée de ces principes, sans copier les assets tiers.

## Six bâtiments, six rôles

Tour de coordination (orchestrateur), centre de réception, atelier documentaire, centre de contrôle, atelier d’exécution, observatoire des résultats (reporting). Associer les six portraits après choix de leur correspondance. La ville ne doit pas inventer d’agents supplémentaires pour remplir le décor.

## Interactions et données

Survol : rôle et état textuel. Clic : panneau avec portrait, mission, étape, dernier événement horodaté, livrables, preuves, erreurs et coût. Navigation clavier et vue tableau alternative. Le bleu peut signaler une exécution réelle en cours ; aucune animation d’activité en l’absence de signal récent. Afficher inactif, en attente de validation, en cours, bloqué, terminé et état inconnu avec texte/icône, pas seulement couleur.

Les échanges entre bâtiments correspondent à des transmissions attestées. Un replay est explicitement historique et ne déclenche aucune action métier. Distinguer sessions, appels, tâches terminées et tokens. Les valeurs absentes sont inconnues, jamais remplacées par zéro.

## Architecture à réaliser

Frontend 3D et vue tableau alimentés par un registre durable côté backend. Adaptateur en lecture des événements Hermes des deux instances. SSE ou polling borné, sans appel LLM pour rafraîchir les indicateurs. Un conteneur applicatif Compose supplémentaire peut servir le cockpit ; la contrainte deux conteneurs concerne les instances Hermes.

Accès privé authentifié. Aucun shell, secret, token ni API d’administration exposé au frontend. Les actions depuis le cockpit passent par des opérations backend autorisées, contrôlées et journalisées.

## Ordre de réalisation

1. Prototype visuel original de six bâtiments sur événements synthétiques, badge Démonstration.
2. Définir le contrat d’événements et brancher une mission réelle de bout en bout.
3. Relier les deux instances après vérification de l’adaptateur et tester perte de connexion, événements retardés et reprise.
4. Ajouter coûts, boîte à idées, filtres, historique et export ; vérifier les chiffres.
5. Ajouter les options voix/gestes après validation de l’accessibilité et du besoin.

État actuel : cahier des charges enregistré, cockpit non développé et non connecté. La capture ne prouve pas la compatibilité NEXORA avec deux instances ; aucune licence ni API tierce n’est présumée disponible.
