# Tenex-Lab Calendrier

Documentation pédagogique MkDocs Material pour le projet **Tenex-Lab Calendrier**.

Le projet documente la réalisation progressive d'une application web de gestion
des présences d'apprentis avec HTML, CSS, JavaScript, Node.js, Express et
PostgreSQL.

> Ce dépôt contient le site de documentation. Il ne contient pas l'application
> complète.

## Prérequis

- Python 3.11 ou supérieur
- Un environnement virtuel Python
- `pip`
- MkDocs Material, installé via `requirements.txt`

## Installation

Depuis la racine du projet :

```bash
python -m venv .venv
```

Sous Windows PowerShell :

```bash
.\.venv\Scripts\Activate.ps1
```

Installer les dépendances :

```bash
python -m pip install -r requirements.txt
```

## Lancer la documentation en local

```bash
python -m mkdocs serve
```

Puis ouvrir :

```text
http://127.0.0.1:8000
```

Si vous utilisez directement le Python du venv sous Windows :

```bash
.\.venv\Scripts\python.exe -m mkdocs serve
```

## Générer le site statique

```bash
python -m mkdocs build
```

Avec le Python du venv :

```bash
.\.venv\Scripts\python.exe -m mkdocs build
```

Le site généré est placé dans :

```text
site/
```

Ce dossier est ignoré par Git, car il est généré automatiquement.

## Commandes utiles

| Commande | Rôle |
|---|---|
| `python -m mkdocs serve` | Lance le serveur local de documentation |
| `python -m mkdocs build` | Génère le site statique |
| `python -m mkdocs build --strict` | Génère le site en traitant les warnings comme erreurs |
| `python -m pip install -r requirements.txt` | Installe les dépendances |

## Structure du dépôt

```text
tenex-lab-calendrier/
├── docs/
│   ├── index.md
│   ├── backend/
│   ├── base-de-donnees/
│   ├── interface/
│   ├── mise-en-route/
│   ├── projet/
│   └── assets/
├── mkdocs.yml
├── requirements.txt
├── .gitignore
└── README.md
```

## Personnalisation visuelle

L'identité Tenex-Lab est configurée avec :

- `docs/assets/images/tenex-lab-logo.png`
- `docs/assets/images/tenex-lab-colors.png`
- `docs/assets/stylesheets/extra.css`

La configuration principale se trouve dans :

```text
mkdocs.yml
```

## Ajouter ou modifier une page

1. Créer ou modifier un fichier Markdown dans `docs/`.
2. Ajouter la page dans la section `nav` de `mkdocs.yml`.
3. Lancer :

```bash
python -m mkdocs serve
```

4. Vérifier le rendu dans le navigateur.

## Vérification avant partage

Avant de publier ou partager la documentation :

```bash
python -m mkdocs build
```

Vérifier aussi :

- aucune page manquante dans la navigation ;
- les liens internes fonctionnent ;
- le logo s'affiche ;
- le footer affiche `© Tenex-Lab 2026 — Made with Material for MkDocs`.

## Licence et usage

© Tenex-Lab 2026
