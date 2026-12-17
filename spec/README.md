# Harness connectors: the spec

Draft 3, proposed on 2026-12-17 for review. The words MUST, MUST NOT, SHOULD
and MAY are as in RFC 2119.

A **harness connector** is a process that runs one agent harness, such as
Claude Code or Codex, and makes it uniform: the same states, prompts, commands
and events, whatever runs underneath. The system that uses one is its
**owner**. This document is everything a connector and its owner share. A
connector built to it works for any owner, and an owner built to it works with
any connector.

`schema/` holds every shape here as zod, with a JSON Schema generated from it.
`host/` is the connector's side of the wire for one written in TypeScript,
`client/` is the owner's, and `conformance/` holds the tests every connector
passes. `fake/` is a scripted connector those tests run against.

## 1. Parts, and what goes where

### 1.1 Parts

- **Harness:** the program an agent runs on, unmodified.
- **Connector:** one running process that runs sessions of one harness. It is
  the only code that knows that harness. One connector program MAY run as many
  connectors, each started with its own connector config: Claude Code at two
  providers, say.
- **Owner:** the system that runs connectors and calls them. It owns all of an
  agent that outlives a run.
- **Session:** one run of the harness for one agent, from start to exit. It is
  named by the agent id the owner gives at start. A connector runs at most one
  session per agent.
- **Conversation:** the harness's own id for one conversation, such as a
  Claude Code session id or a Codex thread id. A session can pass through
  several, since a clear starts a new one. The owner keeps them and passes one
  back to resume.
- **Place:** where a session's harness runs, such as the connector's own
  machine, a container or a microVM. The owner makes it (§6.6).

### 1.2 What goes where

| What | What it holds | Set by | Read by | Travels |
|---|---|---|---|---|
| Connector config | How this connector runs its harness: where it keeps state, which provider it sends inference to, and where that provider's key comes from | whoever runs the connector | the connector, at its start | never on the wire |
| Owner's registry | Each connector the owner uses: the id the owner gives it, and its endpoint | the owner | the owner | never on the wire |
| Declaration | What this connector offers: its harness, its modes, the schema of a start config, its behaviors, what it reads and reports, and which parts of a given it can use | the connector, from its harness and its connector config | the owner | `connector.describe` (§3) |
| Models | What a start may run, live | the connector | the owner | `connector.models` (§6.1) |
| Start config | One start's choices: model, effort, mode, folders | the owner, against the declared schema | the connector | `session.start` (§6.2) |
| Given | What the owner provides one start: a place, an inference route, tool servers and their rules, instructions, and environment | the owner | the connector | `session.start` (§6.6) |
| What happened | States, readings, events, and conversation items | the connector, from what it observes | the owner | the stream (§7) |
| Records | Agent ids and names, conversation timelines, every item the stream carried, and everything the owner builds on them | the owner | the owner | never on the wire |

Control flows one way. The owner calls; the connector answers and streams.

- A connector never calls its owner, never reads the owner's files, and never
  learns the id its owner gives it.
- The owner never reads the connector config or the harness's files. What it
  knows of a harness comes from the declaration, the models and the stream.

### 1.3 Who decides what

A connector is the unit of configuration and state. It runs its harness,
renders the start config and the given into the harness's own terms,
instruments the harness, and turns what it sees into §4, §5 and §7. It holds
no record of its own that an owner needs once a session is gone.

The owner decides everything else:

- **Identity:** which connectors exist, the id of each, and which agent runs on
  which.
- **The place and its edge:** mounts, network, what a harness can reach, and
  keeping the channel closed (§2 rule 3).
- **Rules:** who may do what, which folders an agent may start in, what each
  tool may do, the instructions an agent starts with, and which prompts are
  answered without a person.
- **Credentials for the routes it gives:** the owner adds the key at the far
  end of a route, and adds the caller's identity on a tool call.

