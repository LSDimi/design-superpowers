# Changelog

## 1.0.1

Fixes wrong facts, broken lookups and unsafe defaults.

### Now asks before acting

- Publishing to a Figma library shows the plan and waits for your yes.
- Removing a component follows a staged deprecation: measure use, deprecate, notify, wait, migrate, count again, then ask you to confirm. A component that is still used, or whose use was not measured, is not deleted.
- Before running the lint command set in `.ds-context.md`, the command is shown to you and runs only on a yes.

### Accessibility and reviews

- Corrected WCAG facts: names and sources of the focus and target-size criteria, the 24×24px AA minimum for targets (44×44px is AAA), the size at which text counts as large, and 4.1.1 marked as removed.
- Reviews mark what could not be checked as "Not tested" with the reason, including text over images and gradients, and keyboard and ARIA behaviour on flat images.
- Accessibility verdicts no longer say "Passing"; the best result is "No failures found in tested criteria".
- Severity grades are defined once, and every review table carries effort and sub-agent columns.

### Figma

- A connected PluginOS bridge is now detected and used, including when `figma.adapter` is not set.
- Commands that can work without Figma no longer stop when the bridge is missing. They continue and report what was skipped.
- Screenshots, component search, token export and lint scope use calls that work.
- Corrected the install commands for this plugin and for PluginOS.

### Lookups and project setup

- Knowledge and data searches that returned nothing now return results.
- Project maturity is detected more accurately: a `.ds-context.md` with only Figma settings no longer counts as a design system.
- Enterprise projects are recognised from `ds.maturity` or `governance.tier`, and a missing field is named along with the step it blocks.

### Guidance

- Corrected guidance on tokens, type, colour, motion, forms, loading states and reduced motion.
- San Francisco fonts are recommended as downloads only for Apple-platform mock-ups.
- An installed font is no longer treated as proof of a licence to ship it.
- Extracting a design from a URL no longer invents values that could not be read.
- Token build and lint examples no longer use `npx` or ask you to paste tokens.

### Documentation

- README claims now match what the plugin does: `/design` returns written specifications, and the install, eval and Figma statements are corrected.
