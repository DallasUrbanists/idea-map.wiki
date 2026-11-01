# AI-assisted development

AI tools are optional. You are responsible for understanding, reviewing, and
checking any changes you submit.

## Project instructions

Start with [AGENTS.md](https://github.com/DallasUrbanists/idea-map/blob/main/AGENTS.md).
It links to the contributor guide and the task-oriented agent guide. Follow any
more specific instructions in the directories you change.

The repository also has entry points for particular tools:

- [CLAUDE.md](https://github.com/DallasUrbanists/idea-map/blob/main/CLAUDE.md)
  directs Claude Code to the shared instructions.
- [.github/copilot-instructions.md](https://github.com/DallasUrbanists/idea-map/blob/main/.github/copilot-instructions.md)
  does the same for GitHub Copilot.

Keep these entry points short and link to the shared guidance. Copying rules
between files makes them harder to keep consistent.

## Set up your tool

Use the provider's current instructions to install your tool and sign in:

- [Codex quickstart](https://learn.chatgpt.com/docs/cli): start `codex` from
  the repository folder, or choose that folder as your project.
- [Claude Code quickstart](https://code.claude.com/docs/en/quickstart): use
  the installer for your operating system, check `claude --version`, and start
  `claude` from the repository folder.
- [Copilot IDE quickstart](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide):
  set up a supported editor and account, then open the repository and Copilot Chat.

VS Code is an editor. Your chosen extension or agent supplies the AI features.
Follow that tool's setup instructions, including sign-in and permission settings.
Other tools can use the same project guidance; provide the files manually if needed.

Check costs, usage limits, and permissions before starting. Never include
credentials, private data, or production content in prompts. Use synthetic examples.

## Check which instructions are loaded

A correct-sounding answer does not guarantee that a tool read the project files.
Check its sources or context display as well as its answer.

| Tool | What to check | Official reference |
| --- | --- | --- |
| Codex | It discovers `AGENTS.md` instructions along the directory path. Check that you opened the intended project folder. | [Instruction discovery](https://developers.openai.com/codex/guides/agents-md/) |
| Claude Code | Run `/context` to inspect loaded `CLAUDE.md` files and rules. | [Memory and instructions](https://code.claude.com/docs/en/memory) |
| GitHub Copilot | Inspect the response references for the repository instructions. | [Repository instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) |
| VS Code | Use **Chat: Open Customizations**, check the selected tool's settings, and expand response References. | [Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions) |

Instruction loading varies by tool and mode. A Markdown link does not guarantee
that the linked file was loaded. Inline suggestions may use different context
from chat.

If guidance is missing, attach these files or explicitly ask the tool to read them:

- `AGENTS.md`
- `CONTRIBUTING.md`
- `docs/agent-guidance.md`

Then ask it to name the files it read and summarize the checks and data-protection
rules for a small documentation change. Allow file reading, but don't approve edits,
setup commands, or tests for this first exercise.

If it still misses instructions, check the project folder, tool settings, and
current provider documentation before asking it to make changes.

## Work and hand off for review

Choose a small issue, review the proposed approach and diff, and run the checks
appropriate to the change. The repository's agent guide covers package boundaries,
component reuse, validation, privacy, and safe database work.

In the pull request, describe the issue, changed behavior, checks you actually ran,
and any remaining limitations. Treat generated output as a proposal to review.

## Verification status

The setup and instruction links were checked against official documentation on
2026-10-31. Interfaces change; follow the provider's current instructions if they
differ. Hands-on checks of each tool in a fresh checkout remain tracked in
[#33](https://github.com/DallasUrbanists/idea-map/issues/33); they have not been
completed as part of the onboarding documentation.