The rule for keys is that whoever names a route names its key. A connector
whose connector config names an inference route also names where that route's
key comes from. It then takes no given route and no place (§3), so the key
never enters a place the harness shares.

### 1.4 Running a connector

A connector program is started with two arguments:
`--config <path> --listen <path>`.

- The first is its connector config, whose format the program documents. A
  secret appears there only as its source, never as its value.
- The second is the unix socket to listen on. The owner chooses it and puts
  it in its registry.

How the owner keeps the process running is the owner's affair. A connector
outlives its owner's connection to it (§8 rule 5).

Each connector program is a project of its own. It depends on this spec as a
package and on its harness, and it imports nothing of any owner. It can
therefore move into a repository of its own unchanged.

## 2. The wire

1. JSON-RPC 2.0 over WebSocket, one message per frame.
2. The endpoint is a unix socket, created at mode 0600, which no harness
   sandbox mounts. A loopback TCP port is not private: a container on the same
   machine can usually reach the host's loopback. Reaching a connector across
   a network is not specified here.
3. Nothing inside the harness's sandbox may reach the endpoint, or the channel
   between the connector and its harness. A harness that can write to either
   can answer its own prompts. The channel is the harder half: with
   `docker exec -i`, a second process in a container wrote into the harness's
   stdin through `/proc/<pid>/fd/0`. So the connector runs outside the place,
   and the place keeps the channel closed or refuses to run the harness
   (§6.6).
4. UTF-8 JSON with camelCase keys. A `Time` is RFC 3339 in UTC to the
   millisecond. Ids are strings. Bytes are base64.
5. `initialize` comes first, and each side states the spec version it speaks
   (semver). The connector's answer names its harness too. A different major
   version is refused `not-offered`. Before an accepted `initialize`, every
   other call is a JSON-RPC error. A minor version only adds, and a reader
   ignores fields it does not know.
6. Closed values, such as `SessionState.is` and the codes of §6.4, change only
   with a major version. Open values, such as an item's `kind` or a harness's
   own codes, come through whole.
7. No secret goes in a message, an argv or a log.
8. The connector sends a WebSocket ping at least every 25 s. An owner that
   hears nothing for 75 s replaces the connection.

## 3. The declaration

`connector.describe` answers what the connector offers. An owner decides what
to offer from this, never from a harness's name.

```
Declaration = {
  harness: string,           // 'claude-code', 'codex': the program
  label: string,             // 'Claude Code': the program, as a person reads it
  harnessVersion: string,
  spec: string,              // semver
  config: JsonSchema,        // the start config's schema
  permissionModes: Mode[],
  states: {[is: string]: JsonSchema},  // each state's detail
  commands: {'session.send', 'session.stop': {when: When[]}},
  behaviors: {[name: string]: {
    input: JsonSchema, in: Is[], when: When[], answer: JsonSchema}},
  reads: {screen, tools, items, models: boolean},
  readings: {context, cache, background, usage: boolean},
  takes: {inference: Wire[], toolTransports: ('stdio' | 'http')[],
    toolDecisions: boolean, instructions: boolean, places: boolean},
  presenters?: {[tool: string]: Presenter} }
Wire = 'anthropic' | 'responses' | 'chat'
Mode = {value: string, label: string, blurb: string, dangerous: boolean}
Presenter = {summary?: jq, body?: {schema: 'kv' | 'diff', jq: jq},
  icon?: string, result?: 'content' | 'acknowledgement' | 'terminal'}
```

- The declaration names no connector. Two connectors of one program may
  declare the same thing, and the owner tells them apart by the ids it gave
  them.
- A state missing from `states` is one the connector never reports.
- `takes` says which parts of a given (§6.6) the harness can use: the request
  formats it can send inference in, the tool server transports it can run,
  whether it can take a decision per tool, instructions as text, and a place.
  A given it cannot use is refused `bad-input`, never dropped. A connector
  whose connector config names an inference route declares `inference: []`
  and `places: false` (§1.3).
