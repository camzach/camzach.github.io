---
title: BBLO
description: Site for managing a Blood Bowl league
banner: /portfolio/bblo/showcase.png
showcase: /portfolio/bblo/showcase.png
repo: https://github.com/camzach/blood-bowl-league-organizer
---

## Summary

BBLO (Blood Bowl League Organizer) is a project I started work on in late 2022. My friends and I were running a Blood Bowl league, and using a Google Sheets spreadsheet to keep track of all of the league info. This quickly became tedious, and I decided that building a web app to manage the league for us would be a fun project to work on!

## Features

- Multiple leagues, each with their own coaches, teams, seasons, and schedule
  - Sign in with email or Discord
  - League owners and admins invite coaches with invite links, and can link a Discord server to their league
  - Switch between your leagues from the nav bar
- Create and manage Blood Bowl teams
  - Interactive and intuitive team builder
  - Ability to share a team between multiple players
  - Hire, fire, and advance players, with the rules around skills, advancement costs, and journeymen enforced for you
  - Tooltips on hover explain specific rules and FAQ for player skills
  - A codex of skills and star players to look things up in
- Interactive game scoreboard for tracking games in progress
  - Automatically calculates Team Value imbalance and awards petty cash to compensate
  - Pre-game inducements and journeymen, with costs calculated as you pick
  - Post-game sequence handles SPP, injuries, fan factor, and expensive mistakes
  - In case of a game stoppage or technical issue, in-progress games can be saved and linked to
  - Player info for each team available for quick reference
  - Customizable touchdown songs for each team
- Seasons
  - Automatic round robin schedule generation, with admin tools for rescheduling games
  - League table automatically updated after each completed game
  - Tournament bracket seeded based on league performance
  - Ending a season moves teams into a redraft phase for the next one
  - Subscribe to the schedule in any calendar app with a personal iCal feed

## Development

In my first iteration, I built the frontend in React and the backend in node.js using [apollo](https://www.apollographql.com/) and [graphql-codegen](https://the-guild.dev/graphql/codegen). This was fine for a while but it began to grow cumbersome, in part because I was still discovering the scope of the project, and in part because I was still learning how to build a project like this from the ground up.

Lucky for me, [NextJS 13](https://nextjs.org/blog/next-13) released between the end of our league's first season and the start of our second, and I was able to rewrite the _entire_ project using the new App Router in a fraction of the time it had taken so far.

After abandoning my GraphQL backend, I started using [Prisma](https://www.prisma.io/) in my server components to fetch data. I eventually became frustrated by the query latency I sometimes encountered and migrated to [drizzle](https://drizzle.team/) for more granular control over my queries without sacrificing the simplified mental modal of an ORM.

The data for this project was initially hosted on [CockroachDB](https://www.cockroachlabs.com/), later moved to [Vercel Postgres](https://vercel.com/docs/storage/vercel-postgres) and then [Neon](https://neon.tech/). The app now talks to any Postgres database: it uses Neon's serverless driver when running on Vercel, and a regular `node-postgres` connection everywhere else. A small Docker Compose file spins up Postgres and an S3-compatible store (for touchdown songs) for local development.

For authentication I went from [NextAuth](https://next-auth.js.org/) to [Clerk](https://clerk.com), and have since landed on [Better Auth](https://www.better-auth.com/). Its organization plugin maps neatly onto the idea of a league with owners, admins, and members, and it let me add Discord login and invite links without building them from scratch. Moving to leagues as a first-class concept also meant going back through every query and action to scope it to the active league, and adding database constraints so a game can never mix teams from different leagues.

Eventually I moved off Next entirely and onto [React Router](https://reactrouter.com/) in framework mode, which kept the server-rendered loader and action model I liked while cutting down on framework magic. The UI is styled with [Tailwind](https://tailwindcss.com/) and [daisyUI](https://daisyui.com/), and the tooling is [oxlint](https://oxc.rs/docs/guide/usage/linter) and [oxfmt](https://oxc.rs/).

The project has grown well beyond what I can keep in my head, so it now has a real test suite: unit tests with [Vitest](https://vitest.dev/) for things like schedule generation, league table tiebreakers, advancement costs, and game event processing, and a [Playwright](https://playwright.dev/) end-to-end suite that covers whole flows like drafting a team, playing a game, ending a season, and redrafting. A pre-commit hook runs formatting, lint, typecheck and the unit tests.

There's still plenty I'd like to improve. The mobile experience is the big one -- it's hard to fit as much information as I want on a small screen, and finding ways to compress or eliminate extra info has been an interesting challenge.
