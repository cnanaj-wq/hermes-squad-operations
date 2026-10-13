# Missions, rôles et observabilité

## Responsabilités des six agents

| Profil | Responsabilité | Résultat | Limite |
|---|---|---|---|
| orchestrateur | Décomposer, affecter, superviser, arbitrer exceptions | Plan, dépendances, synthèse et demande de décision | Pas d'auto-approbation d'une action sensible |
| reception | Qualifier et enregistrer les entrées | Dossier et informations manquantes | Ne pas inventer les données absentes |
| documents | Extraire et retrouver les références | Données structurées avec pages/sources et incertitudes | Pas de modification de référentiel pour faire passer un contrôle |
| controle | Appliquer règles et interpréter anomalies | Décision de contrôle justifiée | Calculs via outils déterministes, pas d'autorité juridique implicite |
| execution | Réaliser les opérations autorisées | Identifiant applicatif et preuve | Pas de paiement/changement bancaire/publication non autorisés |
| reporting | Mesurer et expliquer résultats et blocages | Indicateurs et synthèse sourcée | Ne pas compter une tâche prévue comme réalisée |

Choisir petits modèles pour tri/exécution structurée, intermédiaires pour extraction/synthèse, modèle avancé pour exceptions complexes. Valider cette affectation sur un jeu commun ; vérifier vision et appels d'outils, quotas et tarifs réels. Une configuration différente par profil ne nécessite pas six fournisseurs.

## Contrat de mission proposé (pas une API Hermes prétendument native)

Définir : mission_id, business_case, goal, owner, input_refs, data_classification, assigned_profiles, plan_version, steps, dependencies, acceptance_criteria, permissions, approval_requirements, deadline, call_limit, output_token_limit, budget_currency, budget_limit, retry_limit, idempotency_key.

Retour d'étape : mission_id, step_id, attempt_id, agent_id, status, output_refs, evidence_refs, tool_receipts, uncertainties, error_code, retryable, started_at, ended_at, usage, model_id.

Ne pas faire circuler les secrets ni tout l'historique. Conserver les pièces une seule fois et transmettre leurs références contrôlées. Écarter les réponses mal formées ; ne pas exécuter du texte libre comme commande.

## Cycle d'état

Brouillon → planifié → attente_validation si requise → prêt → en_cours → à_revoir → terminé.
Prévoir également bloqué, échoué, annulé, expiré. N'autoriser une étape dépendante qu'après réussite contrôlée des prérequis. Une validation initiale de plan ne remplace pas une validation métier requise sur le résultat exact.

Enregistrer les transitions côté backend et les identités. Relier chaque appel et chaque écriture à la mission. Stocker le résultat d'outil avant de déclarer le succès. Si l'accusé manque, utiliser un état inconnu/à rapprocher, puis interroger le système cible avant de réessayer. Employer une clé d'idempotence et une prise de tâche atomique/bail pour éviter les doubles traitements. Borner reprises, attente et profondeur de délégation ; détecter les cycles.

L'arrêt bloque les nouvelles actions ; une action déjà engagée doit être rapprochée, pas déclarée annulée fictivement. Le replay du journal rejoue une visualisation, jamais les effets métier.

## Mission Control utile

Afficher : mission, responsable, étape, état, dernier événement, fraîcheur, dossier bloquant, délai, coût mesuré/estimé, validation attendue, preuve et livrable. Distinguer signal de présence, appel LLM, tentative, succès technique et succès métier. « Non disponible » pour mesure absente ; pas zéro inventé.

Lire les événements via polling raisonnable, SSE ou autre transport vérifié. Ne pas faire appeler un LLM à chaque rafraîchissement de l'écran. Utiliser une liste/tableau accessible comme vue principale ; la ville 3D est une projection optionnelle du même état.

## Pilote factures

Constituer un jeu avec vérité terrain : facture valide, doublon, total incohérent, fournisseur inconnu, pièce illisible, justificatif manquant, changement bancaire et instruction malveillante dans document. Vérifier extraction par champ, contrôles, orientation, preuve d'écriture et reprise. Ne pas accepter « tous tests passent » sans cas, attendu et observé. Exécuter d'abord sur données fictives, puis sur périmètre réel autorisé. Conserver les corrections humaines comme données d'évaluation, sans automatiser la modification des règles métier.
