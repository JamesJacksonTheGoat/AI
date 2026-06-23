w, so Copilot doesn't invent extra fields

localStorage use is scoped tightly: only score + missed questions, named explicitly

Done-when criteria are testable by you, not by the AI — you should be able to click through and verify each one yourself


Ask

Copy
# App Spec: Flashcard Quiz

## What it does
User flips through flashcards (question/answer), marks each as "got it" or "missed," and sees a score. Progress is remembered if they close and reopen the browser.

## Stack (fixed — don't change)
- Vue 3, no build step (loaded via CDN `<script>` tag)
- Bootstrap 5 (CDN) for styling
- No backend, no server, no database
- Data: local CSV file, loaded with PapaParse (CDN)
- User-specific data: browser `localStorage` only

## Files (keep to this — no more)
```
index.html      (everything: HTML + Vue app + styles)
cards.csv       (the flashcard questions/answers)
```

## Features
1. Load cards from `cards.csv` on page load
2. Show one card at a time: question first, "Show Answer" button reveals answer
3. After revealing answer, two buttons: "Got it" / "Missed"
4. Clicking either advances to next card and updates score
5. Show running score (e.g. "Score: 4/10") at top of page
6. When all cards are done, show final score and a "Restart" button
7. Save score + which cards were missed to localStorage, so reopening the page shows last session's result until they hit Restart

## Data shape (cards.csv)
Columns: `question, answer`
Example row: `What is 7 x 8?, 56`

## User state to remember (localStorage)
- Last completed score (e.g. `{"score": 4, "total": 10}`)
- List of missed question texts

## Done when
- [ ] Page loads cards from CSV and shows first question
- [ ] "Show Answer" reveals the answer text
- [ ] Got it / Missed buttons advance card and update score
- [ ] Final screen shows score and lets user restart
- [ ] Refreshing the page (without restarting) still shows last score
- [ ] App runs by double-clicking `index.html` — no install, no terminal