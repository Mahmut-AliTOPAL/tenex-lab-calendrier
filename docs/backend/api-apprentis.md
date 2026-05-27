# API des apprentis

L'API des apprentis permet de créer, lister, consulter et modifier les
apprentis.

## Rôle du routeur

Un `router` Express regroupe les routes liées à un même sujet. Ici, le fichier
`src/routes/apprentis.routes.js` regroupe les routes liées aux apprentis.

Dans le fichier `src/routes/apprentis.routes.js`, commencez par ce squelette :

```js
import express from "express";

const router = express.Router();

// TODO : ajouter ici les routes liées aux apprentis

export default router;
```

Dans le fichier `src/server.js`, ce routeur devra ensuite être branché avec :

```js
import apprentisRouter from "./routes/apprentis.routes.js";

app.use("/api/apprentis", apprentisRouter);
```

## Routes attendues

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/apprentis` | Lister les apprentis |
| `GET` | `/api/apprentis/:id` | Consulter un apprenti |
| `POST` | `/api/apprentis` | Créer un apprenti |
| `PUT` | `/api/apprentis/:id` | Modifier un apprenti |
| `DELETE` | `/api/apprentis/:id` | Supprimer un apprenti |

## Exemple de création

Requête :

```http
POST /api/apprentis
Content-Type: application/json
```

```json
{
  "nom": "Lovelace",
  "prenom": "Ada",
  "email": "ada.lovelace@example.test"
}
```

Réponse :

```json
{
  "id": 1,
  "nom": "Lovelace",
  "prenom": "Ada",
  "email": "ada.lovelace@example.test"
}
```

## Exemple de route Express

Dans le fichier `src/routes/apprentis.routes.js`, ajoutez :

```js
router.get("/", async (req, res) => {
  const result = await pool.query(
    "SELECT id, nom, prenom, email FROM apprentis ORDER BY nom, prenom"
  );

  res.json(result.rows);
});
```

## Validation minimale

Avant d'insérer un apprenti :

- `nom` ne doit pas être vide ;
- `prenom` ne doit pas être vide ;
- `email` doit être présent ;
- `email` doit être unique.

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `src/routes/apprentis.routes.js` ;
- des routes capables de lister et créer des apprentis ;
- une capture ou un copier-coller d'un JSON retourné par `GET /api/apprentis`.

## Checkpoint

- [ ] J'appelle `GET /api/apprentis` et j'obtiens un tableau JSON.
- [ ] J'appelle `POST /api/apprentis` avec un apprenti valide et la réponse
      contient un `id`.
- [ ] J'appelle `GET /api/apprentis/:id` avec l'`id` créé et je retrouve le même
      email.
- [ ] J'appelle `GET /api/apprentis/999999` et l'API répond avec le code `404`.
- [ ] J'envoie volontairement un email déjà utilisé et l'API renvoie une erreur
      compréhensible.
- [ ] Je vérifie que `src/server.js` branche le routeur avec
      `app.use("/api/apprentis", apprentisRouter)`.

## Exercice

Implémentez la route `GET /api/apprentis/:id`.

Si l'apprenti n'existe pas, renvoyez :

```json
{
  "error": "Apprenti introuvable"
}
```

avec le code HTTP `404`.

## Erreurs fréquentes

- Renvoyer un tableau pour une route de détail.
- Ne pas convertir `req.params.id` en nombre.
- Laisser PostgreSQL renvoyer une erreur brute à l'utilisateur.

## Pour aller plus loin

- Ajouter une recherche par nom.
- Ajouter une pagination.
