# Environnement Red Hat et Podman

Dans ce projet, vous développez depuis **Windows**, mais la base PostgreSQL
tourne sur une machine distante **Red Hat Linux** dans un conteneur **Podman**.

Cette page explique comment relier les deux environnements sans exposer
PostgreSQL directement sur le réseau.

## Schéma global

Côté Windows, vous utilisez :

- le navigateur ;
- VS Code ;
- Node.js / Express ;
- un terminal PowerShell.

Côté machine Red Hat distante, vous utilisez :

- Podman ;
- un conteneur PostgreSQL ;
- la base `tenex_lab`.

La connexion se fait avec un tunnel SSH :

```text
Windows → tunnel SSH → Red Hat → conteneur PostgreSQL
```

À retenir dès maintenant : votre application Node.js sur Windows se connectera à
`127.0.0.1:15432`. Le tunnel SSH redirigera cette connexion vers PostgreSQL sur
la machine Red Hat.

## Prérequis

Avant de commencer, vous devez avoir :

- un accès SSH à la machine Red Hat ;
- votre identifiant SSH ;
- l'adresse de la machine Red Hat ;
- Podman disponible sur la machine Red Hat ;
- un terminal PowerShell côté Windows.

!!! warning "Valeurs à remplacer"
    Dans les commandes, remplacez `utilisateur` et `adresse-machine-redhat` par
    les vraies informations fournies par l'enseignant ou l'administrateur.

## Tester la connexion SSH depuis Windows

Dans PowerShell, testez la connexion :

```powershell
ssh utilisateur@adresse-machine-redhat
```

TODO :

- remplacer `utilisateur` par votre identifiant SSH ;
- remplacer `adresse-machine-redhat` par l'adresse réelle de la machine Red Hat.

Si la connexion fonctionne, vous arrivez dans un terminal Linux distant.

## Vérifier Podman sur Red Hat

Une fois connecté en SSH à la machine Red Hat, vérifiez que Podman est
disponible.

```bash
podman --version
```

Puis listez les conteneurs en cours :

```bash
podman ps
```

Si aucun conteneur ne tourne encore, la liste peut être vide. Ce n'est pas une
erreur.

## Lancer PostgreSQL avec Podman

Sur la machine Red Hat, lancez un conteneur PostgreSQL :

```bash
podman run -d \
  --name tenex-postgres \
  -e POSTGRES_USER=tenex \
  -e POSTGRES_PASSWORD=tenex_dev \
  -e POSTGRES_DB=tenex_lab \
  -p 127.0.0.1:5432:5432 \
  postgres:16
```

Explication des options :

| Option | Rôle |
|---|---|
| `--name tenex-postgres` | Donne un nom au conteneur |
| `POSTGRES_USER=tenex` | Crée l'utilisateur PostgreSQL |
| `POSTGRES_PASSWORD=tenex_dev` | Définit le mot de passe de développement |
| `POSTGRES_DB=tenex_lab` | Crée la base de données du projet |
| `-p 127.0.0.1:5432:5432` | Rend PostgreSQL accessible uniquement depuis la machine Red Hat |
| `postgres:16` | Utilise l'image PostgreSQL version 16 |

Pourquoi `127.0.0.1` côté Red Hat ?

PostgreSQL n'est pas exposé publiquement sur le réseau. Il est accessible
seulement depuis la machine Red Hat elle-même. Depuis Windows, vous passerez par
un tunnel SSH.

!!! note "Mot de passe de développement"
    `tenex_dev` est un mot de passe pédagogique pour l'environnement de
    développement. N'utilisez pas ce type de mot de passe pour une application
    en production.

## Vérifier le conteneur PostgreSQL

Vérifiez que le conteneur tourne :

```bash
podman ps
```

Consultez les logs :

```bash
podman logs tenex-postgres
```

Ouvrez un client PostgreSQL dans le conteneur :

```bash
podman exec -it tenex-postgres psql -U tenex -d tenex_lab
```

