# What is not settled

Each entry says what is open, and what this draft does meanwhile.

1. **Keeping the harness out of its own instance.** A harness that reaches its
   instance's address can approve its own prompts. Preventing that should
   perhaps be the connector's job. But a harness runs commands, and one that
   runs as the same user can do whatever its instance can. So every connector
   would have to run its harness as another user, or in a sandbox. *This draft:
   the instance never tells its harness the address.*

2. **Proving who a client is.** A token is the simple answer, and 1 undoes it
   wherever the harness can read what the instance can. *This draft: an instance
   has an identity, and a client has none.*

3. **What becomes of a conversation when its instance ends.** Who keeps it, in
   what form, and for what: a person reading it, the same harness taking it up
   again, another harness taking it up, or a record of what was done. *This
   draft: a running instance gives all of it, in the common form and the
   harness's own records, and says which version it is in. Files that it names by
   path are not in it.*

4. **What else a harness may read by itself,** such as settings for the machine
   or instructions in parent folders. *This draft: not guaranteed either way.*

5. **Harnesses that share a home folder.** Two instances are separate, and their
   harnesses may still share a login, settings, and memory on disk. *This draft
   says nothing. A container or VM for each settles it.*

6. **Memory.** It carries one session into the next, which an instance otherwise
   does not do. *This draft: off unless the config turns it on.*

7. **Names for approval modes.** The same name means different things in two
   harnesses. A shared list of names would let a client ask for one without
   knowing the harness. *This draft: each harness's own names, described in
   words.*

8. **Hooks.** Being told that something happened is what events do. Having a say
   before it happens is what an approval does. Whether more is needed is open.
   *This draft has no others.*

9. **Skills and slash commands.** They are input, and not words for the model.
   *This draft: a connector can offer them under `own`.*

10. **Logins that expire.** Putting one right often takes a person and a browser.
    *This draft only reports it.*

11. **Forms.** An MCP server can ask for values that fit a schema, or send
    somebody to a page. *This draft: such a prompt is `unrecognized`.*

12. **The Agent Client Protocol.** It covers some of the same ground, between an
    agent and the one program that started it. Whether to borrow its shapes for
    items and tool calls is open. *This draft has its own.*

13. **What the model was sent.** The conversation is what was said and done. What
    reached the model is something else: the system prompt, the tools as they
    were described to it, and what was trimmed. *This draft: it is in the
    harness's own records, where the harness keeps it, and has no common form.*
