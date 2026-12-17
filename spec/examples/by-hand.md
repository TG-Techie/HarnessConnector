# By hand, from a terminal

One session from start to end, with nothing but a shell and `curl`. The
harness, `demo`, and its models are made up.

## What is this program?

```sh
hc-demo describe
```

<!-- check: Description -->
```json
{
  "spec": "0.4.0",
  "connector": { "name": "hc-demo", "version": "1.2.0" },
  "harness": { "name": "demo", "label": "Demo", "version": "3.1.4" },
  "usageCommand": true,
  "config": {
    "access": {
      "type": "object",
      "additionalProperties": false,
      "required": ["provider", "key"],
      "properties": {
        "provider": { "enum": ["example-ai"] },
        "key": { "type": "object", "description": "Where the key is: {\"env\": NAME} or {\"file\": PATH}" }
      }
    },
    "session": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "model": { "type": "string" },
        "effort": { "type": "string" },
        "approvalMode": { "type": "string" },
        "systemPrompt": { "type": "string" },
        "mcpServers": { "type": "array" },
        "toolRules": { "type": "object" },
        "features": { "type": "object" }
      }
    }
  },
  "capabilities": {
    "delivery": ["interrupt", "next-step", "after-turn", "if-free"],
    "configChange": "continues",
    "withdraw": true,
    "compact": { "guidance": true },
    "clear": true,
    "streaming": true,
    "context": true,
    "terminal": { "input": true }
  },
  "features": { "memory": "off", "subagents": "on", "commands": "always-on" },
  "approvalModes": [
    {
      "id": "careful",
      "label": "Careful",
      "description": "Asks before every change and every command.",
      "edits": "asks",
      "commands": "asks",
      "beyond": "asks"
    },
    {
      "id": "workspace",
      "label": "Workspace",
      "description": "Works freely in the project, and asks before going outside it.",
      "edits": "allowed",
      "commands": "allowed",
      "beyond": "asks"
    }
  ],
  "tools": [
    {
      "name": "sh",
      "from": { "is": "harness" },
      "description": "Run a shell command",
      "input": { "type": "object", "properties": { "cmd": { "type": "string" } } },
      "act": "command"
    },
    {
      "name": "patch",
      "from": { "is": "harness" },
      "description": "Change files",
      "input": null,
      "act": "edit"
    }
  ],
  "itemKinds": []
}
```

There is no `writableDirs` in the session schema, so this harness cannot write
outside the project folder, and a config that asked for it would be refused.

## What can I use?

The schema says access needs a provider and a key. The file says where the key
is, and does not hold it:

```sh
cat > access.json <<'END'
{ "provider": "example-ai", "key": { "env": "EXAMPLE_AI_KEY" } }
END

hc-demo catalog --access access.json
```

<!-- check: Catalog -->
```json
{
  "at": "2026-01-31T09:28:10.000Z",
  "account": { "provider": "example-ai", "id": "acct-5f1c", "label": null },
  "models": [
    {
      "id": "large-2",
      "label": "Large 2",
      "description": "For hard problems",
      "contextWindow": 400000,
      "efforts": [
        { "id": "low", "label": "Low" },
        { "id": "high", "label": "High" }
      ],
      "defaultEffort": "low",
      "accepts": ["image/*"]
    },
    {
      "id": "small-2",
      "label": "Small 2",
      "description": "Quick and cheap",
      "contextWindow": 200000,
      "efforts": [],
      "defaultEffort": null,
      "accepts": []
    }
  ],
  "defaultModel": "small-2",
  "approvalModes": [
    { "id": "careful", "is": "usable" },
    { "id": "workspace", "is": "usable" }
  ],
  "defaultApprovalMode": "careful"
}
```

## Start it

```sh
cat > session.json <<'END'
{ "model": "large-2", "approvalMode": "workspace" }
END

cd ~/projects/parser
hc-demo run --id try-1 --access ~/access.json --session ~/session.json --listen unix:/tmp/try-1.sock
```

```jsonl
{"id":"try-1","at":"2026-01-31T09:30:00.120Z","is":"listening","address":"unix:/tmp/try-1.sock","spec":"0.4.0"}
{"id":"try-1","at":"2026-01-31T09:30:02.480Z","is":"up"}
```

## Watch it

In a second terminal, from now on:

```sh
curl -N --unix-socket /tmp/try-1.sock http://hc/events
```

## Say something

In a third:

```sh
curl --unix-socket /tmp/try-1.sock http://hc/messages -d @- <<'END'
{
  "id": "m1",
  "from": { "is": "user" },
  "parts": [{ "is": "text", "text": "Why does the date test fail? Fix it." }],
  "when": "if-free"
}
END
```

