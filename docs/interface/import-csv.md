# Import CSV

L'import CSV permet de reprendre des données existantes.

## Avant de commencer

L'import CSV est plus délicat que l'export, car les données viennent de
l'extérieur. Le serveur doit donc vérifier chaque ligne avant de modifier la
base.

Ce que vous devez déjà avoir :

- une table `apprentis` avec des emails connus ;
- une route d'upsert des présences ;
- une liste de statuts autorisés.

## Exemple de fichier

```csv
email,date_presence,statut
ada.lovelace@example.test,2026-09-14,ecole
ada.lovelace@example.test,2026-09-15,teletravail
```

## Stratégie d'import

1. Lire le fichier.
2. Vérifier les colonnes.
3. Valider chaque ligne.
4. Chercher l'apprenti par email.
5. Insérer ou mettre à jour la présence.
6. Retourner un bilan d'import.

## Deux stratégies de parsing

### Parsing manuel simple

Pour un fichier très simple, vous pouvez découper le texte ligne par ligne.

Dans le fichier `public/js/import-csv.js`, ajoutez :

```js
function parseSimpleCsv(text) {
  const lines = text.trim().split(/\r?\n/);

  // TODO : récupérer la première ligne pour obtenir les colonnes
  // TODO : parcourir les lignes suivantes
  // TODO : découper chaque ligne en valeurs
  // TODO : construire un objet par ligne

  return [];
}
```

Cette approche est utile pour comprendre le format, mais elle ne gère pas
correctement tous les cas : virgules dans une valeur, guillemets, retours à la
ligne dans une cellule.

### Utiliser une bibliothèque

Pour un import plus fiable, utilisez une bibliothèque spécialisée, par exemple
Papa Parse côté navigateur ou une bibliothèque CSV côté Node.js.

L'intérêt d'une bibliothèque :

- gestion des guillemets ;
- gestion des séparateurs ;
- meilleure détection des erreurs ;
- code plus robuste.

!!! warning "Choix pédagogique"
    Le parsing manuel est acceptable pour un exercice guidé. Pour un vrai import
    utilisateur, privilégiez une bibliothèque.

## Lire un fichier côté navigateur

Exemple minimal avec `input type="file"` :

Dans le fichier `public/index.html`, ajoutez :

```html
<input id="csv-file" type="file" accept=".csv,text/csv">
```

Dans le fichier `public/js/import-csv.js`, ajoutez :

```js
const input = document.querySelector("#csv-file");

input.addEventListener("change", async () => {
  const file = input.files[0];

  if (!file) {
    return;
  }

  const text = await file.text();
  const rows = parseSimpleCsv(text);

  console.log(rows);
});
```

## Exemple de bilan

```json
{
  "validRows": 42,
  "ignoredRows": 3,
  "imported": 40,
  "errors": [
    {
      "line": 8,
      "message": "Statut inconnu"
    },
    {
      "line": 12,
      "message": "Email apprenti introuvable"
    }
  ]
}
```

Un bilan d'import doit permettre à l'utilisateur de comprendre ce qui s'est
passé :

- lignes valides ;
- lignes ignorées ;
- lignes réellement importées ;
- erreurs avec numéro de ligne et message clair.

## Erreurs à détecter

| Erreur possible | Exemple | Comportement attendu |
|---|---|---|
| Colonne manquante | Pas de colonne `statut` | Refuser le fichier ou signaler l'erreur |
| Statut inconnu | `present` | Ignorer la ligne et ajouter une erreur |
| Date invalide | `2026-15-40` | Ignorer la ligne et ajouter une erreur |
| Email inconnu | `inconnu@example.test` | Ignorer la ligne sans créer de présence orpheline |
| Ligne vide | Ligne sans contenu | Compter la ligne comme ignorée |
| Doublon | Même email et même date deux fois | Garder une règle claire : ignorer ou remplacer |

## Validation côté serveur

Même si le navigateur vérifie le fichier, le serveur doit refaire les contrôles.

Dans une route backend comme `src/routes/import.routes.js`, utilisez une
validation de ce type :

```js
function isValidStatus(status) {
  return [
    "ecole",
    "entreprise",
    "teletravail",
    "conge",
    "arret_maladie",
    "absence"
  ].includes(status);
}
```

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un exemple de fichier CSV d'import ;
- une fonction ou route qui lit ce fichier ;
- un bilan d'import indiquant les lignes valides, ignorées et en erreur.

## Checkpoint

- [ ] Je prépare un fichier CSV valide avec les colonnes `email`,
      `date_presence` et `statut`.
- [ ] J'importe ce fichier et j'obtiens un bilan JSON avec `imported`, `skipped`
      et `errors`.
- [ ] Je vérifie en SQL qu'une ligne importée existe bien dans `presences`.
- [ ] J'importe volontairement une ligne avec un statut invalide et le bilan
      indique le numéro de ligne en erreur.
- [ ] J'importe une ligne avec un email inconnu et le serveur ne crée pas de
      présence orpheline.

## Exercice

Écrivez la liste des erreurs possibles pendant un import CSV.

Puis complétez la logique d'import pour produire un bilan avec :

- le nombre de lignes valides ;
- le nombre de lignes ignorées ;
- la liste des erreurs avec leur numéro de ligne.

## Erreurs fréquentes

- Faire confiance au CSV sans validation.
- Arrêter tout l'import à la première ligne invalide.
- Importer par nom au lieu d'un identifiant stable comme l'email.

## Pour aller plus loin

- Proposer un aperçu avant import.
- Permettre à l'utilisateur de corriger les lignes invalides.
