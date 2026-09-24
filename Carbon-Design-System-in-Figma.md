Parent page: [Figma Team](Figma-Team)

## What is a "design system," anyway?

A design system is a shared library of building blocks — buttons, form fields, colors, spacing, icons, type styles — plus the rules for how to use them, kept in one place so every designer and every engineer on a product pulls from the same source instead of reinventing each piece from scratch every time.

Think of it as the difference between:
- **Without one:** every screen's "primary button" is drawn separately, so over a few sprints you end up with five slightly different blues, three different corner radii, and a button in the code that doesn't quite match any of them.
- **With one:** there's exactly one "primary button" component. Design drags it onto a screen, engineering imports the same component in code, and both sides are already talking about the same thing by name.

We're using **[IBM's Carbon Design System](https://carbondesignsystem.com/)** — the same one our frontend code is built on (see [ADR: Frontend Framework](ADR-Frontend-Framework)) — now also available as a **Figma library** for the design side. Same components, same names, same tokens, on both sides of the handoff.

## Why we're using one (instead of designing from a blank canvas)

- **Consistency for near-zero extra effort.** Once a component exists in the library, reusing it is free — no redrawing, no "does this look right," no design debates over how many pixels a button should be.
- **Accessibility is already handled.** Carbon's components are built to meet [WCAG 2.1 AA](https://www.w3.org/WAI/WCAG21/quickref/) out of the box — color contrast, focus states, hit-target sizes, and semantics are already correct in the library components. Reusing them means we inherit that compliance instead of re-verifying it by hand on every screen. This lines up directly with the accessibility work the Usability team already tracks (see [Team-Usability](Team-Usability)).
- **Faster, cleaner handoff to engineering.** Because our frontend code is built on Carbon's Web Components (`@carbon/web-components`, see [Front End UI Framework options](Front-End-UI-Framework-options) and `/frontend/docs/carbon-conventions.md` in the repo), a component picked from the Figma library maps directly to a real component in code. Engineers don't have to guess at spacing or colors from a screenshot — they use the matching Carbon component/token and it's correct by construction.
- **This is standard practice in enterprise UX work.** Very few UX designers at established companies design every screen from a blank canvas. Most enterprise products are built on an existing design system — IBM Carbon, Google Material, Microsoft Fluent, Shopify Polaris, Atlassian's design system, and so on — and the day-to-day design job is mostly about *composing* those existing components into new flows, occasionally proposing new components when a real gap shows up, rather than inventing visual style from scratch. Learning to work inside a design system now is a directly transferable skill for that kind of role.

## Getting Carbon into our Figma file

Carbon publishes official **Community libraries** in Figma so any team can use its components without owning/copying the source file. Setup reference: [Carbon's Figma kit docs](https://carbondesignsystem.com/designing/kits/figma/#external-users).

Shauna has already enabled these libraries for our shared team, so if you're working in our Figma file you should already have access. If a library isn't showing up:
1. Open our team's Figma file: [Usability Team Figma File](https://www.figma.com/design/JiULwRGQ4DevLzT0HPGkzA/Usability-Team-Figma-File).
2. Open the **Assets** panel → the library/plug icon → **Libraries**.
3. Under "Community libraries," check that the Carbon libraries (e.g. *IBM Design Language*, *Carbon Design System*) are enabled for this file. If they're missing, follow the "external users" steps in the kit docs above, or ask Shauna/the Figma team.

Once enabled, Carbon's components, color styles, and type styles show up in the Assets panel like any other library — drag them onto the canvas instead of drawing new shapes.

## Dev Mode

Dev Mode is included in every seat on our Figma Education plan. You do not need to request anything extra or upgrade a seat to get it.

To turn Dev Mode on inside a file, open the file in Figma Design, then click the Dev Mode toggle in the toolbar (it sits next to Design in the mode switcher) or press Shift plus D on your keyboard. Use the same toggle, or the same keyboard shortcut, to switch back to Design mode. Opening a link someone shares that was copied while they were in Dev Mode will also drop you straight into Dev Mode automatically.

For the full walkthrough of what Dev Mode shows (specs, code snippets, assets) see Figma's own Guide to Dev Mode: https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode

If someone on the team cannot see the toggle, ask Shauna, since she manages the Education workspace.

## Connecting Carbon components to code

Shauna set up a documentation mapping directly in Figma's Dev Mode panel that links each Carbon component in our Figma library to that same component in the official Carbon Web Components Storybook at https://web-components.carbondesignsystem.com/.

With this in place, opening a Carbon component in Dev Mode gives you a direct link out to that component's real markup, props, and usage examples in IBM's own Storybook, instead of relying on the Figma layer alone. You can go to the code tab in the bottom tab in Storybook, and grab the web components code you need to set up the inital web components code you need. Follow how the other components were set up in the code for guidance.

For Carbon components specifically, mostly ignore the CSS Dev Mode suggests. The Carbon web components we import already ship with their own styling built in, so that generated CSS is usually redundant and sometimes actively wrong to copy in. Use the Code Connect link to the official Storybook instead to see how the component is meant to be used.

This is a different Storybook than the one gift-app uses. Our own components, the ones we build for this project rather than pull from Carbon, are documented in our project Storybook instead. See [Storybook Guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Storybook-Guide) for that.

Because this mapping is published through Figma's Code Connect flow, it lives inside Figma itself. There is nothing to install or pull down from the repo to use it, and it only applies to components sourced from the Carbon library. Ask Shauna if a Carbon component is not linking out correctly, or if you want to see how a specific mapping is set up.

## Using it day to day

- **Start from a Carbon component, don't redraw one.** If you need a button, text input, tag, modal, etc., check the Assets panel first. If it's not there, ask before building a one-off — there's a good chance an existing Carbon variant already covers it.
- **Use Carbon's color and type styles**, not hand-picked hex values — this is what keeps contrast/accessibility correct and keeps design in sync with the tokens engineering uses (see theming in `/frontend/docs/carbon-conventions.md`).
- **Name frames/layers after the Carbon component** where possible (e.g. "Primary Button," "Data Table"). It makes it obvious to engineering which real component a design element maps to when they build it in code.
- **When in doubt, check the real component docs**, not just the Figma layer: [carbondesignsystem.com/components](https://carbondesignsystem.com/components/overview/). It documents variants, states, and accessibility notes that don't always show up on the canvas.

## Demo of using it in a Figma File 

Shauna recorded [a tutorial](https://us06web.zoom.us/rec/share/jWVtcRZELkGZICmYLkAbUGRNOTihoYl6OiZelJeHYzE1gJxNdJYrQMXi1a7Jxazw.PUgwpXzFJZU5E1Pk) and has posted it to Zoom.


## References

- [Carbon Design System](https://carbondesignsystem.com/) — the design system itself.
- [Carbon Figma kits — external users setup](https://carbondesignsystem.com/designing/kits/figma/#external-users) — how the Community libraries get enabled.
- [Usability Team Figma File](https://www.figma.com/design/JiULwRGQ4DevLzT0HPGkzA/Usability-Team-Figma-File) — our shared team file.
- [ADR: Frontend Framework](ADR-Frontend-Framework) and [Front End UI Framework options](Front-End-UI-Framework-options) — why we picked Carbon for code, and its Web Components implementation.
- `/frontend/docs/carbon-conventions.md` in the repo — how we use Carbon's Web Components on the engineering side.

See also: [Figma Team](Figma-Team), [Team-Usability](Team-Usability), [ADR: Frontend Framework](ADR-Frontend-Framework)
