---
name: ui-review
description: Review significant UI changes with mobile and desktop screenshots of affected screens, journeys, dialogs, and interaction states. Prefer a reused sub-agent, with self-review as a fallback.
---

# UI review

Complete a visual review after significant changes to layout, navigation, forms, interaction flows, or shared components, before declaring the UI work complete.

## Capture the affected experience

Identify affected screens and journeys, including screens that use changed shared components. For interlinked controls or concurrent behavior, map the relevant states and transitions to choose screenshot coverage.

Exercise the application at mobile and desktop viewport sizes. Use supported sizes when known; otherwise choose representative narrow mobile and desktop viewports. Record dimensions and whether you used emulation or physical devices.

Capture each affected screen and meaningful journey step at both sizes. Include affected dialogs, menus, drawers, popovers, and other overlays in their open state. Include validation, loading, empty, error, success, and disabled states where the change can affect them. Keep a short coverage list; omit unrelated screens.

Use realistic content and interact with the UI to reach each state. Include enough surrounding context to judge placement, hierarchy, and navigation. Check scrollable content and overlays for clipping, overflow, and inaccessible actions. Label images by screen or journey step, viewport dimensions, and state.

## Review the screenshots

Prefer an available sub-agent used repeatedly in the session. If none is suitable, create one when delegation is available. Reuse the reviewer for subsequent rounds. If a sub-agent is unavailable or cannot view the images, perform a separate self-review pass using the same evidence and questions.

For each review, provide:

- The user goal, intended audience, and task.
- A brief description of the change, constraints, and established design conventions.
- Labeled mobile and desktop screenshots, ordered by screen or journey, with context for each state.
- Coverage gaps and behavior that still images cannot show.

Attach the images or provide accessible paths and instruct the reviewer to open every image with an image-viewing tool. Descriptions, DOM snapshots, and filenames do not substitute for visual inspection. For self-review, open every image yourself.

Ask:

> Is this a clean, user-friendly interface?
>
> Inspect every screenshot, including dialogs and overlays. Assess hierarchy, spacing, alignment, readability, labeling, discoverability, consistency, mobile usability, and whether the next action is clear.
>
> Identify concrete usability problems and regressions. Separate these from optional aesthetic preferences. For each finding, name the screenshot and location, explain the user impact, and suggest a focused improvement.
>
> Report coverage gaps and anything that requires interaction to verify. If you find no substantive issues, say so explicitly.

Give neutral context without steering the reviewer toward approval or a suspected answer.

## Resolve and verify

Evaluate findings against the user goal and established design. Fix substantive issues within scope, exercise affected interactions, and recapture affected views. Have the same reviewer inspect the updated screenshots, or repeat self-review. Continue until no substantive issues remain or a constraint requires user input. Avoid unrelated redesigns based on aesthetic preferences.

Verify findings that depend on interaction in the running application, including keyboard and focus behavior when relevant. Screenshot review alone does not establish functional correctness or accessibility.

Report missing screenshots, viewports, or affected states and what is needed to complete coverage. Do not claim coverage for images or states that were not inspected.

When reporting completion, summarize coverage, substantive fixes, the review result, and remaining limitations. Disclose self-review when used. Link or show representative screenshots and keep the complete reviewed set accessible.
