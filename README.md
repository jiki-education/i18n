# Jiki i18n

Jiki's translated output, and the scripts that produce and publish it.

`locales/` holds nothing but target locales. English is authored beside the code that renders
it, and read from a checkout of that repo at `.source/<repo>`, which is gitignored and
ephemeral: the front-end for almost everything, `videos` for the English subtitle track. See
[ENGLISH-SOURCE.md](./ENGLISH-SOURCE.md) for that model, and [CLAUDE.md](./CLAUDE.md) for
everything else.

## Quick start

```bash
pnpm install                             # only the prose renderer needs it
pnpm source:checkout                     # fetch English (front-end main, shallow + sparse)
pnpm source:checkout --source=videos     # ...and the English subtitle track
pnpm source:checkout --source=api        # ...and the api copy coverage reports

node scripts/coverage.mjs                # what is translated, stale, missing, never started
node scripts/validate.mjs all --no-stamp # the CI gate (production locales)
node scripts/publish.mjs hu              # build the R2 artifacts into dist/
```

Already have a checkout? Point at it instead: `--source-repo=<path>`, or the repo's env
override (`JIKI_SOURCE_REPO`, `JIKI_VIDEOS_REPO`, `JIKI_API_REPO`). A sibling `../front-end`,
`../videos` or `../api` is found automatically.

`coverage` also reports the level milestone emails and the mailer / message YAML, which are
translated in the `api` repo because that copy has not been migrated here yet, so one run
answers "is this language complete?" for everything. It reads the api at `main`, reports and
never gates: with no api checkout those rows say so and nothing fails.

Adding an item to the corpus. There is no registry: an explicit `--type`/`--slug` resolves
against English directly, and the item is in the corpus from the moment a locale holds it.
Until then it is outside every locale's fraction, and `coverage` says how many such items
each type has so that never started is never mistaken for finished.

```bash
node scripts/stub.mjs all --type=concept --slug=arrays   # sentinel-fill it everywhere
node scripts/validate.mjs hu --type=concept --slug=arrays --stamp   # check it and stamp it
```

Translating is not done from here. The `translator` repo owns the one translation engine and
runs the passes; this repo says what is out of date, checks the result, and ships it.

## How work arrives

Translation does not run in CI. A front-end PR marked ready for review opens an **issue here**
carrying the front-end SHA. The orchestrator picks it up and runs the passes from the `translator`
repo, with whatever engine each language uses, against the English at that SHA. It commits the
result straight to `main` here, pushes, and then closes the issue. The open issues list what is
still waiting for translation.

`validate` and `publish` stay in CI, because they gate what reaches R2 and must not depend on
anyone's laptop.

`validate` checks every locale and reports every error, but only errors in a **production locale**
(`locales.json`'s `productionTargets`) fail the run. A gate covering thirty-odd locales at wildly
different stages is permanently red, and a permanently red gate is ignored. The summary line prints
the production and non-production counts side by side so nothing hides behind the scoping, and
`--gate=all` holds every locale to the exit code when you want to sweep the whole corpus. See
CLAUDE.md and the header of `scripts/validate.mjs`.

`node scripts/<name>.mjs --help` is not implemented; each script's header comment is its
documentation, and is the first thing to read before changing one.