- `commands` and each behavior list the `when` values they take (§6.3).
- Permission modes use one vocabulary on every harness: `acceptEdits`,
  `auto`, `plan`, `dontAsk`, `manual`, `bypassPermissions`. Each connector
  maps them to what means the same in its harness, and declares only the ones
  it offers. `bypassPermissions` is declared `dangerous`, and no other mode
  is.
- A start config MUST give `provider`, `model`, `effort`, `permissionMode`,
  `folders` and `contextWindow` these names wherever the harness has them. It
  MUST give `chrome` and `computerUse` these names for the browser and for
  computer use, which are off unless asked for. Whatever only one harness has
  goes under its name, such as `claudeCode.isolation`.
- `folders` is `[{path, access: 'read' | 'write'}]`: folders beyond the
  workspace that the agent may read, or read and write.
- `contextWindow` is the window a start runs a model at, for a model listed
  with a `maxContextWindow` (§6.1). It is no larger than that maximum. Absent,
  the model's own `contextWindow` applies.
- What an owner chooses from is the connector's to say. The modes are in the
  declaration. The models, and each model's efforts, are in
  `connector.models` (§6.1), live. Efforts use one vocabulary where the
  harness has the same: `low`, `medium`, `high`, `xhigh`, `max`.
- A start whose `model` the harness does not serve, or whose `effort` its
  model does not take, is refused `bad-input`. A start that the harness ran on
  another model or effort than it was given fails.
- `presenters` says how an owner draws a tool's calls, keyed by the tool name
  its items carry (§7), so that an owner draws every harness's tools without
  knowing any of them.
  - Each `jq` is an expression over the call's input. `summary` gives its one
    line. `body` gives the call opened, either as labelled values (`kv`, an
    object) or as a change (`diff`, `{before, after}`).
  - An expression MUST use only paths, indexes, pipes, `//`, string
    interpolation, object construction, `if`, `split`, `join`, `last` and
    `length`. An owner falls back to a generic card for an expression it
    cannot evaluate, or whose value does not fit.
  - `icon` is one of `PRESENTER_ICONS` in `schema/`. Any other draws a
    generic symbol.
  - `result` is what the call's output is: `content` to read (the default),
    an `acknowledgement` of what the input already says, or `terminal` output
    with its styling.
  - A tool not named gets the generic card, and every card still opens to the
    call's raw input and output.

## 4. States

A session is in exactly one state.

```
SessionState = {since: Time, observedAt: Time, detail?: Json} & (
  | {is: 'off', why: 'stopped' | 'exited' | 'failed',
     code?: int, screen?: string}
  | {is: 'starting', resuming: boolean}
  | {is: 'idle', queued: int}
  | {is: 'working', on: 'turn' | 'compaction',
     percent?: number, status?: string}
  | {is: 'waiting', prompt: Prompt}
  | {is: 'stuck', why: 'throttled' | 'account' | 'error',
     until?: Time, error?: string}
  | {is: 'unknown', why: string} )
```

- **At rest** is `idle` with `queued: 0`. It is the only state in which
  `when: 'refuse'` acts (§6.3).
- `off` carries the exit code and the last screen, where there was one. A
  session absent from a snapshot (§7) is not running.
- `starting` lasts from the start call until the connector can read the
  harness. A dialog the harness raises before then, such as a folder trust
  gate, is `waiting` with a prompt at `stage: 'launch'`.
- `working.status` is the harness's own status line, verbatim.
- `stuck` means a message would not help. The session is throttled until a
  reset, has an account problem, or stopped on an API error, whose text is in
  `error`.
- `unknown` means the connector cannot tell. It says why and never guesses. A
  read that failed is `unknown`, never `idle`.

Beside the state, where declared:

