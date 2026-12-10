# Skills Collection

A personal collection of high-quality agent skills, designed for own use and useful for the public. These skills extend the capabilities of AI coding agents by providing specialized instruction sets for common development tasks.

## Skills Included

- **[Agentic Refactoring](./agentic-refactoring/SKILL.md)**: Refactors, rewrites, simplifies, modernizes, or de-bloats existing code, functions, components, modules, or documentation sections using an agentic coding workflow with review checkpoints.
- **[Jira Comment Writer](./jira-comment-writer/SKILL.md)**: Draft, post, and update Jira Cloud comments with Atlassian CLI and Atlassian Document Format.
- **[Prompt Boost](./prompt-boost/SKILL.md)**: Iteratively refine and organize complex task prompts to ensure AI agents have all necessary context and clear objectives.
- **[Simplify](./simplify/SKILL.md)**: A systematic three-pass review (Reuse, Quality, Efficiency) to clean up code changes, remove redundancy, and optimize performance.

## Installation

These skills can be installed using the [skills CLI](https://github.com/vercel-labs/skills).

### Quick Install (All Skills)

To install all skills in this repository to all detected agents globally:

```bash
npx skills add aydgn/skills --all -g
```

### Install Specific Skills

To install a specific skill (e.g., `simplify`) globally:

```bash
npx skills add aydgn/skills --skill simplify -g
```

For Jira comments, install the skill and use an authenticated [Atlassian CLI](https://developer.atlassian.com/cloud/acli/) session when posting or editing.

```bash
npx skills add aydgn/skills --skill jira-comment-writer -g
```

### Local Development

If you've cloned this repository locally, you can install from the local path:

```bash
npx skills add . --all -g
```

## Supported Agents

These skills are compatible with a wide range of agents, including:

- **Claude Code**
- **Cursor**
- **GitHub Copilot**
- **Gemini CLI**
- **Windsurf**
- ...and [many others](https://github.com/vercel-labs/skills#supported-agents).

## License

MIT
