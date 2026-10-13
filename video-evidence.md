# Sources, séquences et mécanismes

## Portée de l'analyse — 13 octobre 2026

Source principale : vidéos de Komputer Mechanic fournies par l'utilisateur. Analyse visuelle de captures distribuées sur la durée, avec agrandissement de séquences choisies ; pas de transcription audio exhaustive et pas de visionnage de chaque frame. Les interfaces et textes filmés sont des observations ; la robustesse du backend n'a pas été auditée.

- Ytpp65paFpY, « I Built a PREMIUM Misson Control for My 16 Hermes Agents » : 28 min 10,645 s ; 56 captures de 00:10 à 27:40, intervalle 30 s, puis inspection détaillée à 13:40, 15:10, 17:10, 20:40 et 24:50.
- h9SsHkRSHxo, « 7 Hermes Agent Upgrades » : 9 min 46,118 s ; 20 captures de 00:15 à 09:45, intervalle 30 s, observées dans la conversation.
- XemkZbC-qpY, « Nexora Mission Control Autoinstaller » : 10 min 44,957 s ; 21 captures de 00:15 à 10:15, intervalle 30 s, observées dans la conversation.
- VHrpHmZ3AhE, site gestuel/Higgsfield : fichier non disponible localement au moment de cette analyse, non analysé. Ne pas le confondre avec le mode gestuel visible dans Mission Control.
- TTSPDNUinek, studio de contenu : seulement description dans une capture de l'utilisateur ; vidéo non analysée. L'extension boîte à idées est une exigence utilisateur, pas une fonction vérifiée de NEXORA.

## Mission Control : lecture des écrans

| Passage approximatif | Observation | Mécanisme utile / limite |
|---|---|---|
| 00:40 | Mission avec plan et approbation | Séparation entre demande et exécution ; une UI seule ne prouve pas un contrôle serveur |
| 01:10–01:40 | Fiches agents et activité horaire | Projeter les événements stockés en indicateurs ; ne pas confondre messages et travail réussi |
| 02:10 | Installateur lancé depuis URL via shell | Distribution simplifiée, mais provenance et contenu à examiner avant exécution |
| 03:10–05:10 | Cockpit, états, charge et courbes | Une vue agrégée doit avoir des définitions de métriques et une source réelle |
| 05:40 | Choix de rôle lors de l'ajout d'un agent | Gabarit de profil ; ne constitue pas une nouvelle frontière de sécurité |
| 06:40–08:10 | Voix, réponse texte, schéma reconnaissance vocale puis agent puis synthèse | La voix enveloppe un échange texte ; traitement local de la synthèse ne prouve pas traitement local de la reconnaissance |
| 09:10–10:10 | Pincement pour déplacement, maintien 1,5 s pour clic, ouverture documents | Traduire gestes en événements UI ; pas une capacité de raisonnement supplémentaire. Vérifier caméra, consentement, alternative clavier/souris |
| 11:40–12:10 | Chat ciblé sur un spécialiste | Résolution explicite du profil, conservation de son contexte |
| 12:40–13:40 | Création mission en trois étapes, équipe automatique/manuelle, délai, plafond d'étapes, longueur résultat | Contrat de mission borné ; choix automatique = plan proposé, pas autorisation nouvelle |
| 14:10–15:10 | Plan prêt, approbation, deux étapes Research puis Data, Data en attente de Research, dernière activité horodatée | Dépendances, mise en file et progression. Le texte indique prise en charge périodique ; fréquence et implémentation non vérifiées |
| 16:40–17:40 | Passage du travail de Research à Data ; journal et état de mission | Transmission de résultat avec dépendance satisfaite ; examiner la charge utile avant de conclure à une vraie coopération |
| 17:10 | Historique et replay d'une ancienne mission | Rejouer l'affichage des événements ne doit pas réexécuter les effets métier |
| 18:10 | Document consultable | Sortie durable et consultable plutôt qu'une réponse éphémère |
| 18:40–19:10 | Ordres récurrents, briefing et rapport tokens | La proactivité nécessite un ordonnanceur et des exécutions traçables |
| 19:40–20:40 | Ville 3D et explication d'un journal écrit avant la réponse | Représentation du même état backend ; animation ≠ preuve. Mettre à jour après confirmation d'outil |
| 21:10–22:40 | Santé machine, fichiers et shell intégré | Surfaces d'administration sensibles ; réserver à l'opérateur privé |
| 23:10 | Catalogue d'intégrations | Une carte visible ne prouve ni connexion ni autorisation |
| 24:10–25:40 | Thèmes, typographie, modèles, voix | Configuration séparée par fonction ; l'écran à 24:50 signale que certains réglages restent en aperçu avant connexion aux données réelles |
| 26:10–27:40 | Distribution du dashboard et installateur | Offre de produit, pas benchmark indépendant de temps/coût |

