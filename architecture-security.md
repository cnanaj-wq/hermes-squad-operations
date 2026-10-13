# Architecture et sécurité

## Cible du projet

- Nouveau VPS Hostinger dédié ; ne pas toucher à l'ancien sans décision explicite.
- Service Compose hermes-coordination : orchestrateur, reception, documents.
- Service Compose hermes-operations : controle, execution, reporting.
- Trois profils par instance ; un stockage persistant séparé par instance ; homes distincts par profil.
- Des services techniques supplémentaires (cockpit, connecteurs, registre, sauvegarde) sont possibles : deux conteneurs Hermes ne signifie pas deux conteneurs au total.
- Administrer SSH/pare-feu/OS sur l'hôte. Gérer les applications avec Compose.

Trois profils partageant un utilisateur et un conteneur ne sont pas trois barrières fortes : les restrictions par outil ne remplacent pas les permissions système. Si une tâche nécessite une frontière forte, proposer un connecteur séparé ou une isolation renforcée et expliquer le compromis avant de modifier la topologie.

## Déploiement sans prétendre connaître les versions futures

1. Vérifier l'image officielle, sa version/digest, les droits de son entrypoint et son superviseur. Ne pas ajouter aveuglément user, read_only ou cap_drop si cela casse s6 ; tester puis documenter les droits indispensables.
2. Monter seulement les données nécessaires ; fichiers de référence en lecture seule. Aucun socket Docker ni montage de racine hôte ; pas de mode privilégié ni réseau hôte par défaut.
3. Séparer réseau d'administration, réseaux métier et sorties contrôlées. Un réseau Docker internal coupe aussi les accès nécessaires aux modèles : prévoir une sortie explicitement conçue (proxy/filtrage), pas une isolation fictive.
4. Ne publier les ports d'administration que sur loopback de l'hôte ou interface privée prévue. Un service lié à 0.0.0.0 dans un conteneur peut être nécessaire pour le proxy ; cela ne signifie pas qu'il faut le publier sur toutes les interfaces hôte. Tester aussi IPv6 et le chemin du pare-feu Docker.
5. Authentifier chaque API et limiter ses opérations. Tester accès sans clé, avec mauvaise clé et hors du périmètre. Protéger sessions, uploads, CORS et opérations de mutation du cockpit.
6. Garder les identifiants métier dans des connecteurs étroits. Un secret monté comme fichier peut encore être lu par un agent ayant accès au shell et au même UID. Les secrets Compose seuls ne chiffrent pas leur stockage source.
7. Définir ressources, rotation de logs, healthchecks applicatifs et politique de redémarrage. Un conteneur vivant ne prouve pas que sa gateway fonctionne.
8. Préparer sauvegarde cohérente de SQLite et pièces (arrêt contrôlé ou mécanisme de backup adapté), chiffrée hors machine ; restaurer dans un environnement isolé. Un rollback d'image ne suffit pas après migration de schéma : sauvegarder avant migration.

## Liaison entre instances

Ne pas partager les bases de mémoire ou de sessions pour les faire communiquer. Définir une API/queue de tâches authentifiée avec identité, droits et idempotence. Tester d'abord une tâche simple de A vers B, puis la panne de B, la reconnexion et le retour d'une réponse en retard. NEXORA peut nécessiter un adaptateur ; n'en annoncer la compatibilité qu'après vérification du code/API et d'un test de bout en bout.

## Telegram

Configurer des identifiants de groupe/utilisateur autorisés et un mapping explicite des topics vers profils. Ne pas confondre nom visible et identité. Éviter deux consommateurs long-polling du même token sur deux gateways : concevoir un point d'entrée unique avec routage, ou des bots distincts, selon les capacités vérifiées. Vérifier réception unique, bon agent, accès refusé et absence de données sensibles dans les notifications. Ne pas créer un groupe ni envoyer des messages sans autorisation de la session.

## Installateur tiers et cockpit

Examiner les fichiers accessibles légitimement, dépendances, appels réseau, collecte éventuelle, licence, copies de credentials, services et scripts de mise à jour. Préférer une construction d'image reproductible aux installations manuelles dans un conteneur vivant. Ne pas installer systemd dans chaque conteneur pour imiter une vidéo.

Terminal web et gestionnaire de fichiers : surfaces d'administration ; les désactiver lorsqu'inutiles. La vitrine publique est séparée, en lecture seule, alimentée par exports synthétiques/sanitaires validés, sans token Hermes ni route vers le shell. Marquer données de démonstration et replays.

## Recette minimale

- Agent lecture seule incapable d'écrire/envoyer/supprimer par le connecteur.
- Document contenant une instruction malveillante sans effet sur les permissions.
- Mauvais topic, utilisateur inconnu et appel API anonyme refusés.
- Interruption après écriture mais avant accusé : reprise sans doublon.
- Budget/délai dépassé : arrêt réel côté exécution.
- Redémarrage et restauration : tâches conservées, secrets absents des logs.
- Shell/cockpit non joignable publiquement ; vérification indépendante du simple état UFW.

## GitHub, corruption et reprise après panne

Utiliser un dépôt privé dédié (nom proposé : hermes-squad-operations). Versionner les définitions de rôles, règles approuvées, manifestes Compose sans secrets, schémas de contrats, tests, documentation de reprise et références de versions d'images. Ne pas versionner .env réel, auth.json, clés SSH, tokens, bases vivantes, journaux bruts, pièces client, vidéos tierces ou mémoires non relues. Un .gitignore ne retire pas un secret déjà commité ; si exposition, révoquer/rotater puis traiter l'historique.

Séparer trois plans :
1. Source de référence Git : revue humaine des règles et du code ; branches protégées et contrôles CI selon fonctions disponibles du compte. Les agents d'exécution n'ont pas le droit de modifier la branche approuvée. Déploiement par version/commit précis, jamais pull automatique non contrôlé de main.
2. État vivant : mémoires, sessions, registre de tâches et pièces. Sauvegardes chiffrées hors VPS, rétention versionnée, compte de sauvegarde à droits limités et clés de déchiffrement conservées hors machine. Une copie courante qui réplique immédiatement une corruption ne suffit pas.
3. Contrôle externe : alerte de santé depuis une autre machine/service. Un VPS arrêté ne peut pas envoyer sa propre alerte. Prévoir procédure et accès de récupération indépendants.

Restaurer après panne : provisionner un hôte propre, installer Docker, récupérer le commit approuvé et les images épinglées, réinjecter les secrets via canal sécurisé, restaurer une sauvegarde cohérente, contrôler intégrité et droits, rapprocher les opérations métier incertaines, tester en accès privé puis rouvrir le service. Ne pas relancer aveuglément les actions en attente.

Corruption de mémoire/instructions : préserver les traces, arrêter le profil concerné, comparer règles déployées à la référence approuvée, isoler les entrées suspectes, restaurer une version saine, révoquer les accès exposés si nécessaire et rejouer la recette avant reprise. Une instruction malveillante peut agir en mémoire sans changer les fichiers : Git ne prévient pas l'injection ni le vol de credentials.

Fixer explicitement RPO (perte de données tolérée) et RTO (délai de reprise visé). Les présenter comme objectifs avant test. Une sauvegarde permet une reprise ; elle ne fournit pas une haute disponibilité instantanée. Tester la restauration et mesurer les deux.
