# Restate

A tiny, manual-only skill for Codex and Claude Code. It asks the agent to explain what it thinks you want and what problem you're trying to solve before it starts working. Use it when you want to catch a misunderstanding before any changes are made.

## Install

From the root of this repository, run the block for your client. It installs the skill in your personal skills directory and will not replace an existing `restate`.

**Codex**

```sh
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/restate && cp -R restate ~/.agents/skills/restate
```

**Claude Code**

```sh
mkdir -p ~/.claude/skills
if mkdir ~/.claude/skills/restate; then
  awk 'NR == 2 { print "disable-model-invocation: true" } { print }' \
    restate/SKILL.md > ~/.claude/skills/restate/SKILL.md
fi
```

This installs the skill for your local projects on that machine. If it doesn't appear in the picker, restart the client.

## Use

- **Codex:** type `$restate`, select the skill, and describe the task in the same message. To clarify an existing request, write `$restate Restate my previous request.`
- **Claude Code:** type `/restate` to restate the request already in the chat, or add a new request after it: `/restate Combine the two reports into one weekly summary.`

The skill does not start the task. Once the restatement is right, tell the agent to proceed. Neither client invokes the skill automatically.

The prompt lives in one [SKILL.md](restate/SKILL.md). The Claude Code install adds its manual-only flag to the file header; Codex uses [agents/openai.yaml](restate/agents/openai.yaml).

[Codex skill docs](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skill docs](https://code.claude.com/docs/en/skills)
