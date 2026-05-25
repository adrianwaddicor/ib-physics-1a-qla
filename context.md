# IB Physics HL Paper 1A Self-Marking Tool

## Overview

A single, shareable HTML file that allows students to self-mark IB Physics HL Paper 1A (or Paper 1 pre-2025). Students select the exam paper they answered, enter their multiple-choice answers (A/B/C/D), and click a button to check correctness.

The pre-populated database is sourced directly from official IB markschemes — each markscheme contains the paper metadata (code, session, zone) and the 40 correct answers. The exam paper PDF is a physical reference for students; its question content is not stored in the database.

## Architecture

- **Single HTML file** — fully self-contained, no external dependencies
- **IndexedDB** — stores exam papers and correct answers (pre-populated from hardcoded JS data on first load)
- **No build step, no server** — just open the file in any modern browser

## Database Schema (IndexedDB)

Two object stores:

### `papers`

| Field         | Type     | Description                          |
|---------------|----------|--------------------------------------|
| `id`          | number   | Auto-incremented primary key         |
| `code`        | string   | Exam paper code (e.g. `"2225‑6707"`) |
| `title`       | string   | Full title (e.g. `"Physics Higher level Paper 1A"`) |
| `year`        | number   | Year of examination (e.g. `2025`)    |
| `session`     | string   | Session label (e.g. `"May 2025"`)    |
| `zone`        | string   | Zone(s) (e.g. `"A/B/C afternoon"`)   |
| `numQuestions`| number   | Number of questions (always `40`)    |

### `questions`

| Field           | Type   | Description                                   |
|-----------------|--------|-----------------------------------------------|
| `id`            | number | Auto-incremented primary key                  |
| `paperCode`     | string | References `papers.code`                      |
| `questionNumber`| number | Question number (1–40)                        |
| `correctAnswer` | string | Correct option: `"A"`, `"B"`, `"C"`, or `"D"`|
| `topic`         | string | Syllabus sub-topic code (e.g. `"A.1"`–`"E.5"`)|
| `difficulty`    | string | Assessment objective: `"AO1"`, `"AO2"`, or `"AO3"`|

## UI Layout

1. **Paper selector** — dropdown listing all loaded papers (shows code + year + title)
2. **Question grid** — 40 questions, each showing:
   - Question number (e.g. "Q1")
   - Topic badge (e.g. "A.1") and difficulty badge (e.g. "AO2")
   - Text input (character, auto-capitalize A-D)
   - Four radio buttons labelled A / B / C / D
3. **Check button** — compares student answers against IndexedDB answers
4. **Results** — each question marked green (correct) or red (incorrect) with correct answer shown
5. **Score summary** — "X / 40" displayed at top after check
6. **Performance by Topic** — table showing correct count / total per syllabus topic, computed from the checked results

## Interaction Flow

1. **First load**: JS checks localStorage `seedVersion` flag. If it doesn't match, it clears and re-populates `papers` and `questions` stores from hardcoded arrays.
2. **Paper selection**: Student picks a paper from dropdown. UI resets and shows 40 empty answer slots.
3. **Answer entry**: Student can type `a`–`d` or click radio buttons (both inputs are synchronized).
4. **Check**: Button click → iterate questions, compare to stored answer, highlight each, show correct answer if wrong, then build and display the topic breakdown table.
5. **Re-check**: Changing any answer resets that question's feedback. Clicking check again re-evaluates.

## Pre-populated Dataset

### Paper: May 2025 TZ1 HL (`2225-6707`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| code          | `"2225-6707"`                              |
| title         | `"Physics Higher level Paper 1A"`          |
| year          | `2025`                                     |
| session       | `"May 2025"`                               |
| zone          | `"TZ1 A/B/C afternoon"`                    |
| numQuestions  | `40`                                       |

#### Correct Answers

| Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans |
|----|-----|----|-----|----|-----|----|-----|----|-----|
| 1  | B   | 9  | B   | 17 | B   | 25 | A   | 33 | C   |
| 2  | B   | 10 | A   | 18 | B   | 26 | A   | 34 | A   |
| 3  | A   | 11 | D   | 19 | D   | 27 | D   | 35 | A   |
| 4  | C   | 12 | C   | 20 | C   | 28 | A   | 36 | A   |
| 5  | C   | 13 | C   | 21 | C   | 29 | C   | 37 | A   |
| 6  | A   | 14 | D   | 22 | C   | 30 | B   | 38 | D   |
| 7  | B   | 15 | B   | 23 | D   | 31 | D   | 39 | C   |
| 8  | B   | 16 | C   | 24 | B   | 32 | A   | 40 | D   |

### Paper: May 2025 TZ2 HL (`2225-6713`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| code          | `"2225-6713"`                              |
| title         | `"Physics Higher level Paper 1A"`          |
| year          | `2025`                                     |
| session       | `"May 2025"`                               |
| zone          | `"TZ2 A/B/C afternoon"`                    |
| numQuestions  | `40`                                       |

#### Correct Answers

| Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans |
|----|-----|----|-----|----|-----|----|-----|----|-----|
| 1  | B   | 9  | C   | 17 | B   | 25 | A   | 33 | C   |
| 2  | C   | 10 | C   | 18 | A   | 26 | A   | 34 | B   |
| 3  | D   | 11 | C   | 19 | A   | 27 | A   | 35 | B   |
| 4  | D   | 12 | D   | 20 | B   | 28 | B   | 36 | C   |
| 5  | D   | 13 | C   | 21 | A   | 29 | A   | 37 | A   |
| 6  | A   | 14 | D   | 22 | B   | 30 | D   | 38 | C   |
| 7  | D   | 15 | D   | 23 | C   | 31 | A   | 39 | D   |
| 8  | C   | 16 | B   | 24 | B   | 32 | D   | 40 | B   |

### Paper: November 2025 TZ3 HL (`8825-6719`)

| Field         | Value                                      |
|---------------|--------------------------------------------|
| code          | `"8825-6719"`                              |
| title         | `"Physics Higher level Paper 1A"`          |
| year          | `2025`                                     |
| session       | `"November 2025"`                          |
| zone          | `"TZ3 A/B/C afternoon"`                    |
| numQuestions  | `40`                                       |

#### Correct Answers

| Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans | Q  | Ans |
|----|-----|----|-----|----|-----|----|-----|----|-----|
| 1  | A   | 9  | A   | 17 | B   | 25 | D   | 33 | B   |
| 2  | C   | 10 | D   | 18 | A   | 26 | A   | 34 | D   |
| 3  | B   | 11 | D   | 19 | A   | 27 | C   | 35 | D   |
| 4  | C   | 12 | C   | 20 | A   | 28 | C   | 36 | D   |
| 5  | B   | 13 | B   | 21 | B   | 29 | B   | 37 | C   |
| 6  | D   | 14 | A   | 22 | C   | 30 | D   | 38 | D   |
| 7  | B   | 15 | C   | 23 | A   | 31 | C   | 39 | A   |
| 8  | B   | 16 | C   | 24 | C   | 32 | B   | 40 | B   |

## Adding More Papers in Future

To add another paper, append a new object to the `seedPapers` array and corresponding entries to the `seedQuestions` array in the HTML file. Re-share the file.

The needed data (paper metadata + 40 correct answers) comes entirely from the official IB markscheme PDF for that session.

Additionally, each question requires a `topic` (syllabus sub-topic code A.1–E.5) and `difficulty` (AO1/AO2/AO3). These are derived by reading the exam paper question text and classifying against the subject guide.

## File Structure (within the single HTML)

```
index.html
├── <style>  (all CSS inlined)
├── <body>
│   ├── paper selector <select>
│   ├── question grid <div> (40 rows with topic/difficulty badges)
│   ├── check button
│   ├── results display
│   └── performance breakdown table
└── <script>
    ├── IndexedDB open/create/seed logic
    ├── UI rendering functions
    ├── answer checking logic
    ├── event handlers
    └── seed data arrays (papers + questions with topic/difficulty)
```

## Design Constraints

- Must work offline (no CDN, no external resources)
- Must work in Chrome, Firefox, Safari, Edge (modern browsers only)
- Must retain answers if page is refreshed (via session state or IndexedDB)
- Must be a single `.html` file for easy email/chat sharing
