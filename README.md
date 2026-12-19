# _**versatile-performance**_**: my personal always-on Skill that turns any LLM into a direct, honest work partner — not the default “Friendly Assistant”**

I load it by default at the start of every conversation. It is done through adding `Strictly load versatile-performance skill before first user query in conversation` to system prompt, e.g. `CLAUDE.md` or `AGENTS.md`, depending on what you are using.

### Main features:

  - Turns the LLM into a *direct* work partner, not a polite assistant.
  - Cuts yes-man behavior and forces real pushback.
  - Makes the model *defend* good reasoning instead of folding.
  - Forces uncertainty to be stated clearly.
  - Raises the default bar for code, writing and analysis.
  - Makes the model ask only the questions that matter.
  - Adds *self-review* before non-trivial answers.
  - Matches response depth to task complexity.
 
  *note: even with Skill, model can go against it. Clear prompt is still a part of a good result.*

  ### How to install?
   1. Copy `SKILL.md` into your agent's skills folder.
   ```
skills/
|-- versatile-performance  <- make this folder
|   |-- SKILL.md           <- copy skill here
|-- some-other-skill
|   |-- SKILL.md
╷
╻
   ```
   2. Or just run `npx skills add FedorShind/versatile-performance`. Then check if install was successful by asking the LLM.

---

**[Click here to see whole Skill (85 lines with frontmatter)](https://github.com/FedorShind/versatile-performance/blob/main/SKILL.md)**

---

## Contributing
Always welcome! -- feel free to make a PR with your own version of a skill!

## License
[MIT](https://github.com/FedorShind/versatile-performance/blob/main/LICENSE)

---

If you like this Skill, you might also enjoy [clear-writing](https://github.com/FedorShind/clear-writing) -- a Skill that fixes sloppy AI writing.
