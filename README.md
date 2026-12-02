# Minuteur Electron

Un minuteur de bureau simple, développé avec **React**, **TypeScript**, **Vite** et **Electron**, au style Windows 7 grâce à [7.css](https://khang-nd.github.io/7.css/).

## Fonctionnalités

- Réglage des heures, minutes et secondes avec des flèches ▲ / ▼
- Lancement du minuteur dans une fenêtre dédiée
- Son joué à la fin du compte à rebours

## Prérequis

- [Node.js](https://nodejs.org/) (version récente)
- npm

## Installation

```bash
npm install
```

## Lancer en développement

```bash
npm run dev
```

## Construire l'application

```bash
npm run build
```

Les exécutables sont générés dans le dossier `release/` :

- **Windows** : installateur `.exe`
- **Linux** : `.AppImage` et `.deb`

## Structure du projet

```
electron/   # Processus principal Electron (main.ts, preload.ts)
src/        # Interface React (pages, minuteur, styles)
build/      # Icônes de l'application
```

## Auteur

- [mq2vin](https://github.com/mq2vin)

## Collaborateurs

- [abdellah2o](https://github.com/abdellah2o)
