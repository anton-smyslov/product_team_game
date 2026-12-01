# The Quarter

A browser game for product leads and engineering managers who suspect Scrum isn't working for their team.

You play through one week at the office, the game matches your situation to one of eight ways of working, and you then practise running it before taking a rollout plan and a capacity calculator back to work.

## Play

**Play it online: https://anton-smyslov.github.io/product_team_game/**

To run it locally, download the repository and open `index.html` in a browser. Keep the `i18n` folder next to it for German and Russian. There is nothing to install and no server; everything runs in your browser and nothing is sent anywhere.

## What's in it

- **Two personas:** product lead and engineering manager, with their own wording, cast and playbook.
- **Three difficulty levels:** Easy (6 scenes), Medium (9) and Hardcore (12 scenes, a 25-second clock, and the quarter can be lost).
- **Three languages:** English, German and Russian, chosen from a small selector in the top-right corner. The choice is remembered, and switching mid-game re-renders the current screen.
- **Three voices:** Millennial and Gen Z modes change the jokes and the way characters talk, with jokes dealt from shuffled decks so replays differ. Plain mode turns off the jokes, the narrator and the chapter cards for facilitated sessions.
- **Problem-first result:** the diagnosis names the underlying problem first (for example "No agreed way to handle urgent work"), with a first move that works under any method. The framework comes second, with a strong, moderate or weak fit.
- **Pair mode:** after Act 1 you can send your counterpart a link. They play their own week, and the game then shows where your answers differ, which problem each of you sees, a method you could both back and questions to discuss. The link carries your Act 1 answers and nothing else; there is no server.
- **Eight frameworks:** Shape Up, Kanban, Scrumban, XP with continuous delivery, dual-track / continuous discovery, the Linear Method, FaST Agile, and a trimmed-down Scrum.
- **A practice round:** judgement calls under the recommended method, with a plot twist halfway through.
- **A rollout playbook:** what changes in your role, a pitch for leadership, a phased plan and things to measure. It can be copied as Markdown.
- **A capacity calculator** tailored to the framework: parallel bets or projects for Shape Up, Linear and FaST; a throughput forecast for Kanban, Scrumban, XP and Scrum; a time budget for continuous discovery.

## Things to know

- The recommendation comes from a fixed scoring table, not from an AI model. The weights are a judgement call and live in the `QUESTIONS` and `EXTRA` blocks of `index.html`.
- The underlying problem is picked the same way, from the `CONSTRAINTS` block. It is named only when at least one answer points to it clearly.
- The four health meters are a game device, not a measurement of a real team.
- The calculator's starting values are guesses taken from your answers. The throughput forecast means nothing until you enter your own delivery history.

## Files

- `index.html` is the game.
- `i18n/de.js` and `i18n/ru.js` are the German and Russian translations, keyed by the English source text. If a file is missing, that language is left out of the selector; a missing entry falls back to English.
- `interview.html` is the earlier plain questionnaire version, kept for reference.

## Licence

MIT. See `LICENSE`.
