# Harry Potter Wiki

Browse Hogwarts houses, characters and spells.

**Live demo:** https://hp-wiki.vercel.app

![Spells page](docs/screenshot.png)

## Features

- **Houses:** pick a house on the home page to see its founder, its values and its members
- **Characters:** search all characters by name, with details such as wand, patronus and ancestry
- **Spells:** search spells by name and read what they do

Data comes from the free [HP-API](https://hp-api.onrender.com). It can take a little while to respond to the first request.

## Tech stack

Next.js 15 (App Router), React 19, TypeScript, SCSS Modules

## Run it locally

```bash
git clone https://github.com/InciAbacioglu/hp-wiki.git
cd hp-wiki
npm install
npm run dev
```

Then open http://localhost:3000. No API key is needed.

*A fan project, not affiliated with Warner Bros. or J.K. Rowling.*
