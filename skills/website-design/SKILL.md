---
name: website-design
description: Design or review websites and web interfaces, including layouts, responsive prototypes, design systems, and frontend implementation. Use for visual design and for UX, accessibility, or frontend efficiency review.
---

# Website design

## Design and build

- Start with the audience, the work they came to do, real content, and the
  approved brand or visual direction. Build the page hierarchy around the next
  useful action. Make labels say where a link goes or what a control does.
- For a new direction or substantial redesign, sketch the important page
  types and journeys before implementation. Set a compact palette, type
  scale, spacing and component states. Compare early layouts on narrow and
  wide screens using equivalent content. Carry the chosen direction into
  shared components rather than making each page a separate composition.
- Use typography, imagery, and visual emphasis to reveal what is specific
  to the work. Give decorative treatments only the space and motion they
  earn. Review the rendered result alongside the brief and fix anything
  that obscures the content, action or state.
- Use semantic HTML and native controls where they meet the need. Preserve
  visible focus, logical keyboard order, labelled inputs and accessible
  names. Make validation errors actionable and preserve entered values.
  Use appropriate input types and autocomplete. Keep content readable at
  narrow widths and zoom. Reflect shareable views such as search results or
  filters in the URL when that lets visitors return to the same view.

## Keep the frontend efficient

| Decision | What to verify |
| --- | --- |
| Make the route to the task direct. Keep unnecessary steps, fields and detours out of the journey. | Try a representative journey from its normal entry point. Check that useful content or completion is easy to reach. |
| Size and compress media for the viewport. Keep important first-view content promptly available. Defer offscreen media and load heavy players or third-party embeds on request. Provide equivalent text or captions where needed. | Inspect what the browser loads before and after interaction. Check image sizes at a phone viewport, stable layout, and that the fallback is usable. |
| Prefer system fonts when they serve the design. Where web fonts are justified, load the weights and character coverage the page needs. Use HTML and CSS for built-in behavior, and load script or dependencies only where they add functionality. | Inspect font and script requests. Confirm that removing or deferring a payload preserves the intended behavior, appearance and language coverage. |
| Use motion to clarify state or direct attention. Let users control ongoing movement or playback. | Test reduced motion and pause controls. Check that important content and action feedback remain available. |
| Use a project-specific budget or baseline for representative routes. Compare a cold visit and a repeat visit where caching matters. Measure the full journey when interaction defers significant work. | Record compressed transfer and request count, with device, network and cache conditions. Check browser main-thread work if script or animation changed materially. Treat these as resource-use indicators. Report energy or emissions only with a stated measurement or estimation method. |

## Review

Open representative pages at narrow and wide widths. Follow the primary
journeys through success and relevant empty, error and loading states.
Check focus visibility, keyboard reachability, contrast, labels and feedback,
and reduced-motion behavior. Use automated accessibility checks alongside
manual checks where available. For findings, give the concrete trigger,
user-visible effect and location or screen. State what was verified and any
material gaps.

## Sources

This skill synthesizes the pinned [Anthropic Frontend Design skill](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/SKILL.md)
and the [Vercel Web Design Guidelines skill](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/SKILL.md) with its pinned [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md).
The efficiency checks draw on [W3C Web Sustainability Guidelines, 16 October 2026 Group Note Draft](https://www.w3.org/TR/2026/DNOTE-web-sustainability-guidelines-20261016/),
especially §§ 2.4, 2.9–2.11, 3.1, 3.5–3.7 and 3.9–3.12. The sources document
provenance. The workflow uses the guidance in this file.
