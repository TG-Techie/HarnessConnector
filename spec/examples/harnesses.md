# Four harnesses against this spec

A spec written from one harness fits one harness. This holds it against four
that differ, and says where each one strains it.

It is worked out on paper, from what each publishes. No connector has been
built to this draft yet. What was read, on 2026-12-17:

| Harness | Read |
|---|---|
| **Codex** | the types its `app-server` generates, 0.174.0 |
| **Claude Code** | the type declarations of the Claude Agent SDK, 0.3.351 |
| **Pi** | the documentation of its RPC mode |
| **An ACP agent** | the Agent Client Protocol, version 1: prompt turns, config options, modes, tool calls, elicitation, subagents |

The last is not one harness but any that speaks that protocol. One connector
could wrap all of them.

## What each has

| | Codex | Claude Code | Pi | ACP agent |
|---|---|---|---|---|
| **How it is driven** | JSON-RPC | JSON over stdin and stdout, or its terminal | JSON lines over stdin and stdout | JSON-RPC |
| **Busy or idle** | thread status, with flags for waiting on an approval or on input | session state: `idle`, `running`, `requires_action` | events. `agent_settled` means nothing more will happen by itself | a turn lasts until its request is answered |
| **`next-step`** | `turn/steer` | a message with priority `next` | `steer` | not in what was read |
| **`after-turn`** | held by the connector until the turn ends | a message with priority `later` | `follow_up` | held by the connector |
| **`interrupt`** | `turn/interrupt`, then a new turn | a message with priority `now` | `abort`, then a prompt | `session/cancel`, then a prompt |
| **Approvals** | a request for each command, file change, or permission | a callback for each tool call | none in what was read | `session/request_permission` |
| **Questions and forms** | questions, and forms from MCP servers | dialogs, and forms from MCP servers | requests from extensions | forms and links |
| **`compact`** | yes, without guidance | a slash command | yes, with guidance | reported, not asked for |
| **`clear`** | a new thread | a slash command, which changes the session id | `new_session` | a new session |
| **Subagents** | items in the thread | messages that name the tool call they came from | none in what was read | child sessions, each with its own id |
| **Usage limits** | read and pushed, by window | pushed, by window | none in what was read | none in what was read |

## Where each one strains it

### Codex

- **A mode is two settings.** When to ask, and what the sandbox allows, are
  chosen separately. The connector lists the useful pairs as modes and names
  them itself. The rulings describe a pair better than its name would.
- **An approval can carry a new rule,** such as "allow commands that begin with
  this". It fits `allow`, `always`. What the rule covers is only in the label,
  so a client that answers without a person should choose `once`.
- **It has a word for something else.** A Codex *thread* is a conversation
  here. A *thread* here is a subagent's work.
- **It reads `AGENTS.md` itself,** so the connector does not pass it again.
- **One server can hold many threads.** The connector uses a server of its own
  for its one session.

### Claude Code

- **There are two ways in.** Its JSON interface gives typed states, prompts,
  and queued messages. Its terminal gives a person the interface they know,
  and leaves the connector to read a screen. The spec is the same either way.
  The second has `terminal` to offer, and will give `unrecognized` more often.
- **Its session id changes** on a clear, and when a plan is accepted into a
  fresh context. That is `harnessId` changing, with `conversation.started`.
  The instance's id does not.
- **A usage limit can be waited out.** It may retry by itself when the limit
  resets. That is `halted` by `limit`, `then` `continues`.
- **A mode asked for is not always the mode it gets.** So `PUT /approval-mode`
  answers with what is on.
- **It can answer with another model** after a refusal. `Session.model` changes,
  and the config does not.

### Pi

- **It does not ask for approval.** `approvalModes` is empty, and
  `Session.approvalMode` is null. A client that needs approvals finds that out
  from `describe`, not from something going wrong.
- **It expands text.** `/skill:name` and `/template` are replaced before the
  model sees them. Text is meant to arrive as words, so the connector has to
  stop that, or refuse text that would be expanded.
- **Its queue is a list of texts.** There are no ids in it. To say which of two
  queued messages was taken, the connector matches on the words, and two equal
  texts are told apart only by their order.
- **An interrupt goes on with what is queued,** unless the queue is cleared
  first. That is why `POST /interrupt` asks.
- **Compaction keeps the newest part as it was.** That is `kept` on a
  `summary`.

### An ACP agent

- **Modes have a name and a description, and nothing more.** A connector that
  does not know the agent cannot say what a mode allows. The rulings are then
  `null`, and a client can show the mode but not choose it by what it does.
- **Subagents are sessions there and threads here.** Each can stop and start
  again, and the agent may lose track of one. `ThreadStatus` has both.
- **Why it stopped is thin.** The end of a turn has five reasons, and errors
  have text. Telling a usage limit from an expired login means reading that
  text, and a connector that is not sure says `error`.
- **The agent may ask its client to read files and run commands.** The
  connector is that client, and does it on the machine the instance is on.

## What they have in common, and this draft leaves out

- **A person can run a command through the harness,** so that its output joins
  the conversation. Three of the four have it. The item says `by: 'user'`.
  Asking for one is not in the API yet.
- **Names for sessions.** At least three can give a session a title.
- **Files as context.** Each lets a message refer to a file or a place in one,
  in its own way. `path` covers only a whole file.