## Sept améliorations : éléments observés

1. 00:45–01:45 : spécialisation et sujets Telegram. Résoudre (bot, chat, topic) vers une identité ; tester avec une consigne distincte par profil. Le besoin de plugin montré peut dépendre de la version.
2. 02:15–03:15 : modèles de coûts différents. Principe pertinent, tarifs, modèles et compatibilité d'abonnements à revérifier officiellement. Un abonnement de chat ne vaut pas automatiquement crédit API.
3. 03:45–04:45 : mémoire structurée et séparation faits internes/sources externes. Conserver provenance, date et résolution des contradictions ; éviter l'accumulation non filtrée.
4. 05:15–05:45 : briefing planifié. Un scheduler, des accès et un budget sont nécessaires.
5. 06:15–07:15 : autorisation de connecteurs, lecture seule et résistance aux instructions dans un email. La garantie doit être imposée par les droits effectifs, pas seulement écrite dans une règle.
6. 07:45 : groupes d'agents Content/Work/Personal/Client sous Docker sur un serveur. Illustre une séparation par domaine ; ne démontre ni configuration Compose ni économie de tokens.
7. 08:15–09:15 : missions approuvées, historique et accès privé. Tester aussi le refus, l'expiration, l'arrêt et la reprise.

## Auto-installateur : éléments observés

- 05:45 : Hermes préinstallé requis. NEXORA complète l'existant.
- 06:15–06:45 : choix des profils. Une mention de mode développement contournant la licence apparaît dans la démonstration : ne jamais la reproduire ; utiliser un accès légitime.
- 07:15 : copie d'auth.json dans plusieurs profils. Examiner portée et isolation des identifiants ; ne pas cloner aveuglément les accès métier.
- 07:15–08:15 : création de topics Telegram et redémarrage gateway. Opérations externes, à effectuer uniquement dans le groupe prévu et autorisé.
- 08:15–09:15 : dashboard, composants gestuels, synthèse locale et services utilisateur systemd. Ce parcours filmé n'est pas un fichier Compose prêt à l'emploi.
- 09:15–09:45 : accès Tailscale optionnel ou tunnel SSH vers port local. Vérifier la publication réelle des ports sur l'hôte.

## Documentation consultée et à revalider

- https://hermes-agent.nousresearch.com/docs/user-guide/docker/
- https://hermes-agent.nousresearch.com/docs/user-guide/profiles
- https://komputermechanic.com/tutorials/hermes-agent-mission-control-dashboard-3
- https://komputermechanic.com/tutorials/hermes-agent-mission-control-dashboard-3/install
- Vidéos : https://www.youtube.com/watch?v=Ytpp65paFpY ; https://www.youtube.com/watch?v=h9SsHkRSHxo ; https://www.youtube.com/watch?v=XemkZbC-qpY

La documentation Hermes consultée indique une supervision s6 dans l'image, des homes séparés par profil et des API par profil. Ne pas convertir ces indications en garantie pour n'importe quelle image/version. La compatibilité de NEXORA avec deux instances indépendantes demeure non prouvée.

## Pourquoi l'ensemble peut fonctionner

L'architecture combine spécialisation du contexte, stockage persistant, outils applicatifs, gestion des dépendances, boucle de supervision et projection visuelle des événements. Les LLM interprètent et proposent ; le code assure les états, autorisations, écritures et limites. Cette séparation est une recommandation de conception, non une conclusion sur du code NEXORA non examiné. Les bénéfices dépendent des tests et mesures sur les vrais dossiers.
