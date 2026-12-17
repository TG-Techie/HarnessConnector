# What the session is doing

A session is in exactly one state. The instance works it out from what it can
see of the harness, never from what it last told the harness to do.

```ts
type State = { since: Time } & (
  /** The harness is coming up. */
  | { is: 'starting' }

  /**
   * Nothing is under way, nothing is unfinished, and nothing is queued. A
   * message starts a turn. Work may still be running behind it: see
   * `GET /background`.
   */
  | { is: 'idle' }

  /** Something is under way, and needs nothing from outside to go on. */
  | { is: 'working'; on: Work }

  /**
   * Something is unfinished, and cannot go on until something outside the
   * session changes. `turn` is the turn that is still open, or null if it ended.
   */
  | { is: 'halted'; by: Halt; turn: string | null }

  /** The harness's process is being replaced, for a config change. */
  | { is: 'reconfiguring' }

  /** The session is over, and the instance is about to be. */
  | { is: 'ended'; exit: Exit }

  /** The instance cannot tell. `why` says what it saw, or could not read. */
  | { is: 'unknown'; why: string }
)

type Work =
  | { is: 'turn'; turn: string }
  /** `turn` is the turn it happens in, or null if it is between turns. */
  | { is: 'compaction'; turn: string | null }
  /** The last request to the model failed, and the harness will try again by itself. */
  | { is: 'retrying'; turn: string; error: string; nextTryAt: Time | null }
```

## Idle, working, or halted

Two questions settle it:

1. **Is something unfinished?** If not, the session is `idle`.
2. **Does it need something from outside the session first?** An answer, more
   usage, a login, a message. If so it is `halted`, even if it will notice by
   itself when that comes. If not it is `working`, however quiet it looks.

Some cases that are easy to get wrong:

| What is seen | State | Because |
|---|---|---|
| One tool call waits for approval while another still runs | `halted` | the turn cannot finish without an answer |
| A person interrupted the turn | `idle` | they meant it to stop |
| The provider is overloaded, and the harness will try again in 30 s | `working`, `retrying` | the harness is dealing with it |
| Usage has run out, and the harness will wait four hours for it to reset | `halted`, `limit` | the account has to change first, though `then` is `continues` |
| The retries ran out | `halted`, `error` | the work stopped halfway |
| The turn reached the most steps it was allowed | `halted`, `cut-off` | the work stopped halfway |
| The model declined to go on | `idle` | it finished, by saying no |
| A turn ended, and a queued message is about to start the next | `working` | there is no moment when nothing is queued |
| The turn goes on, while a subagent in the background waits for approval | `working` | the turn does not need the answer. The prompt stands in `GET /prompts` all the same |
| A build started by the last turn still runs | `idle` | a message would be taken; `background` lists the build |
| The process is alive, and its output makes no sense | `unknown` | `idle` would be a guess |

**A session is free** when no turn is under way: it is `idle`, or it is
`halted` and `turn` is null. A message then starts a turn. Other documents use
the word in this sense only.

A state that could not be read is `unknown`. It MUST NOT be given as `idle`,
or as the last state that could be read.

## Why it halted

```ts
type Halt =
  /** The harness asked something. Each id is in `GET /prompts`. */
  | { is: 'prompt'; prompts: string[] }

  /** A usage limit was reached. */
  | {
      is: 'limit'
      /** `Limit.id`, if it can be told which. */
      limit: string | null
      resetsAt: Time | null
      /** Whether the harness carries on once it resets, or waits for a message. */
      then: 'continues' | 'needs-message'
    }

  /** The provider does not accept the login. Somebody has to put that right outside the session. */
  | { is: 'login'; message: string }

  /** The turn stopped on an error, and the harness has given up on it. A message tries again. */
  | { is: 'error'; message: string; detail?: Json }

  /** The turn reached the longest reply, or the most steps, that it was allowed. */
  | { is: 'cut-off'; by: 'length' | 'steps' }
```

`message` and `detail` are the harness's or the provider's own words, complete.
An error nobody has seen before is the one whose text matters most.

What ends each one:

| Halted by | Goes on when |
|---|---|
| `prompt` | every prompt it waits on is answered, or is withdrawn by the harness |
| `limit` | the limit resets, and then either by itself or on a message, as `then` says |
| `login` | the login works again, which a client cannot bring about through this API |
| `error`, `cut-off` | a message is sent |

A dialog the connector cannot read is a halt by `prompt`, whose prompt is
`unrecognized` ([prompts.md](prompts.md#when-it-cannot-be-read)).

A prompt does not always halt the session, so a client that answers prompts
watches for `prompt.raised`, not for `halted`.

## Turns

```ts
type Turn = {
  id: string
  startedAt: Time
  startedBy: TurnStart
}

/** What set a turn off. Only the first is something a client did. */
type TurnStart =
  /** More than one if the harness took several that were queued. */
  | { is: 'messages'; messages: string[] }
  /** Typed into the harness directly, not sent through this API. */
  | { is: 'terminal' }
  /** A time the agent, or the harness, had set. */
  | { is: 'schedule' }
  /** A command or subagent that was left running finished, or had something to say. */
  | { is: 'background'; background: string | null }
  /** The harness, for a reason of its own. */
  | { is: 'harness'; why: string }

/** How a turn ended. Only `done` means the agent had finished. */
type Outcome =
  | { is: 'done' }
  | { is: 'interrupted' }
  /** The model declined to go on. */
  | { is: 'refused'; message: string | null }
  /** It reached the longest reply, or the most steps, that it was allowed. */
  | { is: 'cut-off'; by: 'length' | 'steps' }
  | { is: 'failed'; message: string; detail?: Json }

/** What a turn used. A count the harness does not give is null. */
type Tokens = {
  input: number | null
  /** The part of `input` that the provider had cached. */
  cached: number | null
  output: number | null
}
```

A turn halted by a prompt is still open, and goes on once it is answered. One
halted by an error, or cut off, has ended. So `turn.ended` says what became of
a turn, and `State` says whether anything is waiting on somebody.

Turns can start without a client, so a client that wants to know when an agent
is finished with something watches for the turn that took its message
([messages.md](messages.md)), not for `idle`.

## Background

```ts
/** Something that outlasts the turn that started it, or will start one. */
type Background = {
  id: string
  since: Time
  /** What it is, for a person to read: the command, the subagent's task. */
  label: string
} & (
  | { is: 'command' }
  /** `thread` is in `GET /threads`, if this instance has threads. */
  | { is: 'subagent'; thread: string | null }
  /** A turn will start at `at`. Null if only the harness knows when. */
  | { is: 'wake'; at: Time | null }
  | { is: 'other'; kind: string }
)
```

All of it ends when the session does. An idle session with nothing in
`GET /background` stays idle until somebody sends it something.
