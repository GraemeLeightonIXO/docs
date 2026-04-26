# digihub.li Documentation

Public-facing documentation for [digihub.li](https://digihub.impacts.exchange/marketplace) — the Liechtenstein-based digital innovation hub for sovereign European ecosystems, enabled by [IXO infrastructure](https://docs.ixo.world/introduction).

## Audiences

The site has two primary audiences:

1. **Members** — organisations, cooperatives, public bodies, and individuals across the EU/EEA who use digihub.li to run their digital operations.
2. **Service providers** — builders and operators publishing agents, oracles, and tools to the marketplace.

## Structure

| Tab | Purpose |
| :-- | :-- |
| Overview | What digihub.li is, case studies, sovereignty principles, architecture, IXO infrastructure |
| For Members | Quickstart, get started, account/passkeys, business continuity, Organisation Domains, services, governance, EU sovereignty |
| For Service Providers | Light path and full path, services catalogue, building, hosting, credentialing, procurement |
| Pricing & Support | Pricing, support contacts, FAQ |
| Resources | Glossary, networks, IXO ecosystem, Liechtenstein ecosystem |

## Local development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```bash
npm i -g mint
```

From this directory:

```bash
mint dev
```

Then open `http://localhost:3000`.

## Branding

Theme colours and logo are configured in [`docs.json`](./docs.json):

- `colors.primary` (`#64B9AF`), `light` (`#7AF0FE`), `dark` (`#54575A`) — official digihub.li teal palette extracted from brand SVGs.
- `logo.light` / `logo.dark` — official Wort-Bildmarke logos (teal for light backgrounds, white for dark).
- `favicon` — official Bildmarke (icon-only) in teal.

## Naming convention

Always refer to the brand and platform as **"digihub.li"** (lowercase, with `.li` TLD), even at sentence start.

## Contributing content

Content lives in `.mdx` files organised under:

- `overview/`
- `members/` (with `members/services/` for individual service pages)
- `providers/`
- `support/`
- `resources/`

When adding a page, register it in the corresponding `tab > group > pages` list inside `docs.json`.

## Deployment

Install the Mintlify GitHub app from the [Mintlify dashboard](https://dashboard.mintlify.com) to auto-deploy on push to the default branch.
