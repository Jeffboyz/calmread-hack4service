# 🌿 CalmRead — Read Hard Text, Calmly

**Hack4Service: AcessHack entry.** CalmRead turns dense, overwhelming text — a
government letter, terms & conditions, a school notice — into something a
neurodivergent reader can actually get through: it **measures** the difficulty,
**simplifies** the language transparently, lets you read **one sentence at a
time**, **reads aloud**, and checks **colour contrast** with real WCAG math.

No accounts. No uploads. No tracking. One HTML file; every calculation runs
locally in the browser, so private letters stay private.

## Try it in 10 seconds

Open `index.html` and press **“Try the sample letter”** — a deliberately
bureaucratic notice is analyzed and simplified instantly. Or deep-link a demo
state: `index.html?demo=analysis`, `?demo=simplify`, `?demo=focus`,
`?demo=contrast`.

## What it does (all real, no mocks)

| Feature | How it actually works |
|---|---|
| **Readability analysis** | Published Flesch Reading Ease + Flesch–Kincaid Grade formulas over real syllable counting; long sentences (>20 words) and complex words (3+ syllables) are highlighted in place, hardest words listed. |
| **Plain-language simplification** | Auditable rule-based editing: ~70 bureaucratic phrase/word swaps (*“in order to” → “to”*, *“utilize” → “use”*, *“due to the fact that” → “because”*) plus splitting long sentences at clause boundaries. **Every change is listed**, and before/after are re-measured with the same formulas so the improvement is a number, not a claim. Sample letter: Flesch **0 → 61** (plain English), grade **18+ → 8.6**. |
| **Focus mode** | One sentence at a time, large type, progress bar, ←/→ arrow-key navigation — built for ADHD attention and reduced visual overwhelm. |
| **Text-to-speech** | `speechSynthesis`, sentence-by-sentence so the focus highlight follows the voice; speed control 0.5×–1.6×; graceful message if the browser has no TTS. |
| **Dyslexia-friendly reading** | Adjustable text size, line spacing and letter spacing applied to all reading surfaces. |
| **WCAG contrast checker** | Exact WCAG 2.1 relative-luminance ratio, AA/AAA verdicts for normal & large text, live preview, and a **“Fix it for me”** that finds the nearest shade passing 4.5:1. |
| **Keyboard-first** | Skip link, visible focus rings, `Alt+A` analyze, `Alt+S` simplify, `Alt+F` focus, `Esc` stops speech, ARIA live announcements, `prefers-reduced-motion` respected. |
| **Guardrails** | Empty/emoji-only/whitespace input gets a friendly explanation, not a crash; pasted HTML is escaped and rendered as inert text; input over 50,000 characters is truncated with a visible notice. |

## Architecture

```mermaid
flowchart TD
    A[Paste text or one-click sample] --> B{Guardrails<br/>empty? too short? &gt;50k chars?}
    B -->|blocked| C[Friendly explanation, no crash]
    B -->|ok| D[Core engine — pure JS, no DOM]
    D --> E[analyze: syllables, Flesch,<br/>Flesch–Kincaid, long/complex flags]
    D --> F[simplify: phrase swaps +<br/>clause-boundary sentence splits]
    D --> G[contrast: WCAG luminance,<br/>ratio, AA/AAA, nearest-fix search]
    E --> H[Highlighted text + stats]
    F --> I[Before/after re-measured<br/>+ every change listed]
    F --> J[Focus mode: 1 sentence,<br/>arrow keys, progress]
    J --> K[speechSynthesis<br/>highlight follows voice]
    G --> L[Live preview + verdicts]
    M[Node tests] -. extract &amp; run the exact<br/>shipped core from index.html .-> D
```

The core engine is a pure, DOM-free module embedded in `index.html` between
`CALMREAD_CORE` markers. The Node test suite **extracts that exact shipped
code** and runs it — a green test run proves the deployed logic, not a copy.

## Run the tests

```bash
node tests/test.js   # 41 assertions
./verify.sh          # tests + file/HTML sanity checks
```

Coverage includes: known syllable counts; a bureaucratic letter scoring hard
(Flesch 0) and plain text scoring easy (100); simplification measurably
raising the score; WCAG reference values (black/white = 21:1,
`#767676`/white ≈ 4.54:1, `#777777`/white ≈ 4.48:1); contrast auto-fix
re-verified independently; and hostile inputs (empty, null, emoji-only,
HTML/script-laden, 228k characters, no punctuation, non-English).

## Tech stack

- **HTML5 + CSS3 + vanilla JavaScript** — single file, zero dependencies,
  zero build step, works offline from `file://`.
- **Web Speech API** (`speechSynthesis`) for text-to-speech.
- **Node.js** (tests only) — no packages required.

## How it maps to the judging criteria

- **Accessibility impact:** serves ADHD (focus mode, TTS pacing), dyslexia
  (spacing/size controls, plain language), and autistic readers (literal,
  unambiguous phrasing; predictable one-step-at-a-time UI) — plus anyone
  facing official letters in a second language.
- **Real functionality:** every number on screen is computed from the user's
  actual text with published formulas; simplification changes are enumerated
  and re-measured; contrast verdicts use the WCAG definition, verified
  against published reference ratios in tests.
- **Usability:** one-click demo, keyboard-complete, no sign-up wall, works on
  a phone, private by design (nothing leaves the device — critical for the
  medical/government letters this tool targets).
- **Honesty:** CalmRead tells you to re-read the original before acting on an
  official letter. It makes text calmer; it does not pretend to change what
  the sender decided.

## Limitations (stated plainly)

- Simplification is English rule-based editing, not an LLM rewrite — by
  design: it is auditable, instant, free, and works offline, but it will not
  restructure truly tangled logic.
- Syllable counting is the standard vowel-group heuristic; readability scores
  are estimates, as they are everywhere these formulas are used.
- TTS voice quality depends on the visitor's device/browser.
