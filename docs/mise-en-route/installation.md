# Installation de l'environnement

Cette page décrit l'environnement nécessaire pour développer le projet.

## Avant de commencer

Cette étape sert à vérifier que votre poste peut lancer un projet Node.js et se
connecter plus tard à PostgreSQL. Ne codez pas encore l'application : préparez
seulement les outils et le dossier de travail.

Ce que vous devez obtenir avant de passer à la suite :

- les commandes `node --version` et `npm --version` fonctionnent ;
- le projet contient un `package.json` ;
- les dépendances de base peuvent être installées.

## Outils requis

| Outil | Usage |
|---|---|
| Node.js | Exécuter le serveur Express |
| npm | Installer les dépendances |
| PostgreSQL | Stocker les données |
| Git | Versionner le code |
| VS Code | Éditer le projet |
| Navigateur | Tester l'interface |

!!! note "PostgreSQL dans l'environnement Tenex-Lab"
    Dans l'environnement Tenex-Lab, PostgreSQL ne sera pas installé directement
    sur Windows. Il tournera sur une machine Red Hat distante, dans un conteneur
    lancé avec Podman. Depuis Windows, vous y accéderez grâce à un tunnel SSH.

    La page suivante détaille cette configuration.

## Vérifier Node.js

Dans un terminal :

```bash
node --version
npm --version
```

Vous devez obtenir deux numéros de version.

## Initialiser un projet Node.js

```bash
mkdir tenex-lab-calendrier
cd tenex-lab-calendrier
npm init -y
```

## Installer Express et PostgreSQL

```bash
npm install express pg dotenv
npm install --save-dev nodemon
```

## Exemple de scripts npm

Dans `package.json`, ajoutez aussi `"type": "module"` pour utiliser la syntaxe
`import` / `export` dans les fichiers JavaScript du serveur.

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

## CommonJS et ES modules

Node.js accepte deux styles de modules JavaScript.

| Style | Exemple |
|---|---|
| CommonJS | `const express = require("express")` |
| ES modules | `import express from "express"` |

Dans ce projet, la documentation utilise **ES modules**. Cela permet d'écrire :

```js
import express from "express";
export function hello() {}
```

!!! warning "Configuration obligatoire"
    Sans `"type": "module"` dans `package.json`, Node.js peut refuser les lignes
    qui commencent par `import` avec une erreur du type `Cannot use import
    statement outside a module`.

## Variables d'environnement

Créez un fichier `.env` :

```env
PORT=3000
DATABASE_URL=postgres://postgres:postgres@localhost:5432/tenex_lab
```

!!! warning "Sécurité"
    Ne versionnez pas le fichier `.env` dans Git. Ajoutez-le dans `.gitignore`.

## Checkpoint

- [ ] `node --version` fonctionne.
- [ ] `npm --version` fonctionne.
- [ ] PostgreSQL est installé.
- [ ] `package.json` contient `"type": "module"`.
- [ ] Je peux lancer un serveur Node.js localement.

## Exercice

Créez un fichier `src/server.js` qui affiche simplement :

```js
console.log("Serveur Tenex-Lab prêt");
```

Puis lancez-le avec :

```bash
node src/server.js
```

## Erreurs fréquentes

- Installer les dépendances dans le mauvais dossier.
- Oublier de relancer le serveur après une modification.
- Confondre le port du serveur Express avec le port PostgreSQL.

## Pour aller plus loin

- Installer `psql`, le client en ligne de commande PostgreSQL.
- Configurer un outil graphique comme DBeaver ou pgAdmin.
