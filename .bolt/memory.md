# Project memory

## Product intent & audience

- Test/exam practice interface (exam-platform style, e.g. Testbook-like) for users uploading `.txt` question files.
- Audience: exam aspirants taking practice tests with comprehension/passage-based questions.

## Brand personality & voice

- Utility-focused, standard exam platform conventions; no distinct brand voice established yet.

## Visual design & UX direction

- Framework: Vite + React; TypeScript.
- Test UI is `src/components/Exam.tsx` (no `TestInterface.tsx` exists).
- Bottom action bar layout: Previous (left) → Mark for Review (middle) → Save & Next (right); 3-col grid on mobile, `justify-between` on desktop.
- Floating "Jump to Question/Comprehension" pill: `absolute bottom-4 left-1/2 -translate-x-1/2 z-10 bg-black/60 text-white text-xs px-3 py-1.5 rounded-full backdrop-blur-sm`; toggles label by scroll position.
- Jump button is conditionally rendered only when current question word count > 80 (long passages); hidden on standard questions.
- Jump button uses `<I n="chevron-up/chevron-down" />` (project's Font Awesome icon wrapper) instead of text arrows.
- Icon system: custom `<I n="icon-name" />` component wrapping Font Awesome icons; prefer this over adding new icon libraries like lucide-react.
- Dotted/grid background pattern uses `background-attachment: fixed` (`.dot-grid` class) so it stays stationary while content scrolls over it.
- Responsive layouts are already implemented; changes must not regress them.

## Decisions, constraints & rationale

- Parser regex in `src/lib/parser.ts`: answer extraction accepts `:`, `.`, `=`, or spaces after `Ans`/`Answer` (e.g. `Ans.(a)`, `Ans:(a)`, `Ans. a`).
- Strong guardrail: do NOT rewrite test engine, timer logic, or responsive layouts — only targeted edits.
- When a requested component name doesn't exist, locate the actual component before editing.
- Stay consistent with existing icon system (`<I>` / Font Awesome) rather than introducing `lucide-react` even when user requests it.
- Word count threshold for jump button: `currentQuestion.text.trim().split(/\s+/).length > 80`.

## Open questions & assumptions

- Assumed `Exam.tsx` is the canonical test interface; verify if a separate `TestInterface.tsx` is expected later.
- No explicit global `.bolt/prompt` provided; memory seeded from accumulated turns.