- `context`: `{used, window}`, in tokens.
- `cache`: `{lastRequestAt, lifeSeconds}`.
- `background`: `[{id, since, kind: 'shell' | 'agent' | 'wake' | string,
  label}]`. A wake set for later, such as a scheduled prompt, is one. It dies
  with the process.
- `usage`: `{provider, windows: [{name, usedPercent, resetsAt}]}`.

## 5. Prompts

```
Prompt = {
  id: string,                // one occurrence
  stage: 'launch' | 'session',
  kind: 'approval' | 'question' | 'dialog' | 'draft' | 'unrecognized',
  title: string, body?: string,
  options: Option[],         // empty when unrecognized
  declines?: string }        // the option that turns it down
Option = {id: string, label: string,
  effect: 'allow-once' | 'allow-always' | 'deny' | 'cancel'
        | 'answer' | 'submit' | 'discard'}
```

- The same dialog standing again after it fell is a new occurrence, with a new
  id.
- A `draft` is text standing in the harness's input that the harness did not
  take, with `submit` and `discard` as its options. A harness with no input
  box never raises one.
- `unrecognized` means the harness says it is waiting and the connector cannot
  read what on. It is reported and never answered.
- Declining a `launch` prompt ends the session.
- A connector never answers a prompt on its own. Which prompts are answered
  without a person is the owner's rule. Answering safely is the connector's
  (§6.2 rule 3).

## 6. Methods

### 6.1 Reads

| Method | Answer |
|---|---|
| `connector.describe` | the Declaration |
| `connector.sessions` | `[{agent, state, conversation?, readings}]` for every session it runs or can see. One it did not start is listed under the name it runs under. |
| `connector.models {provider?, given?}` | `{models: [Model], default: id \| null}`: what a start may run, and what it runs when it names none |
| `connector.preview {config, given, resume?}` | `{command: string[]}`: what a start would run, with secrets named and not shown |
| `session.screen {agent}` | the terminal's text, where declared |
| `session.tools {agent}` | `{servers: [{name, status: 'connected' \| 'not-connected' \| 'pending'}]}` or `{unreadable: string}` |
| `session.delivery {agent, text}` | `{delivery: 'committed' \| 'queued' \| 'absent'}`: where the harness's record or queue holds `text`. It takes the text because that is what a record holds; a connector keeps no record of its own to map an id. |
| `conversation.items {conversation, after?, limit, given?}` | `{items: Item[], next?}`: a conversation's items from the harness's own record, for one the owner did not keep as it streamed (§7). A session that is off is read in the place its `given` names, which holds its files. |

```
Model = {id, label?, blurb?, family?: {name, tracks?: true},
  contextWindow?, maxContextWindow?, loadsAtStart?: true, provider?,
  efforts: {values: [{value, label, blurb?}], default: value | null} | null}
```

- A model is a release in a family, where the harness has families. A
  family's models are listed together, newest first, led by the one that
  `tracks` the family. That one's id names the family, and a start on it runs
  the family's newest release.
- `blurb` is what the model is for, in the harness's words.
- `maxContextWindow` is given where a start may run the model at less, as a
  local server serves a model at the length it loaded it with. `loadsAtStart`
  means nothing serves the model yet, so a start loads it first.
- A harness that runs at more than one provider tags each model with its
  `provider`. An effort's `default` is null where the harness does not say
  which it runs at.

A read that runs the harness when no session does, such as `connector.models`,
or `conversation.items` for a session that is off, runs it as its `given`
says: in its place, on its inference route. With no given, it runs the harness
where the connector runs.

### 6.2 Commands

| Method | Input | `ok` carries |
|---|---|---|
| `session.start` | `agent, folder, config, given, resume?: {conversation}` | `{conversation, state}` |
| `session.stop` | `agent, when` | `{code?}` |
| `session.send` | `agent, text, deliveryId?, when` | `{delivery: 'committed' \| 'queued' \| 'unrecorded'}` |
| `session.interrupt` | `agent` | `{halted: 'turn'}` or `{halted: 'prompt', prompt}` |
| `session.answer` | `agent, prompt, option, text?` | `{}` |
| `session.invoke` | `agent, behavior, input, when` | the behavior's declared answer |

