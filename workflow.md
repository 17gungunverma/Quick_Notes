# WORKFLOW.md — Vague vs. Precise Prompting Drill

**Feature built twice:** Add Note form validation (title required, content
required, inline errors instead of relying only on native browser validation)
**Branches:** `feature/note-form-v1` (vague prompt), `feature/note-form-v2`
(precise prompt + verification loop)

## Round 1 — Vague Prompt
Prompt used: *"Add validation to the add note form."*

What it produced:
- Title and content validated as whole trimmed strings (`.trim()` on
  the full value), with a length cap (80 / 2000 chars)
- Error text written into `<span class="form-error">` elements, with
  an `input-error` CSS class toggled for styling
- No `aria-invalid` or `aria-describedby` anywhere
- Error-clearing logic duplicated inline in both `validateForm()` and
  `openNoteDialog()`

## Round 2 — Precise Prompt + Verification
Prompt used: full spec referencing existing files, requiring per-line
task validation, no `alert()`, `aria-invalid`/`aria-describedby`,
shared trim-and-validate logic, plus a test-writing step.

What it produced:
- Content parsed via a shared `getTaskLines()` helper — splits on
  newline, trims each line, drops blanks, requires >=1 real line — used
  identically for both validation and save
- `aria-invalid="true"/"false"` and `aria-describedby` added to both
  inputs; error `<span>`s got `role="alert"`
- Error-clearing centralized into one `clearFormErrors()` function,
  called from both `validateForm()` and `openNoteDialog()`

## Diff Comparison (from actual `git diff feature/note-form-v1 feature/note-form-v2`)

**Correctness**
- Content validation genuinely improved: multi-line input with a
  trailing blank line (e.g. `"Buy milk\n   \n"`) is checked and saved
  identically in v2 via `getTaskLines()`, whereas v1's whole-string
  `.trim()` only catches fully-blank content, not blank lines mixed
  into otherwise valid content.

**Accessibility**
- v1 has no `aria-invalid`/`aria-describedby` at all — a screen reader
  gets zero indication a field is invalid.
- v2 adds both, plus `role="alert"` on the error spans, so errors are
  actually announced. This is a real, meaningful accessibility
  improvement, not just a checkbox.

**Edge cases / AI mistakes caught**
- **CSS regression**: the diff shows the `.form-error` and
  `.input-error` CSS rules present in v1's `style.css` being *deleted*
  in v2 — with nothing added back. Round 2's error `<span>`s and
  `aria-invalid` states have zero styling: no red border, no red text.
  The "more careful" round shipped a visible UI regression that round
  1 didn't have.
- **Dead code left in place**: rather than replacing the old
  implementation, round 2 commented out the entire previous versions
  of `app.js` (all functions) and `index.html` (the whole original
  `<!DOCTYPE html>...</html>` document) and pasted the new version
  underneath. None of it executes, but it roughly doubled both files'
  size and made the real diff much harder to read than it should have
  been.

**Review effort**
- v1: fast to generate; the only issues were architectural (duplicated
  reset logic, no per-line handling) — found by reading two functions
  side by side.
- v2: took longer to prompt for, and needed a second cleanup pass
  after the fact — deleting dead commented blocks and restoring the
  missing CSS — before the branch was actually shippable. The
  precise-prompt round still had a real bug in it; it wasn't a free
  win, it just failed in different, less obvious ways (invisible
  regression instead of a missing feature).

## AI Mistake Caught
Round 2 silently deleted the `.form-error` / `.input-error` CSS rules
from `style.css` while adding the JS/HTML that depends on those exact
classes to be visible. The error *logic* (aria-invalid, error text)
was correct, but the error *styling* was gone — a regression that
wouldn't show up just by reading `app.js`, only by actually opening
the form in a browser and triggering a validation error.

## Takeaway
More detailed prompting produced better validation logic, but it
didn't prevent mistakes — it just moved them. A one-line prompt
produced an obviously incomplete feature; a detailed prompt produced a
feature that looked complete in the JS/HTML but silently broke a CSS
file it never mentioned needing to touch. The lesson isn't "precise
prompts avoid AI mistakes," it's "you still have to actually run the
thing and look at it" — the verification step in the brief exists for
exactly this reason, and I only caught this bug by reading the full
diff, not by trusting the code looked right.
