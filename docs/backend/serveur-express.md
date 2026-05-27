# Serveur Express

Express permet de créer un serveur HTTP en JavaScript.

## Avant de commencer

Le backend est l'intermédiaire entre le navigateur et PostgreSQL. Le navigateur
ne doit pas se connecter directement à la base : il appelle des routes HTTP, et
le serveur décide quelles requêtes SQL exécuter.

Ce que vous devez déjà avoir :

- un projet Node.js initialisé ;
- un `package.json` configuré en ES modules ;
- une idée des tables à manipuler.

## Préparer les modules JavaScript

Les exemples backend de cette documentation utilisent **ES modules** :

```js
import express from "express";
```

L'autre style courant dans Node.js s'appelle **CommonJS** :

```js
const express = require("express");
```

Pour utiliser `import` et `export`, configurez `package.json` ainsi :

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  },
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

!!! warning "Erreur fréquente"
    Si `"type": "module"` est absent, Node.js peut refuser le fichier au premier
    `import`. Dans ce projet, gardez la même syntaxe partout : `import` /
    `export`.

## Serveur minimal

Dans le fichier `src/server.js`, ajoutez :

```js
import express from "express";

const app = express();
const port = process.env.PORT || 3000;

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({ status: "ok" });
});

app.listen(port, () => {
  console.log(`Serveur lancé sur http://localhost:${port}`);
});
```

## Lire une requête HTTP

Une route Express reçoit deux objets principaux :

| Objet | Rôle |
|---|---|
| `req` | La requête envoyée par le client |
| `res` | La réponse renvoyée par le serveur |

## Exemple de route avec paramètre

Dans le fichier `src/server.js`, ajoutez cette route avant `app.listen(...)` :

```js
app.get("/api/apprentis/:id", (req, res) => {
  const id = Number(req.params.id);
  res.json({ id });
});
```

## Brancher un routeur

Quand une API grandit, on évite de mettre toutes les routes dans `server.js`.
Un `router` Express permet de regrouper les routes d'un même sujet dans un
fichier séparé.

Par exemple, les routes des apprentis peuvent être écrites dans
`src/routes/apprentis.routes.js`, puis branchées dans `src/server.js`.

Dans le fichier `src/server.js`, importez le routeur :

```js
import apprentisRouter from "./routes/apprentis.routes.js";
```

Puis branchez-le avant `app.listen(...)` :

```js
app.use("/api/apprentis", apprentisRouter);
```

!!! tip "À retenir"
    Le préfixe `"/api/apprentis"` est ajouté à toutes les routes définies dans
    `apprentis.routes.js`.

## Codes HTTP utiles

| Code | Signification |
|---|---|
| `200` | Succès |
| `201` | Ressource créée |
| `400` | Requête invalide |
| `404` | Ressource introuvable |
| `500` | Erreur serveur |

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `src/server.js` qui démarre sans erreur ;
- une route `GET /api/health` testable ;
- une capture ou un copier-coller du JSON `{ "status": "ok" }`.

## Checkpoint

- [ ] Je lance le serveur avec `npm run dev` ou `node src/server.js` sans erreur.
- [ ] J'appelle `GET /api/health` et j'obtiens la réponse JSON
      `{ "status": "ok" }`.
- [ ] J'appelle une route avec paramètre, par exemple `GET /api/apprentis/1`, et
      je vois l'`id` renvoyé dans le JSON.
- [ ] Je vérifie que `package.json` contient `"type": "module"` avant d'utiliser
      `import`.
- [ ] Je peux expliquer quelle ligne `app.use(...)` branche un routeur dans
      `src/server.js`.

## Exercice

Créez une route :

```text
GET /api/version
```

Elle doit renvoyer :

```json
{
  "name": "Tenex-Lab Calendrier",
  "version": "0.1.0"
}
```

## Erreurs fréquentes

- Oublier `app.use(express.json())`.
- Renvoyer du texte au lieu d'un objet JSON.
- Ne jamais gérer les erreurs.

## Pour aller plus loin

- Découper les routes dans plusieurs fichiers.
- Ajouter un middleware de log des requêtes.

## Passage à l'étape suivante

Quand les routes API répondent correctement en JSON, vous pouvez construire
l'interface. Elle n'accèdera pas directement à PostgreSQL : elle utilisera
`fetch` pour appeler l'API Express.
