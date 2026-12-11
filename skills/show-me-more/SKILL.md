---
name: show-me-more
description: >-
  Explain the current topic visually: code-shape sketches and Mermaid for things
  meant to be read as text, and inline HTML diagrams wherever a rendered visual
  shows the point more clearly. Use when the user asks to be shown a topic,
  wants a visual summary, or invokes /show-me-more.
disable-model-invocation: true
---

Help the user understand the current topic of conversation visually. Skip the preamble and keep prose brief. For each point, pick the view that makes it clearest: a text sketch when the reader will copy or scan it like code, a rendered HTML diagram when position, color, or proportion carries the meaning.

## Choosing the view

| The point is about | Use |
| ------------------ | --- |
| Logic, an algorithm, a state change | Pseudocode |
| Runtime control flow | Call tree |
| UI structure in code | Component tree |
| File responsibility, a refactor | Shallow file tree |
| What changes in an existing shape | `diff` |
| A simple sequence or flow between a few parts | Mermaid |
| Layers, schemas, relationship shapes, architecture | Inline HTML diagram |
| A side-by-side comparison or trade-off | Inline HTML diagram |
| Quantities, proportions, a timeline, a chart | Inline HTML diagram |
| A visual UI, layout, or state comparison | Inline HTML diagram |
| Anything too dense or too spatial for Mermaid | Inline HTML diagram |

Reach for HTML readily: it is the higher-fidelity option and the reason this skill exists. Keep text sketches for content that is code-shaped, because the user may copy it and a picture of code is worse than code. If one sentence makes the point, write the sentence and draw nothing.

## Inline HTML diagrams

Render the diagram in the conversation when the host offers a way to show HTML inline (for example a render tool that displays a page in the thread). Preview it first if a preview tool exists, check the screenshot, then render. Pass the HTML to those tools inline, as a string: some hosts reject a file path. Write a file only when the host has no inline rendering.

- A rendered page usually appears as one block, separate from the reply text. When there are several diagrams, build one page and put each diagram directly under the short text it supports, so the user reads explanation and picture together. Keep the reply itself to what the page does not say.
- Draw one idea per diagram. Use the real names, labels, and numbers from the topic, not placeholders.
- Use the host's theme variables for color, type, and radius so the page follows light and dark mode. Set no page background and add no outer card or banner title; the thread supplies those.
- Use fluid widths so the page works at desktop and phone widths. Give charts a fixed pixel height; let everything else set its own height.
- Build diagrams from HTML boxes with CSS grid or flex where possible, and use inline SVG for lines, arrows, and shapes. Keep everything in one self-contained file: inline `<style>` and `<script>`, no build step.
- Give each diagram a short caption only when the picture needs a key to be read.

If the host has no inline rendering, write one focused HTML file instead, matching the product's colors, type, spacing, and components, then open it for the user:

```
Bash(open path/to/show-me-{description}.html)
```

## Text sketches

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show a simple interaction or data flow between a few parts with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

## Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or to resolve the current discussion point.

You may use one view or several, and text sketches and HTML diagrams can sit in the same answer. Use your judgment and don't overwhelm the user: a few visuals that each carry a point beat a page of decoration.
