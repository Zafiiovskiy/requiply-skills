# Requiply Skills

Agent Skills that help Claude operate the [Requiply](https://requiply.com) rental
& booking management MCP server effectively.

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

## Layout

```
requiply-assistant/
├── SKILL.md      # core operating manual (loaded when the skill triggers)
└── reference.md  # detailed per-tool parameter catalog (read on demand)
```

## Usage

This skill is designed to be paired with the Requiply MCP server. Once installed,
Claude loads it whenever the user works with their Requiply rental business
through the MCP tools.
