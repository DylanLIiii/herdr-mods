# herdr-mods

Monorepo for DylanLIiii's Herdr modules. All active development happens in this repository.

## Modules

| Directory | Project | Description |
| --- | --- | --- |
| [`herdr-magpie-router/`](herdr-magpie-router/) | Magpie Router | Native Herdr sidebar for Magpie routes, usage, and live routing activity. |
| [`herdr-spaces/`](herdr-spaces/) | Spaces | Native project sidebar with a persistent task ledger and one Main agent per project. |
| [`herdr-sulan/`](herdr-sulan/) | Sulan | Native sidebar for project catch-up, agent activity, progress, and side chat. |

Each module remains a self-contained project with its own documentation, package metadata, installation scripts, tests, and license. See the module README for product and installation details.

## Develop

Clone the monorepo and work inside the relevant module directory:

```sh
git clone https://github.com/DylanLIiii/herdr-mods.git
cd herdr-mods
cd herdr-sulan # or herdr-magpie-router / herdr-spaces
```

Install the Node dependencies used by Magpie Router and Sulan:

```sh
npm ci --prefix herdr-magpie-router
npm ci --prefix herdr-sulan
```

Run all module checks and unit tests from the repository root:

```sh
npm run check
npm test
```

You can also run `npm run check` and `npm test` inside an individual module. Magpie Router's browser tests remain available separately as `npm run test:ui --prefix herdr-magpie-router`.

## Repository history

The complete `main` histories of the three original repositories were imported with their files moved into the corresponding top-level directories. Original commit authorship and timestamps are preserved.

Tags from Spaces are namespaced as `herdr-spaces-v*`. Use the same `<module>-v*` convention for future module release tags.
