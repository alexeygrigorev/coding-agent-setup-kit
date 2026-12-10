# Prompts

The prompts I use, in the order I use them. Start a new session for each step.

## 1. Scope the idea

In a chat assistant, before any code. Save the result to `_docs/plan.md`.

```text
I want to build <your idea>.

Help me set the scope for this project precisely. I want to brainstorm with you
and understand how the tool should work. Give me options.

Ask me one question at a time and keep your output short.
```

When you're done:

```text
Save everything to a markdown file that I can download.
```

## 2. Choose the stack

```text
Read _docs/plan.md. Propose multiple options for the tech stack and
explain each option.

Don't write code yet.
```

## 3. Create the backlog

```text
Create a backlog with tasks in _docs/tasks.md.

Each task should be small enough to finish in one session, and
independent enough that I could hand it to someone who has not read
the others.

Use this template for each task:

## <number>. <title>
Goal: <one line>
Description: <two or three sentences on what the task involves>

The first task should be setting up an empty project with a passing test.

Don't write code yet.
```

Review the tasks, merge the ones that are too small, split the ones that don't fit into one session. Then move them to GitHub issues:

```text
Create a public GitHub repo for this project.
Move each task from _docs/tasks.md into a GitHub issue.
```

## 4. Groom, implement, test

One issue, one role, one fresh session each:

```text
Groom issue #4
```

```text
Implement issue #4
```

```text
Test issue #4
```

On FAIL, start a new engineer session with the QA comment as input. Repeat until QA says PASS.

## 5. Run the backlog in a loop

In Claude Code and Codex:

```text
/goal work through the backlog
```

The condition must be something the agent can check. Good conditions: "all issues are groomed", "all tests pass", "no file is over 200 lines". Bad: "make the code better". If your agent has no `/goal`, you can build the same loop with stop hooks.

## 6. Launch a subagent

```text
Launch a subagent to implement #101. Follow the process.
```

```text
Launch software engineer for #101
```

The second one uses the definition in `.agents/agents/`. Some agents, like Claude Code, need a restart to see a new definition.

## 7. Update the documents after corrections

```text
Based on the corrections I made, find the relevant documents and update them.
Commit the current work before changing the documents.
```

## 8. Save the session as a skill

At the end of a session where you did the task together with the agent:

```text
Save this as a skill. Cover the workflow we followed and keep all the corrections I made in mind, so the next agent can do the task correctly from the start.

This skill is specific to this project, so don't create a global skill.
```

Keep the last line: without it, Codex creates a global skill.
