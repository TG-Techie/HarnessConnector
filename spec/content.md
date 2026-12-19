# The conversation

A conversation is a list of items, in order. It says what it is written in, so
that it can be kept and read without its instance.

```ts
/** `GET /conversation` */
type Conversation = {
  /** The version of this spec that it is written in. */
  spec: string
  connector: { name: string; version: string }
  harness: Harness
  /** As in `Session`. */
  id: string
  items: Item[]
  /** With `?records=true`: all that the harness itself recorded over the same stretch, in its order. */
  records?: HarnessRecord[]
}

/** From a harness that keeps no record, a message that it sent the connector. */
type HarnessRecord = {
  id: string
  /** Whole, as the harness wrote it. A string if it is not JSON. */
  raw: Json
}

type Item = {
  id: string
  at: Time
  /** With `?records=true`: the ids of the records it came from. */
  records?: string[]
  /** Null if it came between turns. */
  turn: string | null
  /** The subagent whose work it is. Null: the session's own agent. */
  subagent: string | null
} & (
  | {
      is: 'message'
      from: { is: 'agent' } | From
      parts: (Part | Unrecognized)[]
      /** Its id, if it came through `POST /messages`. */
      message: string | null
    }
  /** Reasoning. Null if the harness does not show what it was. */
  | { is: 'thinking'; text: string | null }
  /** A call and its result are one item, which changes as it goes. */
  | { is: 'tool'; tool: string; input: Json; act: Act; result: ToolResult }
  /** The agent's list of what it means to do. */
  | { is: 'plan'; steps: { text: string; is: 'to-do' | 'doing' | 'done' }[] }
  /** Compaction: the model now has this in place of what came before. */
  | { is: 'summary'; text: string | null }
  /** The conversation was taken back to just after the item `to`, or to its start. The model no longer has what came between. */
  | { is: 'rewind'; to: string | null }
  /** The harness telling whoever is watching something. */
  | { is: 'notice'; text: string }
  /** One of the harness's own kinds, from `Description.itemKinds`. */
  | { is: 'own'; kind: string; data: Json }
  | Unrecognized
)

type Part =
  /** Markdown. */
  | { is: 'text'; text: string }
  | { is: 'file'; file: File }

/** The connector could not place it. */
type Unrecognized = { is: 'unrecognized'; raw: Json }

type File = {
  name: string
  /** MIME type. */
  type: string
  /** Where it is on the instance's machine, or its bytes in base64. */
  at: { path: string } | { data: string }
}
```

A client may be on another machine. `GET /file?path=PATH` gives the bytes of a
file that the conversation names, and of no other.

**Who said it matters.** Harnesses record much as the "user" that no person
said: another agent's words, a timer, a hook. A connector that cannot tell who
it was says `system`, and never `user`.

## Nothing is lost

No common form holds everything that harnesses record. So a conversation can be
had both ways at once: `?records=true` adds the harness's own records beside the
items. One record can make several items, and several can make one.

- A record in which nothing was said or done makes no item. There can be more of
  those than of the others. They are still in `records`.
- What the connector does not know becomes `unrecognized`, even if it knows the
  rest of the same record. It never leaves something out, or takes it for
  bookkeeping, because it does not know it.

With the records, a later version of a connector can place what an earlier one
could not, in a conversation that is long over.

## Tools

Every harness has its own tools. Each is listed under its own name, with what
its calls amount to in terms that are the same everywhere. A client can show a
call, or decide on one, without knowing the harness.

```ts
/** `GET /tools`: what this session has. */
type Tool = {
  name: string
  from: { is: 'harness' } | { is: 'mcp'; server: string }
  description: string | null
  act: Act['is']
}

/** What a call does. */
type Act =
  | { is: 'command'; command: string }
  | { is: 'read'; paths: string[] }
  /** `diff` is a unified diff. */
  | { is: 'edit'; files: { path: string; diff: string | null }[] }
  | { is: 'search'; query: string }
  | { is: 'web'; query: string }
  | { is: 'subagent'; task: string }
  /** To another agent. */
  | { is: 'message'; to: string; text: string }
  /** Giving files to whoever is watching. */
  | { is: 'deliver'; files: File[] }
  | { is: 'other' }

type ToolResult =
  | { is: 'waiting'; prompt: string }
  | { is: 'running' }
  | { is: 'done' | 'failed' | 'interrupted'; output: (Part | Unrecognized)[] }
  /** It never ran. */
  | { is: 'denied' }
```

## Subagents

A subagent lives inside the session and ends with it. It is not an instance.
Where its work can be seen, its items are in the conversation under its id, and
`GET /subagents` lists them. Where it can't, there is only the call that
started it.

```ts
type Subagent = {
  id: string
  task: string
  startedAt: Time
  is: 'running' | 'done' | 'failed' | 'stopped'
}
```
