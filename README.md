# Fast Query, Wrong Answer: When AI Writes SQL That Runs but Lies

AI assistants write SQL that looks right, runs without errors, and returns a number. Sometimes that number is quietly wrong — and nothing in the result tells you.

This project collects the traps where AI-written SQL silently lies, and a verification checklist for catching them.

## The traps

- **Fan-out joins** — joining a table with multiple matching rows multiplies your totals without any error
- **NULL traps** — comparisons and filters that silently drop rows because of how SQL treats NULL
- **Timezone boundaries** — "yesterday" and month-end filters that shift depending on which timezone the database thinks in
- **DISTINCT hiding duplicates** — using DISTINCT to make duplicates disappear instead of asking why they were there

## What this project explores

- AI-written SQL versus hand-written SQL on the same questions: where each goes wrong
- Why these errors are silent — the query succeeds, the output looks plausible, the answer is wrong
- A short verification checklist beginners can run before trusting any query, whoever or whatever wrote it

## Status

This work has been submitted as a talk proposal to SQLDay 2027 and is awaiting a decision. Example queries and the checklist will be added here as they are prepared.

## Author

Muhammad Ahsan Tariq — Paris-based MBA student at IPLME with a BSc in Computer Science, moving from Unity game development into data engineering and AI/ML. Skills include Python, SQL, PostgreSQL, Spark, ETL, Docker, and GCP.

- GitHub: https://github.com/ahsan-rana007
- Portfolio: https://ahsan-rana007.github.io/Portfolio/

## License

MIT — see [LICENSE](LICENSE).