Dans `psql`, vous pouvez tester :

```sql
SELECT current_database();
```

Pour quitter `psql` :

```text
\q
```

## Créer un tunnel SSH depuis Windows

Le tunnel SSH permet de rendre PostgreSQL accessible depuis Windows comme s'il
était local.

Dans un terminal PowerShell sur Windows, lancez :

```powershell
ssh -L 15432:127.0.0.1:5432 utilisateur@adresse-machine-redhat
```

Explication :

| Élément | Rôle |
|---|---|
| `15432` | Port local ouvert sur Windows |
| `127.0.0.1:5432` | PostgreSQL vu depuis la machine Red Hat |
| `utilisateur@adresse-machine-redhat` | Accès SSH à la machine Red Hat |

Tant que cette commande reste ouverte, Windows peut joindre PostgreSQL via :

```text
127.0.0.1:15432
```

!!! warning "Terminal à garder ouvert"
    Ne fermez pas le terminal du tunnel pendant le développement. Si le tunnel
    est fermé, l'application Node.js ne pourra plus se connecter à PostgreSQL.

## Configurer le fichier `.env`

Côté projet Node.js sur Windows, configurez `.env` avec le port local du tunnel.

```env
DB_HOST=127.0.0.1
DB_PORT=15432
DB_USER=tenex
DB_PASSWORD=tenex_dev
DB_NAME=tenex_lab
```

Ce que cela signifie :

- Node.js se connecte à `127.0.0.1:15432` côté Windows ;
- le tunnel SSH redirige vers `127.0.0.1:5432` côté Red Hat ;
- PostgreSQL tourne dans le conteneur Podman ;
- si le tunnel est fermé, la connexion à la base échoue.

## Checkpoint

- [ ] Depuis Windows, `ssh utilisateur@adresse-machine-redhat` fonctionne.
- [ ] Sur Red Hat, `podman ps` affiche le conteneur `tenex-postgres`.
- [ ] Sur Red Hat, `podman exec -it tenex-postgres psql -U tenex -d tenex_lab`
      ouvre bien `psql`.
- [ ] Depuis Windows, le tunnel SSH
      `ssh -L 15432:127.0.0.1:5432 utilisateur@adresse-machine-redhat` reste
      ouvert.
- [ ] Dans le projet Node.js, `.env` contient `DB_HOST=127.0.0.1` et
      `DB_PORT=15432`.
- [ ] L'application Node.js peut se connecter à PostgreSQL tant que le tunnel est
      ouvert.

## Erreurs fréquentes

| Problème | Cause possible | Correction |
|---|---|---|
| Le port `5432` est déjà utilisé sur Windows | PostgreSQL local tourne déjà | Utiliser le port local `15432` pour le tunnel |
| Connexion base impossible | Tunnel SSH fermé | Relancer la commande `ssh -L ...` |
| SSH refuse la connexion | Mauvais identifiant ou mauvaise adresse | Vérifier `utilisateur@adresse-machine-redhat` |
| L'application utilise le mauvais port | `.env` contient `5432` au lieu de `15432` | Mettre `DB_PORT=15432` |
| Le conteneur n'apparaît pas | PostgreSQL est arrêté | Vérifier avec `podman ps -a`, puis redémarrer le conteneur |
| Mot de passe refusé | Mauvais `DB_PASSWORD` | Vérifier la valeur utilisée au lancement du conteneur |
| Confusion sur `localhost` | `localhost` Windows et `localhost` Red Hat ne sont pas la même machine | Passer par le tunnel SSH |

## À retenir

- PostgreSQL tourne sur la machine Red Hat.
- PostgreSQL est lancé dans un conteneur Podman.
- Windows y accède grâce à un tunnel SSH.
- Node.js ne se connecte pas directement à la machine Red Hat.
- Node.js se connecte à `localhost:15432` côté Windows.
- Le tunnel doit rester ouvert pendant le développement.
