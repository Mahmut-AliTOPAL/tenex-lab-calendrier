# API des présences

L'API des présences est le coeur métier de l'application.

## Rôle du routeur

Un `router` Express regroupe les routes liées à un même sujet. Ici, le fichier
`src/routes/presences.routes.js` regroupe les routes liées aux présences.

Dans le fichier `src/routes/presences.routes.js`, commencez par ce squelette :

```js
import express from "express";

const router = express.Router();

// TODO : ajouter ici les routes liées aux présences

export default router;
```

Dans le fichier `src/server.js`, ce routeur devra ensuite être branché avec :

```js
import presencesRouter from "./routes/presences.routes.js";

app.use("/api/presences", presencesRouter);
```

## Routes attendues

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/presences?mois=2026-09` | Lister les présences d'un mois |
| `GET` | `/api/apprentis/:id/presences` | Lister les présences d'un apprenti |
| `POST` | `/api/presences` | Créer ou modifier une présence pour un apprenti et une date |
| `PUT` | `/api/presences/:id` | Optionnel : modifier une présence déjà identifiée par son `id` |
| `DELETE` | `/api/presences/:id` | Supprimer une présence |

## Stratégie retenue : upsert

Pour une cellule du calendrier, on utilise :

```text
POST /api/presences
```

Cette route fonctionne comme un **upsert** :

- si aucune présence n'existe encore pour `apprenti_id + date_presence`, elle est créée ;
- si une présence existe déjà pour `apprenti_id + date_presence`, son `statut` est mis à jour.

Le mot **upsert** vient de la contraction de :

- `update` : mettre à jour ;
- `insert` : insérer.

Cette stratégie est adaptée à une grille de calendrier, car l'interface connaît
naturellement l'apprenti, la date et le statut choisi. Elle n'a pas toujours
besoin de connaître l'identifiant technique `id` de la ligne en base.

!!! note "Rôle de PUT"
    `PUT /api/presences/:id` peut exister dans une API plus complète, mais ce
    n'est pas la route principale utilisée par le calendrier. Dans ce projet, la
    saisie d'une cellule passe par `POST /api/presences` avec upsert.

## Créer ou modifier une présence

```json
{
  "apprenti_id": 1,
  "date_presence": "2026-09-14",
  "statut": "ecole"
}
```

## Requête SQL avec conflit

PostgreSQL permet d'exprimer l'upsert avec `ON CONFLICT`.

La contrainte `UNIQUE (apprenti_id, date_presence)` garantit qu'un apprenti ne
peut avoir qu'une seule présence pour une date donnée. Si une insertion viole
cette contrainte, PostgreSQL exécute la partie `DO UPDATE`.

Dans une requête utilisée par `src/routes/presences.routes.js`, utilisez :

```sql
INSERT INTO presences (apprenti_id, date_presence, statut)
VALUES ($1, $2, $3)
ON CONFLICT (apprenti_id, date_presence)
DO UPDATE SET statut = EXCLUDED.statut
RETURNING *;
```

## Exemple de route

La route suivante applique la même stratégie pour une création et une
modification depuis le calendrier.

Dans le fichier `src/routes/presences.routes.js`, ajoutez :

```js
router.post("/", async (req, res) => {
  const { apprenti_id, date_presence, statut } = req.body;

  const result = await pool.query(
    `INSERT INTO presences (apprenti_id, date_presence, statut)
     VALUES ($1, $2, $3)
     ON CONFLICT (apprenti_id, date_presence)
     DO UPDATE SET statut = EXCLUDED.statut
     RETURNING *`,
    [apprenti_id, date_presence, statut]
  );

  res.status(201).json(result.rows[0]);
});
```

!!! tip "Même route, même geste utilisateur"
    Pour l'utilisateur, choisir un statut dans une cellule est toujours le même
    geste. Le serveur décide ensuite s'il doit créer ou mettre à jour la ligne.

## Validation

- L'apprenti doit exister.
- La date doit être valide.
- Le statut doit être autorisé.

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `src/routes/presences.routes.js` ;
- une route `POST /api/presences` qui fonctionne en upsert ;
- une capture ou un copier-coller du JSON retourné après modification d'une présence.

## Checkpoint

- [ ] J'appelle `POST /api/presences` avec un `apprenti_id`, une `date_presence`
      et un `statut` valides ; la réponse contient la présence enregistrée.
- [ ] J'appelle une deuxième fois `POST /api/presences` avec le même
      `apprenti_id` et la même `date_presence`, mais avec un autre `statut`.
- [ ] Je vérifie en SQL qu'une seule ligne existe pour ce couple :
      `SELECT COUNT(*) FROM presences WHERE apprenti_id = 1 AND date_presence = '2026-09-14';`
- [ ] J'appelle `GET /api/presences?mois=2026-09` et la présence modifiée apparaît
      dans le JSON.
- [ ] J'envoie volontairement un statut invalide et l'API renvoie une erreur.
- [ ] Je vérifie que `src/server.js` branche le routeur avec
      `app.use("/api/presences", presencesRouter)`.

## Exercice

Implémentez `GET /api/presences?mois=YYYY-MM`.

Indice :

Dans la route `GET /api/presences`, la condition SQL peut commencer par :

```sql
WHERE date_presence >= $1
  AND date_presence < $2
```

## Erreurs fréquentes

- Stocker le mois sous forme de texte séparé.
- Autoriser plusieurs présences pour la même date.
- Ne pas vérifier le statut reçu.
- Utiliser `PUT /api/presences/:id` depuis le calendrier alors que l'interface ne
  connaît pas forcément l'`id` de la présence.

## Pour aller plus loin

- Ajouter un commentaire optionnel sur une présence.
- Enregistrer l'utilisateur qui a fait la modification.
