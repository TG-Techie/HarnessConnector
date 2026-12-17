# The conversation

A conversation is a list of items, in order. Each is one thing: something
said, something done, or something that happened to the conversation itself.

```ts
type Item = {
  /** Never changes, and is never used again in this instance. */
  id: string
  /** The conversation it is in, as in `Session.conversation.id`. */
  conversation: string
  /** `main`, or the id of the subagent whose work it is. */
  thread: string
  /** The turn it belongs to. Null if it came between turns. */
  turn: string | null
  at: Time
  /** Once true, the item does not change again. */
  settled: boolean
  /** Only when asked for, with `?raw=true`. Whatever the harness gave that this was made from. */
  raw?: Json[]
} & ItemBody

type ItemBody =
  /** Something said, by anyone. */
  | {
      is: 'message'
      from: Speaker
      parts: Part[]
      /** The id it was sent with, if it came through `POST /messages`. */
      message: string | null
    }

  /** The model's reasoning, where the harness shows any. */
  | { is: 'thinking'; text: string; form: 'full' | 'summary' }

  /** One call to a tool, from its start to its result. The item changes as it goes. */
  | {
      is: 'tool'
      /** As in `Tool.name`. */
      tool: string
      /** `user` when a person ran it through the harness, to put its output in the conversation. */
      by: 'agent' | 'user'
      /** Exactly what was passed. */
      input: Json
      /** What the call does, in terms that are the same for every harness. */
      act: Act
      progress: Progress
    }

  /** The agent's list of what it means to do. The whole list, each time it changes. */
  | { is: 'plan'; steps: { text: string; status: 'to-do' | 'doing' | 'done' }[] }

  /** What came before this was replaced, for the model, by `text`. The items themselves stay. */
  | {
      is: 'summary'
      /** Null if the harness does not show it. */
      text: string | null
      because: 'asked' | 'full' | 'other'
      /** The oldest earlier item that the model still has as it was. Null if there is none, or it cannot be told. */
      kept: string | null
      tokensBefore: number | null
      tokensAfter: number | null
    }

  /** The harness telling whoever is watching something. The model does not see it. */
  | { is: 'notice'; level: 'info' | 'warning' | 'error'; text: string }

  /** A kind of its own that the harness has, from `Description.itemKinds`. */
  | { is: 'other'; kind: string; text: string | null; data: Json }

  /** The connector could not place it. */
  | { is: 'unrecognized'; data: Json }
```

`GET /items` and the item events give the same items. An item in one is never
missing from the other.

## Who said it

Harnesses often record everything the model did not say as coming from the
"user": a person's words, another agent's, the output of a hook, a timer going
off. A reader then credits a person with things they never said. So a message
says which it is.

```ts
type Speaker =
  /** The agent this session runs. */
  | { is: 'agent' }
  /** A person, or a client that did not say otherwise. */
  | { is: 'user'; name?: string }
  /** Another agent. Not a subagent of this one: those have threads. */
  | { is: 'peer'; name: string | null }
  /** No one. Something put words in front of the model. */
  | {
      is: 'system'
      because: 'schedule' | 'background' | 'hook' | 'instructions' | 'memory' | 'client' | 'other'
      name?: string
    }
```

A connector that cannot tell who a message is from gives `system` with
`other`. It never guesses `user`.

## What was said

```ts
type Part =
  /** Markdown, unless `format` says otherwise. */
  | { is: 'text'; text: string; format?: 'markdown' | 'plain' }
  | { is: 'file'; file: FileRef }
  | { is: 'json'; value: Json }

/** A file or an image. Its bytes are at `GET /blobs/<blob>`. */
type FileRef = {
  name: string
  /** MIME type. */
  type: string
  /** Null if the bytes cannot be had any more. */
  blob: string | null
  bytes: number | null
  /** Where it is on the instance's machine, if it is there. */
  path: string | null
}
```

## Tools

`GET /tools` lists what the agent can call in this session. Every harness
brings different ones, under different names, so two things are given for
each: the harness's own name and input, and what a call to it amounts to.

