# Style du calendrier

Le CSS rend le calendrier lisible. Il ne change pas les données, mais il aide
l'utilisateur à comprendre rapidement les statuts et les périodes importantes.

Dans Tenex-Lab Calendrier, le tableau peut contenir beaucoup d'informations :
plusieurs apprentis, tous les jours d'un mois et plusieurs statuts différents.
Sans CSS, le calendrier devient vite difficile à lire.

## Avant de commencer

Cette étape arrive avant ou pendant la construction de l'interface calendrier.
L'objectif n'est pas de faire une maquette complexe, mais de rendre le tableau
clair, sobre et professionnel.

Ce que vous devez obtenir avant de passer à la suite :

- un fichier `public/css/style.css` ;
- des classes CSS pour les statuts principaux ;
- un calendrier lisible sur un écran standard.

## Notions à comprendre

Le CSS sert à séparer la structure HTML de la présentation visuelle.

Dans ce projet :

- le HTML décrit les cellules du calendrier ;
- JavaScript ajoute les statuts ;
- CSS rend les statuts visibles avec des couleurs et espacements cohérents.

## Organiser le style

Dans le fichier `public/css/style.css`, regroupez les styles par zone.

```css
/* TODO : styles généraux */

/* TODO : barre de navigation du calendrier */

/* TODO : tableau du calendrier */

/* TODO : statuts de présence */
```

Gardez des noms de classes simples et lisibles, par exemple :

```html
<td class="status-cell statut-ecole">École</td>
```

Une bonne convention de nommage permet de comprendre rapidement le rôle d'une
classe :

- `calendar-table` pour le tableau ;
- `status-cell` pour une cellule de statut ;
- `statut-ecole`, `statut-entreprise`, etc. pour les statuts métier.

## Rendre le tableau lisible

Un tableau de présences peut devenir large. Commencez par travailler :

- l'espacement des cellules ;
- l'alignement du texte ;
- la lisibilité des en-têtes ;
- la distinction des week-ends.

Exemple partiel :

```css
.calendar-table {
  width: 100%;
  border-collapse: collapse;
}

.calendar-table th,
.calendar-table td {
  /* TODO : ajouter une bordure légère */
  /* TODO : ajouter un espacement intérieur */
}

.status-cell {
  /* TODO : ajouter un padding */
  /* TODO : centrer le texte */
  /* TODO : ajouter une bordure légère */
}
```

## Classes CSS pour les statuts

Chaque statut peut avoir une classe dédiée. L'objectif est de reconnaître le
statut sans rendre l'interface trop colorée.

```css
.statut-ecole {
  /* TODO : choisir une couleur de fond lisible */
}

.statut-entreprise {
  /* TODO : choisir une couleur différente mais sobre */
}

.statut-teletravail {
  /* TODO : choisir une couleur facile à distinguer */
}

.statut-conge {
  /* TODO : choisir une couleur calme */
}

.statut-arret-maladie {
  /* TODO : choisir une couleur d'alerte lisible */
}

.statut-absence {
  /* TODO : choisir une couleur visible sans être agressive */
}
```

## Utiliser les couleurs Tenex-Lab

La documentation utilise déjà l'identité Tenex-Lab. Pour l'application, gardez
un style sobre :

- vert principal pour les éléments structurants ;
- citron clair pour les accents ;
- gris anthracite pour le texte ;
- peu de couleurs très saturées dans les cellules.

Évitez de transformer le calendrier en mosaïque trop vive. Les couleurs doivent
aider à lire, pas attirer l'attention partout.

Exemple partiel d'utilisation sobre :

```css
:root {
  --tenex-green: #132f13;
  --tenex-lemon: #cee44a;
  --tenex-text: #2b2b2b;
}

.calendar-header {
  /* TODO : utiliser le vert Tenex-Lab pour structurer l'en-tête */
}

.statut-ecole {
  /* TODO : utiliser une couleur claire avec un texte lisible */
}
```

## Vérifier la lisibilité

Avant de valider votre style, regardez le calendrier comme un utilisateur :

- les textes sont-ils lisibles sans zoomer ?
- les statuts sont-ils différenciables sans connaître le code couleur ?
- les week-ends ou jours particuliers ne créent-ils pas de confusion ?
- le tableau reste-t-il utilisable avec beaucoup de colonnes ?

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `public/css/style.css` organisé par sections ;
- les six classes de statut demandées ;
- une capture d'écran du calendrier avec plusieurs statuts visibles.

## Checkpoint visuel

- [ ] Le tableau reste lisible avec plusieurs apprentis et plusieurs jours.
- [ ] Les statuts école, entreprise, télétravail, congé, arrêt maladie et
      absence sont visuellement différenciés.
- [ ] Les textes restent lisibles sur les couleurs choisies.
- [ ] L'interface reste sobre et cohérente avec les couleurs Tenex-Lab.

## Exercice

Complétez les classes CSS de statut, puis comparez deux versions :

- une version trop colorée ;
- une version sobre et lisible.

Expliquez laquelle est la plus adaptée à une application de suivi.

Ajoutez ensuite une classe CSS pour chaque statut métier :

- `statut-ecole` ;
- `statut-entreprise` ;
- `statut-teletravail` ;
- `statut-conge` ;
- `statut-arret-maladie` ;
- `statut-absence`.

## Erreurs fréquentes

- Utiliser trop de couleurs différentes.
- Choisir une couleur de fond qui rend le texte illisible.
- Mettre toute la mise en forme directement dans le HTML avec `style=""`.
- Oublier de tester le tableau avec plusieurs lignes et plusieurs colonnes.
- Utiliser des noms de classes qui ne correspondent pas aux statuts métier.
