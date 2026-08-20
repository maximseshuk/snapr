# snapr docs

Documentation site for [snapr](https://github.com/maximseshuk/snapr), built with [Mintlify](https://mintlify.com).

```bash
pnpm install
pnpm run openapi   # regenerate api-reference/openapi.json from the Go sources
pnpm run dev       # local preview on http://localhost:3000
```

Useful checks before pushing:

```bash
pnpm run validate      # validate docs.json and page frontmatter
pnpm run check-links   # find broken internal links
```

Pages live next to `docs.json` as `.mdx` files. The navigation is defined in `docs.json`.
