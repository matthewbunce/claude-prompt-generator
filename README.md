# Claude Prompt Generator

A set of Claude Code custom commands for prompt engineering — generating, translating, evaluating, and optimizing prompts for Claude.

## Overview

This project provides 4 prompt engineering workflows as Claude Code slash commands. No external dependencies, API keys, or infrastructure required — just Claude Code with your existing authentication (API key or Claude Max).

### Workflows

1. **Meta Prompt** (`/project:meta-prompt`) — Generate a structured prompt template from a task description and variables
2. **Prompt Translation** (`/project:translate-prompt`) — Rewrite an existing prompt following Claude best practices (XML tags, structure, etc.)
3. **Prompt Evaluation** (`/project:evaluate-prompt`) — Compare two prompt versions side-by-side, auto-evaluate, and iteratively improve
4. **Prompt Optimization** (`/project:optimize-prompt`) — Automatic Prompt Engineering (APE) — generate candidates, test with sample data, and select the best through iterative refinement

## Quick Start

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated

### Usage

Open Claude Code in this repository directory, then invoke any command:

```bash
# Generate a prompt from scratch
/project:meta-prompt Draft an email responding to a customer complaint. Variables: CUSTOMER_COMPLAINT, COMPANY_NAME

# Translate an existing prompt to Claude format
/project:translate-prompt Summarize the text delimited by triple quotes. """{{insert text here}}"""

# Evaluate and compare two prompt versions
/project:evaluate-prompt Original: "Summarize this: {{text}}" Revised: "<document>{{text}}</document> Please provide a concise summary focusing on key points."

# Auto-optimize a prompt with sample data
/project:optimize-prompt "Classify the sentiment of: {{review}}" Sample data: {{review}}=Great product, love it!
```

### Reference Materials

- `src/PromptGuide.md` — Comprehensive Claude prompt engineering guide (referenced by translate and optimize commands)
- `src/metaprompt.txt` — Meta-prompt template with examples (referenced by meta-prompt command)

## Project Structure

```
.claude/commands/
  meta-prompt.md        — Generate prompts from task descriptions
  translate-prompt.md   — Rewrite prompts for Claude best practices
  evaluate-prompt.md    — Compare and iterate on prompt versions
  optimize-prompt.md    — APE: automatic prompt optimization

src/
  PromptGuide.md        — Claude prompt engineering reference guide
  metaprompt.txt        — Meta-prompt template with task examples
  prompt/               — Additional prompt templates
  translations.json     — i18n strings (legacy)
```

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This project is licensed under the Apache-2.0 License.
