# The REST API

An instance serves HTTP/1.1 at the address it was given. Bodies are JSON. The
event stream and the terminal are served at the same address.

## Every route

Required of every connector:

| Route | Does | Answers with |
|---|---|---|
| `GET /instance` | | `Instance` |
| `GET /session` | | `Session` |
| `GET /state` | | `State` |
| `GET /config` | | `Config` |
| `PUT /config` | replaces the config ([config.md](config.md#changing-config-while-running)) | `Session` |
| `GET /tools` | the tools this session has | `Tool[]` |
| `GET /items` | the conversation ([content.md](content.md#reading-it)) | `Page<Item>` |
| `GET /items/ID` | | `Item` |
| `GET /blobs/ID` | a file or image an item refers to | its bytes, under its own content type |
| `GET /messages` | every message sent through this API | `Page<Message>` |
| `GET /messages/ID` | | `Message` |
| `POST /messages` | sends one ([messages.md](messages.md)) | `Message` |
| `GET /prompts` | the prompts standing now | `Prompt[]` |
| `POST /prompts/ID/answer` | answers one ([prompts.md](prompts.md)) | `Resolution` |
| `GET /background` | what is running or waiting behind the turn | `Background[]` |
| `POST /interrupt` | stops the turn ([below](#stopping-a-turn)) | `State` |
| `POST /end` | ends the session, and the instance | `State` |
| `GET /events` | the event stream ([events.md](events.md)) | |

Present with the capability that names them
([capabilities.md](capabilities.md)):

| Route | Capability |
|---|---|
| `DELETE /messages/ID` | `withdraw` |
| `POST /compact` | `compact` |
| `POST /clear` | `clear` |
| `PUT /approval-mode` | `approvalMode` |
| `GET /threads`, and `POST /threads/ID/stop` with its `stop` | `threads` |
| `POST /background/ID/stop` | `stopBackground` |
| `GET /context` | `context` |
| `GET /usage` | `usage` |
| `GET /terminal`, `GET /terminal/stream` | `terminal` |
| `POST /own/NAME` | `own` |

## Answers

```ts
/**
 * Every answer but a blob's and a failure's. `position` is a place in the
 * event stream: `value` has in it everything up to that event, and nothing
 * after it. `GET /events?after=<position>` carries on from exactly there.
 */
type Answer<T> = { position: number; value: T }

/** Part of a list, in order. */
type Page<T> = {
  values: T[]
  /** Pass as `before` to get the page before this one. Null: there is none. */
  before: string | null
}
```

A list that can grow takes `?limit=` and `?before=`. Without `before`, it
answers with the newest, so the first request gets the end of a long
conversation. Within a page, the oldest is first.

## Doing something

1. **Writes happen one at a time,** in the order they arrive. Each is finished
   before the next begins, so two clients never mix their words.
2. **Each write is decided on the harness as it is at that moment,** not on
   the last state that was reported.
3. **An answer comes when the thing is done,** or when the harness has taken
   it on, as each route says. It is never sent merely because the request was
   read.

## Stopping a turn

`POST /interrupt` ends the turn that is under way, and withdraws any prompt it
was waiting on. With no turn under way, it changes nothing.

```ts
/** The body of `POST /interrupt`. */
type Interrupt = {
  /**
   * What becomes of messages that are queued.
   * - `keep`: they stay queued, so the next one starts a turn at once.
   * - `withdraw`: they are taken back, and the session goes idle. Needs the
   *   `withdraw` capability.
   */
  queued: 'keep' | 'withdraw'
}
```

It has no default. Some harnesses go on with what is queued after an
interrupt, which surprises a person who pressed stop.

## Errors

The status code says whether anything happened:

- **4xx, and 501:** nothing did. The request can be put right and sent again.
- **Any other 5xx:** something may have. Read before trying again.

```ts
type Failure = {
  error: {
    code: FailureCode
    /** For a person to read: what was wrong, and with what. */
    message: string
    /** The harness's own words or codes, when there are any. */
    detail?: Json
  }
}

type FailureCode =
  /** 400. The body, or a value in it, is not one this instance can use. */
  | 'bad-input'
  /** 404. No such item, message, prompt, or route. */
  | 'not-found'
  /** 409. The state does not allow it. `detail` is the `State`. */
  | 'wrong-state'
  /** 409. The prompt is no longer standing. Nothing was answered. */
  | 'prompt-gone'
  /** 409. A message with this id was sent before, and it was different. */
  | 'id-reused'
  /** 410. Events from that position are no longer kept (events.md). */
  | 'position-gone'
  /** 501. This instance does not have the capability. */
  | 'not-supported'
  /** 500. The harness refused, or failed, part of the way. */
  | 'harness-failed'
  /** 503. The instance could not read its harness, so it could not decide. */
  | 'unreadable'
  /** 504. It was handed to the harness, and nothing shows what became of it. */
  | 'unconfirmed'
```

An instance that cannot read something says `unreadable`. It MUST NOT answer
with an empty list or an old value in its place.
