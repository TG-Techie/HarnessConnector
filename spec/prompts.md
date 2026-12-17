# What the harness asks

A prompt is anything the harness puts to somebody and waits on: permission for
a tool call, a question from the agent, a form from an MCP server, a dialog of
the harness's own.

How a connector learns of it and how it carries out the answer are its own
business. One harness sends a request over a channel. Another draws a dialog in
a terminal, and its connector has to read the screen and press keys. Neither
shows here. Here there is a typed prompt, and an answer to it.

```ts
type Prompt = {
  /** One occurrence. The same question asked again has a new id. */
  id: string
  raisedAt: Time
  /** The thread it came from: `main`, or a subagent's. */
  thread: string
  /** The tool call it is about, as an item id. Null if it is not about one. */
  item: string | null
  /** Who is asking. */
  askedBy: { is: 'harness' } | { is: 'agent' } | { is: 'mcp'; server: string }
} & PromptBody

type PromptBody =
  /** May this happen? */
  | {
      is: 'approval'
      /** In the harness's words. */
      title: string
      /** What would happen, in the same terms as a tool call's (content.md). */
      act: Act
      /** Why the agent says it wants to, or why the harness stopped it. */
      reason: string | null
      options: ApprovalOption[]
    }

  /** Which, or what? */
  | { is: 'question'; questions: Question[]; dismissible: boolean }

  /** Values that fit a schema. */
  | { is: 'form'; title: string; schema: JsonSchema; dismissible: boolean }

  /** Go to a page, and say when it is done. */
  | { is: 'link'; title: string; url: string; dismissible: boolean }

  /** The harness is waiting on something the connector cannot read. */
  | { is: 'unrecognized'; raw: Json }

type ApprovalOption = {
  /** Means something only within this prompt. */
  id: string
  label: string
  effect: ApprovalEffect
}

/** What choosing an option does. */
type ApprovalEffect =
  /**
   * It happens. `for` says how long that answer lasts.
   * - `once`: for this call.
   * - `session`: for calls like it until the session ends.
   * - `always`: for later sessions as well, so it changes something outside
   *   this instance.
   */
  | { is: 'allow'; for: 'once' | 'session' | 'always' }
  /**
   * It does not happen. `then` says what the agent does.
   * - `continues`: it is told, and goes on with its turn.
   * - `stops`: the turn ends.
   */
  | { is: 'deny'; then: 'continues' | 'stops' }
  /** Something else, which `label` describes. */
  | { is: 'other' }

type Question = {
  id: string
  text: string
  /** Empty if it only takes free text. */
  choices: { id: string; label: string; description: string | null }[]
  /** How many choices may be picked. */
  pick: 'one' | 'many'
  /** Whether an answer may be free text, in place of a choice or beside it. */
  freeText: boolean
  /** The answer is a secret. The instance MUST NOT show it in any answer or event. */
  secret: boolean
}
```

## Answering

`POST /prompts/ID/answer` takes an `AnswerBody`, and answers with the
`Resolution` once the harness has taken it.

```ts
type AnswerBody =
  /** For `approval`. A `note` is passed to the agent, if the harness can. */
  | { option: string; note?: string }
  /** For `question`, by question id. Every question needs one. */
  | { answers: { [question: string]: { choices: string[]; text?: string } } }
  /** For `form`: a value that fits its schema. */
  | { form: Json }
  /** For `link`: it has been done. */
  | { done: true }
  /** For any prompt that is `dismissible`: there will be no answer. */
  | { dismiss: true }

/** Why a prompt is no longer standing. */
type Resolution = { at: Time } & (
  /** Through this API. */
  | { is: 'answered'; answer: AnswerBody }
  /** In the harness itself, such as by somebody at its terminal. */
  | { is: 'answered-elsewhere' }
  /** The harness stopped asking: the turn was interrupted, or it timed out. */
  | { is: 'withdrawn'; why: string | null }
)
```

1. **An answer is for one occurrence.** Before it carries one out, the instance
   reads the harness afresh. If that prompt is no longer the one standing, it
   answers `prompt-gone` and does nothing. The next prompt may look the same
   and ask about something else.
2. **The first answer counts.** Any client may answer. One that comes second
   gets `prompt-gone`.
3. **Several may stand at once,** as when the agent makes several calls
   together. They can be answered in any order. If the harness shows only one
   at a time, only that one is listed.

## Who decides

An instance MUST NOT answer a prompt on its own judgment. An answer comes from
one of three places:

1. **The config.** A question that `approvalMode`, `toolRules`, or any other
   part of the config settles is never raised as a prompt. That includes what
   a harness asks while it starts: the connector arranges beforehand whatever
   the config already answers.
2. **The harness,** in a mode where a ruling is `judged`. That raises no
   prompt either, unless the harness decides that a person should look.
3. **A client.** Everything else is raised, and stands until it is answered. A
   client that answers some prompts by rule, without a person, is an ordinary
   client.

## When it cannot be read

`unrecognized` is what a connector gives when its harness is plainly waiting,
and it cannot tell on what. It happens when a harness adds a dialog, or
rewords one.

- `raw` is everything the connector can see, such as the text of the screen.
- It has no options, and an answer to it is `bad-input`. A guess could approve
  something nobody read.
- With the `terminal` capability, a client can look at the harness and deal
  with it directly ([capabilities.md](capabilities.md#terminal)). The prompt is
  then `answered-elsewhere`.
- Without it, what is left is `POST /interrupt` and `POST /end`.
