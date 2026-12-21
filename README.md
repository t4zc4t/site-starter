# site-starter

The starting point for every new project of mine.

## Starting a new project

1. Copy this repo's files into the new repo.
2. Fill in the This project part of CONTRIBUTING.md: what it is, how changes go live, the first decisions and the site map. Leave everything above This project exactly as it is.
3. For a website, keep site/_headers and load site/assets/guard.js on every page. Add an outside address to the Content-Security-Policy only when the site really needs it.
4. The rules check in .github/workflows runs on its own and compares the shared part with this repo's copy, the master.

## Changing a shared rule

Change it in this repo's CONTRIBUTING.md first, then copy the same words into every other repo, this one included. The rules check flags any repo that was missed.
