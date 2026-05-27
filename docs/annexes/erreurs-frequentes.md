# Erreurs fréquentes

Cette page rassemble les problèmes les plus courants pendant le projet.

## Le serveur ne démarre pas

Vérifiez :

- que les dépendances sont installées ;
- que vous êtes dans le bon dossier ;
- que le port n'est pas déjà utilisé ;
- que le fichier appelé existe bien.

```bash
npm install
npm run dev
```

## La base refuse la connexion

Causes possibles :

- PostgreSQL n'est pas lancé ;
- `DATABASE_URL` est incorrecte ;
- la base n'existe pas ;
- l'utilisateur ou le mot de passe est faux.

## `req.body` est vide

Vous avez probablement oublié :

```js
app.use(express.json());
```

## La route renvoie `404`

Vérifiez :

- l'URL appelée ;
- la méthode HTTP ;
- le préfixe utilisé dans `app.use`;
- l'ordre de déclaration des routes.

## Le calendrier affiche le mauvais mois

En JavaScript, les mois commencent à `0`.

```js
new Date(2026, 0, 1); // janvier
new Date(2026, 8, 1); // septembre
```

## La présence existe déjà

Si vous avez une contrainte `UNIQUE (apprenti_id, date_presence)`, une insertion
peut échouer si la ligne existe déjà. Utilisez `ON CONFLICT` pour faire un
upsert.

## Le CSV est mal ouvert dans Excel

Points à vérifier :

- encodage UTF-8 ;
- séparateur attendu ;
- présence d'un en-tête ;
- valeurs correctement échappées.

## Checkpoint

- [ ] Je lis le message d'erreur complet.
- [ ] Je vérifie le terminal serveur.
- [ ] Je teste l'API indépendamment de l'interface.

## Exercice

Choisissez une erreur que vous avez rencontrée et documentez :

- le symptôme ;
- la cause ;
- la correction ;
- le test qui prouve que c'est corrigé.

## Pour aller plus loin

- Ajouter un middleware global de gestion d'erreurs.
- Ajouter des logs structurés côté serveur.
