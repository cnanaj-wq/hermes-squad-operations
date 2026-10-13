# Coûts, temps et bénéfices vérifiables

## Protocole

Fixer un jeu de dossiers et des critères de qualité identiques pour le manuel et l'assisté. Mesurer préparation, traitement actif, attente, contrôle, correction, supervision et incidents. Documenter taille d'échantillon, complexité et biais d'apprentissage ; séparer cas simples et exceptions. Conserver médiane et percentile élevé quand l'échantillon le permet, pas seulement la moyenne.

Chronométrer aussi le projet : cadrage, sécurité, installation, connecteurs, tests, dépannage, documentation. Distinguer temps humain actif, durée calendaire et calcul machine. Ne pas reconstituer a posteriori un temps mesuré à partir des messages de chat : le marquer estimé.

## Comptabilité des modèles

Enregistrer fournisseur, identifiant exact, date du tarif, tokens entrée/sortie/cache selon catégories non chevauchantes, coût des outils, reprises et tâches échouées. Éviter de compter deux fois les tokens mis en cache déjà inclus dans l'entrée totale. Si un fournisseur ne renvoie pas une mesure, indiquer inconnu ou estimation documentée.

Coût LLM estimé = somme des volumes facturables par catégorie × tarif correspondant. Réconcilier avec facture/usage fournisseur. Distinguer coût API réellement payé et valeur théorique des tokens inclus dans un abonnement. Ne pas affirmer que l'abonnement ChatGPT/Claude couvre une intégration Hermes sans vérification officielle et technique.

Docker réduit éventuellement la charge d'administration et facilite la reproductibilité ; il ne réduit pas intrinsèquement les tokens. Les gains viennent de tâches ciblées, contexte réduit, réutilisation des résultats, modèles adaptés et calculs hors LLM. Un conteneur inactif sans appel modèle ne consomme pas de tokens mais a un coût d'infrastructure.

## Formules

- Temps humain net gagné par dossier = temps manuel actif − (temps de supervision + contrôle + correction assistés).
- Coût assisté par dossier = coût variable IA/outils + quote-part infrastructure/maintenance + coût du temps humain résiduel.
- Gain financier net périodique = dépenses réellement évitées ou marge additionnelle justifiée − nouveaux coûts récurrents.
- Retour sur investissement simple = coût initial / gain financier net périodique positif. Si gain nul/négatif ou non établi, ne pas calculer un délai fictif.

Valoriser séparément la capacité libérée au taux horaire choisi. Ne pas convertir automatiquement le TJM en économies de trésorerie, ni supposer que toutes les heures libérées sont vendues. Préciser période d'amortissement et méthode d'allocation des coûts fixes ; ne pas compter deux fois la maintenance.

## Indicateurs

Temps humain/dossier, délai bout en bout, taux de réussite métier, taux de reprise, erreurs par champ, anomalies détectées et faux positifs, coût/dossier réussi (inclure les échecs), coûts totaux, temps de maintenance et nombre de validations. Pour les idées : coût/idée retenue, temps de recherche/revue, part transformée en test, résultat du test ; le volume d'idées seul n'est pas un bénéfice.

Définir des plafonds explicites et un arrêt côté exécution. Une alerte n'est pas un plafond bloquant. En concurrence, réserver une enveloppe avant l'appel et réconcilier après ; prévoir la réponse dont le coût arrive tard. Ne pas déclarer le budget strict si les outils ne permettent pas de l'imposer.

## Communication publique

Présenter période, cas, volume, baseline, méthode, coût initial/récurrent, temps humain résiduel, limites et données synthétiques le cas échéant. Afficher les résultats négatifs aussi. Les nombres visibles dans une vidéo tierce ne sont ni nos résultats ni un objectif garanti. Ne pas promettre un facteur de productivité avant mesure.
