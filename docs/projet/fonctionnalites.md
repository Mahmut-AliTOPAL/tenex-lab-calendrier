# Fonctionnalités attendues

Cette page liste les fonctionnalités du projet. Elles doivent être développées
progressivement, en commençant par un noyau simple et testable.

## Fonctionnalités principales

| Fonctionnalité | Description | Priorité |
|---|---|---|
| Lister les apprentis | Afficher les apprentis enregistrés | Haute |
| Afficher un calendrier mensuel | Voir les jours d'un mois | Haute |
| Saisir une présence | Choisir un statut pour une date | Haute |
| Modifier une présence | Mettre à jour un statut existant | Haute |
| Gérer les sprints | Enregistrer début et fin de sprint | Moyenne |
| Exporter en CSV | Produire un fichier exploitable | Moyenne |
| Importer un CSV | Reprendre des données existantes | Moyenne |
| Afficher des statistiques | Compter les statuts par période | Basse |

## Statuts autorisés

Le projet doit manipuler un ensemble contrôlé de statuts.

```js
const STATUTS = [
  "ecole",
  "entreprise",
  "teletravail",
  "conge",
  "arret_maladie",
  "absence"
];
```

!!! tip "Pourquoi contrôler les valeurs ?"
    Sans liste fermée, vous risquez d'avoir `Ecole`, `école`, `ecole`,
    `EC` ou `présent` pour représenter la même idée.

## Règles métier minimales

- Une présence concerne un seul apprenti.
- Une présence concerne une seule date.
- Une présence possède un statut valide.
- Un apprenti ne doit pas avoir deux présences différentes pour la même date.
- Un sprint possède une date de début et une date de fin.
- La date de fin d'un sprint doit être postérieure ou égale à la date de début.

## Exemple de réponse API

```json
{
  "id": 12,
  "apprenti_id": 3,
  "date_presence": "2026-10-05",
  "statut": "teletravail"
}
```

## Checkpoint

- [ ] Je connais les fonctionnalités prioritaires.
- [ ] Je sais distinguer une règle métier d'un détail d'interface.
- [ ] Je comprends pourquoi les statuts doivent être normalisés.

## Exercice

Classez les fonctionnalités en deux lots :

- version minimale utilisable ;
- améliorations possibles.

## Erreurs fréquentes

- Commencer par l'import CSV avant d'avoir une base stable.
- Créer des statuts libres dans un champ texte sans validation.
- Oublier le cas où une présence existe déjà pour une date donnée.

## Pour aller plus loin

- Ajouter des rôles utilisateur : apprenti, enseignant, administrateur.
- Ajouter un historique des modifications de présence.
