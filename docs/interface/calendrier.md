# Interface calendrier

L'interface calendrier affiche les jours d'un mois et les statuts des apprentis.

## Avant de commencer

L'interface est la partie visible par l'utilisateur. Elle ne contient pas la
logique de stockage : elle affiche les données reçues de l'API et envoie les
actions de l'utilisateur au backend.

Ce que vous devez déjà avoir :

- une API capable de renvoyer des présences en JSON ;
- une page HTML de base ;
- un fichier JavaScript côté navigateur.

## Objectif

L'utilisateur doit pouvoir :

- choisir un mois ;
- voir les apprentis ;
- consulter les statuts jour par jour ;
- repérer les week-ends et les sprints ;
- modifier rapidement une présence.

## Structure HTML possible

Dans le fichier `public/index.html`, ajoutez la zone du calendrier :

```html
<main>
  <header class="calendar-toolbar">
    <button id="previous-month">Mois précédent</button>
    <h1 id="current-month">Septembre 2026</h1>
    <button id="next-month">Mois suivant</button>
  </header>

  <section id="calendar"></section>
</main>
```

## Générer les jours d'un mois

Dans le fichier `public/js/calendrier.js`, ajoutez :

```js
function getDaysInMonth(year, monthIndex) {
  const days = [];
  const date = new Date(year, monthIndex, 1);

  while (date.getMonth() === monthIndex) {
    days.push(new Date(date));
    date.setDate(date.getDate() + 1);
  }

  return days;
}
```

## Exemple d'appel API

Dans le fichier `public/js/api.js`, ajoutez :

```js
async function fetchPresences(month) {
  const response = await fetch(`/api/presences?mois=${month}`);
  return response.json();
}
```

## Relier une présence à une cellule

Une présence reçue depuis l'API correspond à un couple :

- un apprenant ;
- une date.

Exemple minimal de donnée reçue :

```json
{
  "apprenti_id": 1,
  "date_presence": "2026-09-14",
  "statut": "ecole"
}
```

Pour retrouver la bonne cellule dans le tableau, vous pouvez construire une clé
unique avec l'identifiant de l'apprenant et la date.

Exemple de clé :

```js
const key = `${presence.apprenti_id}-${presence.date_presence}`;
```

Ensuite, chaque cellule du calendrier peut porter la même clé dans un attribut
HTML, par exemple `data-cell-key`.

```html
<td data-cell-key="1-2026-09-14"></td>
```

L'idée est donc :

1. construire la clé à partir de la présence ;
2. chercher la cellule qui possède cette clé ;
3. afficher le statut dans cette cellule.

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `public/index.html` avec une zone de calendrier ;
- un fichier `public/js/calendrier.js` qui génère les jours du mois ;
- une capture d'écran du calendrier affiché dans le navigateur.

## Checkpoint

- [ ] J'affiche le mois de septembre 2026 et je vois exactement 30 colonnes ou
      cellules de jour.
- [ ] Je change de mois avec les boutons précédent/suivant et le titre du mois
      est mis à jour.
- [ ] J'appelle `GET /api/presences?mois=2026-09` depuis le navigateur et les
      présences reçues apparaissent dans les bonnes cellules.
- [ ] Je produis une capture d'écran montrant une ligne par apprenti et une
      colonne par jour.
- [ ] Je coupe volontairement le serveur API et l'interface affiche une erreur
      ou un état vide compréhensible.

## Exercice

Affichez un tableau avec :

- une ligne par apprenti ;
- une colonne par jour du mois ;
- le statut dans chaque cellule quand il existe.

Complétez ensuite une fonction qui met à jour une cellule à partir d'une
présence reçue de l'API.

```js
function updatePresenceCell(presence) {
  const key = `${presence.apprenti_id}-${presence.date_presence}`;

  // TODO : retrouver la cellule correspondant à cette clé
  // TODO : afficher le statut dans la cellule
}
```

## Erreurs fréquentes

- Générer les jours à la main.
- Oublier que les mois JavaScript commencent à `0`.
- Recharger toute la page après chaque modification.

## Pour aller plus loin

- Ajouter un filtre par groupe.
- Ajouter une légende de couleurs par statut.
