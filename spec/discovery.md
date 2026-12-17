# What can be known before there is a session

Three commands answer questions without a session. Each runs, prints one JSON
document on stdout, and exits. None of them needs, starts, or looks for an
instance.

| Command | Needs | Answers with |
|---|---|---|
| `hc-x describe` | nothing | `Description`: what this program is and can do |
| `hc-x catalog --access FILE` | an access config | `Catalog`: what this account may use |
| `hc-x usage --access FILE` | an access config | `Usage`: how much of it is left, now |

The exit code is 0 with an answer. It is 2 for an access config the connector
cannot use, and 1 if it could not find out. With either, stdout holds a
`Failure` ([api.md](api.md#errors)).

- `describe` MUST NOT need a network or a login.
- `catalog` and `usage` may ask the provider, and may start the harness to ask
  it. They MUST NOT run the model, or leave a session behind.
- A connector that cannot tell usage without a session says so with
  `usageCommand: false`, and the command fails.

## Describe

```ts
/** What is so of this program, whoever runs it, on this machine. */
type Description = {
  /** The version of this spec it speaks. */
  spec: string
  connector: { name: string; version: string }
  /** The version depends on what is installed, which is why this is asked and not shipped in a file. */
  harness: Harness
  /** Whether `hc-x usage` can answer. Every connector answers the other commands. */
  usageCommand: boolean
  config: {
    access: JsonSchema
    /** The common fields this harness can honour, and its own under `own`. */
    session: JsonSchema
  }
  /** Everything it can do. An instance may be able to do less, and never more. */
  capabilities: Capabilities
  features: { [F in Feature]?: FeatureDefault }
  /** Every mode the harness has. Empty if it never asks for approval. */
  approvalModes: ApprovalMode[]
  /** The tools the harness brings itself. What a session has is in `GET /tools`. */
  tools: Tool[]
  /** The harness's own kinds of item, which arrive as `other` (content.md). */
  itemKinds: { name: string; label: string; description: string }[]
}
```

### Approval modes

Harnesses name their modes differently, and the same name can mean different
things. So a mode is described by what it lets the agent do, and a client
picks one by that.

```ts
type ApprovalMode = {
  /** The harness's own name for it, or the connector's if it has none. */
  id: string
  label: string
  description: string
  /** Changing files in the working directory and `writableDirs`. */
  edits: Ruling | null
  /** Running commands that stay within those folders. */
  commands: Ruling | null
  /** Anything that reaches further: other files, the network, the machine. */
  beyond: Ruling | null
}

/**
 * - `allowed`: it happens, and nobody is asked.
 * - `asks`: a prompt is raised (prompts.md).
 * - `judged`: the harness has a model decide, and may still raise a prompt.
 * - `denied`: it does not happen, and nobody is asked.
 *
 * Null means the connector cannot tell. It MUST NOT guess one from the mode's name.
 *
 * Where a mode treats some cases differently, this is the ruling for a case
 * that nothing else has settled, and `description` says what the others are.
 */
type Ruling = 'allowed' | 'asks' | 'judged' | 'denied'
```

A client that wants an agent nobody has to watch looks for a mode with no
`asks` in it. One that wants to see every change looks for `edits: 'asks'`.

## Catalog

```ts
/** What one account may use, as of `at`. */
type Catalog = {
  at: Time
  account: Account
  models: Model[]
  /** What a session with no `model` runs. Null if the harness decides by itself. */
  defaultModel: string | null
  /** For each mode in `Description.approvalModes`, whether this account may use it. */
  approvalModes: ModeStanding[]
  /** What a session with no `approvalMode` runs in. Null if the harness has none. */
  defaultApprovalMode: string | null
}

type Account = {
  /** As the access config names it. */
  provider: string
  /**
   * The same for the same account, on every machine and in every instance, so
   * that a client can tell which of them share one limit. It says nothing
   * else. Null if the connector cannot tell.
   */
  id: string | null
  /** For a person to read. It may be an email address, so treat it as private. */
  label: string | null
}

type Model = {
  /** What `SessionConfig.model` takes. */
  id: string
  label: string
  /** What it is for, in the provider's words. */
  description: string | null
  /** In tokens. Null if the provider does not say. */
  contextWindow: number | null
  /** Weakest first. Empty if the model has none to choose from. */
  efforts: { id: string; label: string }[]
  /** What a session with no `effort` runs at. Null if there are none, or the harness does not say. */
  defaultEffort: string | null
  /** Kinds of input it takes besides text, as MIME patterns: `image/*`. */
  accepts: string[]
  /** The approval modes it can run in. Absent: all that the account may use. */
  approvalModes?: string[]
}

type ModeStanding = { id: string } & (
  | { is: 'usable' }
  /** Such as an organization's policy. */
  | { is: 'not-usable'; why: string }
)
```

A catalog goes out of date. A session config that was right against an older
one may be refused, and the refusal says which value was the problem.

## Usage

Usage needs the same access config as the catalog, but it is live: it moves
while sessions run, and every session on the account moves it.

```ts
/** How much of an account is used, as of `at`. */
type Usage = {
  at: Time
  account: Account
  /** Empty if the account has no limits, as when it pays for each request. */
  limits: Limit[]
}

type Limit = {
  /** The same from one reading to the next. */
  id: string
  /** For a person to read: `5 hours`, `This week`. */
  label: string
  /** The share that is used, from 0 to 1. */
  used: number
  /** The length of the period it covers. Null if it is not a period. */
  periodSeconds: number | null
  /** When `used` next returns to 0. Null if it does not, or cannot be told. */
  resetsAt: Time | null
  /** The models it applies to. Absent: all of them. */
  models?: string[]
}
```

A running instance reports usage too, whenever its harness mentions it
(`usage.changed`, [capabilities.md](capabilities.md#usage)). Both name the
account. Someone running several instances can put the readings together by
`account.id` and keep the latest. No instance does that for them.
