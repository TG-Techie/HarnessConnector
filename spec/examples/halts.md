# Four ways a session stops

Each of these looks the same from outside: the agent has gone quiet. `GET
/state` tells them apart.

## 1. It asks, and a rule answers

<!-- check: State -->
```json
{
  "since": "2026-01-31T10:00:00.000Z",
  "is": "halted",
  "by": { "is": "prompt", "prompts": ["p4"] },
  "turn": "t2"
}
```

<!-- check: Prompt[] -->
```json
[
  {
    "id": "p4",
    "raisedAt": "2026-01-31T10:00:00.000Z",
    "thread": "main",
    "item": "i31",
    "askedBy": { "is": "harness" },
    "is": "approval",
    "title": "Fetch https://docs.example.com/api?",
    "act": { "is": "fetch", "url": "https://docs.example.com/api" },
    "reason": null,
    "options": [
      { "id": "1", "label": "Yes", "effect": { "is": "allow", "for": "once" } },
      { "id": "2", "label": "Yes, for this session", "effect": { "is": "allow", "for": "session" } },
      { "id": "3", "label": "No", "effect": { "is": "deny", "then": "continues" } }
    ]
  }
]
```

This client has a rule of its own: reading `docs.example.com` is fine. It
checks `act`, not the title, and looks for the option whose effect is
`allow`, `once`. It knows nothing of the harness:

<!-- check: AnswerBody -->
```json
{ "option": "1" }
```

## 2. The agent asks, and a person answers

<!-- check: Prompt -->
```json
{
  "id": "p5",
  "raisedAt": "2026-01-31T10:20:00.000Z",
  "thread": "main",
  "item": "i40",
  "askedBy": { "is": "agent" },
  "is": "question",
  "dismissible": true,
  "questions": [
    {
      "id": "db",
      "text": "Which database should the tests use?",
      "choices": [
        { "id": "a", "label": "SQLite", "description": "Nothing to install" },
        { "id": "b", "label": "Postgres", "description": "The same as production" }
      ],
      "pick": "one",
      "freeText": true,
      "secret": false
    }
  ]
}
```

<!-- check: AnswerBody -->
```json
{ "answers": { "db": { "choices": ["b"], "text": "Version 17, in a container." } } }
```

While the person was thinking, somebody else answered at the terminal. The
client gets a 409, and nothing is answered twice:

<!-- check: Failure -->
```json
{
  "error": {
    "code": "prompt-gone",
    "message": "Prompt p5 was answered elsewhere at 2026-01-31T10:24:10.000Z."
  }
}
```

## 3. Nobody can read what it asks

The harness was updated last night, and has a dialog the connector has never
seen.

<!-- check: Prompt -->
```json
{
  "id": "p6",
  "raisedAt": "2026-01-31T11:00:00.000Z",
  "thread": "main",
  "item": null,
  "askedBy": { "is": "harness" },
  "is": "unrecognized",
  "raw": {
    "screen": [
      "  Your plan now includes shared sessions.",
      "  > Turn on",
      "    Not now"
    ]
  }
}
```

There is nothing to choose, because the connector does not know what it would
be choosing. This instance has `terminal` with `input`, so the client shows
the screen to a person. They press Down and Enter there, and the stream says:

```sse
id: 900
data: {"position":900,"at":"2026-01-31T11:06:00.000Z","is":"prompt.resolved","prompt":"p6","resolution":{"at":"2026-01-31T11:06:00.000Z","is":"answered-elsewhere"}}
```

A client with nobody to ask reports `raw` to whoever maintains the connector,
and either waits or ends the session.

## 4. It is out of usage

<!-- check: State -->
```json
{
  "since": "2026-01-31T12:10:00.000Z",
  "is": "halted",
  "by": {
    "is": "limit",
    "limit": "five-hour",
    "resetsAt": "2026-01-31T15:00:00.000Z",
    "then": "needs-message"
  },
  "turn": null
}
```

There is nothing to answer, and a message sent now would fail as well. `then`
says that this harness will not carry on by itself, so at 15:00 the client
sends one. With `continues`, sending one would have made it read the same
instruction twice.

## And one that is not a halt

<!-- check: State -->
```json
{
  "since": "2026-01-31T13:00:00.000Z",
  "is": "working",
  "on": {
    "is": "retrying",
    "turn": "t9",
    "error": "503 overloaded",
    "nextTryAt": "2026-01-31T13:00:30.000Z"
  }
}
```

The provider is busy, and the harness is dealing with it. If it gives up, the
state becomes `halted` by `error`, with the provider's last words.
