# The event stream

`GET /events` is a stream of server-sent events (`text/event-stream`). Each
has its position as `id` and an `Event` as `data`:

```sse
id: 41
data: {"position":41,"at":"2026-01-31T09:30:00.000Z","is":"turn.started","turn":{"id":"t3","startedBy":{"is":"messages","messages":["m7"]},"startedAt":"2026-01-31T09:30:00.000Z"}}
```

## Following without a gap

1. Read what you need from REST. Each answer has a `position`.
2. `GET /events?after=POSITION`, with the lowest one you got. Every event after
   it arrives, in order.
3. If the connection drops, ask again with the last position you handled. A
   browser does this by itself, through the `Last-Event-ID` header, which means
   the same as `after`.

Events are safe to see twice. One that carries a value carries all of it, so a
client that started from a lower position than it had to ends in the same
place.

- With no `after`, the stream starts from now.
- When one thing gives several events, the one that says what happened comes
  before the values it changed: `turn.ended`, then `state.changed`.
- Positions only go up, for the whole life of the instance. They may skip.
- An instance SHOULD keep every event for its whole life. One that has dropped
  some answers an `after` from before them with `position-gone`. The client
  then starts again at step 1.
- An instance never skips an event for a client that reads slowly. It closes
  that connection, and the client asks again.
- The instance sends a comment line at least every 15 seconds. A client that
  has heard nothing for 45 should connect again.

## The events

Every event is one of two kinds, and a client treats them differently:

- **A value changed.** It carries the whole new value, which replaces the old
  one. Only the latest matters.
- **Something happened.** It is true for good. Missing one means missing it,
  even if every value looks the same afterwards: a session that was idle,
  worked, and is idle again has finished a turn.

```ts
type Event = { position: number; at: Time } & (
  // A value changed. Each is what the matching GET answers with.

  | { is: 'state.changed'; state: State }
  | { is: 'session.changed'; session: Session }
  | { is: 'config.changed'; config: Config }
  | { is: 'tools.changed'; tools: Tool[] }
  | { is: 'background.changed'; background: Background[] }
  | { is: 'message.changed'; message: Message }
  /** With `threads`. */
  | { is: 'thread.changed'; thread: Thread }
  /** With `context`. */
  | { is: 'context.changed'; context: Context }
  /** With `usage`. */
  | { is: 'usage.changed'; usage: Usage }

  // Something happened.

  /** An item is new. It may still change, until it is `settled`. */
  | { is: 'item.added'; item: Item }
  /** An item is different, and is given whole. Same id, same place in the conversation. */
  | { is: 'item.changed'; item: Item }
  /**
   * With `streaming`. Text was added to the end of an item that is not yet
   * settled. A client may ignore these: `item.changed` follows with all of it.
   */
  | { is: 'item.appended'; item: string; part: number; text: string }
  | { is: 'turn.started'; turn: Turn }
  | { is: 'turn.ended'; turn: Turn; outcome: Outcome; tokens: Tokens | null }
  | { is: 'prompt.raised'; prompt: Prompt }
  | { is: 'prompt.resolved'; prompt: string; resolution: Resolution }
  /** A new conversation began, and the one before it is over. */
  | { is: 'conversation.started'; conversation: string; because: 'cleared' | 'config-changed' | 'harness' }
  /**
   * The connector met something it does not know. `where` is what it was
   * reading: a screen, a file, a message from the harness.
   */
  | { is: 'unrecognized'; where: string; raw: Json }
)
```

`unrecognized` is how a change in the harness gets noticed. A connector sends
it for anything it would otherwise skip. What plainly belongs in the
conversation is an `unrecognized` item instead. If the state cannot be told
because of it, the state is `unknown` as well.