```ts
type Tool = {
  /** As the model calls it. */
  name: string
  from: { is: 'harness' } | { is: 'mcp'; server: string }
  description: string | null
  input: JsonSchema | null
  /** The `is` of the `Act` its calls have. `other` if none fits. */
  act: Act['is']
}

/** What a tool call does. A client can show, count, or judge calls by this without knowing the harness. */
type Act =
  | { is: 'command'; command: string; workingDir: string | null }
  | { is: 'read'; paths: string[] }
  | { is: 'edit'; changes: FileChange[] }
  /** Looking for something in files. */
  | { is: 'search'; query: string; in: string | null }
  | { is: 'web-search'; query: string }
  | { is: 'fetch'; url: string }
  /** Starting a subagent, or talking to one. `thread` is null until it has started. */
  | { is: 'subagent'; task: string; thread: string | null }
  /** Writing to an agent that is not a subagent. */
  | { is: 'message'; to: string; text: string }
  /** Giving files to whoever is watching: an attachment, a page, an image. */
  | { is: 'deliver'; files: FileRef[]; url: string | null; caption: string | null }
  /** Asking a question. The prompt carries what was asked. */
  | { is: 'ask' }
  /** Setting a time to wake up. */
  | { is: 'schedule'; at: Time | null; note: string | null }
  /** A tool from an MCP server, unless one of the others fits. */
  | { is: 'mcp'; server: string }
  | { is: 'other' }

type FileChange = {
  path: string
  was: 'added' | 'changed' | 'deleted' | 'moved'
  /** For `moved`: where it was. */
  from: string | null
  /** Unified diff. Null if the harness does not give one. */
  diff: string | null
}

type Progress =
  /** The model is still writing the call. `input` and `act` are not whole yet. */
  | { is: 'writing' }
  /** It waits on a prompt. */
  | { is: 'waiting'; prompt: string }
  | { is: 'running'; since: Time }
  | { is: 'done'; at: Time; output: Part[]; exitCode: number | null }
  /** It ran, and did not work. */
  | { is: 'failed'; at: Time; output: Part[]; exitCode: number | null }
  /** It never ran. */
  | { is: 'denied'; at: Time; by: 'client' | 'config' | 'harness'; why: string | null }
  | { is: 'interrupted'; at: Time; output: Part[] }
```

A connector gives an `Act` only when the input plainly shows it. A shell
command that happens to read a file is a `command`.

## Subagents

A harness may run agents of its own inside the session. They are not
instances: they live and die with this session, and they share its config.
Each one's work is a **thread**. The session's own work is the thread `main`.

```ts
type Thread = {
  id: string
  /** The thread that started it: `main`, or another subagent's. */
  parent: string
  /** The tool call that started it. Null if the harness does not say. */
  item: string | null
  label: string
  task: string | null
  model: string | null
  startedAt: Time
  status: ThreadStatus
}

type ThreadStatus =
  | { is: 'running' }
  /** It stopped, as `outcome` says. Some harnesses can give it more to do, and then it runs again. */
  | { is: 'stopped'; at: Time; outcome: Outcome }
  /** The harness has lost sight of it. */
  | { is: 'unknown'; why: string }
```

- With the `threads` capability, a subagent's items are in `GET /items` with
  its `thread`. `?thread=ID` gives one thread's items.
- Without it, a subagent shows only as the tool call that started it.
- A prompt a subagent raises is a prompt like any other, with its `thread`.
- `State` is about the session as a whole. A subagent that the main turn waits
  for is part of that turn. One left running behind it is in
  `GET /background`.

## Reading it

`GET /items` gives the conversation that is current now, newest page first
([api.md](api.md#answers)).

| Query | Gives |
|---|---|
| `limit`, `before` | one page |
| `conversation=ID` | an earlier conversation of this session, from before a clear |
| `thread=ID` | one thread |
| `raw=true` | `raw` on each item |

- A connector MUST be able to give `raw` for every item. The common form is
  somebody's reading of what the harness wrote, and the next reader may need
  what was actually there.
- What a running instance can give is its own session, from its start until
  now. What happens to a conversation after its instance ends is not settled
  ([open.md](open.md#history-after-an-instance-ends)).
