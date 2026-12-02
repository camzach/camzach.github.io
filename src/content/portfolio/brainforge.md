---
title: BrainForge
description: Practice tools for KeyForge players - card recognition drills, board state puzzles, and a card viewer
banner: /portfolio/brainforge/showcase.png
showcase: /portfolio/brainforge/showcase.png
repo: https://github.com/camzach/brainforge
---

## Summary

BrainForge is a collection of study tools for [KeyForge](https://www.keyforgegame.com/), a card game where every deck is unique and a big part of getting good is knowing what is in the card pool. I built it to help myself (and hopefully a few friends) get ready for sealed events and to get better at finding the right line of play.

The app has three modes, each named after an artifact from the game:

- **Shard of Knowledge** drills card recognition and recall
- **Puzzling Trinket** is a directory of curated board state puzzles
- **Codex of True Names** is a browsable, filterable viewer for the whole card pool

## Features

- Card recognition challenges
  - Choose an expansion, optionally narrow to a single house, and pick which card types to practice
  - Choose which _parts_ of a card to be quizzed on (name, traits, power, armor, amber, rules text), and the app splits the card into fragments for you to match back up with the right slots
  - Handles the odd corners of the card pool, like gigantic creatures (stitched together from two card halves), evil twins, and token creatures
- Puzzle directory
  - Every puzzle has a difficulty rating, optional hints, and a step-by-step solution with commentary
  - Puzzles are defined as typed scenarios and linked to a separate play app, so you can actually try your line out on the board
  - Anyone can submit a puzzle of their own by email
- Card viewer
  - Search by title and filter by expansion, house, and card type
  - Virtualized grid so scrolling through thousands of cards stays smooth
- The site itself works entirely in the browser, with no backend

## Development

BrainForge is a client-side React app built with [Vite](https://vitejs.dev/), [TanStack Router](https://tanstack.com/router), and the React Compiler, written in TypeScript and deployed to GitHub Pages.

The most interesting part of the project is how it handles card data. Rather than hitting an API, a build script reads a source card database and distills it into a small SQLite file (about 700KB for roughly 2,600 cards). The browser loads that file and queries it directly using [sqlite-wasm](https://sqlite.org/wasm), which means filtering, searching, and building quiz questions are all just SQL queries running locally. A version file with a checksum lets the client know when the database has changed so it can fetch the new one instead of using a stale cache.

Cleaning up the source data took more work than I expected. Cards are reprinted across expansions with different art, "anomaly" cards and skybeasts don't belong to a single house, and gigantic creatures are stored as two separate cards. The build script normalizes all of that into a `cards` table and a `card_printings` table, and a separate script downloads the card images, converts them to WebP, and stitches gigantic creature halves together.

The deploy pipeline runs on GitHub Actions. It pulls the source database from Cloudflare R2, caches it and the card images keyed on the object's ETag so unchanged builds are fast, builds the site, and publishes it to GitHub Pages.

The puzzle format is described by a JSON schema shared with the play app. A script generates TypeScript types from that schema at build time, so puzzle definitions are type-checked against what the play app will actually accept.

I'd like to keep growing the puzzle collection and find more ways to quiz yourself beyond matching card parts.
