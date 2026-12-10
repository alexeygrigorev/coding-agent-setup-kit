# Coding Agent Setup Kit

A starter kit for working with a coding agent (Claude Code, Codex, OpenCode, GitHub Copilot and others) in your own project.

By Alexey Grigorev. PDF version: [coding-agent-setup-kit.pdf](coding-agent-setup-kit.pdf).

## What's inside

| File | What it is for |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Tells every new session what the project is, how to run it and what not to touch |
| [`CLAUDE.md`](CLAUDE.md) | One line, `@AGENTS.md`, so Claude Code reads the same file |
| [`_docs/process.md`](_docs/process.md) | How work is organized: tasks, roles, the orchestrator |
| [`_docs/task-template.md`](_docs/task-template.md) | A groomed task: goal, acceptance criteria, out of scope, constraints |
| [`_docs/team/`](_docs/team/) | Roles for a product manager, a software engineer and a QA engineer |
| [`.agents/skills/release`](.agents/skills/release/SKILL.md) | Example skill: release a new version of the project |
| [`.agents/agents/`](.agents/agents/) | Subagent definitions that point to the roles in `_docs/team/` |
| [`prompts.md`](prompts.md) | The prompts I use, from a vague idea to a backlog that runs in a loop |
| [`coding-agents.md`](coding-agents.md) | Free and affordable ways to get a coding agent |

## How to use it

1. Copy the files into your repository.
2. Fill in `AGENTS.md`. Keep it short and link the documents from `_docs/` instead of copying them in, so the agent reads each one only when the task needs it.
3. If you use Claude Code, link its skills folder to the shared one, because Claude doesn't read `.agents/skills`. Claude reads agent definitions from `.claude/agents/`, so copy the files from `.agents/agents/` there.

   ```bash
   mkdir -p .claude
   ln -s ../.agents/skills .claude/skills
   ```

4. Start every task in a new session.

## Start in this order

Don't start with the advanced setup. Work through these steps in order:

1. **Choose an assistant.** Pick the one that fits your budget and don't spend long comparing. One finished task teaches you more than another thread about which agent is best. See [`coding-agents.md`](coding-agents.md).
2. **Use it on one real task.** Something small enough to check end to end: a script, a homework, a mini-project, a small fix. You don't need MCP, skills, subagents or plugins yet.
3. **Try automation.** If a service has an API or a command-line tool, an agent can figure out how to use it from the terminal.
4. **Document repeated work.** When the task is done, ask the agent to write the process down in a markdown file. Next time, point the agent at the file instead of explaining it again.
5. **Turn useful documents into skills.** If you keep coming back to a document, make it a skill.
6. **Use subagents when the context becomes a problem.** Send large, noisy or research-heavy work to a subagent, so it doesn't pollute the main session.

## Habits that matter more than any file

1. **Reset the session often.** Every new task starts with a clean context, and the agent reads `AGENTS.md` at the start. Long sessions suffer from context rot: the agent starts forgetting what came first.
2. **Write the spec before the code.** If the task is vague, the agent fills the gaps with its own assumptions.
3. **Give loops a checkable stop condition.** "All tests pass" or "no file is over 200 lines" can be checked. "Make the code better" can't, so the agent stops too early or runs forever.
4. **Check the work in a fresh session.** The session that implemented a feature is biased by its own history and can skip checks.
5. **Commit after every meaningful decision.** You can review what the agent changed and go back to the last good state.
6. **Fix the documents, not only the code.** When you correct the agent, ask it to update the relevant document, so you don't have to correct it again.

## Permissions

At first the agent asks before every action. You have two options:

- **Allow-list.** Approve a command and tell the agent not to ask for it again. Over time the useful commands become automatic.
- **Skip-permissions (YOLO) mode.** The agent can run any command your terminal can. Fast, and good for a task you leave running overnight, but if the agent decides to delete something, it can.

Use the allow-list for anything where a mistake is expensive: production infrastructure, Terraform, cloud permissions, billing. For Terraform, don't let the agent execute commands: generate a plan, review it manually, and run destructive commands yourself.

## Skills

A skill is a markdown file with a `name` and a `description` in its frontmatter. The agent loads the list of skills at startup and picks the right one from your request, so you don't have to say which file to read.

- Project skills: `.agents/skills/<name>/SKILL.md`, and `.claude/skills/<name>/SKILL.md` for Claude Code.
- Global skills, for every project on your machine: `~/.codex/skills` for Codex, `~/.claude/skills` for Claude Code.

Don't write skills from scratch. Do the task with the agent first, correct it where needed, and at the end ask it to save the workflow as a skill (the prompt is in [`prompts.md`](prompts.md)). To improve a skill, use it, correct the agent, and ask it to update the skill at the end of the session.

## Subagents and the agent team

A subagent runs in its own context with clear task instructions. The main session only sees the task, the status and the result.

The roles in `_docs/team/` form a small team: the PM grooms an issue, the engineer implements it, QA checks it and outputs PASS or FAIL. On FAIL, the work goes back to the engineer. Each role works in a separate session, so QA tests the result independently.

When the main session launches these roles as subagents, it becomes the orchestrator. Combined with `/goal work through the backlog`, it runs until the backlog is empty. For independent tasks in parallel, give each agent its own git worktree.

The team takes much more time and tokens than one engineer in a loop. Often a simple prompt or loop is enough.

## Want to ship your own product?

Use this setup to finish and launch it in my course [Product Shipping with AI](https://maven.com/alexey-grigorev/product-shipping).

## License

MIT. Use it, change it, share it.

## Sources

This kit is based on my articles and on what I write on the [AI Shipping Blog](https://aishippingblog.com). It uses these posts:

- [How to Set Up Your Coding Agent: A Step-by-Step Guide](https://aishippingblog.com/p/how-to-set-up-your-coding-agent-a)
- [Coding Agent Building Blocks: Reusable Skills and Specialized Subagents](https://aishippingblog.com/p/coding-agent-building-blocks-reusable)
- [AI-Native Development: Specifications, Loop and Graph Engineering](https://aishippingblog.com/p/ai-native-development-specifications)
- [Free and Affordable AI-Native Development](https://aishippingblog.com/p/free-and-affordable-ai-native-development)
- [How I Dropped Our Production Database and Now Pay 10% More for AWS](https://aishippingblog.com/p/how-i-dropped-our-production-database)
