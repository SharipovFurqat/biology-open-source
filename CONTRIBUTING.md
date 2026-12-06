# Contributing to Biology Open Source

Thank you for helping make biology education free and accessible. Teachers, students, developers and translators are all welcome. You don't need to be an expert: fixing a typo or correcting one question already helps.

## Ways to contribute

- Add or improve questions. Teachers and students can write new questions or fix mistakes.
- Translate. Help add English or other languages.
- Improve the website. Fix bugs, improve design, add features.
- Report problems. Open an issue if you find a wrong answer, a bug, or an unclear explanation.

## Adding questions

Questions live in data/questions/<language>/<topic>.json, for example data/questions/uz/hujayra.json.

Each question looks like this:

{
  "id": "bio-000001",
  "lang": "uz",
  "topic": "hujayra",
  "difficulty": "easy",
  "question": "Hujayraning energiya markazi qaysi organoid?",
  "options": ["Ribosoma", "Mitoxondriya", "Lizosoma", "Yadro"],
  "answer": 1,
  "explanation": "Mitoxondriyada ATF sintezlanadi."
}
Rules:

- id must be unique. Use the next free number.
- answer is the position of the correct option, starting from 0.
- difficulty is easy, medium or hard.
- Always write a short explanation.
- Every question must have exactly one correct answer, and it should be checked against a textbook or reliable source.
- Translations keep the **same id** and change only lang and the text, so versions stay linked.
- Make sure the JSON is valid (no comma after the last item). You can check it at jsonlint.com.

## How to submit a chanOn GitHub (no coding needed):):**

1. Open the file you want to change and click the pencil (Edit) icon.
2. Make your change and clCommit changeses**, choosing "Create a new branch and start a pull request".
3. Describe what you changed and whWith Git:t:**

1. Fork the repository and create a branch.
2. Make your change and commit with a clear message.
3. Open a pull request.

## Guidelines

- Be respectful and kind. Everyone here is learning.
- Keep pull requests small and focused on one thing.
- Do not copy questions or text from copyrighted books, exam papers or websites. Write your own.
- By contributing, you agree that code is released under MIT Licensese** and questions and learning materials unCC BY-SA 4.0.0**.

## Good first issues

Look for issues labeled good first issue. They are small tasks suited to new contributors.

## Questions?

Open an issue and we will help you get started.
