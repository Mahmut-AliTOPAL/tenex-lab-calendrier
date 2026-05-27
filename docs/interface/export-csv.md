# Export CSV

L'export CSV permet de produire un fichier utilisable dans un tableur.

## Avant de commencer

L'export CSV est une fonctionnalité avancée : elle devient utile quand les
présences existent déjà en base et peuvent être récupérées par l'API.

Ce que vous devez déjà avoir :

- des présences enregistrées ;
- une route qui permet de filtrer par mois ;
- un format de colonnes décidé à l'avance.

## Format attendu

Exemple :

```csv
apprenti,date_presence,statut
Ada Lovelace,2026-09-14,ecole
Ada Lovelace,2026-09-15,entreprise
```

## Route possible

```text
GET /api/export/presences?mois=2026-09
```

## Construire une ligne CSV

Une valeur CSV doit être échappée si elle contient :

- une virgule `,` ;
- un point-virgule `;` si votre fichier utilise ce séparateur ;
- un guillemet `"` ;
- un retour à la ligne.

La règle principale : si une valeur est entourée par des guillemets, chaque
guillemet interne doit être doublé.

Exemple :

```csv
"Ada, Lovelace","2026-09-14","a dit ""présente"""
```

Dans le fichier `public/js/export-csv.js`, ajoutez :

```js
function escapeCsvValue(value, separator = ",") {
  const text = String(value ?? "");

  // TODO : détecter si text contient le séparateur
  // TODO : détecter si text contient un guillemet
  // TODO : détecter si text contient un retour à la ligne
  // TODO : si nécessaire, entourer la valeur avec des guillemets
  // TODO : penser à doubler les guillemets internes

  return text;
}
```

Questions guidées :

1. Comment gérer une valeur contenant un point-virgule ?
2. Comment gérer une valeur contenant un guillemet ?
3. Comment déclencher le téléchargement ?

## Transformer des objets en CSV

Exemple de données JavaScript :

```js
const presences = [
  {
    apprenti: "Ada Lovelace",
    date_presence: "2026-09-14",
    statut: "ecole"
  },
  {
    apprenti: "Alan Turing",
    date_presence: "2026-09-14",
    statut: "teletravail"
  }
];
```

Transformation à compléter :

Dans le fichier `public/js/export-csv.js`, ajoutez :

```js
function objectsToCsv(rows, columns, separator = ",") {
  const header = columns.join(separator);

  const lines = rows.map((row) => {
    // TODO : transformer chaque objet en ligne CSV
    // Indice : utilisez columns.map(...)
    return "";
  });

  return [header, ...lines].join("\n");
}

const csvContent = objectsToCsv(
  presences,
  ["apprenti", "date_presence", "statut"]
);
```

Le résultat attendu :

```csv
apprenti,date_presence,statut
Ada Lovelace,2026-09-14,ecole
Alan Turing,2026-09-14,teletravail
```

## Télécharger le CSV côté navigateur

Si le CSV est généré dans le navigateur, vous pouvez créer un fichier
téléchargeable avec un `Blob`.

Dans le fichier `public/js/export-csv.js`, ajoutez :

```js
function downloadCsv(filename, csvContent) {
  // TODO : créer un Blob avec le contenu CSV

  // TODO : créer une URL temporaire avec URL.createObjectURL(...)
  // TODO : créer un lien <a>
  // TODO : renseigner link.href et link.download
  // TODO : déclencher le clic sur le lien
  // TODO : libérer l'URL temporaire

  console.log(filename, csvContent);
}

downloadCsv("presences-2026-09.csv", csvContent);
```

## Réponse HTTP

Dans une route backend comme `src/routes/export.routes.js`, renvoyez le CSV avec
ces en-têtes :

```js
res.setHeader("Content-Type", "text/csv; charset=utf-8");
res.setHeader(
  "Content-Disposition",
  'attachment; filename="presences-2026-09.csv"'
);
res.send(csvContent);
```

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- une route ou une fonction d'export CSV ;
- un fichier CSV exporté contenant un en-tête ;
- une preuve que le fichier s'ouvre correctement dans un tableur.

## Checkpoint

- [ ] J'appelle `GET /api/export/presences?mois=2026-09` et le navigateur
      télécharge un fichier `.csv`.
- [ ] J'ouvre le fichier exporté et la première ligne contient l'en-tête
      `apprenti,date_presence,statut`.
- [ ] Je vérifie qu'une présence connue en base apparaît dans le fichier.
- [ ] Je teste une valeur contenant une virgule ou un guillemet et je vérifie
      qu'elle est correctement échappée dans le CSV.
- [ ] Je contrôle dans l'onglet réseau que la réponse utilise le type
      `text/csv`.

## Exercice

Ajoutez une route d'export qui renvoie toutes les présences d'un mois.

Complétez aussi les fonctions `escapeCsvValue`, `objectsToCsv` et `downloadCsv`
sans copier une solution complète : testez chaque fonction avec un petit tableau
de présences.

## Erreurs fréquentes

- Oublier l'en-tête CSV.
- Ne pas échapper les valeurs contenant une virgule.
- Renvoyer du JSON au lieu du CSV.

## Pour aller plus loin

- Ajouter un export par apprenti.
- Ajouter un export compatible avec l'ancien fichier Excel.
