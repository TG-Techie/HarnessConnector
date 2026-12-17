# Config

An instance is given all of its config when it starts. There are two kinds,
and they answer different questions:

| | Access config | Session config |
|---|---|---|
| Says | how the harness reaches a model: which provider, as which account | what this one session is to be |
| Needed for | the catalog, usage, and a session | a session |
| Shape | each connector's own | mostly common to all connectors |

**The test for a field:** if changing it could change the catalog, it is
access config. If it changes only what this session does, it is session
config.

The model is the instructive case. The field means the same thing on every
connector, so it is common. Its legal values depend on the account, so they
come from the catalog. The choice is made for one session, so it is session
config.

A separate question is asked of every field in either kind: does it mean the
same thing on every harness? If so it is **common**, and this document defines
it. If not it is the **harness's own**, and the connector's schema defines it.

## Rules for both

1. **Nothing is dropped.** A connector MUST refuse a config with a field it
   does not know, a field its harness cannot honour, or a value it cannot use.
   A config quietly ignored gives a session that differs from the one asked
   for, and nobody finds out until it matters.
   The same holds for what only the provider can judge. A session MUST NOT
   start on another model, effort, or mode than its config asked for. If the
   harness comes up on another, the start has failed.
2. **The schema says what is accepted.** `describe` gives a JSON Schema for
   each kind ([discovery.md](discovery.md)). A common field missing from the
   schema is one this harness does not have.
3. **A secret is named, never written.** Config is copied into logs and shown
   in answers, so it holds where a secret is, and not the secret.

```ts
/** Where to find a secret. Read by the instance when it needs it. */
type SecretRef =
  /** A variable in the instance's environment. */
  | { env: string }
  /** A file's whole content, less one trailing newline. */
  | { file: string }
```

The harness gets the environment its instance was started with. A connector
SHOULD leave out the variables that `SecretRef`s name, unless its harness can
only be given the secret that way.

## Access config

```ts
/** Its shape is the connector's own, given by `Description.config.access`. */
type AccessConfig = { [field: string]: Json }
```

Nothing in it is common yet. A connector that can use a login its harness has
already saved on the machine has a field that says to, so that using one is a
choice somebody made.

## Session config

```ts
/** Every field may be left out. What that means is said on each. */
type SessionConfig = {
  /** An id from the catalog. Absent: the catalog's default. */
  model?: string

  /** One of the model's efforts. Absent: the model's default. */
  effort?: string

  /** An id from `Description.approvalModes` that the catalog allows. Absent: the catalog's default. */
  approvalMode?: string

  /**
   * Added to the harness's own system prompt, after the working directory's
   * `AGENTS.md`. It does not replace what the harness itself says.
   * Absent: nothing is added.
   */
  systemPrompt?: string

  /**
   * MCP servers for this session. Absent: none. Servers the harness finds
   * elsewhere are covered by "What the harness reads by itself" in instance.md.
   */
  mcpServers?: McpServer[]

  /**
   * Folders outside the working directory that the agent may write to, as
   * absolute paths. Each must exist. Absent: none.
   */
  writableDirs?: string[]

  /**
   * What to do about single tools, by the name in `Tool.name`. This comes
   * before the approval mode. Absent, or for a tool not named: the approval
   * mode decides.
   */
  toolRules?: { [tool: string]: 'allow' | 'ask' | 'deny' }

  /** Parts of the harness to turn on or off. Absent: each feature's default. */
  features?: { [F in Feature]?: boolean }

  /** Fields only this harness has, under the connector's schema. */
  own?: { [field: string]: Json }
}

type McpServer = { name: string } & (
  | {
      is: 'stdio'
      command: string
      args: string[]
      env: { [name: string]: string | SecretRef }
    }
  | {
      is: 'http'
      url: string
      headers: { [name: string]: string | SecretRef }
    }
)
```

### Features

Harnesses come with abilities that differ, and that a client may want gone
rather than handled. These have one meaning everywhere:

```ts
type Feature =
  /**
   * Keeping notes from one session for later ones. Off by default on every
   * connector: an instance starts from its config, and memory is a second,
   * unseen input to it.
   */
  | 'memory'
  /** Starting agents of its own. */
  | 'subagents'
  /** Running shell commands. */
  | 'commands'
  /** Leaving a command or subagent running after the turn that started it. */
  | 'background'
  /** Setting itself a time to wake up. */
  | 'schedules'
  /** Searching or fetching from the web, by the harness's own tools. */
  | 'web'

/**
 * How a harness has a feature. A feature it does not have is not listed.
 *
 * - `on`, `off`: the default, which the session config can change.
 * - `always-on`: it cannot be turned off, and a config that tries is refused.
 */
type FeatureDefault = 'on' | 'off' | 'always-on'
```

A harness whose memory cannot be turned off lists it as `always-on`. That is
the one case where memory is not off by default, and a client can see it.

## Changing config while running

`PUT /config` replaces the config, whole. There is no partial change: what is
sent is what the session then has.

```ts
/** `GET /config`, and the body of `PUT /config`. */
type Config = { access: AccessConfig; session: SessionConfig }

/** The whole body of `PUT /config`. */
type ConfigChange = Config & {
  /**
   * What to do if a turn is under way.
   * - `if-free`: refuse with `wrong-state`, and change nothing.
   * - `interrupt`: stop the turn, then change.
   */
  when: 'if-free' | 'interrupt'
}
```

1. The instance checks the new config as it would at a start. One it cannot
   use is refused, and the session carries on untouched.
2. It ends the harness's process, and starts another with the new config. The
   state is `reconfiguring` meanwhile. The instance, its id, its address, and
   its event stream carry on.
3. `capabilities.configChange` says in advance what becomes of the
   conversation. With `continues`, the new process takes it up. With
   `starts-over`, the session has a new, empty one, as after a clear. A change
   of access config may start over either way, since another provider may not
   be able to read the conversation. `conversation.started` says when it did.
4. If the new process does not come up, the session has failed, and the
   instance ends.

The answer comes once the new process can take a message. Messages still
queued are kept, and are taken by the new process.
