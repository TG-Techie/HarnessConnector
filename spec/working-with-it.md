# Working with the agent

This is what an instance is for. Everything here is the same on every harness.

| To | |
|---|---|
| say something to it | `POST /messages` |
| know whether it has read it | the message's `delivery` |
| hear what it says, and watch what it does | the conversation's items, as they come |
| answer what it asks | `POST /prompts/ID/answer` |
| add something while it works | a message with `when`: `next-step` |
| stop it | `POST /interrupt`, or a message with `when`: `interrupt` |
| give it files, and get files from it | parts of a message, and `deliver` in the conversation |
| have it start afresh, or make room | `POST /clear`, `POST /compact` |
| change what it runs on, or may do | `PUT /config`, `PUT /approval-mode` |
| use the harness's own interface | `GET /terminal` |

A few of these are [optional](api.md#what-is-optional), because not every
harness can.

## Sending it a message

A message starts the agent working, or joins what it is already doing. A person,
another agent, or a program can send one, and it says which.

```ts
/** `POST /messages` */
type NewMessage = {
  /** Chosen by the client. The same id again sends nothing, and answers how the first one stands. */
  id: string
  from: From
  parts: Part[]
  /** The earliest it may be read, if a turn is under way. */
  when:
    /** Stop the turn, and start another with this. */
    | 'interrupt'
    /** During the turn, as soon as the harness can add something. */
    | 'next-step'
    /** After the turn. */
    | 'after-turn'
}

/** Who is speaking, other than the agent itself. From a client, it is the client's word. */
type From =
  | { is: 'user'; name?: string }
  /** Another agent. */
  | { is: 'peer'; name?: string }
  /** Nobody: a timer, a hook, a finished command, a program. `what` says which. */
  | { is: 'system'; what: string }

/** `GET /messages/ID`, and the answer to `POST /messages`. */
type Message = NewMessage & { delivery: Delivery }

type Delivery = { at: Time } & (
  /** The model has not seen it. */
  | { is: 'queued' }
  /** It is in front of the model. This is the moment to call it read. */
  | { is: 'taken'; turn: string }
  /** It never will be, as after a clear or at the end. */
  | { is: 'dropped' }
  /** It was handed over, and after 30 seconds the harness shows neither. It is not sent again. A later sign still makes it `taken`. */
  | { is: 'unconfirmed' }
)
```

- `taken` is decided by what the harness shows. Having written the message to
  it is not enough.
- With nothing under way, a message starts a turn, whatever its `when`. That is
  also how to try again after an error.
- A message sent while the harness is starting or restarting is queued. One
  sent while a prompt stands waits for the prompt, unless it interrupts.
- Harnesses differ in which `when` they can do. `Options.delivery` lists them.
- Text reaches the model as it was written. If a harness would read some text
  as a command, its connector prevents that, or refuses the message.
- The model is told who is speaking, unless it is a user with no name. Where
  the harness has no way to say it, the connector puts a line before the text.

## Getting the reply

`taken` names the turn that has the message. What the agent says and does from
there are the items of that turn, and each is sent as it comes. One that is
still being written is sent again as it grows. The reply is complete when the
turn ends, and how it ended says whether the agent finished.

A message that joined a turn under way shares it with whatever else the turn is
about. It has no reply of its own.

## Stopping it

`POST /interrupt` stops the turn, and answers once it has stopped. The turn ends
as `interrupted`, a standing prompt is withdrawn, and what was done stays done.
Work in the background goes on, and messages still queued are taken next, as
after any turn. A message that interrupts is taken before them.

## Answering what it asks

A prompt is anything the harness puts to somebody and waits on: may I run this,
which of these do you want. Until it is answered, the agent does nothing more.

```ts
type Prompt = {
  /** One occurrence. The same question asked again is a new prompt. */
  id: string
  at: Time
  /** Whose it is. Null: the session's own agent. */
  subagent: string | null
} & (
  /** May this happen? */
  | { is: 'approval'; title: string; act: Act; options: Option[] }
  /** Which, or what? The agent's own questions, and any other dialog of the harness that can be read. */
  | { is: 'question'; questions: Question[] }
  /** The harness is waiting, and the connector cannot read on what. `raw` is what it sees. */
  | { is: 'unrecognized'; raw: Json }
)

type Option = {
  id: string
  label: string
  /** `allow-always` outlives this session. */
  effect: 'allow-once' | 'allow-for-session' | 'allow-always' | 'deny' | 'deny-and-stop' | 'other'
}

type Question = {
  id: string
  text: string
  /** Empty if it takes only text. */
  choices: { id: string; label: string }[]
  /** Whether more than one may be chosen. */
  many: boolean
  /** Whether text may be given. */
  freeText: boolean
}

/** `POST /prompts/ID/answer` */
type Answer =
  /** To an approval. */
  | { option: string }
  /** To a question, by question id. */
  | { answers: { [question: string]: { choices: string[]; text?: string } } }
```

- **An answer is for one prompt.** The instance reads the harness again before
  it answers. If that prompt is no longer standing, it refuses, and does
  nothing. So of two answers, the first counts.
- **An instance never answers by its own judgment.** What the config already
  settles is not asked. Everything else waits for a client.
- **An unrecognized prompt takes no answer.** A guess could approve something
  nobody read. A client can deal with it in the terminal, where there is one,
  or interrupt.
- How a connector reads a dialog and presses its keys is its own business. A
  harness with an API needs none of that.
