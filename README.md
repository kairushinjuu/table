# Which GitHub Copilot model should I use?

A quick guide for VS Code • 17 December 2026

**Find your task and start with the suggested effort.** If your model has no effort setting, leave it on default. Use only models and information approved for your work.

| I want to… | Start with | Effort | Relative rate |
|---|---|---|---|
| Write an email, translate text or summarise a short document | Claude Haiku 5.5 | Low | $ |
| Create an Excel formula, explain an error or make a small fix | GPT-6 Luna | Low | $ |
| Combine several documents into one clear brief | Gemini 4 Hydrogen | Medium | $$ |
| Write a VBA macro, PowerShell script or SQL query | Gemini 4 Hydrogen | Medium | $$ |
| Run tests or work through routine terminal tasks | GPT-6.1 Terra | Medium | $$ |
| Change several related files or implement a complex feature | Claude Sonnet 5.5 | Medium | $$$ |
| Plan a system change or investigate a recurring bug | GPT-6.2 Sol | Medium | $$$ |
| Compare documents, audit code or check for missing requirements | Gemini 4 Neon | Medium | $$$ |
| Review how code protects sensitive information | Gemini 4 Carbon | High | $$$$ |
| Investigate a difficult problem after a focused retry failed | Claude Opus 5.5 | High | $$$$ |

**For example**, use Hydrogen to combine meeting notes into a list of actions. If you need an independent check, ask Neon to compare the list with the notes and flag missing owners, deadlines or decisions. Skip the second pass when you can verify the result yourself.

## How to avoid wasting credits

- **Low** works well for a clear, short request. Give an example of the output you want.
- **Medium** is a good start when the task involves several decisions or files.
- **High** is for difficult investigations. First check that Copilot has the relevant files, error message and expected result.
- If a tool cannot access a file or service, fix that problem before paying for another attempt.
- Start a fresh chat when switching topics. Ask for only the changes or findings you need.

## If the first answer falls short

| What went wrong? | Try next |
|---|---|
| The summary missed connections between documents | Ask Hydrogen to group related points and list disagreements. |
| A script fails a specific test | Give Sonnet 5.5 the failing example and expected output. |
| The cause of a bug is still unclear | Ask GPT-6.2 Sol on High to test competing explanations. |
| A review missed a requirement | Ask Neon to match every requirement to evidence and flag gaps. |
| A sensitive change needs approval | Have a qualified person review it before release. |

## About the recommendations

These are practical starting points, not benchmark rankings. Model availability varies by plan, organisation and editor version. The dollar signs compare standard token rates among the listed models. More signs mean a higher rate. Total credits depend on how much Copilot reads, reasons, writes and retries. Rates can change.

### GitHub sources

[Model strengths](https://github.com/github/docs/blob/main/data/tables/copilot/model-comparison.yml) · [Pricing](https://github.com/github/docs/blob/main/data/tables/copilot/models-and-pricing.yml) · [Plans](https://github.com/github/docs/blob/main/data/tables/copilot/model-supported-plans.yml) · [VS Code support](https://github.com/github/docs/blob/main/data/tables/copilot/model-supported-clients.yml) · [Choosing a model](https://github.com/microsoft/vscode-docs/blob/main/docs/agents/guides/choose-a-model.md)
