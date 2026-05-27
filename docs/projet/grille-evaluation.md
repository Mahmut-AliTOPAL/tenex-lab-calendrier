# Grille d'évaluation

Cette grille sert de repère pour construire, relire et présenter le projet
Tenex-Lab Calendrier.

La note est proposée sur **20 points**. Chaque critère vaut **2 points**.

## Barème sur 20 points

| Critère | Points |
|---|---:|
| Base de données | 2 |
| API backend | 2 |
| Interface calendrier | 2 |
| Gestion des présences | 2 |
| Sprints | 2 |
| Import/export CSV | 2 |
| Qualité du code | 2 |
| Git et organisation | 2 |
| Documentation | 2 |
| Soutenance | 2 |
| **Total** | **20** |

## Niveaux par critère

| Critère | Insuffisant | Correct | Solide | Excellent |
|---|---|---|---|---|
| Base de données | Les tables sont absentes, incomplètes ou ne permettent pas de stocker les données principales. | Les tables principales existent et les données sont persistées. | Les clés primaires, clés étrangères, contraintes `UNIQUE` et validations de statut sont présentes. | Le schéma est robuste, documenté, avec données de test et requêtes de vérification. |
| API backend | Le serveur ne démarre pas ou les routes principales sont absentes. | Les routes principales répondent avec du JSON. | Les erreurs, validations et codes HTTP sont traités correctement. | L'API est organisée, cohérente, testable et évite les duplications. |
| Interface calendrier | Le calendrier n'est pas utilisable ou n'affiche pas les données attendues. | Le mois, les apprentis et les statuts sont affichés. | La navigation entre mois et la lecture des données API fonctionnent clairement. | L'interface est lisible, réactive, gère les erreurs et reste ergonomique. |
| Gestion des présences | Les présences ne peuvent pas être créées ou modifiées correctement. | Une présence peut être enregistrée pour un apprenti et une date. | L'upsert `POST /api/presences` fonctionne sans doublon pour un même apprenti et une même date. | Les validations, erreurs visibles et cas limites sont correctement gérés. |
| Sprints | Les sprints sont absents ou sans lien avec le calendrier. | Un sprint peut être créé et listé. | Les sprints qui croisent un mois sont récupérés correctement. | Les sprints sont affichés clairement dans le calendrier et les cas de chevauchement sont maîtrisés. |
| Import/export CSV | L'import ou l'export est absent. | Un export ou import simple fonctionne. | L'import et l'export respectent un format documenté et contrôlent les erreurs courantes. | Le bilan d'import est précis, l'export est propre, et les cas avec virgules ou guillemets sont gérés. |
| Qualité du code | Le code est difficile à lire, dupliqué ou concentré dans quelques fichiers. | Le code est compréhensible et fonctionne pour les cas principaux. | Le projet est découpé en fichiers cohérents, avec noms clairs et fonctions ciblées. | Le code est maintenable, homogène, peu dupliqué et facile à faire évoluer. |
| Git et organisation | Le dépôt est désorganisé ou contient des fichiers inutiles/secrets. | Le dépôt contient les fichiers nécessaires au lancement. | Les commits sont réguliers, l'arborescence est claire et `.env` n'est pas versionné. | L'historique Git montre une progression propre, avec messages utiles et structure reproductible. |
| Documentation | Les consignes de lancement sont absentes ou insuffisantes. | Un `README.md` explique l'installation et le lancement. | La documentation couvre la base, l'API, l'interface et les limites connues. | La documentation permet à un autre apprenant de relancer, tester et comprendre le projet. |
| Soutenance | La présentation est confuse ou ne montre pas le fonctionnement réel. | Les fonctionnalités principales sont montrées. | La démonstration suit un scénario clair et explique les choix techniques. | La soutenance montre une donnée de bout en bout, anticipe les questions et identifie les limites. |

## Conversion indicative

Pour chaque critère :

| Niveau | Points conseillés |
|---|---:|
| Insuffisant | 0 |
| Correct | 1 |
| Solide | 1,5 |
| Excellent | 2 |

## Checkpoint

- [ ] Je peux attribuer un niveau à chaque critère avec une preuve observable.
- [ ] Je peux montrer une donnée de bout en bout : interface, API, PostgreSQL.
- [ ] Je peux identifier les critères encore fragiles avant la soutenance.

## Exercice

Avant le rendu, évaluez votre projet avec cette grille et notez les points à
améliorer.

## Erreurs fréquentes

- Confondre quantité de code et qualité de code.
- Ajouter des fonctionnalités non terminées au lieu de stabiliser le coeur.
- Ne pas tester le projet après avoir cloné le dépôt dans un autre dossier.

## Pour aller plus loin

- Ajouter une grille d'auto-évaluation individuelle.
- Ajouter une revue de code entre groupes.
