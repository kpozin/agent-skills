---
name: one-way-door-decisions
description: Get a definitive user decision before resolving an unspecified design or implementation choice with major complexity, performance, or monetary costs, when the request is underspecified or the task comes from another agent.
---

# Get approval for one-way door decisions

Before committing to a design or implementation option, check whether all of these conditions apply:

- The user underspecified the request, or another agent assigned the task.
- The user has not already decided the relevant tradeoff.
- At least one available option carries a major cost in complexity, performance, or money.

Treat such a choice as a one-way door decision even if it is technically reversible. Get a definitive decision from the user before proceeding with work that depends on the choice, including when you prefer the cheaper or simpler option.

1. Explain the decision, the viable options, and their material costs. State your recommendation and why.
2. Ask the user to select an option or explicitly approve the recommendation. Explain that this skill requires their decision because the unresolved tradeoff has a major cost.
3. Wait for a definitive answer. Do not treat silence, elapsed time, general task authorization, or another agent's preference as the user's decision. If the answer leaves the choice unresolved, ask a focused follow-up.
4. Continue independent, non-pivotal subtasks while waiting. Keep dependent implementation blocked; do not create commitments that effectively make the choice for the user.
5. Once the user decides, proceed within that decision. Ask again only if new information materially changes the tradeoff.

If another agent assigned the task, report the decision requirement to that agent so it can obtain the user's answer. Do not substitute approval from the assigning agent for a definitive user decision.

Resolve routine, low-impact choices autonomously. Reuse an applicable user decision already present in the conversation instead of requesting approval again.