1. **A start is verified.** `session.start` answers only once it sees the
   session `idle`, `working`, `waiting` or `stuck`. A stuck session runs, and
   a behavior such as a clear may mend it. If the harness died first, the
   start fails with what the harness printed.
   - Before it spawns, the connector makes whatever its harness needs to start
     unattended in that folder, such as a trust or tool-approval entry. It
     writes only entries for that folder, and nothing that changes the harness
     anywhere else.
   - It renders the given (§6.6). It adds only what its connector config asks
     for, and never a route, tool server, variable or instructions file of its
     own choosing.
2. **A send happens once.** An owner gives a `deliveryId` to a message it may
   retry. Given one, the send first reads the harness's own record and queue.
   A message already there is answered from them, and nothing is typed.
   - The match is by what the record holds. A harness that records the id
     itself is matched by id. A harness whose record holds only text is
     matched by text. An owner that means one text twice, as two messages,
     leaves `deliveryId` off or makes the texts differ.
   - `committed` means the harness's record shows it taken; `queued`, that the
     harness's own queue holds it; `unrecorded`, that the input let go of it
     and the record does not show it.
   - The text arrives as the user's own words, never as a paste.
3. **An answer goes to the standing occurrence only.** The connector reads the
   harness fresh. If `prompt` is not the occurrence standing, or the option no
   longer means what it did, it refuses `prompt-gone` and sends nothing.
4. **One write at a time, whole.** A write into a session holds it from its
   first read to its settle, and a second write waits.
5. **Decisions read fresh.** Every decision to act reads the harness at that
   moment, never the last published state, which can be up to a poll old.

### 6.3 When

`when` says what to do about a session that is not at rest. It is required
wherever it is taken, with no default.

```
When = 'refuse' | 'queue' | 'steer' | 'interrupt'
```

- `refuse`: act only at rest, read fresh, and judged again on the read that
  decides the act. Otherwise refuse `state`.
- `queue`: hand it to the harness's own queue now. The harness takes it after
  the turn, or within it if the harness chooses.
- `steer`: put it into the running turn now.
- `interrupt`: end the turn first, then act.

Each command and behavior declares the values it takes. A value it does not
declare is refused `not-offered`, never queued silently. Waiting for rest, and
holding a message for a later turn, are the owner's: it watches the stream and
calls with `refuse` once it sees rest.

### 6.4 Answers and refusals

```
Answer  = {ok: Json} | {refused: Refusal}
Refusal = {code: string, message: string, detail?: Json}
```

Every method answers this way, reads included. A JSON-RPC error means the
machinery failed (a spawn, the harness, the socket), not that the call was
turned down.

| Code | When |
|---|---|
| `not-found` | no such session or conversation |
| `not-offered` | not declared |
| `bad-input` | fails the declared schema, a folder that is not one, a model or effort the harness does not serve (§3), or a given the harness cannot use |
| `state` | the state does not allow it now; `detail.state` is the state read |
| `prompt-gone` | the prompt answered no longer stands |
| `unreadable` | a read the call decides on failed, and nothing was done |

A harness's own codes go under its name, with the facts in `detail`, such as
`claude-code.submit-not-taken`.

### 6.5 Shared behaviors

A behavior named here means the same on every connector that declares it, so
an owner may act on it without knowing the harness (`ClearInput`,
`ClearAnswer` and `CompactInput` in `schema/`). A connector that has no such
thing declares nothing, and the owner refuses `not-offered` before it sends
anything. The owner never sends the harness's own spelling as a message.

- `clear`, input `{}`: the session goes on in a new, empty conversation, on
  the settings it ran. It answers `{conversation}`, the new one, and the
  stream says `conversation.changed` with `why: 'cleared'`.
