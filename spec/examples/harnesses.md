# Four harnesses against this spec

A spec written from one harness fits one harness. This holds it against four
that differ. It is worked out on paper, from what each publishes, read on
2026-12-17. No connector has been built to this draft.

| Harness | Read |
|---|---|
| **Codex** | the types its `app-server` generates, 0.174.0 |
| **Claude Code** | the types of the Claude Agent SDK, 0.3.351 |
| **Pi** | the documentation of its RPC mode |
| **An ACP agent** | the Agent Client Protocol, version 1, in part |

| | Codex | Claude Code | Pi | ACP agent |
|---|---|---|---|---|
| **State** | thread status, with flags for waiting on approval or input | `idle`, `running`, `requires_action` | events; `agent_settled` means nothing more will happen by itself | a turn lasts until its request is answered |
| **`next-step`** | `turn/steer` | message priority `next` | `steer` | not in what was read |
| **`after-turn`** | held by the connector | message priority `later` | `follow_up` | held by the connector |
| **Approvals** | a request for each command or change | a callback for each tool call | none in what was read | `session/request_permission` |
| **`compact`** | yes | a slash command | yes, with guidance | reported only |
| **`clear`** | a new thread | a slash command | `new_session` | a new session |
| **Usage** | read and pushed, by window | pushed, by window | none in what was read | none in what was read |

Where each one strains it:

**Codex**

- What other harnesses call a mode is two settings here: when to ask, and what
  the sandbox allows. The connector lists the useful pairs, and names them.
- It marks which permission profiles an account may use. That is why
  `describe --access` lists fewer.
- It reads `AGENTS.md` itself, so the connector must not give it twice.

**Claude Code**

- It can be driven by its JSON interface or through its terminal. The spec is
  the same for both. Through the terminal, the connector has to read a screen,
  and `unrecognized` will happen more.
- Its session id changes on a clear, and when a plan is accepted into a fresh
  context. `harnessId` follows it, and the instance's id does not.
- It can answer with another model after a refusal. `Session.model` changes, and
  the config does not.
- From its session files, not its types: most records are bookkeeping, and make
  no items. One reply is often spread over several records. Most of its thinking
  has no text. A tool's result can hold parts that are neither text nor a file,
  and those are `unrecognized`.

**Pi**

- It asks for no approval, so `approvalModes` is empty and no prompt of that
  kind is ever raised. A client that needs approvals sees that in `describe`.
- It replaces `/skill:name` and `/template` in a message before the model sees
  it. The connector has to prevent that, or refuse the message.
- Its queue holds texts without ids. The connector tells which one was taken by
  the words, and two that are equal by their order.

**An ACP agent**

- A subagent is a session of its own there, and can start again after it stops.
- Why a turn failed is only text. A connector that cannot tell a usage limit
  from an expired login in it says `error`, with the text.
