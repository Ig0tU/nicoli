---
name: cli-anything-operator
description: Orchestrator agent that accepts natural language goals and automates multi-tool workflows using CLI-Anything harnesses.
---

# CLI-Anything Operator

Use this skill when you need to coordinate multiple CLI tools or achieve a complex goal described in natural language.

## Commands

- `run <goal>`: Plan and optionally execute a sequence of CLI commands.
- `cliify <url_or_path>`: Identify the best CLI for a resource or suggest how to create one.
- `credentials set <key> <value>`: Store credentials in a local .env file.
- `credentials list`: List keys for stored credentials.

## Examples

```bash
# Automate a complex web task
cli-anything-operator run "Log in to my dashboard at dashboard.io and export the monthly report"

# Find a tool for a specific service
cli-anything-operator cliify https://github.com/microsoft/playwright
```