- `compact`, input `{guidance?}`: the harness compacts the conversation in
  place, and keeps what `guidance` names. A harness that cannot be told what
  to keep declares an input without `guidance`, so a compaction given some is
  refused `bad-input` and never run without it. It answers `{}` once the
  compaction has begun. The state is `working` on `compaction` while it runs,
  `compacted` says it ended, and the conversation holds an item of kind
  `summary` for it.

### 6.6 What the owner gives

```
Given = {
  place?: Place,
  inference?: {url: string, wire: Wire},
  tools: Tool[],
  instructions?: string,
  env: {[name: string]: string} }
Tool = {name: string,
  decisions?: {[tool: string]: 'allow' | 'ask' | 'deny'},
  timeouts?: {startup: number, call: number}} & (
  | {transport: 'stdio', command: string[],
     env: {[name: string]: string}, envFrom: string[]}
  | {transport: 'http', url: string} )
Place = {command: string[]}
```

1. Every address, path and command in the given is as the harness sees it
   from inside its place. The owner made the place, so the owner composes
   them; the connector translates none.
2. `inference`, when given, is where every model request goes, in `wire`'s
   format. The far end adds the key, so the harness holds none. Absent, the
   harness uses the route its connector config names, or, with none, its own
   provider and login where it runs.
3. `tools` are the tool servers this start adds, each rendered in the
   harness's own form.
   - `decisions` names what a tool may do: `allow` runs it without asking,
     `ask` asks, and `deny` turns it off. A tool not named takes the
     harness's default. A rule the harness cannot keep, such as a pattern,
     the owner resolves before the start, or refuses.
   - `timeouts`, when given, are the seconds the harness waits for the server
     to start, and for one call. Absent, the harness's own apply.
4. `instructions`, when given, is the whole text the agent starts with. The
   connector puts it where the harness takes instructions, and turns off the
   harness's own search for instruction files. Absent, the harness finds its
   own.
5. `env` goes into the harness's environment, and on to each stdio tool
   server that names a variable in `envFrom`. No secret goes here: everything
   in the place can read it.
6. A **place** is a program the owner names. The connector runs
   `[...place.command, '--env', 'K=V', …, '--', ...argv]` as the harness's
   process, with one `--env` flag per entry of `env`, since a place cannot
   tell the given environment from the one it inherits. Its stdin and stdout
   are the channel. The place program:
   - makes the place, runs `argv` inside it with stdin and stdout passed
     through, and writes only its own messages to stderr;
   - refuses, exiting non-zero before `argv` runs, if it cannot keep the
     channel closed (§2 rule 3);
   - on SIGTERM, ends `argv`;
   - once `argv` ends, takes the place down and exits with `argv`'s code.

   `argv[0]` names the harness's program. A place may run its own install of
   it, at the declared `harnessVersion`. With no place, `argv` runs where the
   connector does, with no edge. The connector holds the place program so
   that it outlives the connector's restarts (§8 rule 5).

## 7. The stream

`stream.subscribe {agents?}` answers `{subscription}`. Entries follow as
`stream.entry` notifications, `{subscription, epoch, seq, entry}`, and each
entry names what it is in `type`.

- The first entry is a `snapshot`: every session's state and readings.
- `epoch` changes when the connector restarts, and `seq` numbers a
  subscription's entries from 0, the snapshot. An owner that sees a new epoch
  or a gap treats its picture as stale and subscribes again.
- Nothing is replayed across a disconnect. States come back in the snapshot,
  and items through `conversation.items`. Records are the owner's.

A state entry carries a whole current value, and a later one replaces it. An
event is something that happened, and nothing undoes it. Between two
snapshots, working, idle and working again looks like nothing happened, yet a
turn ended; events are what an owner acts on.

