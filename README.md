# Guestbook for Pluxum

An example [Pluxum](https://github.com/Pluxum/pluxum) module: members leave a line at `/guestbook`,
and the home page shows the latest three. It is small, but uses each part a module can have:

| Part            | Where                                                            |
| --------------- | ---------------------------------------------------------------- |
| Table           | `src/database.ts`, `migrations/0000_baseline.sql`                |
| API             | `src/index.ts`: `list`, `sign`, `remove`                         |
| Slot            | `src/web/sidebar.tsx`, in `home.sidebar`                         |
| Page            | `src/web/page.tsx`, at `/guestbook`                              |
| Styles and text | `src/style.css` (in `@layer plugin`), `locales/`                 |

## Install

In Pluxum, open **Admin → Modules → Add module**. Pick Guestbook from the
[Module Catalog](https://pluxum.dev/plugins), or use **Install by package name** and enter
`@pluxum/plugin-guestbook`.

Uninstalling removes the code and keeps the entries. When an account is removed, its entries go too.

## Develop

The guide to writing a module is at [pluxum.dev/docs/plugins](https://pluxum.dev/docs/plugins).

```sh
pnpm install
pnpm typecheck
pnpm test    # real runtime and migration, in-memory database, stand-ins for the forum's services
pnpm build   # writes dist/ and fills in the `pluxum` block of package.json
```

- Everything the module imports is bundled, except the dependencies the host shares (`@pluxum/sdk`,
  React, `@pluxum/ui`, Drizzle and a few more), so all of them are `devDependencies`.
- `import type {} from '@pluxum/sdk/forum'` gives the injected `forum` and `api` services their types.
- Never change a migration that has been released; add a new file.

## Release

Set the new version in `package.json`, commit it, then push a tag of the same version:

```sh
git tag v0.1.2 && git push origin v0.1.2
```

`.github/workflows/release.yml` publishes it to npm through trusted publishing.

## License

AGPL-3.0-only
