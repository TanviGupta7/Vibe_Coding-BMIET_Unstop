## Project Overview
This submission includes fixes for two buggy files using AI prompt engineering:
- `buggy.py`: Python average calculator
- `buggy.html`: Mobile menu UI

Both tasks were completed using prompt patterns: Role, Constraints, and Critique → Refine, documented in `prompts.md`.

## Task 1: Python — Average Calculator

### Fixes Applied
- Skipped header row using `next(reader)`
- Ignored blank lines and non-numeric values using `try-except`
- Calculated average only from valid marks
- Printed result rounded to two decimal places
- Returned `None` if no valid data, avoiding `nan` output

### File Edited
- `buggy.py`

## Task 2: HTML — Mobile Menu

### Fixes Applied
- Replaced menu text with a real `<button>` for accessibility
- Added `aria-controls`, `aria-expanded`, and `role="navigation"`
- Used JavaScript to toggle menu via click and Enter/Space
- Added visible `:focus` styles for keyboard users
- Verified layout works on 360px screens

### File Edited
- `buggy.html`

## Included Files
- `buggy.py`
- `buggy.html`
- `marks.csv`
- `prompts.md` — contains 3 AI prompts per task with notes
- `README.md` — this file

## AI Prompting Summary
Used prompt engineering to guide AI fixes:
- Role: Defined the AI’s job (e.g., Python bug fixer, accessibility reviewer)
- Constraints: Listed rules (no new libraries, keep file names)
- Critique → Refine: Asked AI to review and improve its own solution

AI MODULES USED- 
1- GEMINI- 2.5 PRO
2- CO-PILOT- QUICK RESPONSE

## Acceptance Checklist
- [x] Menu works on 360px screen, toggles via click and keyboard
- [x] Focus styles visible and accessible
- [x] Average calculator skips bad rows and shows correct result
- [x] `prompts.md` includes 3 prompt types with notes
- [x] Changes limited to provided files

## Submission Format
Zip file name: `AI_IIOT_Tanvi_Saksham.zip`

Venue: BMIET Auditorium & Labs, Sonepat  
Queries: events@bmiet.in


