# The harness connector spec

Draft 4, version 0.4.0. Everything here is a proposal until it is agreed.

A **harness connector** wraps one session of an agent harness, such as Codex
or Claude Code, and serves it in terms that are the same for every harness.

## Reading order

| Document | Answers |
|---|---|
| [problem.md](problem.md) | What this is for, and the ideas the rest is built on |
| [instance.md](instance.md) | Starting one, its life, its identity, and how it ends |
| [config.md](config.md) | What an instance is given |
| [discovery.md](discovery.md) | What can be known before there is a session |
| [api.md](api.md) | The REST API, errors, and the rules every request follows |
| [events.md](events.md) | The event stream, and how to follow it without a gap |
| [state.md](state.md) | What the session is doing, and why it stopped |
| [messages.md](messages.md) | Sending a message, and knowing it arrived |
| [prompts.md](prompts.md) | What the harness asks, and how it is answered |
| [content.md](content.md) | The conversation: items, tools, subagents |
| [capabilities.md](capabilities.md) | What is optional, and what each option means when present |
| [open.md](open.md) | What is not settled |

Worked examples, in [examples/](examples/):

| Example | Shows |
|---|---|
| [by-hand.md](examples/by-hand.md) | One session from a terminal, start to end, with `curl` |
| [message-mid-turn.md](examples/message-mid-turn.md) | A message sent to a busy agent, followed until it is read |
| [halts.md](examples/halts.md) | Four ways a session stops, and what a client does about each |
| [config-change.md](examples/config-change.md) | Changing the model in the middle of a session |
| [harnesses.md](examples/harnesses.md) | Four harnesses held against this spec, and where each one strains it |
| [many.md](examples/many.md) | Several instances, in VMs, under one agent identity |

## Terms

| Term | Means |
|---|---|
| **Harness** | The agent program being wrapped, unmodified |
| **Session** | One run of the harness, from its start to its end. The thing being wrapped |
| **Harness connector** | A program that wraps one kind of harness. Named `hc-` and the harness, as in `hc-codex` |
| **Instance** | One running process of a harness connector, wrapping one session |
| **Client** | Anything connected to an instance: a person with `curl`, a script, an editor |
| **Conversation** | What the model is working from. A session has one at a time, and starts a new one when it is cleared |
| **Turn** | One stretch of the agent's work, from what set it off until it stops |
| **Item** | One thing in a conversation: a message, a tool call, a summary |
| **Access config** | How the harness reaches a model: which provider, as which account |
| **Session config** | What this one session is to be |
| **Catalog** | What an account may use: models, efforts, modes |

Harnesses use some of these words for other things. Here they mean only this.

## Conventions

- MUST, MUST NOT, SHOULD, and MAY are as in RFC 2119.
- Types are TypeScript, as a notation. A connector may be written in anything.
  Each type is defined in one document, and its doc comments are part of the
  spec.
- `?` on a field means it may be absent, and the comment says what its absence
  means. A field that is present and unknown is `null`.
- JSON is UTF-8, with camelCase names.
- No harness or provider is named outside the examples. A rule that needs one
  is a rule about that harness, and belongs in its connector.

```ts
/** RFC 3339, in UTC, to the millisecond: `2026-01-31T09:30:00.000Z`. */
type Time = string

/** Any JSON value. */
type Json = null | boolean | number | string | Json[] | { [key: string]: Json }

/** A JSON Schema, draft 2020-12. */
type JsonSchema = { [key: string]: Json }
```

## Versions

The spec's version is semver. Within one major version, a connector may be
newer than its client, so a client MUST:

- ignore a field it does not know;
- treat an `is` it does not know the way the type's own catch-all is treated,
  such as `unknown` for a state and `other` for an item.
