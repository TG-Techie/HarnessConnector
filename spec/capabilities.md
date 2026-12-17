# What is optional

Everything in the other documents is required unless it names a capability. A
capability is something many harnesses have and some do not. Where it is
present it means exactly what is written here, so a client that has checked
for it can rely on it without knowing the harness.

These are things a client can do with an instance. What the agent itself can
do, such as run commands, is under [features](config.md#features).

`describe` lists what the program can do at most. `GET /instance` lists what
this instance can do. A request for something that is not there is refused with
`not-supported`, and nothing happens.

```ts
type Capabilities = {
  /** What `when` may be on a message. Always includes `if-free`. */
  delivery: Timing[]

  /** What becomes of the conversation when the config changes (config.md). */
  configChange: 'continues' | 'starts-over'

  /** Files can be sent with a message. `types` are MIME patterns. The model has a say too: `Model.accepts`. */
  attachments?: { types: string[] }

  /** A queued message can be taken back. */
  withdraw?: true

  /** The conversation can be compacted. `guidance`: the request may say what to keep. */
  compact?: { guidance: boolean }

  /** The session can go on in a new, empty conversation. */
  clear?: true

  /** The approval mode can be changed without a config change. */
  approvalMode?: true

  /** Text arrives as it is written, as `item.appended`. */
  streaming?: true

  /** What subagents do can be seen. `stop`: one can be stopped. */
  threads?: { stop: boolean }

  /** Background work can be stopped, one piece at a time. */
  stopBackground?: true

  /** How full the model's context is can be read. */
  context?: true

  /** The account's usage is reported while the session runs. */
  usage?: true

  /** The harness's own terminal can be seen. `input`: and typed into. */
  terminal?: { input: boolean }

  /** Things only this harness can do. */
  own?: OwnAct[]
}
```

A connector whose harness could do one of these, and that does not implement
it, leaves it out. A missing capability says nothing about the harness.

## Compact

`POST /compact` with `{"guidance": "..."}` or `{}`. The harness replaces the
conversation so far with a summary, for the model. `guidance` says what to
keep. Given to a harness that cannot be told, it is refused as `bad-input`.

It answers with the `State` once compaction has begun. The state is `working`
on `compaction`. When it ends there is a `summary` item. The conversation is
the same one, and its earlier items can still be read.

If the session is not free, it is refused with `wrong-state`. A harness may
also compact by itself, even within a turn. That looks the same, with
`because: 'full'`.

## Clear

`POST /clear` with `{}`. It answers with the `Session` once there is a new,
empty conversation, on the same config. `conversation.started` says so to
everyone else. The instance and its id are the same, and the conversation
before it can still be read.

If the session is not free, it is refused with `wrong-state`. Messages that
are queued are `dropped`.

## Approval mode

`PUT /approval-mode` with `{"mode": "..."}`, an id the catalog allows. It
answers with the `Session` once the harness says which mode is on. Read it
there: a harness may settle on another mode than the one it was asked for. The
mode decides every tool call from then on, and a prompt that is standing
stays. `GET /config` shows the mode that was asked for, as if the session had
been started with it.

The harness may also change its mode by itself, or somebody may at its
terminal. That is a `session.changed` event.

## Context

```ts
/** `GET /context`. In tokens. */
type Context = {
  used: number
  /** The most the model can take. */
  window: number
  /** Where the harness will compact by itself. Null if it will not, or does not say. */
  compactsAt: number | null
}
```

## Usage

`GET /usage` answers with the `Usage` of [discovery.md](discovery.md#usage), as
this instance last saw it. It is only as new as `at` says: a harness usually
learns its usage from the answers to its own requests. `hc-x usage` asks
afresh.

## Terminal

Some harnesses are programs drawn in a terminal, and some people want to see
that, or take it over. This gives them the harness itself, underneath
everything else in this spec.

```ts
/** `GET /terminal`: the screen as it is now. */
type Terminal = {
  columns: number
  rows: number
  /** One string for each row, without styling. */
  lines: string[]
  /** The same, with its styling, as ANSI escape sequences. */
  styled: string[]
  cursor: { column: number; row: number } | null
}
```

`GET /terminal/stream` is a WebSocket.

- The instance sends binary frames, which are the terminal's output. The first
  one draws the whole screen, so a client needs nothing else to begin.
- With `input`, the client may send binary frames, which are typed as they
  are, and text frames holding `{"columns": 120, "rows": 40}`, which change its
  size. Without `input`, either one closes the connection.

What happens there is the session's, like anything else. A message somebody
types arrives as an item, and a dialog they answer is `answered-elsewhere`.

Two hands on one keyboard need a rule. While the instance is typing something
of its own, a client's input waits. While a person has unsent text in the
harness's input, the instance does not type over it: a write that would is
refused with `wrong-state`.

## The harness's own

```ts
/** Something only this harness can do. Done with `POST /own/<name>`. */
type OwnAct = {
  name: string
  label: string
  /** What it does, for a person deciding whether to use it. */
  description: string
  input: JsonSchema
  /** What it answers with. */
  output: JsonSchema
}
```

This is also where a harness's slash commands and skills belong, for a
connector that offers them.

Listing them is how something becomes common. When a second harness has the
same thing, with the same meaning, it can be given a name in this document.
