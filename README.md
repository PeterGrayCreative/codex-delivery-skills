# Codex Delivery Skills

Reusable skills for scoped engineering delivery, subagent orchestration, and taking GitHub pull requests through review and CI to a green state. The same skill directories support Codex and Claude Code.

## Included skills

- `linear-atomic-delivery`: delivers Linear-tracked work as small, reviewable, validated slices.
- `luna-orchestrated-delivery`: coordinates bounded implementation by Luna workers in Codex or Sonnet workers in Claude Code, with primary-agent review and verification.
- `gh-pr-green-loop`: drives an existing pull request through in-scope review feedback and required CI checks.

## Install in Codex

From this checkout, copy the directories into your personal Codex skills directory. In a project, you can also place them under `.agents/skills/`. Invoke a skill with `$skill-name`.

```sh
codex_skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$codex_skills_dir"
cp -R gh-pr-green-loop linear-atomic-delivery luna-orchestrated-delivery "$codex_skills_dir/"
```

See [OpenAI's skill setup guide](https://learn.chatgpt.com/docs/build-skills) for discovery and configuration.

## Install in Claude Code

From this checkout, copy the directories into `~/.claude/skills/` to use them across projects. For a project-only installation, copy the same directories into the target repository's `.claude/skills/`. Copy the entire directory so each skill keeps its references. `agents/openai.yaml` provides Codex-specific metadata. Claude Code loads the instructions from `SKILL.md`.

```sh
mkdir -p "$HOME/.claude/skills"
cp -R gh-pr-green-loop linear-atomic-delivery luna-orchestrated-delivery "$HOME/.claude/skills/"
```

Open Claude Code in the target repository. Confirm the skills appear in `/skills`. Invoke `/gh-pr-green-loop`, `/linear-atomic-delivery`, or `/luna-orchestrated-delivery` with your task. See [Claude Code skill discovery](https://code.claude.com/docs/en/skills#choose-where-skills-load).

- **GitHub.** Install Git and GitHub CLI, then use `gh auth status` to confirm GitHub access before a PR workflow. Run `gh auth login` if you need to authenticate. The PR and Linear skills include CLI fallbacks for the optional Codex GitHub helpers. See [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login).
- **Linear.** If your organization already provides a Linear MCP connection, use it. Otherwise, run the command below in the target repository, open Claude Code, and use `/mcp` to authenticate. You can supply the issue requirements directly when Linear access is unavailable. See [Linear MCP setup](https://linear.app/docs/mcp#claude-code).

  ```sh
  claude mcp add --transport http linear-server https://mcp.linear.app/mcp
  ```

- **Models.** Use `sonnet` for bounded implementation and `opus` for harder design or review. These aliases resolve to Sonnet 5.5 and Opus 5.5 on the Anthropic API. Check `/model` and `/tasks` to see what your provider and session use. Consider `fable` for the hardest long-running work when your plan and provider support it. Start at the selected model's default effort and raise it when verification or edge cases warrant it. See [Claude Code model configuration](https://code.claude.com/docs/en/model-config).

