# The harness connector spec

Draft 5, version 0.5.0. A proposal until it is agreed.

## The problem

**An agent can only be worked with on its harness's terms.** Sending it a
message, knowing whether it was read, getting the reply, answering what it
asks, stopping it, telling whether it is busy, done, or stuck: every harness has
its own way for each. Often that way was made for one person at a terminal, and
a program has to imitate that person.

So whatever is built around agents gets built around one harness. Its settings
files become the system's config, its quirks become the system's states, and
its transcript becomes the record. To use another harness, because an account
has run out, or a provider is cheaper, or another harness does the job better,
all of that is built again, and the agent can't come along.

What is missing is the agent session as a thing in itself: something that any
person, program, or other agent can talk to and follow in the same way,
whichever harness is running it.

## The answer

A **harness connector** is a harness with that as its outside. You start it
where you would have started the harness, and work with the agent through it.
One running **instance** wraps one **session** of the harness, and what you meet
is the canonical session that this spec describes.

- **You can do with the agent what you could at its own terminal:** talk to it,
  answer it, correct it, stop it. So can several at once, and so can a program.
- **The harness stays as shipped.** Its connector makes it uniform. That
  includes states the harness has no notion of, such as starting.
- **What only one harness has is listed, not erased.** Its own tools, settings,
  and abilities keep their names, beside the common ones.
- **What the connector does not recognize is passed on whole.** Harnesses
  change without notice. A connector that guesses turns a new dialog into
  "idle", and nobody comes to look.
- **An instance is complete by itself.** It does not know who started it, who
  is connected, or whether there are others.

The last gives the test for every line of this spec: does it make sense for one
instance, started by hand from a terminal, with nothing else running?

What to run, where, for whom, and what to do when it ends are decided by
whoever runs it. So are the machine, the container or VM, and the network.

## The documents

| | |
|---|---|
| [instance.md](instance.md) | Starting one, its identity, its config, and asking what it can do |
| [working-with-it.md](working-with-it.md) | Sending the agent messages, getting replies, answering what it asks, stopping it |
| [session.md](session.md) | How it stands: busy, done, or stuck, and on what |
| [content.md](content.md) | The conversation: what was said and done, and by whom |
| [api.md](api.md) | The REST API, the events, and what is optional |
| [open.md](open.md) | What is not settled |

Worked examples: [a session by hand](examples/by-hand.md), [two agents on two
harnesses](examples/two-agents.md), [a busy agent and a stuck
one](examples/busy-and-stuck.md), and [four harnesses held against this
spec](examples/harnesses.md).

## Terms

| Term | Means |
|---|---|
| **Harness** | The agent program being wrapped, as shipped |
| **Session** | The agent at work in one instance, from its start to its end. A clear or a config change does not end it |
| **Harness connector** | A program that wraps one kind of harness, named `hc-` and the harness: `hc-codex` |
| **Instance** | One running process of a harness connector, wrapping one session |
| **Client** | Anything connected to an instance |
| **Turn** | One stretch of the agent's work, from what set it off until it stops |
| **Access config** | How the harness reaches a model: which provider, as which account |
| **Session config** | What this one session is to be |

## Conventions

- MUST, MUST NOT, SHOULD, and MAY are as in RFC 2119.
- Types are written in TypeScript. A connector may be written in anything. Each
  type is defined once, and its doc comments are part of the spec.
- `?` on a field means it may be absent. `null` means it is not known, or there
  is none.
- A client ignores a field it does not know. It shows an `is` it does not know
  as unrecognized, and does not act on it.

```ts
/** RFC 3339, in UTC: `2026-01-31T09:30:00Z`. */
type Time = string

/** Any JSON value. */
type Json = null | boolean | number | string | Json[] | { [key: string]: Json }

type JsonSchema = { [key: string]: Json }
```

## How it changes

This spec cannot foresee all that harnesses will do. So it will change, and a
conversation that somebody kept has to stay readable when it does.

- An instance and a conversation each say which version of this spec they are
  in, as `spec`. Versions follow SemVer. From 1.0, a minor version only adds:
  fields, values of `is`, endpoints, options. Before 1.0, any version may
  change anything.
- A name that is dropped is never used again for something else.
- A client that keeps a conversation, or passes it on, keeps what it does not
  know in it.
