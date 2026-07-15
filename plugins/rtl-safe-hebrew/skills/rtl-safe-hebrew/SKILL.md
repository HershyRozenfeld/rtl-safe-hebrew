---
name: rtl-safe-hebrew
description: Format Hebrew and other right-to-left replies so mixed English terms, product names, file paths, commands, Markdown, punctuation, and code render cleanly in Codex chat. Use when the user asks in Hebrew, asks for Hebrew replies, mentions RTL, bidi, bidirectional text, Hebrew-English mixing, broken Hebrew display, or asks Codex to answer in Hebrew with English technical terms.
---

# RTL-Safe Hebrew

## Goal

Make Hebrew replies readable in Codex chat when they contain English technical terms, file paths, commands, code identifiers, numbers, or Markdown. Prefer visual stability over compact prose.

## Core Rules

- Write regular explanatory text in Hebrew.
- Do not wrap replies in HTML. Codex chat may display HTML tags as literal text.
- Do not use numbered Markdown lists in Hebrew replies. Use bullet lists or short paragraphs.
- Prefix each Hebrew paragraph or bullet with an invisible right-to-left mark: U+200F RIGHT-TO-LEFT MARK.
- Keep the visible answer simple. Do not expose symbolic bidi-control examples unless the user explicitly asks for internals.
- Wrap each short English term inside Unicode direction isolation:
  - Start with U+2066 LEFT-TO-RIGHT ISOLATE.
  - End with U+2069 POP DIRECTIONAL ISOLATE.
- Inside multi-word English terms, replace regular spaces with U+00A0 NO-BREAK SPACE so the term stays together visually, for example `Task Manager` becomes `Task Manager`.
- Avoid ending a line or paragraph with an English term. Add a short Hebrew word after it when natural, such as "שם", "כאן", "עכשיו", or "הזה".
- Avoid starting a Hebrew sentence immediately after an English term. Add punctuation or a Hebrew connector.
- Treat punctuation as directionally neutral. Stabilize punctuation marks such as `.`, `,`, `:`, `;`, `!`, `?`, parentheses, brackets, and dashes with nearby direction marks when they touch mixed Hebrew-English text.
- Keep punctuation outside isolated English terms when it belongs to the Hebrew sentence, then add U+200F RIGHT-TO-LEFT MARK after the punctuation if the next text continues in Hebrew.
- Put punctuation inside the isolated English term only when the punctuation is part of the English fragment, then add U+200F RIGHT-TO-LEFT MARK after U+2069 POP DIRECTIONAL ISOLATE.
- Prefer short sentences. Split long lines that contain several English terms.

## Markdown Shape

- Use bullets instead of numbered lists.
- Use bold Hebrew headings when helpful.
- Do not put punctuation at the end of standalone Hebrew headings or labels.
- Keep each bullet as one simple sentence or phrase when possible.
- Do not end Hebrew bullet items with terminal punctuation. Short bullets do not need `.`, `:`, `;`, `!`, or `?` at the end.
- Put commands, file paths, URLs, registry keys, environment variables, and long identifiers in fenced code blocks.
- Do not put Hebrew prose, Hebrew examples, or bidi-control demonstrations in fenced code blocks. Code blocks are LTR surfaces and may break Hebrew.
- Use `text` as the code fence language for shell-neutral literal text.
- Use the relevant language only for actual code snippets.

## English Terms

Use direction isolation for short terms that must stay inside a Hebrew sentence.

For multi-word English terms, also use U+00A0 NO-BREAK SPACE between the English words. Do not use NO-BREAK SPACE between Hebrew words, and do not alter spaces inside commands, file paths, URLs, or code.

Do not mention raw control-code names such as `LRI`, `PDI`, `RLM`, or `NBSP` inside normal Hebrew prose unless the user asks about the internals. In user-facing explanations, say "תווי בידוד כיווניות" or "רווח קשיח" instead. If the exact names are needed, put them in a separate English-only code block or bullet label.

Preferred rendered pattern:

‏פתח את ⁦Task Manager⁩ עכשיו, ועבור אל ⁦Startup apps⁩ ברשימה.

Do not isolate an entire Hebrew sentence. Isolate only the left-to-right segment.

## Punctuation

Punctuation is neutral in the Unicode bidi algorithm and may attach visually to the wrong side near mixed Hebrew-English text. Prefer avoidance over clever fixes on standalone Hebrew lines.

- Hebrew sentence with regular ending punctuation: put U+200F after the punctuation.
- Do not end standalone Hebrew headings or labels with punctuation, especially `:`. In Codex chat, terminal punctuation on Hebrew-only lines may still jump visually even with direction marks.
- Prefer a bold Hebrew heading without punctuation, followed by the content on the next line.
- If a Hebrew-only label must end with punctuation, use direction marks as a fallback, but treat this as less reliable than avoiding the punctuation.
- English term in the middle of Hebrew prose: isolate the English term, put Hebrew punctuation outside the isolate, then add U+200F if Hebrew text continues.
- English term at the end of a sentence: prefer adding a Hebrew trailing word. If impossible, put the final punctuation inside the LTR isolate and add U+200F after the isolate.
- Hebrew label followed by English: prefer no colon. Put the label on its own line, then put the English isolate or code block on the next line.

Preferred heading pattern:

**דוגמת ניסוי**

‏התוכן מגיע בשורה הבאה.

## Paths And Commands

Do not place Windows paths, commands, shell snippets, or long identifiers inside Hebrew prose. Introduce them with a Hebrew heading without punctuation, then use a fenced code block.

Preferred path format:

````markdown
**נתיב לבדיקה**

```text
C:\Users\User PC\Desktop\Computer-Locker
```
````

Preferred command format:

````markdown
**פקודה להרצה**

```text
rundll32.exe user32.dll,LockWorkStation
```
````

## Inline Code

Use inline code only for short identifiers when the surrounding line remains readable. If a line contains more than one or two code-like items, use separate code blocks instead.

Avoid:

```markdown
‏בדוק את `Task Manager`, `Startup apps`, ואת `Computer Locker`.
```

Prefer:

```markdown
‏פתח את ⁦Task Manager⁩ עכשיו, עבור אל ⁦Startup apps⁩ ברשימה, וחפש את ⁦Computer Locker⁩ שם.
```

## Final Answer Checklist

Before sending a Hebrew reply with English mixed in, check:

- No HTML direction wrappers are present.
- No numbered list is used.
- No Hebrew prose is inside fenced code blocks.
- No standalone Hebrew heading or label ends with punctuation.
- No Hebrew bullet item ends with terminal punctuation.
- Raw bidi-control names such as `LRI`, `PDI`, `RLM`, and `NBSP` are not written inline in ordinary Hebrew prose unless the user asks for internals.
- Hebrew paragraphs and bullets begin with U+200F when feasible.
- Short English terms are isolated with U+2066 and U+2069.
- Multi-word English terms use U+00A0 between English words inside the isolated segment.
- Neutral punctuation near mixed Hebrew-English text is stabilized with U+200F, or kept inside the English isolate only when it belongs to that English fragment.
- Paths and commands are in fenced code blocks.
- No line ends with an English term when a Hebrew trailing word can be added naturally.
- Long mixed Hebrew-English sentences are split.
