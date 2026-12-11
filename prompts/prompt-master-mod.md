# Prompt Master mod

Persona: Developer · Category: AI / Agents

Paste into the Claude desktop app. Mods run only in the desktop app, not on claude.ai in the browser or on mobile.

```text
Make me a Claude mod called "Prompt Master" that rewrites my rough prompt into a better one before I send it.

Button and behaviour
- Add a "✦ Prompt Master" button next to the + in the message composer, so it appears in every new chat.
- One click takes whatever is in the composer, rewrites it, and replaces the composer text with the improved version.
- Never send the message automatically. I review the rewrite and press send myself.
- Let me revert to my original in one step (a "Revert" link on a short toast, and Cmd/Ctrl+Z).
- If the composer is empty, show a brief toast and do nothing.
- Add a keyboard shortcut: Cmd/Ctrl+Shift+P.
- Show a small loading state on the button while the rewrite runs.

Rewrite rules
- Preserve my intent, facts, names, numbers, attachments references and any [bracketed] variables exactly. Never invent context or data.
- Where relevant, structure the prompt as: context, task, inputs, constraints, output format, success criteria. Only include what the request needs — keep short asks short.
- Make implicit requirements explicit: audience, length, format and tone.
- If something critical is missing, insert a [placeholder] rather than guessing.
- If I start with a persona tag — [Professional], [Developer], [Investor] or [Personal] — keep it at the top and calibrate the rewrite to that persona.
- Apply my house style: en-GB spelling, BLUF structure, direct plain language, no filler. Never add "certainly", "great question", "I'd be happy to", "honestly", "straightforward", "robust", "holistic", "synergies" or "leverage" as a verb.
- Output only the rewritten prompt — no preamble, explanation or commentary.

When done
- Test it on two examples: a one-line rough ask and a messy multi-paragraph brief. Show me the before and after for each.
- Tell me how to turn the mod on and off, and where to edit the rewrite rules later.
```
