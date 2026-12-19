# A busy agent, and a stuck one

## A message while it works

A chat bridge passes on a person's message. The agent is in the middle of a
turn that a timer started.

<!-- check: NewMessage -->
```json
{
  "id": "chat-88214",
  "from": { "is": "user", "name": "Robin" },
  "parts": [{ "is": "text", "text": "Leave the changelog alone, I have it open." }],
  "when": "next-step"
}
```

The answer is `queued`, and the bridge shows the message as delivered. Suppose
the connection had dropped before the answer came. The bridge sends the same
thing again, and since the id is the same, the agent still gets it once.

When the test run ends, the harness puts the message in front of the model:

```sse
data: {"at":"2026-01-31T14:03:47Z","is":"message","message":{"id":"chat-88214","from":{"is":"user","name":"Robin"},"parts":[{"is":"text","text":"Leave the changelog alone, I have it open."}],"when":"next-step","delivery":{"is":"taken","at":"2026-01-31T14:03:47Z","turn":"t12"}}}
```

Now it is read. To learn what came of it, the bridge waits for `t12` to end. No
turn was ever started by this message, so waiting for one would never end.

## Why has it gone quiet?

`GET /session` says. These four look the same from outside.

**It asks for approval.** The client looks up the prompt, and answers it or
shows it to somebody.

<!-- check: State -->
```json
{ "since": "2026-01-31T10:00:00Z", "is": "halted", "by": { "is": "prompt" } }
```

**It is out of usage.** There is nothing to answer, and a message would fail.

<!-- check: State -->
```json
{
  "since": "2026-01-31T12:10:00Z",
  "is": "halted",
  "by": { "is": "limit", "resetsAt": "2026-01-31T15:00:00Z" }
}
```

**The provider is busy,** and the harness is trying again. Nobody has to do
anything.

<!-- check: State -->
```json
{ "since": "2026-01-31T13:00:00Z", "is": "working", "on": "retry" }
```

**It shows something the connector has never seen,** because the harness was
updated last night. It is halted by a prompt, and the prompt is this:

<!-- check: Prompt -->
```json
{
  "id": "p6",
  "at": "2026-01-31T11:00:00Z",
  "subagent": null,
  "is": "unrecognized",
  "raw": { "screen": ["Your plan now includes shared sessions.", "> Turn on", "  Not now"] }
}
```

Nothing is offered to choose, because the connector does not know what it would
be choosing. The client opens the terminal for a person, who answers there. The
prompt is then gone, `answered-in-harness`.
