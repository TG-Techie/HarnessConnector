# A message to a busy agent

A chat bridge passes a person's messages to an agent, and shows them as read
when the agent has read them. The agent is in the middle of something.

## Ask what this harness can do

<!-- check: Timing[] -->
```json
["interrupt", "next-step", "after-turn", "if-free"]
```

That is `capabilities.delivery` from `GET /instance`. The bridge prefers
`next-step`. Had it not been there, it would have used `after-turn`.

## Send it

The id is the one the chat service gave the message, so it stays the same if
the bridge has to send it again.

<!-- check: NewMessage -->
```json
{
  "id": "chat-88214",
  "from": { "is": "user", "name": "Robin" },
  "parts": [{ "is": "text", "text": "Leave the changelog alone, I have it open." }],
  "when": "next-step"
}
```

<!-- check: Answer<Message> -->
```json
{
  "position": 204,
  "value": {
    "id": "chat-88214",
    "from": { "is": "user", "name": "Robin" },
    "parts": [{ "is": "text", "text": "Leave the changelog alone, I have it open." }],
    "when": "next-step",
    "sentAt": "2026-01-31T14:02:11.000Z",
    "delivery": { "is": "queued", "at": "2026-01-31T14:02:11.050Z" }
  }
}
```

The bridge shows it as delivered. It is not read: the agent is waiting for a
test run, and has seen nothing.

## The connection drops

The bridge restarts. It never learned whether its request arrived, so it sends
the same thing again. Nothing is sent twice. The answer is how the first one
stands, which is still `queued`.

Then it follows the stream from the position in that answer:
`GET /events?after=204`.

## It is read

The test run ends, and the harness adds the message before its next request to
the model.

```sse
id: 211
data: {"position":211,"at":"2026-01-31T14:03:47.300Z","is":"item.added","item":{"id":"i90","conversation":"c1","thread":"main","turn":"t12","at":"2026-01-31T14:03:47.300Z","settled":true,"is":"message","from":{"is":"user","name":"Robin"},"parts":[{"is":"text","text":"Leave the changelog alone, I have it open."}],"message":"chat-88214"}}

id: 212
data: {"position":212,"at":"2026-01-31T14:03:47.300Z","is":"message.changed","message":{"id":"chat-88214","from":{"is":"user","name":"Robin"},"parts":[{"is":"text","text":"Leave the changelog alone, I have it open."}],"when":"next-step","sentAt":"2026-01-31T14:02:11.000Z","delivery":{"is":"taken","at":"2026-01-31T14:03:47.300Z","turn":"t12","item":"i90"}}}
```

Now the bridge shows it as read. `t12` is the turn that was already under way,
so the agent has the message while it works, and not after.

## What came of it

The bridge watches for the end of `t12`:

```sse
id: 260
data: {"position":260,"at":"2026-01-31T14:09:02.000Z","is":"turn.ended","turn":{"id":"t12","startedAt":"2026-01-31T13:55:20.000Z","startedBy":{"is":"schedule"}},"outcome":{"is":"done"},"tokens":null}
```

The turn was started by a timer, not by Robin. That is why the bridge follows
the turn that *took* the message. Waiting for a turn the message *started*
would have waited forever.

## When nothing shows what became of it

Suppose the harness had taken the text, and its record never showed it:

<!-- check: Delivery -->
```json
{
  "is": "unconfirmed",
  "at": "2026-01-31T14:02:26.000Z",
  "why": "Written to the harness. Its record shows neither a queued nor a taken message after 15 s."
}
```

The bridge says it is not sure the message arrived, and lets Robin decide. If
it shows up later, another `message.changed` says `taken`.
