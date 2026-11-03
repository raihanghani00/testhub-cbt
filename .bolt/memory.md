# Project memory

## Product intent & audience

- Test/exam practice interface (exam-platform style, e.g. Testbook-like) for users uploading `.txt` question files.
- Audience: exam aspirants taking practice tests with comprehension/passage-based questions.

## Brand personality & voice

- Utility-focused, standard exam platform conventions; no distinct brand voice established yet.

## Visual design & UX direction

- Framework: Vite + React; TypeScript.
- Test UI is `src/components/TestInterface.tsx` (canonical; `Exam.tsx` may also exist).
- Bottom action bar layout: Previous (left) → Mark for Review (middle) → Save & Next (right); 3-col grid on mobile, `justify-between` on desktop.
- Question header row (top): Q badge + section indicator on left; per-question stopwatch badge placed immediately after section indicator, inside the left flex container.
- Per-question stopwatch: compact badge with clock icon (`<I n="clock" />`) + `MM:SS` text (e.g. `🕒 00:24`); uses existing `st.time` value and `fmtTime` formatter.
- Floating "Jump to Question/Comprehension" pill: `absolute bottom-4 left-1/2 -translate-x-1/2 z-10 bg-black/60 text-white text-xs px-3 py-1.5 rounded-full backdrop-blur-sm`; toggles label by scroll position.
- Jump button conditionally rendered only when current question word count > 80; uses `<I n="chevron-up/chevron-down" />`.
- Icon system: custom `<I n="icon-name" />` component wrapping Font Awesome icons; prefer this over adding new icon libraries like lucide-react.
- Dotted/grid background pattern uses `background-attachment: fixed` (`.dot-grid` class) so it stays stationary while content scrolls over it.
- Responsive layouts are already implemented; changes must not regress them.

## Decisions, constraints & rationale

- Per-question time tracking already exists: `st.time` (from `qs[q.id]`) increments every second via timer tick effect; persists per question — revisiting resumes accumulated time. No new interval/effect needed.
- `fmtTime` utility already imported and formats seconds as `MM:SS`; reused for stopwatch display.
- Parser regex in `src/lib/parser.ts`: answer extraction accepts `:`, `.`, `=`, or spaces after `Ans`/`Answer`.
- Strong guardrail: do NOT rewrite test engine, main global test timer, Firebase logic, timer logic, or responsive layouts — only targeted edits.
- When a requested component name doesn't exist, locate the actual component before editing.
- Stay consistent with existing icon system (`<I>` / Font Awesome) rather than introducing `lucide-react`.
- Word count threshold for jump button: `currentQuestion.text.trim().split(/\s+/).length > 80`.

## Open questions & assumptions

- Both `TestInterface.tsx` and `Exam.tsx` may exist; confirm which is canonical if conflicts arise.
- No explicit global `.bolt/prompt` provided; memory seeded from accumulated turns.