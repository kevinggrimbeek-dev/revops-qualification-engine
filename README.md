# RevOps Qualification Engine

An interactive account qualification demo built on the scoring rules in [RevOps Python](https://github.com/kevinggrimbeek-dev/revops-python).

**[Try the live demo](https://kevin-grimbeek-projects.ornatekiwi.chatgpt.site/qualification.html)**

## Run locally
Clone or download the repository and open `index.html` in any modern web browser. No dependencies, API keys or server are required. You can also open the folder in VS Code to inspect the source.

Enter a fictional company, industry, employee count, renewal window and contract status. The score and its reasons update immediately. Add accounts to the ranked queue, remove entries, reset the sample queue or export CSV.

## Scoring
- 100 or more employees: +2
- Target industry (retail, manufacturing or healthcare): +1
- Renewal within 30 days: +2; within 60 days: +1
- Expired contract: −2

High priority starts at 5; medium starts at 3. The demo uses fictional data and processes all inputs in the browser. Changes aren't persisted on reload. This is an illustrative rules-based tool, not a calibrated conversion prediction.

[Portfolio](https://kevin-grimbeek-projects.ornatekiwi.chatgpt.site/)
