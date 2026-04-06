# Agent Skills Repository

Welcome to my personal playbook of AI Agent Skills!

This repository contains custom `skills` configurations that extend the capabilities of AI coding assistants for highly specific productivity workflows. By providing these playbooks, the agent can instantly adapt to complex undocumented edge cases without needing to be manually prompted.

## How to Use
To give your agent access to these skills, simply drop this repository onto your machine and symlink or copy the `skills` folder into any project's `.agents/` directory.

```bash
# Example: Symlinking your global skills into a new project
mkdir -p /path/to/my-project/.agents
ln -s /path/to/agent-skills/skills /path/to/my-project/.agents/skills
```

## Available Skills
* **`bulk-form-automation`**: Best practices and robust Javascript injection snippets for completing massive data entry forms without relying on slow UI clicking or hitting visual CAPTCHA blockers.
