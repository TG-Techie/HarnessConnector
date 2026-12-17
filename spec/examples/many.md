# Several instances, under one agent identity

Somebody runs a group of agents. Each agent runs in a small VM, and an agent
may move from one harness to another. None of this is in the spec. The example
shows what the spec leaves to them, and that it is enough.

## What they keep

They keep a table of their own. An instance never sees it.

| Agent | Harness today | Instance | Address |
|---|---|---|---|
| `docs-writer` | Demo | `docs-writer.7` | VM 12, port 7000 |
| `reviewer` | Other | `reviewer.31` | VM 15, port 7000 |

The agent's name is theirs and lasts as long as they like. The instance id is
new for each start. Putting a number after the agent's name is only their way
of making ids unique.

## Starting one

They make the VM, its network, and its files, and then run the connector in
it, as they would have run the harness:

```sh
cd /work/docs
hc-demo run --id docs-writer.7 \
  --access /config/access.json --session /config/session.json \
  --listen tcp:10.0.12.2:7000
```

The address can be reached from outside the VM, because they said so. Who can
reach it is decided by the network they made, since an instance does not yet
check who a client is.

They keep stdout. `listening` tells them to connect, `up` that the harness
runs, and `ended` why it stopped, even if they were not connected at the time.

## Choosing what to run

They build a screen that lists models. They run `hc-demo catalog` and
`hc-other catalog`, keep the answers for an hour, and show both. No instance
has to exist for that, and neither connector knows of the other.

## Two instances on one account

Both agents turn out to be on one account, and each reports usage:

<!-- check: Usage -->
```json
{
  "at": "2026-01-31T14:00:00.000Z",
  "account": { "provider": "example-ai", "id": "acct-5f1c", "label": null },
  "limits": [
    { "id": "five-hour", "label": "5 hours", "used": 0.81, "periodSeconds": 18000, "resetsAt": "2026-01-31T15:00:00.000Z" }
  ]
}
```

They match on `account.id`, and keep the reading with the latest `at`. Adding
the two together would be wrong: both are readings of one limit.

## Moving an agent to another harness

`docs-writer` is to carry on under the other harness.

1. They read what they want to keep from the first instance, with `GET /items`.
2. They end it: `POST /end`.
3. They start `hc-other` with a new id, `docs-writer.8`.
4. They change their table. To everyone who knows `docs-writer`, it is the same
   agent.

The new instance knows nothing of the old one. If it should know what was
going on, they tell it, in `systemPrompt` or in a first message. What a good
form for that would be is an [open question](../open.md#history-after-an-instance-ends).

## When one goes quiet

They follow every instance's stream, answer each `prompt.raised` by their
rules or ask a person, and act on the state:

| State | They do |
|---|---|
| `working` | nothing |
| `idle`, with nothing in `GET /background` | give it work, or end it |
| `halted` by `prompt` | nothing more: the answer is on its way |
| `halted` by `limit` | wait until `resetsAt`, and send a message then if `then` is `needs-message` |
| `halted` by `login` | tell a person |
| `halted` by `error` or `cut-off` | send a message once, then tell a person |
| `unknown` | tell a person |

The table is the same for both harnesses.