<!-- check: Answer<Message> -->
```json
{
  "position": 12,
  "value": {
    "id": "m1",
    "from": { "is": "user" },
    "parts": [{ "is": "text", "text": "Why does the date test fail? Fix it." }],
    "when": "if-free",
    "sentAt": "2026-01-31T09:31:00.000Z",
    "delivery": { "is": "taken", "at": "2026-01-31T09:31:00.210Z", "turn": "t1", "item": "i1" }
  }
}
```

The second terminal fills up. Shortened:

```sse
id: 9
data: {"position":9,"at":"2026-01-31T09:31:00.200Z","is":"turn.started","turn":{"id":"t1","startedAt":"2026-01-31T09:31:00.200Z","startedBy":{"is":"messages","messages":["m1"]}}}

id: 10
data: {"position":10,"at":"2026-01-31T09:31:00.200Z","is":"state.changed","state":{"since":"2026-01-31T09:31:00.200Z","is":"working","on":{"is":"turn","turn":"t1"}}}

id: 11
data: {"position":11,"at":"2026-01-31T09:31:00.210Z","is":"item.added","item":{"id":"i1","conversation":"c1","thread":"main","turn":"t1","at":"2026-01-31T09:31:00.210Z","settled":true,"is":"message","from":{"is":"user"},"parts":[{"is":"text","text":"Why does the date test fail? Fix it."}],"message":"m1"}}

id: 19
data: {"position":19,"at":"2026-01-31T09:31:09.000Z","is":"item.added","item":{"id":"i3","conversation":"c1","thread":"main","turn":"t1","at":"2026-01-31T09:31:09.000Z","settled":false,"is":"tool","tool":"sh","by":"agent","input":{"cmd":"npm test -- dates"},"act":{"is":"command","command":"npm test -- dates","workingDir":null},"progress":{"is":"running","since":"2026-01-31T09:31:09.000Z"}}}

id: 20
data: {"position":20,"at":"2026-01-31T09:31:12.400Z","is":"item.changed","item":{"id":"i3","conversation":"c1","thread":"main","turn":"t1","at":"2026-01-31T09:31:09.000Z","settled":true,"is":"tool","tool":"sh","by":"agent","input":{"cmd":"npm test -- dates"},"act":{"is":"command","command":"npm test -- dates","workingDir":null},"progress":{"is":"failed","at":"2026-01-31T09:31:12.400Z","output":[{"is":"text","text":"expected 2026-01-31, got 2026-01-30","format":"plain"}],"exitCode":1}}}
```

## It asks

To fix the test it wants a package, and the network is outside the project.

```sse
id: 31
data: {"position":31,"at":"2026-01-31T09:32:40.000Z","is":"prompt.raised","prompt":{"id":"p1","raisedAt":"2026-01-31T09:32:40.000Z","thread":"main","item":"i7","askedBy":{"is":"harness"},"is":"approval","title":"Run a command that needs the network?","act":{"is":"command","command":"npm install tzdata","workingDir":null},"reason":"The test needs time zone data.","options":[{"id":"yes","label":"Yes","effect":{"is":"allow","for":"once"}},{"id":"always","label":"Yes, and do not ask again for npm install","effect":{"is":"allow","for":"always"}},{"id":"no","label":"No","effect":{"is":"deny","then":"continues"}}]}}

id: 32
data: {"position":32,"at":"2026-01-31T09:32:40.000Z","is":"state.changed","state":{"since":"2026-01-31T09:32:40.000Z","is":"halted","by":{"is":"prompt","prompts":["p1"]},"turn":"t1"}}
```

```sh
curl --unix-socket /tmp/try-1.sock http://hc/prompts/p1/answer \
  -d '{ "option": "no", "note": "Use what Node has built in." }'
```

<!-- check: Answer<Resolution> -->
```json
{
  "position": 34,
  "value": {
    "at": "2026-01-31T09:33:05.000Z",
    "is": "answered",
    "answer": { "option": "no", "note": "Use what Node has built in." }
  }
}
```

## It finishes

```sse
id: 58
data: {"position":58,"at":"2026-01-31T09:34:30.000Z","is":"turn.ended","turn":{"id":"t1","startedAt":"2026-01-31T09:31:00.200Z","startedBy":{"is":"messages","messages":["m1"]}},"outcome":{"is":"done"},"tokens":{"input":48210,"cached":39000,"output":1904}}

id: 59
data: {"position":59,"at":"2026-01-31T09:34:30.000Z","is":"state.changed","state":{"since":"2026-01-31T09:34:30.000Z","is":"idle"}}
```

## End it

```sh
curl --unix-socket /tmp/try-1.sock http://hc/end -X POST
```

The first terminal prints its last line, and the prompt comes back with exit
code 0:

```jsonl
{"id":"try-1","at":"2026-01-31T09:40:00.000Z","is":"ended","exit":{"is":"asked"}}
```
