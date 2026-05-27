# Annexes JavaScript

Cette annexe regroupe des rappels JavaScript utiles pour le projet.

## `fetch`

```js
async function getJson(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Erreur HTTP ${response.status}`);
  }

  return response.json();
}
```

## Créer un élément HTML

```js
function createCell(text) {
  const td = document.createElement("td");
  td.textContent = text;
  return td;
}
```

## Manipuler une date

```js
const date = new Date(2026, 8, 14);

console.log(date.getFullYear()); // 2026
console.log(date.getMonth());    // 8, donc septembre
console.log(date.getDate());     // 14
```

## Formater une date en `YYYY-MM-DD`

```js
function formatDate(date) {
  return date.toISOString().slice(0, 10);
}
```

!!! warning "Fuseaux horaires"
    `toISOString()` utilise UTC. Pour une application plus avancée, soyez
    attentifs aux décalages de date.

## Gérer les erreurs

```js
try {
  const presences = await getJson("/api/presences?mois=2026-09");
  console.log(presences);
} catch (error) {
  console.error(error);
}
```

## Checkpoint

- [ ] Je sais utiliser `async` et `await`.
- [ ] Je sais créer des éléments DOM.
- [ ] Je sais envoyer et recevoir du JSON.

## Exercice

Écrivez une fonction `renderStatusLabel(status)` qui transforme :

- `ecole` en `École` ;
- `arret_maladie` en `Arrêt maladie` ;
- `teletravail` en `Télétravail`.

## Pour aller plus loin

- Étudier les modules JavaScript.
- Découvrir les tests unitaires avec Node.js.
