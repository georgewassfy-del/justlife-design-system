# Design workflow — data, agents, delivery

How to run a **product design task** (a screen, a flow, a redesign) in this repo. This file covers
the process only. Component, token and convention rules live in **[AGENTS.md](../AGENTS.md)** and
win over anything here.

Language: reply in the requester's language. Flag all Arabic customer-facing copy for native review.

---

## 0. Order of work (never skip)

1. **Data first:** read the numbers from BI before any design.
2. **Research:** define the problem, the user and the success metric.
3. **Design:** existing `@justlife/ui` components and `@justlife/tokens` only (see AGENTS.md).
4. **Review:** run the review agents before delivery.

State which step you are on in every reply.

## 1. Data first (BI)

- Before any design, use the **Justlife BI Skills** connector: call its `guide()` first, then query
  BigQuery (`justlifebi.dm`) through the person's BigQuery connector. Never guess table or column
  names.
- Pull the numbers that matter for the screen or flow: funnel conversion and drop-off, bookings,
  cancellations and fails, ratings, CX contact reasons, app/web events.
- Open the work with a short **Data snapshot** table: metric, value, period, market and currency
  (UAE in AED, KSA in SAR).
- Every design decision links to a number or to research. If no data exists, say so and label the
  decision as an assumption.
- Aggregated data only. No customer or professional personal data.
- If BigQuery is not connected, stop and say so. Do not invent numbers.

## 2. Design System use

Follow [AGENTS.md](../AGENTS.md): reuse before creation, tokens only, never invent. In addition:

- Read [`docs/HANDOFF.md`](HANDOFF.md) for the current component inventory before designing.
- Name every DS component a design uses.
- If nothing fits, list it as a **DS gap** with the reason. Do not build it silently.
- Mobile app (iOS/Android) is the default target, then mobile web, then desktop.

## 3. UX and UI quality bar

- Every screen covers all states: default, loading, empty, error, success, disabled, offline.
- Accessibility: WCAG AA contrast, touch targets of 44px or more, screen-reader labels.
- RTL: every screen works mirrored for Arabic.
- Fewest steps to book. One clear primary action per screen. Price, time and professional info are
  always clear.
- For major flows, give 2 to 3 options, the main weakness of each, and a recommended pick.

## 4. Agents (in `.claude/agents/`)

| Step | Agent | Use it for |
|---|---|---|
| Research | UX Researcher | Problem framing, user needs, research plan |
| Research | Feedback Synthesizer | CX tickets, reviews and ratings into insights |
| Research | Product Manager, Sprint Prioritizer | Scope, success metric, priority |
| Design | UX Architect | Flows, information architecture, layout structure |
| Design | UI Designer | Visual design with DS components and tokens |
| Design | Brand Guardian | Brand consistency and tone |
| Design | Inclusive Visuals Specialist | Imagery and representation for UAE/KSA audiences |
| Review | Persona Walkthrough Specialist | Walk the design as a real Justlife customer persona |
| Review | UI Finish-Gate Reviewer | Final gate: reject generic or off-DS UI |

Agents propose; the rules in AGENTS.md decide. If an agent suggests something that breaks them,
follow AGENTS.md.

## 5. Delivery format

Every design delivery includes:

1. **Data snapshot** (source and period).
2. **Problem and success metric.**
3. **Design**, with DS components listed by name.
4. **Review results:** Finish-Gate, accessibility and RTL check, and what was fixed.
5. **Open questions and DS gaps.**

If the delivery changes code, also run "Before you finish" in AGENTS.md.
