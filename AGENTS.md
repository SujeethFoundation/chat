# Instructions for agents

Read README.md first. This repo follows the [Sujeeth Foundation documentation standard](https://github.com/SujeethFoundation/sujeethfoundation.github.io/blob/main/docs/github.md).

- Change a setting in code, change the README Settings table in the same commit. Names only, never values.
- Change a route, payload or table another part depends on, update the README Seams section and the seam table in the standard.
- Run the tests (`python -m pytest -q`) and `python3 tools/docs_check.py` from a checkout of the website repo before you open a pull request.
- Never commit secrets, connection strings or personal data.