| State entry | Carries |
|---|---|
| `state` | agent, SessionState |
| `context`, `cache`, `background`, `usage` | agent, the reading |

| Event | Carries |
|---|---|
| `started` | agent, conversation, resuming |
| `conversation.changed` | agent, conversation, why: `cleared`, `forked`, or open |
| `exited` | agent, code?, screen? |
| `turn.started` | agent, turn |
| `turn.ended` | agent, turn, outcome: `done`, `interrupted`, or `error` |
| `prompt.raised` | agent, Prompt |
| `prompt.resolved` | agent, prompt, how: `answered` or `gone`, option? |
| `message.delivered` | agent, deliveryId, delivery |
| `compacted` | agent, conversation |
| `item.added`, `item.changed` | agent, conversation, Item |
| `unrecognized` | agent?, where, raw |

```
Item = {
  id: string, at: Time, turn?: string,
  speaker: 'user' | 'agent' | 'system',
  kind: 'text' | 'thinking' | 'tool-call' | 'tool-result' | 'message'
      | 'summary' | 'attachment' | 'notice' | 'scheduled' | string,
  text?: string,
  tool?: {name, input?, output?, error?},
  raw: string }
```

- `raw` is the harness's own record of the item, whole. An owner SHOULD keep
  every item it receives, raw and normal form together, so that nothing the
  harness wrote is lost to the normal form, and the normal form can be made
  again when this spec changes. `conversation.items` fills in only what the
  owner never received.
- A changed item comes again, whole, under the same id.
- A turn's start is never dropped, whatever started it. A scheduled prompt is
  an item of kind `scheduled`.
- Thinking with no readable text is not an item.
- `message` is an item the harness itself marks as sent by another session.

## 8. How a connector behaves

1. It reads state from what it observes, such as a process, a file, a screen
   or a server's events, never from what it last did. It is the only writer of
   a session's state.
2. What it does not recognize it reports whole, as `unrecognized`. If that
   leaves the state unclear, the state is `unknown`. So a harness that changes
   its format gets noticed instead of misread.
3. It cleans up after itself. Words a stopped send left in an input box are
   its to clear, and a session that died is reported `exited`, with its last
   screen.
4. What only its harness has goes in a state's `detail`, or in a behavior
   under its own name, such as `claude-code.key`.
5. It outlives its owner's connection. An owner that drops mid-turn changes
   nothing, and the turn finishes. A restart of the connector leaves its
   sessions running for the next process to hold.
6. It assumes no other connector, owner or deployment. Two connectors of one
   program on one machine keep their state, processes and names apart, as
   their connector configs say.

## 9. Conformance

`conformance/suite.ts` holds the tests every connector runs against itself
over the wire, and `conformance/client.ts` checks each answer and entry
against the schema before a test sees it. A connector's own tests call
`conformanceSuite(name, fixture)`.

The fixture starts and stops the connector and drives its harness. It
provides:
- a folder and a start config to start in;
- a start config on which the harness dies at launch;
- a message on which the harness works for a given time;
- a message on which it waits on a prompt;
- a way to kill it.

The tests:

- `initialize` refuses another major version;
- a start is answered only once the session is seen, and a harness that dies
  at launch fails it;
- a send repeated with one `deliveryId` goes in once;
- `refuse` is refused while working;
- an answer to a stale prompt id is `prompt-gone`, and nothing is sent;
- an owner dropped mid-turn leaves the turn to finish;
- a connector restart gives a new epoch, and a killed harness is absent from
  the next snapshot;
- two connectors of one program, with different connector configs, run side
  by side without seeing each other's sessions.

They run against `fake/`, whose `connector.ts` runs `harness.ts`, a scripted
harness in tmux. Its cues are messages: `work <ms>`, `ask <title>` (a prompt
with options `yes` and `no`), and `die <code>`. A start config of
`{dieOnLaunch: true}` kills it at launch. So the tests are checked against
something other than the connectors they test.
