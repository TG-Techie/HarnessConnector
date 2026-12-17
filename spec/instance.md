# An instance

An instance is started like any other process, wraps one session, and is gone
when that session ends.

## Starting one

```sh
cd /work/my-project
hc-codex run --id build-7 --access access.json --session session.json --listen unix:/run/build-7.sock
```

| Argument | Gives |
|---|---|
| the working directory | the folder the session works in |
| `--id` | the instance's identity (below) |
| `--access` | a file holding the [access config](config.md#access-config) |
| `--session` | a file holding the [session config](config.md#session-config) |
| `--listen` | where to serve: `unix:PATH`, or `tcp:HOST:PORT`, where port `0` means any free one |

All of these are required, except that a session config with nothing to say may
be left out. An instance MUST NOT look for config anywhere else.

## Its life

1. **It reads its config.** Config it cannot use ends it here, before it
   listens, with exit code 2 and the reason on stderr.
2. **It listens.** The API answers from this moment, so a client can watch the
   harness start, and answer what it asks while starting.
3. **It starts the harness.** The state is `starting` until the harness can
   take a message.
4. **It serves the session,** for as long as that lasts. An idle session is
   not a finished one. An instance never ends for want of work.
5. **It ends when its session ends,** and the session ends when the instance
   does. It is never used for a second session.

While it runs, it prints one line of JSON on stdout at each of these moments,
so that whoever started it needs no connection to know how it went. Anything
meant for a person to read goes to stderr.

```ts
/** One line on stdout. */
type OutputLine = { id: string; at: Time } & (
  /** The API answers. Says nothing yet about the harness. */
  | { is: 'listening'; address: string; spec: string }
  /** The harness has started and can take a message. */
  | { is: 'up' }
  /** The last line. The process exits next. */
  | { is: 'ended'; exit: Exit }
)

/** How a session ended. */
type Exit =
  /** It was told to: `POST /end`, or a signal. Exit code 0. */
  | { is: 'asked' }
  /** The harness ended by itself, without an error. Exit code 0. */
  | { is: 'finished' }
  /** The harness died, or never came up. Exit code 1. */
  | {
      is: 'failed'
      during: 'start' | 'session'
      message: string
      /** The harness's own exit code, or null if it was ended by a signal or cannot be told. */
      harnessExitCode: number | null
      /** The last thing the harness printed, if anything. */
      lastOutput: string | null
    }
```

### Ending

`POST /end`, SIGTERM, and SIGINT all ask an instance to end. It then:

1. ends the harness, and every process the harness started that it can find;
2. sends the last event, `state.changed` with `ended`, to each client;
3. removes the files it made for itself;
4. exits.

An instance that dies without doing this SHOULD take its harness with it. A
harness left running with no instance is a session nobody can see.

### What does not carry over

An instance cannot pick up where another left off. A conversation ends with
its instance. This may change in a later version. For now it removes a whole
class of questions about which instance a conversation belongs to.

## Its identity

The id is given by whoever starts the instance, and is unique to it: a new
instance gets a new id. It is 1 to 128 characters from `A-Z a-z 0-9 . _ -`.
The instance cannot check that nobody else has it, and does not need to. It
uses the id in everything it prints and serves, and in the name of every file
it makes for itself.

Two other ids are easily mistaken for it:

- **The harness's own id for its conversation** is given in `Session` below. It
  belongs to the harness. Some harnesses change it when a session is cleared.
- **The identity of an agent** that lives longer than one instance, or moves
  from one harness to another, belongs to whoever gives it that identity. An
  instance never learns of it. [examples/many.md](examples/many.md) shows the
  two side by side.

```ts
/** `GET /instance`: what stays the same for an instance's whole life. */
type Instance = {
  id: string
  /** The version of this spec it speaks. */
  spec: string
  connector: { name: string; version: string }
  harness: Harness
  startedAt: Time
  /** Absolute. */
  workingDir: string
  /** What this instance can do. A subset of what `describe` lists. */
  capabilities: Capabilities
}

type Harness = {
  /** Lowercase, and the same on every machine: `codex`. */
  name: string
  /** For a person to read: `Codex`. */
  label: string
  /** The installed version, as the harness gives it. Null if it is not installed. */
  version: string | null
}
```

## The session it wraps

What was asked for and what is running are separate facts. The config says
what was asked. `Session` says what is so, and a harness can change that by
itself, such as by falling back to another model.

```ts
/** `GET /session`: what is in effect now. */
type Session = {
  conversation: {
    /** The instance's own id for it. Changes when the session is cleared. */
    id: string
    /** The harness's id for it, if it has one. */
    harnessId: string | null
    startedAt: Time
  }
  /** The model answering now. Null if the harness does not say. */
  model: string | null
  /** Null if the model has none, or the harness does not say. */
  effort: string | null
  /** The approval mode that is on. Null if the harness has none. */
  approvalMode: string | null
  mcpServers: McpStatus[]
}

type McpStatus = { name: string } & (
  | { is: 'starting' }
  | { is: 'connected' }
  /** Somebody has to log in. `url` is where, if the server says. */
  | { is: 'needs-login'; url: string | null }
  | { is: 'failed'; error: string }
)
```

## What the harness reads by itself

The session gets its instructions from two places, and both are guaranteed:

1. the file `AGENTS.md` in the working directory, if there is one;
2. `systemPrompt` in the session config.

Both are part of the session's system prompt, in that order unless the harness
fixes another. A connector whose harness already reads `AGENTS.md` MUST NOT
give it twice.

A harness may read more: settings for the whole machine, instruction files in
other folders, a login it saved earlier. Whether it does is **defined by the
implementation, not guaranteed, and reserved for a later version of this
spec.** A client MUST NOT count on it either way.

## Several on one machine

Any number of instances may run on one machine, of the same connector or of
different ones, in the same folder or in different ones. So an instance MUST
NOT:

- use a fixed port, path, or process name;
- look for other instances, or behave differently because there are some;
- change a file its harness shares between sessions, except to record something
  about this session that the harness needs in order to run it.

This keeps instances apart. It does not keep their harnesses apart: see
[open.md](open.md#harnesses-that-share-a-home-folder).

## Who may connect

An instance does not yet check who a client is
([open.md](open.md#proving-who-a-client-is)). Whoever reaches the address can
read the conversation, send messages, and answer approvals. Until that is
settled:

- A unix socket MUST be created readable and writable by its user only.
- An instance listens on exactly the address it was given, and never on a wider
  one. With `tcp:`, whoever starts it has decided who can reach that address.
  Loopback is not private: every user on the machine can reach it, and often
  every container.
- The instance MUST NOT tell its harness the address, through the environment,
  an argument, or an inherited file descriptor.
