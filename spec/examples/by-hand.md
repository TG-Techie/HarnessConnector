# A session by hand

One session from start to end, with a shell and `curl`. The harness, `demo`, and
its models are made up.

## What can it do?

```sh
echo '{ "provider": "example-ai", "key": { "env": "EXAMPLE_AI_KEY" } }' > access.json
hc-demo describe --access access.json
```

<!-- check: Description -->
```json
{
  "spec": "0.5.0",
  "connector": { "name": "hc-demo", "version": "1.0.0" },
  "harness": { "name": "demo", "label": "Demo", "version": "3.1.4" },
  "config": {
    "access": { "type": "object", "required": ["provider", "key"] },
    "session": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "model": { "type": "string" },
        "effort": { "type": "string" },
        "approvalMode": { "type": "string" },
        "systemPrompt": { "type": "string" },
        "mcpServers": { "type": "array" },
        "features": { "type": "object" }
      }
    }
  },
  "models": [
    { "id": "large-2", "label": "Large 2", "contextWindow": 400000, "efforts": ["low", "high"] },
    { "id": "small-2", "label": "Small 2", "contextWindow": 200000, "efforts": [] }
  ],
  "approvalModes": [
    { "id": "careful", "label": "Careful", "description": "Asks before every change and command." },
    { "id": "workspace", "label": "Workspace", "description": "Works freely in the folder, and asks before reaching outside it." }
  ],
  "features": ["memory", "commands"],
  "tools": [
    { "name": "sh", "from": { "is": "harness" }, "description": "Run a command", "act": "command" },
    { "name": "patch", "from": { "is": "harness" }, "description": "Change files", "act": "edit" }
  ],
  "itemKinds": [],
  "options": { "delivery": ["next-step", "after-turn"], "clear": true, "terminal": true }
}
```

## Start it

```sh
echo '{ "model": "large-2", "approvalMode": "workspace" }' > session.json
cd ~/projects/parser
hc-demo run --id try-1 --access ~/access.json --session ~/session.json --listen unix:$HOME/try-1.sock
```

In a second terminal, follow what happens:

```sh
curl -N --unix-socket ~/try-1.sock http://hc/events
```

## Say something

In a third:

```sh
curl --unix-socket ~/try-1.sock http://hc/messages --json '{
  "id": "m1",
  "from": { "is": "user" },
  "parts": [{ "is": "text", "text": "Why does the date test fail? Fix it." }],
  "when": "after-turn"
}'
```

<!-- check: Message -->
```json
{
  "id": "m1",
  "from": { "is": "user" },
  "parts": [{ "is": "text", "text": "Why does the date test fail? Fix it." }],
  "when": "after-turn",
  "delivery": { "is": "taken", "at": "2026-01-31T09:31:00Z", "turn": "t1" }
}
```

The second terminal shows the work:

```sse
data: {"at":"2026-01-31T09:31:00Z","is":"turn","turn":{"id":"t1","startedAt":"2026-01-31T09:31:00Z","startedBy":"message","ended":null}}

data: {"at":"2026-01-31T09:31:09Z","is":"item","item":{"id":"i3","at":"2026-01-31T09:31:09Z","turn":"t1","subagent":null,"is":"tool","tool":"sh","input":{"cmd":"npm test -- dates"},"act":{"is":"command","command":"npm test -- dates"},"result":{"is":"running"}}}

data: {"at":"2026-01-31T09:31:12Z","is":"item","item":{"id":"i3","at":"2026-01-31T09:31:09Z","turn":"t1","subagent":null,"is":"tool","tool":"sh","input":{"cmd":"npm test -- dates"},"act":{"is":"command","command":"npm test -- dates"},"result":{"is":"failed","output":[{"is":"text","text":"expected 2026-01-31, got 2026-01-30"}]}}}
```

## It asks

```sse
data: {"at":"2026-01-31T09:32:40Z","is":"prompt","prompt":{"id":"p1","at":"2026-01-31T09:32:40Z","subagent":null,"is":"approval","title":"Run a command that needs the network?","act":{"is":"command","command":"npm install tzdata"},"options":[{"id":"1","label":"Yes","effect":"allow-once"},{"id":"2","label":"No","effect":"deny"}]}}
```

```sh
curl --unix-socket ~/try-1.sock http://hc/prompts/p1/answer --json '{ "option": "2" }'
```

It goes on without the package, replies, and is done:

```sse
data: {"at":"2026-01-31T09:34:29Z","is":"item","item":{"id":"i9","at":"2026-01-31T09:34:29Z","turn":"t1","subagent":null,"is":"message","from":{"is":"agent"},"parts":[{"is":"text","text":"The test assumed UTC. I fixed the parser and left the test as it was. All 41 pass."}],"message":null}}

data: {"at":"2026-01-31T09:34:30Z","is":"turn","turn":{"id":"t1","startedAt":"2026-01-31T09:31:00Z","startedBy":"message","ended":{"at":"2026-01-31T09:34:30Z","how":"done"}}}
```

## Talk on

```sh
curl --unix-socket ~/try-1.sock http://hc/messages --json '{
  "id": "m2",
  "from": { "is": "user" },
  "parts": [{ "is": "text", "text": "Good. Add a test for a leap second too." }],
  "when": "after-turn"
}'
```

It is the same conversation, and the agent knows what "too" means. If it sets
off in the wrong direction, `curl -X POST --unix-socket ~/try-1.sock
http://hc/interrupt` stops it, and the next message corrects it.

## Keep it

```sh
curl --unix-socket ~/try-1.sock 'http://hc/conversation?limit=all&records=true' > try-1.json
```

The file holds what was said and done, what the harness itself recorded, and
which version of this spec it is written in. It can be read without the
instance. Files that it names by path are not in it.

## End it

```sh
curl -X POST --unix-socket ~/try-1.sock http://hc/end
```

The first terminal has its prompt back, and the exit code is 0.
