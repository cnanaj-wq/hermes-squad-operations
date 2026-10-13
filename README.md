# Hermes Squad Operations

Socle privé pour six agents Hermes sur un nouveau VPS Hostinger.

## État réel

Documentation initiale uniquement. Aucun VPS déployé, aucune sauvegarde active et aucune protection de branche vérifiée à ce stade.

## Architecture décidée

Deux conteneurs Hermes de trois profils chacun, orchestrateur compris. Tous les services applicatifs sous Docker Compose. Les profils ne constituent pas une isolation forte.

| Groupe | Agent | Fonction |
| --- | --- | --- |
| Coordination | Orchestrateur | Planification, budgets, suivi |
| Coordination | Réception | Qualification des demandes et pièces |
| Coordination | Documents | Extraction et structuration |
| Opérations | Contrôle | Qualité, incohérences, autorisations |
| Opérations | Exécution | Actions autorisées sans doublons |
| Opérations | Reporting | Résultats, coûts et délais |

## Références

- [Architecture, sécurité et restauration](architecture-security.md)
- [Rôles et contrats de mission](mission-contracts.md)
- [Boîte à idées proactive](proactive-ideas.md)
- [Coûts et bénéfices](economics.md)
- [Analyse des vidéos et limites](video-evidence.md)

## Protection et reprise

Versionner les configurations sans secret, rôles, tests et procédures. Les agents proposeront leurs modifications par branches et PR sans pouvoir remplacer seuls la version approuvée. Restrictions à configurer et vérifier avant tout accès agent.

Sauvegarder données, mémoires et journaux dans un stockage chiffré hors VPS avec historique. Conserver les clés séparément et tester une restauration sur machine vierge. GitHub ne garantit ni disponibilité du VPS ni bascule automatique.

Ne jamais déposer de clés API, .env réels, auth.json, factures, exports clients ou sauvegardes. Le .gitignore ne remplace pas la revue des contenus.

## Prochaines étapes

1. Vérifier la version officielle de Hermes et épingler son image Docker.
2. Écrire et tester Compose sur le nouvel hôte, puis les droits minimaux.
3. Configurer les protections GitHub, sauvegardes hors VPS et surveillance externe.
4. Tester isolation, panne, restauration et absence de double exécution.
5. Lancer le pilote de factures sur données fictives et mesurer qualité, coûts et temps humain.

Docker ne réduit pas directement les tokens. Les modèles seront choisis par rôle après mesure. La boîte à idées sera bornée en budget et fréquence. La vitrine publique et les effets visuels viennent après recette métier.
