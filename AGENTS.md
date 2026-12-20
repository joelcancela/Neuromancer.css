# Agent guidance

## Consumer projects

Neuromancer is used by these projects:

- GoDex (`../GoDex`)
- Portfolio (`../joelcancela.github.io`)
- PokeTCGSky (`../PokeTCGSky`)
- Yu-Gi-Oh (`../Yu-Gi-Oh_Sky.js`)

## Showcase coverage

Every new public component or reusable utility added to `neuromancer.css` must have a representative example in `showcase.html`. Include relevant variants and interactive states where applicable, and keep the README preview in sync when the showcase changes substantially.

Changes to `neuromancer.css` must not introduce regressions in any consumer. Before changing or removing a selector, utility, CSS variable, or component style:

1. Search all four consumer projects for usage and project-specific overrides of the affected styles.
2. Preserve existing behavior unless a deliberate breaking change is requested.
3. Validate relevant consumer builds after the change when the repositories are available: run `npm run build` in GoDex and `npm run release` in the Angular Portfolio and PokeTCGSky projects. Yu-Gi-Oh has no npm build script; inspect its stylesheet integration and affected UI directly.
4. If a consumer build or compatibility check cannot be run, state that explicitly rather than assuming compatibility.

Do not modify or publish consumer-project changes unless requested. Keep Neuromancer changes focused and update its README when public usage or behavior changes.
