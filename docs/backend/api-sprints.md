# API des sprints

Les sprints permettent de repérer des périodes de travail dans le calendrier.

Dans Tenex-Lab Calendrier, un sprint sert à afficher une période importante au
milieu des présences : par exemple un sprint de projet, une itération de
développement ou une période de livraison. Les présences répondent à la
question "où est l'apprenti ce jour-là ?", tandis que les sprints répondent à la
question "dans quelle période de projet se trouve-t-on ?".

## Rôle du routeur

Un `router` Express regroupe les routes liées à un même sujet. Ici, le fichier
`src/routes/sprints.routes.js` regroupe les routes liées aux sprints.

Dans le fichier `src/routes/sprints.routes.js`, commencez par ce squelette :

```js
import express from "express";

const router = express.Router();

// TODO : ajouter ici les routes liées aux sprints

export default router;
```

Dans le fichier `src/server.js`, ce routeur devra ensuite être branché avec :

```js
import sprintsRouter from "./routes/sprints.routes.js";

app.use("/api/sprints", sprintsRouter);
```

## Routes attendues

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/sprints` | Lister les sprints |
| `GET` | `/api/sprints?mois=2026-05` | Lister les sprints qui croisent un mois |
| `POST` | `/api/sprints` | Créer un sprint |
| `PUT` | `/api/sprints/:id` | Modifier un sprint |
| `DELETE` | `/api/sprints/:id` | Supprimer un sprint |

## Exemple de sprint

```json
{
  "nom": "Sprint 3",
  "date_debut": "2026-05-18",
  "date_fin": "2026-05-29"
}
```

## Création SQL

Dans une requête utilisée par `src/routes/sprints.routes.js`, utilisez :

```sql
INSERT INTO sprints (nom, date_debut, date_fin)
VALUES ($1, $2, $3)
RETURNING *;
```

## Récupérer les sprints d'un mois

Pour afficher le calendrier de mai 2026, l'interface peut appeler :

```text
GET /api/sprints?mois=2026-05
```

Cette route doit renvoyer les sprints qui croisent le mois demandé. Un sprint
croise un mois si :

- il commence avant la fin du mois ;
- il se termine après le début du mois.

Autrement dit, il n'est pas nécessaire que le sprint soit entièrement contenu
dans le mois. Un sprint du 28 avril au 9 mai doit apparaître dans le calendrier
de mai.

## Intersection de dates

Pour le mois de mai 2026, on peut définir :

- début du mois : `2026-05-01` ;
- début du mois suivant : `2026-06-01`.

La condition SQL suivante récupère les sprints qui croisent cette période :

Dans la route `GET /api/sprints`, utilisez une requête de ce type :

```sql
SELECT id, nom, date_debut, date_fin
FROM sprints
WHERE date_debut < $2
  AND date_fin >= $1
ORDER BY date_debut;
```

Avec les paramètres :

```text
$1 = 2026-05-01
$2 = 2026-06-01
```

Cette condition exclut seulement les sprints totalement avant mai ou totalement
après mai.

## Exemple de réponse JSON

```json
[
  {
    "id": 2,
    "nom": "Sprint 2",
    "date_debut": "2026-04-28",
    "date_fin": "2026-05-09"
  },
  {
    "id": 3,
    "nom": "Sprint 3",
    "date_debut": "2026-05-18",
    "date_fin": "2026-05-29"
  }
]
```

## Validation

Avant insertion :

- le nom ne doit pas être vide ;
- `date_debut` doit être une date valide ;
- `date_fin` doit être une date valide ;
- `date_fin` doit être supérieure ou égale à `date_debut`.

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `src/routes/sprints.routes.js` ;
- une route `GET /api/sprints?mois=YYYY-MM` ;
- une capture ou un copier-coller du JSON des sprints qui croisent un mois.

## Checkpoint

- [ ] J'appelle `POST /api/sprints` avec `date_debut` et `date_fin` valides ; la
      réponse contient un `id`.
- [ ] J'appelle `GET /api/sprints` et je retrouve le sprint créé dans le tableau
      JSON.
- [ ] J'essaie de créer un sprint avec `date_fin` avant `date_debut` et l'API
      refuse la requête.
- [ ] J'insère un sprint du `2026-04-28` au `2026-05-09`, puis j'appelle
      `GET /api/sprints?mois=2026-05` et je vérifie qu'il est renvoyé.
- [ ] J'insère un sprint du `2026-06-02` au `2026-06-12`, puis j'appelle
      `GET /api/sprints?mois=2026-05` et je vérifie qu'il n'est pas renvoyé.
- [ ] Je peux montrer sur un calendrier de mai quelles dates sont couvertes par
      chaque sprint renvoyé.
- [ ] Je vérifie que `src/server.js` branche le routeur avec
      `app.use("/api/sprints", sprintsRouter)`.

## Exercice

Créez une route qui renvoie uniquement les sprints qui croisent un mois donné.

Exemple :

```text
GET /api/sprints?mois=2026-05
```

## Erreurs fréquentes

- Autoriser une date de fin avant la date de début.
- Confondre sprint et présence.
- Supprimer un sprint sans demander confirmation côté interface.

## Pour aller plus loin

- Gérer les chevauchements entre sprints.
- Ajouter une couleur par sprint.
