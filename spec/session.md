# How it stands

Whether the agent is busy, done, or stuck, and what it is running on. What was
asked for is in the config, and what is so is here. They can differ: a harness
may fall back to another model by itself.

```ts
/** `GET /session` */
type Session = {
  state: State
  /** The one under way, or else the last one. Null before the first. */
  turn: Turn | null
  conversation: {
    /** The instance's own. New after a clear, and after a config change that the conversation could not survive. */
    id: string
    harnessId: string | null
  }
  model: string | null
  effort: string | null
  approvalMode: string | null
  /** How full the model's context is, in tokens. */
  context: { used: number; window: number } | null
  mcpServers: ({ name: string } & McpStatus)[]
  /** What runs, or waits, behind the turn. */
  background: Background[]
}

type McpStatus =
  | { is: 'starting' | 'connected' | 'needs-login' }
  | { is: 'failed'; error: string }
```

## State

```ts
type State = { since: Time } & (
  | { is: 'starting' }
  /** Nothing is under way, and nothing is unfinished. */
  | { is: 'idle' }
  /** Something is under way, and will go on by itself. */
  | { is: 'working'; on: 'turn' | 'compaction' | 'retry' }
  /** Something is unfinished, and waits on something outside the session. */
  | { is: 'halted'; by: Halt }
  /** The harness is restarting, for a config change. */
  | { is: 'restarting' }
  | { is: 'ended' }
  /** The instance cannot tell. */
  | { is: 'unknown'; why: string }
)

type Halt =
  /** It asks something (working-with-it.md). */
  | { is: 'prompt' }
  /** The account is out of usage. */
  | { is: 'limit'; resetsAt: Time | null }
  /** The provider refuses the login. */
  | { is: 'login'; message: string }
  /** It failed, and the harness has stopped trying. `message` is the harness's own words, whole. */
  | { is: 'error'; message: string }
```

- The state comes from what the harness shows, never from what it was last told
  to do.
- What cannot be read is `unknown`. It is never `idle`, and never the last
  state that could be read.
- A harness that retries by itself is `working`. One that has given up is
  `halted`.
- A turn that waits on a prompt is still under way. One that failed has ended,
  the session is `halted`, and the next message starts a new turn.

### Turns

Not every turn comes from a message, so each says what started it. Not every
turn that ends is finished, so each says how it ended.

```ts
type Turn = {
  id: string
  startedAt: Time
  startedBy: 'message' | 'schedule' | 'background' | 'harness'
  /** Null while it is under way. */
  ended: {
    at: Time
    how:
      | 'done'
      | 'interrupted'
      /** The model declined to go on. */
      | 'refused'
      /** It ran into a limit on length or steps. */
      | 'cut-off'
      | 'failed'
  } | null
}

/** Something that outlasts its turn, or will start one. It ends with the session. */
type Background = {
  id: string
  is: 'command' | 'subagent' | 'wake' | 'other'
  /** The command, the task, or the reason. */
  label: string
  since: Time
}
```
