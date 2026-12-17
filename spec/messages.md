# Sending a message

`POST /messages` gives the agent something to read. What happens to it after
that is followed by its id.

```ts
/** The body of `POST /messages`. */
type NewMessage = {
  /**
   * Chosen by the client, and unique in this instance. Sending the same id
   * and content again sends nothing, and answers with how the first one
   * stands. So a client that got no answer can simply send again.
   */
  id: string
  from: Sender
  parts: InputPart[]
  when: Timing
}

/**
 * Who it is from, as the client says. The instance does not check it. A
 * harness that can tell its model who is speaking is told. Either way the item
 * in the conversation carries it.
 */
type Sender =
  /** A person. */
  | { is: 'user'; name?: string }
  /** Another agent. */
  | { is: 'peer'; name: string }
  /** A program that is neither, such as a timer or a build. */
  | { is: 'system'; name: string }

type InputPart =
  | { is: 'text'; text: string }
  /** With `attachments`. `data` is base64. */
  | { is: 'file'; name: string; type: string; data: string }
  /** With `attachments`. A file the harness can already reach, as an absolute path. */
  | { is: 'path'; path: string }

/** The earliest moment the agent may read it. If no turn is under way, every one of these is now. */
type Timing =
  /** Stop the turn, and start another with this. */
  | 'interrupt'
  /** Within the turn, as soon as the harness can add something without stopping it. */
  | 'next-step'
  /** Once the turn has ended. */
  | 'after-turn'
  /** Only if the session is free (state.md). Otherwise refuse with `wrong-state`, and send nothing. */
  | 'if-free'
```

`when` has no default. Harnesses do different things with a message that comes
while they work, and each of them surprises somebody. `capabilities.delivery`
lists the ones this harness can do. `if-free` is always among them, and
`after-turn` can be, since an instance can hold a message itself.

**Text is words, never a command.** Many harnesses treat some input specially,
such as a line that starts with `/`. The connector delivers text so that the
model reads exactly what was sent. If its harness leaves no way to do that for
some text, it refuses that text with `bad-input`.

## Where it has got to

```ts
/** A message sent through this API. */
type Message = NewMessage & { sentAt: Time; delivery: Delivery }

type Delivery =
  /** The harness or the instance has it. The model has not seen it. */
  | { is: 'queued'; at: Time }
  /** It is in the conversation: the model's next request has it in. */
  | { is: 'taken'; at: Time; turn: string; item: string }
  /** It was taken back before the model saw it. */
  | { is: 'withdrawn'; at: Time }
  /** It will never be taken, as when a clear emptied the queue. */
  | { is: 'dropped'; at: Time; why: string }
  /** It was handed over, and nothing shows what became of it. */
  | { is: 'unconfirmed'; at: Time; why: string }
```

```
            ┌──────────────► withdrawn
            │
 sent ──► queued ──► taken
   │        │
   │        ├──────────────► dropped
   │        ▼
   └──► unconfirmed ──► taken, or dropped, if it later shows
```

- `POST /messages` answers once the message is `queued`, `taken`, or
  `unconfirmed`. One that has shown as neither of the first two after 30
  seconds is `unconfirmed`. Every change after that is a `message.changed`
  event.
- **`taken` is the moment to call a message read.** It is decided on what the
  harness shows, such as its record of the conversation or an event of its
  own. Writing it to the harness is not enough.
- It means that the words are in front of the model, not that the model acted
  on them. `turn` names the turn that took it, and that turn's `turn.ended`
  says what came of it.
- The instance MUST NOT send an `unconfirmed` message again by itself. Read
  twice is worse than not known, and the client can decide.
- With `withdraw`, `DELETE /messages/ID` takes back a `queued` message, and
  answers with the `Message`. If it was taken first, that is `wrong-state`.

## Order

Messages with the same `when` are taken in the order they were sent. One sent
with `interrupt` goes ahead of what is queued. Harnesses
may take several queued messages at once, in one turn. Each is still its own
item, with its own id, and they share a `turn`.
