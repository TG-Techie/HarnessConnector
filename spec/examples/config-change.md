# Changing the model in the middle of a session

A session started on a small model. The problem turned out to be hard.

## Read the config, change it, send it whole

<!-- check: Answer<Config> -->
```json
{
  "position": 410,
  "value": {
    "access": { "provider": "example-ai", "key": { "env": "EXAMPLE_AI_KEY" } },
    "session": { "model": "small-2", "approvalMode": "workspace", "toolRules": { "sh": "ask" } }
  }
}
```

`PUT /config` takes all of it, so the client changes the model and sends back
the rest as it was. Leaving `toolRules` out would remove the rule.

<!-- check: ConfigChange -->
```json
{
  "access": { "provider": "example-ai", "key": { "env": "EXAMPLE_AI_KEY" } },
  "session": {
    "model": "large-2",
    "effort": "medium",
    "approvalMode": "workspace",
    "toolRules": { "sh": "ask" }
  },
  "when": "if-free"
}
```

## Refused, with nothing changed

<!-- check: Failure -->
```json
{
  "error": {
    "code": "bad-input",
    "message": "session.effort: large-2 has no effort \"medium\". It has \"low\" and \"high\"."
  }
}
```

The session is still running on `small-2`. Nothing was stopped in order to
find out.

## Accepted

With `"effort": "high"`, the instance ends the harness's process and starts
another. Everyone connected sees:

```sse
id: 412
data: {"position":412,"at":"2026-01-31T16:00:00.000Z","is":"state.changed","state":{"since":"2026-01-31T16:00:00.000Z","is":"reconfiguring"}}

id: 413
data: {"position":413,"at":"2026-01-31T16:00:03.100Z","is":"config.changed","config":{"access":{"provider":"example-ai","key":{"env":"EXAMPLE_AI_KEY"}},"session":{"model":"large-2","effort":"high","approvalMode":"workspace","toolRules":{"sh":"ask"}}}}

id: 414
data: {"position":414,"at":"2026-01-31T16:00:03.100Z","is":"session.changed","session":{"conversation":{"id":"c1","harnessId":"3f0a","startedAt":"2026-01-31T15:10:00.000Z"},"model":"large-2","effort":"high","approvalMode":"workspace","mcpServers":[]}}

id: 415
data: {"position":415,"at":"2026-01-31T16:00:03.100Z","is":"state.changed","state":{"since":"2026-01-31T16:00:03.100Z","is":"idle"}}
```

The conversation is still `c1`, as `"configChange": "continues"` had promised.
The instance, its address, and this stream never went away.

On a connector that says `starts-over`, there would also have been a
`conversation.started`, because `config-changed`, and an empty conversation.
A client that minds asks before it changes anything.

## What was asked, and what runs

An hour later the provider moves the session to another model:

```sse
id: 530
data: {"position":530,"at":"2026-01-31T17:02:00.000Z","is":"session.changed","session":{"conversation":{"id":"c1","harnessId":"3f0a","startedAt":"2026-01-31T15:10:00.000Z"},"model":"small-2","effort":null,"approvalMode":"workspace","mcpServers":[]}}

id: 531
data: {"position":531,"at":"2026-01-31T17:02:00.000Z","is":"item.added","item":{"id":"i220","conversation":"c1","thread":"main","turn":"t31","at":"2026-01-31T17:02:00.000Z","settled":true,"is":"notice","level":"warning","text":"Large 2 is not available right now. Continuing with Small 2."}}
```

`GET /config` still says `large-2`, which is what was asked for. `GET
/session` says `small-2`, which is what is running.
