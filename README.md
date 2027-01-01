# LLM model retirement check

Fails the build when your code names an AI model that is about to be retired, and marks the line on
the pull request.

`gpt-4o`, `gpt-4o-mini`, `gpt-4.1` and `gpt-4.1-mini` leave OpenAI's API on **January 14, 2027**.
[What changes, and what breaks if you only rename the model](https://agentcost.tech/gpt-4o-shutdown).

```yaml
name: Model retirements
on:
  schedule: [{ cron: "0 9 * * 1" }]
  pull_request:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: agentcost-ai/model-retirement-check@v1
        with:
          path: src
          within: 30
```

| Input | Default | |
|---|---|---|
| `path` | `.` | Folder to scan. Point it at your source if your docs name old models on purpose. |
| `within` | `30` | Report models already retired, or retiring within this many days. |

It covers every announced retirement in [AgentCost's catalog](https://agentcost.tech/docs/models):
OpenAI, Anthropic, Google, AWS Bedrock, Azure, Mistral and others. The scan is one Python file with
no dependencies. It downloads the list of dates and compares it with your files on the runner. Your
code is not sent anywhere, and no key is needed.

Run it on your machine with the same file:

```bash
curl -O https://agentcost.tech/check_retirements.py
python check_retirements.py . --within 30
```

MIT licensed. Made by [AgentCost](https://agentcost.tech), open-source cost tracking for AI agents.
