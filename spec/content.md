# The conversation

A conversation is a list of items, in order.

```ts
type Item = {
  id: string
  at: Time
  /** Null if it came between turns. */
  turn: string | null
  /** The subagent whose work it is. Null: the session's own agent. */
  subagent: string | null
} & (
  | {
      is: 'message'
      from: { is: 'agent' } | From
      parts: Part[]
      /** Its id, if it came through `POST /messages`. */
      message: string | null
    }
  /** Reasoning, where the harness shows it. */
  | { is: 'thinking'; text: string }
  /** A call and its result are one item, which changes as it goes. */
  | { is: 'tool'; tool: string; input: Json; act: Act; result: ToolResult }
  /** The agent's list of what it means to do. */
  | { is: 'plan'; steps: { text: string; is: 'to-do' | 'doing' | 'done' }[] }
  /** Compaction: the model now has this in place of what came before. */
  | { is: 'summary'; text: string | null }
  /** The harness telling whoever is watching something. */
  | { is: 'notice'; text: string }
  /** One of the harness's own kinds, from `Description.itemKinds`. */
  | { is: 'own'; kind: string; data: Json }
  /** The connector could not place it. */
  | { is: 'unrecognized'; raw: Json }
)

type Part =
  /** Markdown. */
  | { is: 'text'; text: string }
  | { is: 'file'; file: File }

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

`?raw=true` adds to each item, as `raw`, what the harness itself recorded for
it. Every record the harness wrote is in the `raw` of some item, and one the
connector cannot place is an `unrecognized` item. Nothing the harness wrote is
lost to the common form.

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
  | { is: 'done' | 'failed' | 'interrupted'; output: Part[] }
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
