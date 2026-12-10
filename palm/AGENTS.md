# Docs agent guide

This folder is a Mintlify docs site. `docs.json` holds the settings and navigation; each `.mdx` file is a page.

- Run `mint instructions` for Mintlify's current writing and config rules.
- Preview with `mint dev`. Before you finish, run `mint validate` and `mint broken-links`.
- Add every new page to `navigation` in `docs.json`.
- Use the components listed at https://mintlify.com/docs/components. Don't invent new ones.
