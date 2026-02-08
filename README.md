<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./plainsight-labs-logo-dark.svg" />
    <img src="./plainsight-labs-logo.svg" alt="PlainSight Labs" width="160" />
  </picture>
</p>

# Theme Governance

This repository defines binding governance constraints for all PlainSight Labs public Hugo themes.

Governed themes:
- `hugo-theme-aperture`
- `hugo-theme-invariant`
- `hugo-theme-operator`

Downstream theme repositories SHOULD mirror the governance files in this repository verbatim and treat this
repository as the canonical source of truth.

## What’s Here

- `NON_GOALS.md` — what themes must never do
- `STRUCTURAL_GOALS.md` — structural implementation constraints (CSS variables, no `!important`, etc.)
- `AGENTS.md` — binding execution rules for automated agents and humans

## Non-Goals vs Goals

These governance files constrain the substrate behavior of themes. They do not define branding, visual
identity, or product narrative.

## Licensing

This repository is MIT licensed for code and documentation, with an explicit asset exception for
`plainsight-labs-logo.svg`, which is copyrighted and not covered by the MIT license. See `LICENSE` for
details.
