# AI-assisted development

AI tools are optional contributor aids; contributors remain responsible for understanding, reviewing and validating changes. Keep one canonical repository instruction source and thin harness-specific entry points to prevent conflicting copies. The files described here are planned backlog work, not files already present in the new repository.

Create a root AGENTS.md that directs agents to canonical project guidance. Add a Claude Code CLAUDE.md entry point and GitHub Copilot repository instructions under .github/copilot-instructions.md as appropriate. Document VS Code instruction discovery and supported agent modes. Path-specific instructions should have clear scope and avoid duplicating global rules.

Canonical guidance must describe architecture/package boundaries, component/story discovery, native development, focused validation, test ownership, privacy/security, secret handling, migration safety and definition of done. Prohibit unnecessary test proliferation and baseline regeneration merely to pass checks. Require concrete evidence and stop unsupported assumptions from becoming invented component APIs.

CONTRIBUTING should cover installing/authenticating one's chosen harness, opening the project root, checking loaded instructions, selecting a bounded issue, reviewing the proposed diff, running appropriate checks and preparing a reviewable PR. Do not put credentials into prompts or tracked files. Explain provider costs, permissions and context limits without requiring a particular paid product.

Harness guidance changes; verify current official documentation during implementation:

- [Codex repository guidance](https://developers.openai.com/codex/guides/agents-md/)
- [Claude Code memory/instructions](https://code.claude.com/docs/en/memory)
- [GitHub Copilot repository instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

Verify instruction discovery with a small controlled task for each documented harness. Use a clear handoff: issue, scope, relevant stories/contracts, changed behavior, validation and remaining limitations.
