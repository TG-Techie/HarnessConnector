# Two agents on two harnesses

One agent writes, and another reviews, each on a harness of its own. Two
instances are running:

```sh
hc-codex run --id writer   --access a.json --session writer.json   --listen tcp:127.0.0.1:7001
hc-pi    run --id reviewer --access b.json --session reviewer.json --listen tcp:127.0.0.1:7002
```

All that is needed to work with either is one function: say something, and get
the reply.

```ts
/** Connects to `GET /events`. Resolves once connected, so nothing after that is missed. */
declare function follow(instance: string): Promise<AsyncIterable<Event>>
declare function post<T>(url: string, body: Json): Promise<T>
/** Shows a prompt to a person, and sends their answer. */
declare function showToPerson(instance: string, prompt: Prompt): void

async function ask(instance: string, from: From, text: string): Promise<string> {
  const events = await follow(instance)
  const id = crypto.randomUUID()
  let { delivery } = await post<Message>(`${instance}/messages`, {
    id,
    from,
    parts: [{ is: 'text', text }],
    when: 'after-turn',
  })
  const said = new Map<string, string>()
  for await (const event of events) {
    if (event.is === 'message' && event.message.id === id) delivery = event.message.delivery
    if (delivery.is === 'dropped' || delivery.is === 'unconfirmed') throw new Error(delivery.is)
    if (event.is === 'prompt') showToPerson(instance, event.prompt)
    if (delivery.is !== 'taken') continue

    if (event.is === 'item' && event.item.turn === delivery.turn && event.item.subagent === null) {
      const item = event.item
      if (item.is === 'message' && item.from.is === 'agent') {
        said.set(item.id, item.parts.map((part) => (part.is === 'text' ? part.text : part.file.name)).join(''))
      }
    }
    if (event.is === 'turn' && event.turn.id === delivery.turn && event.turn.ended) {
      if (event.turn.ended.how !== 'done') throw new Error(event.turn.ended.how)
      return [...said.values()].join('\n\n')
    }
  }
  throw new Error('the instance ended')
}
```

Then the two can work together:

```ts
async function writeAndReview(task: string) {
  const writer = 'http://127.0.0.1:7001'
  const reviewer = 'http://127.0.0.1:7002'

  const draft = await ask(writer, { is: 'user' }, task)
  const review = await ask(reviewer, { is: 'peer', name: 'writer' }, draft)
  return ask(writer, { is: 'peer', name: 'reviewer' }, review)
}
```

- **Nothing here names a harness.** To swap them, or to run both on one, only
  the two commands change.
- **Each agent is told who is speaking.** The review comes from a peer, so the
  writer does not take it for the user's word.
- **A prompt goes to a person.** The reviewer asking to run something is not for
  the writer to approve.
- **Neither instance knows of the other.** This program connects them, and it
  could as well be a chat, an editor, or a test runner.
