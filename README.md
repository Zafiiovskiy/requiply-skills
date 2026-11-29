# Requiply Skills

Agent Skills for [Requiply](https://requiply.com) rental & booking management:
operating a rental business through the Requiply MCP server, and building rental
websites on Requiply with Nuxt.

## Skills

### [`requiply-assistant`](requiply-assistant/)

An operating manual for the Requiply MCP. It teaches Claude how to orient itself
in a rental business, the correct tool-call order for creating a booking, the
working-hours / timezone rules for booking dates, the difference between the
user-visible booking number and the internal id, and which report answers which
question.

- **Name:** Requiply Rental Operations Assistant
- **Description:** Operating guide for the Requiply rental & booking management
  MCP server — inventory, availability, pricing, clients, booking requests, and
  reports.
- **Entry point:** [`requiply-assistant/SKILL.md`](requiply-assistant/SKILL.md)
- **Reference:** [`requiply-assistant/reference.md`](requiply-assistant/reference.md)
  (full per-tool catalog)

### [`requiply-nuxt`](requiply-nuxt/)

Builds rental business websites with Nuxt and the
[`@requiply/nuxt`](https://www.npmjs.com/package/@requiply/nuxt) module: setup and
API key safety, which component or composable fits which page, server rendering
for SEO, custom product cards with `<RequiplyProduct>`, theming the booking
widgets (tokens, wording, CSS parts), server routes with the secret key, and how
to verify the result.

- **Entry point:** [`requiply-nuxt/SKILL.md`](requiply-nuxt/SKILL.md)
- **Reference:** [`requiply-nuxt/reference.md`](requiply-nuxt/reference.md)
  (every option, prop, composable field, theme token, CSS part and message key)

## Layout

```
requiply-assistant/
├── SKILL.md      # core operating manual (loaded when the skill triggers)
└── reference.md  # detailed per-tool parameter catalog (read on demand)
requiply-nuxt/
├── SKILL.md      # rules, page recipes and checks for Nuxt sites
└── reference.md  # full module API (read on demand)
```

## Usage

`requiply-assistant` pairs with the Requiply MCP server: Claude loads it whenever
the user works with their Requiply rental business through the MCP tools.

`requiply-nuxt` loads when a coding agent works on a Nuxt site that shows a
Requiply catalog, takes bookings or restyles the booking widgets. Copy the folder
into your project's `.claude/skills/` (or your agent's skills directory).
