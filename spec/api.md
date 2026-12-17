# The API

HTTP, with JSON bodies, at the address the instance was given. REST answers with
full states. Events say what happens, as it happens.

| | |
|---|---|
| `GET /instance` | `Instance` |
| `GET /session` | `Session` |
| `GET /config` | `Config` |
| `PUT /config` | takes a `Config`, answers `Session` once the harness is up again |
| `GET /tools` | `Tool[]` |
| `GET /conversation` | `Conversation`, with its newest `?limit=` items, oldest first: a number, 100 if not given, or `all`. `?before=ID` gives the ones before that item. `?records=true` adds the harness's own records |
| `GET /file?path=PATH` | the bytes of a file that an item names |
| `POST /messages` | takes a `NewMessage`, answers `Message` once it is queued, taken, or unconfirmed |
| `GET /messages/ID` | `Message` |
| `GET /prompts` | `Prompt[]`, those standing now |
| `POST /prompts/ID/answer` | takes an `Answer` |
| `POST /interrupt` | stops the turn |
| `POST /end` | ends the session and the instance |
| `GET /events` | the events |

```ts
type Config = { access: AccessConfig; session: SessionConfig }
```

Where no answer is named, it is empty, and it comes once the thing is done.

Writes into a session happen one at a time, so two clients never mix their
words.

## Events

`GET /events` sends server-sent events, each with an `Event` as its data.

```ts
type Event = { at: Time } & (
  | { is: 'session'; session: Session }
  | { is: 'config'; config: Config }
  | { is: 'tools'; tools: Tool[] }
  /** New, or changed. */
  | { is: 'item'; item: Item }
  | { is: 'message'; message: Message }
  | { is: 'subagent'; subagent: Subagent }
  /** It started, or ended. */
  | { is: 'turn'; turn: Turn }
  | { is: 'prompt'; prompt: Prompt }
  /** A prompt no longer stands. */
  | { is: 'prompt-gone'; prompt: string; how: 'answered' | 'answered-in-harness' | 'withdrawn' }
  /** The connector met something it does not know. */
  | Unrecognized
)
```

They come in the order things happened, and each carries the whole of what it is
about. To join late, or again after a break, connect to the events first, read
what you need from REST, and then apply the events. The stream ends with the
instance.

## What is optional

Most harnesses have these, and some do not. Where one is present, it means
exactly this.

```ts
type Options = {
  /** Which `when` a message can have. */
  delivery: NewMessage['when'][]
  /** Messages can carry files. */
  files?: true
  /** `POST /compact`. `guidance`: it can take `{"guidance": string}`, what to keep. */
  compact?: { guidance: boolean }
  /** `POST /clear`: the session goes on in a new, empty conversation. */
  clear?: true
  /** `PUT /approval-mode`, with `{"mode": string}`: changes it without a restart. */
  approvalMode?: true
  /** `POST /mcp-servers/NAME/reconnect` */
  mcpReconnect?: true
  /** `GET /subagents`, and their items. */
  subagents?: true
  /** `GET /terminal`: the harness's own terminal. */
  terminal?: true
  /** `POST /own/NAME`: what only this harness can do. */
  own?: { name: string; description: string; input: JsonSchema }[]
}
```

`compact` and `clear` are refused while a turn is under way.

`GET /terminal` is a WebSocket. Binary frames carry what the terminal shows, the
whole screen first, and what is typed into it. It is the harness itself, under
everything else here: what is typed there shows up as items and events like
anything else.

## Errors

```ts
type Failure = { error: { code: string; message: string; detail?: Json } }
```

| Status | `code` | |
|---|---|---|
| 400 | `bad-input` | something in the request cannot be used |
| 404 | `not-found` | |
| 409 | `turn-under-way` | it has to wait for the turn, or interrupt it |
| 409 | `prompt-gone` | that prompt no longer stands |
| 409 | `id-reused` | a different message had this id |
| 501 | `not-supported` | this instance does not have that option, or that `when`, or the prompt takes no answer |
| 502 | `harness-failed` | the harness refused, or failed |
| 503 | `unreadable` | the harness could not be read, so nothing was decided |

With 502, something may have happened. With the others, nothing did. `detail` is
whatever the harness said, whole.
