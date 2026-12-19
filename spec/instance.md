# An instance

## Starting one

```sh
cd /work/my-project
hc-codex run --id build-7 --access access.json --session session.json --listen unix:/run/build-7.sock
```

| | |
|---|---|
| working directory | the folder the session works in |
| `--id` | its identity |
| `--access`, `--session` | files holding its two configs |
| `--listen` | where it serves its API: `unix:PATH` or `tcp:HOST:PORT` |

It reads its config, listens, and then starts the harness. It ends when the
session ends, and the session ends when it does. Being idle is not an end.

- Config it cannot use ends it before it listens, with exit code 2 and the
  reason on stderr.
- `POST /end`, SIGTERM, and SIGINT end it. It ends the harness and what the
  harness started, and exits with code 0.
- If the harness dies, or never comes up, it exits with code 1 and the reason
  on stderr.

**Nothing carries over.** The next instance cannot pick up where this one left
off. That may change in a later version.

**Any number can run on one machine,** of one connector or several. An instance
uses no fixed port, path, or name, and does not look for others.

## Its identity

Whoever starts an instance gives it its id, which is unique to it. The
instance keeps it for life, through a clear and through a config change.

The harness has ids of its own for its conversation, and may change them. They
are shown, as `harnessId`, and nothing depends on them. An agent that lives
longer than one instance, or moves between harnesses, has an identity that
belongs to whoever runs it.

```ts
/** `GET /instance`. It does not change while the instance runs. */
type Instance = {
  id: string
  /** The version of this spec that it speaks. */
  spec: string
  connector: { name: string; version: string }
  harness: Harness
  startedAt: Time
  workingDir: string
  /** The optional parts of the API that it has (api.md). */
  options: Options
}

type Harness = {
  /** `codex` */
  name: string
  /** `Codex` */
  label: string
  /** Null if it is not installed. */
  version: string | null
}
```

## Its config

There are two kinds:

- **Access config** is how the harness reaches a model: which provider, as
  which account. It is enough to ask which models there are and how much usage
  is left. Each connector has its own form for it.
- **Session config** is what this one session is to be. Most of it is common to
  all connectors.

If changing a field could change which models there are, it is access config.

```ts
/** The connector's own. `describe` gives its schema. */
type AccessConfig = { [field: string]: Json }

/** Any field may be left out, and then the harness's own default holds. */
type SessionConfig = {
  /** From `Description.models`. */
  model?: string
  /** One of the model's `efforts`. */
  effort?: string
  /** From `Description.approvalModes`. */
  approvalMode?: string
  /** Added to the harness's own system prompt. */
  systemPrompt?: string
  mcpServers?: McpServer[]
  /** Folders besides the working directory that the agent may write to. */
  writableDirs?: string[]
  /** What to do about single tools, by name, before the approval mode is asked. */
  toolRules?: { [tool: string]: 'allow' | 'ask' | 'deny' }
  /** Abilities to turn on or off. */
  features?: { [F in Feature]?: boolean }
  /** What only this harness has. `describe` gives its schema. */
  own?: { [field: string]: Json }
}

type McpServer = { name: string } & (
  | { is: 'stdio'; command: string; args: string[]; env: { [name: string]: string | SecretRef } }
  | { is: 'http'; url: string; headers: { [name: string]: string | SecretRef } }
)

/** Where a secret is. A config never holds the secret itself. */
type SecretRef = { env: string } | { file: string }

/** Abilities that harnesses have in different forms, and that a client may not want. */
type Feature =
  /** Keeping notes for later sessions. Off unless it is asked for. */
  | 'memory'
  | 'subagents'
  /** Shell commands. */
  | 'commands'
  /** Leaving work running after a turn. */
  | 'background'
  /** The harness's own web search and fetch. */
  | 'web'
```

**Nothing in a config is ignored.** A field the harness cannot honour, or a
value it cannot use, is refused, at the start or at a change. A session MUST NOT
start on another model, effort, or mode than its config says.

### Changing it

`PUT /config` takes a whole new config. The harness's process ends and another
starts. The instance carries on, and so does the conversation where the
harness can. It is refused while a turn is under way.

### What else the harness reads

`AGENTS.md` in the working directory is part of the session's system prompt,
followed by `systemPrompt`. Anything else a harness reads by itself, such as
settings for the whole machine, is defined by the implementation, not
guaranteed, and reserved for a later version.

## Asking before there is a session

Two commands print JSON and exit. Neither needs an instance.

- **`hc-x describe`** says what this connector and its harness have. With
  `--access FILE` it also says which models there are, and lists only what that
  account may use.
- **`hc-x usage --access FILE`** says how much of the account's usage is left.

One that cannot answer exits with code 1 and the reason on stderr. Some
harnesses, for one, only learn their usage during a session.

```ts
type Description = {
  spec: string
  connector: { name: string; version: string }
  harness: Harness
  /** The common fields missing from `session` are ones this harness does not have. */
  config: { access: JsonSchema; session: JsonSchema }
  /** Null without `--access`. */
  models: Model[] | null
  approvalModes: ApprovalMode[]
  features: Feature[]
  /** The harness's own tools (content.md). */
  tools: Tool[]
  /** The harness's own kinds of item (content.md). */
  itemKinds: { name: string; description: string }[]
  options: Options
}

type Model = {
  id: string
  label: string
  /** In tokens. */
  contextWindow: number | null
  /** Weakest first. Empty if there is no choice. */
  efforts: string[]
}

type ApprovalMode = {
  /** The harness's own name for it. */
  id: string
  label: string
  /** What it allows, and when it asks. */
  description: string
}

type Usage = {
  at: Time
  /** Empty if the account has no limits. */
  limits: {
    /** `5 hours` */
    label: string
    /** From 0 to 1. */
    used: number
    resetsAt: Time | null
  }[]
}
```

## Who may connect

Whoever reaches the address can read everything and approve anything. Proving
who a client is, and keeping the harness from reaching its own instance, are
both [open](open.md). For now, a unix socket is private to its user, and the
instance never tells its harness the address.
