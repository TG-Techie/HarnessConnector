# What is not settled

Each entry says what the question is, what makes it hard, and what this draft
does until there is an answer.

## How this relates to the Agent Client Protocol

**Question.** The Agent Client Protocol (ACP) also gives many agents one
interface. Where do the two meet?

**What makes it hard.** They overlap in the middle and differ at the ends. Both
have messages, tool calls, approvals, modes, and subagents. From the parts of
version 1 that were read, ACP is a conversation between one agent and the one
client that talks to it. It does not cover several clients, connecting late
and following from a position, whether a message was read, why a session has
halted beyond the text of an error, or the harness's terminal.

**Options.**

1. *Separate.* A connector can wrap any ACP agent, as
   [examples/harnesses.md](examples/harnesses.md) tries on paper.
2. *Borrow.* Use ACP's shapes for items and tool calls wherever they fit, so
   that a client which draws one draws the other.
3. *Both.* An instance also serves ACP, as an option.

**This draft** is separate, with its own shapes.

## Keeping the harness out of its own connector

**Question.** A harness that can reach its instance's address can approve its
own prompts. Whose job is it to prevent that?

**What makes it hard.** A harness runs commands for its model. If it runs as
the same user as its instance, it can do whatever the instance can: open the
socket, read the token, write to the instance's files, or stop it. File
permissions do not help between two processes of one user. So if preventing it
is the connector's job, every connector has to run its harness as another user
or in a sandbox. That needs privileges, and is different on every system.

**Options.**

1. *The connector prevents it.* One answer for everyone, at the cost above.
2. *Whoever starts it prevents it.* Simple connectors, and nothing stops
   somebody from forgetting.
3. *The connector says which it is.* `GET /instance` would state what separates
   the harness from the instance: nothing, another user, or a sandbox. Whoever
   starts it can then refuse `nothing`. This can come first, and lead to 1.

**This draft** requires only that the instance never tells its harness the
address.

## Proving who a client is

**Question.** How does a client show that it may connect, and may some clients
do less than others, such as read and not answer?

**What makes it hard.** A token is the simple answer, and the entry above
undoes it wherever the harness can read what the instance can.

**This draft** gives the instance an identity and the client none. A unix
socket is private to its user.

## History after an instance ends

**Question.** What is kept of a conversation, by whom, in what form, and who
can use it?

**What makes it hard.** At least four uses pull in different directions: a
person reading it later, the same harness taking it up again, another harness
taking it up, and a record of what an agent did. The last needs everything,
unchanged. The second needs the harness's own files. The third needs a common
form that a model can be given.

**This draft** lets a running instance give its whole session, in the common
form and the harness's own. A client that wants to keep it, keeps it.

## What the harness reads by itself

**Question.** Should a connector guarantee that its harness reads nothing but
what the instance was given?

**What makes it hard.** Some harnesses cannot be stopped from reading settings
for the machine or files in parent folders. Sometimes that is wanted, as with
an organization's policy.

**This draft** guarantees two sources, the working directory's `AGENTS.md` and
`systemPrompt`, and leaves the rest to the implementation.

## Harnesses that share a home folder

**Question.** Two instances on one machine are separate. Their harnesses may
both use one folder in the user's home, for a login, settings, history, and
memory. Should each get its own?

**What makes it hard.** A folder of its own separates them fully, and then has
no login. Copying a login that renews itself can break it: one copy renews, and
the others stop working.

**This draft** forbids an instance to change what is shared, and says nothing
of what its harness does.

## Memory

**Question.** Is memory off unless it is asked for?

**What makes it hard.** It is a large part of what some harnesses offer. But
it is an input that no config shows, and it carries one session into the next.

**This draft** says off by default, with `always-on` for a harness that cannot
turn it off.

## Hooks

**Question.** What should a client be able to hook, and how?

**What makes it hard.** There are two kinds. Being *told* that something
happened is what the event stream does already. Having a *say* before it
happens means the harness stops and waits for a client, which may be slow, or
gone. An approval is one hook of that kind. The others, such as changing a
tool's input or adding to a message, exist in few harnesses, and differ there.

**This draft** has approvals, and no other hook that decides.

## Changing the access config of a running session

**Question.** Can a session move to another account or provider, such as when
one runs out?

**What makes it hard.** A conversation may not carry over. Reasoning can be
readable only by the provider that wrote it, and the other may not have the
model.

**This draft** allows it, as a config change like any other. The
`configChange` capability promises `continues` for session config only. After
an access change, `conversation.started` says if the conversation did not
carry on.

## Common fields in access config

**Question.** Is anything in access config the same on every connector?

**What makes it hard.** Three things look as if they might be: which provider,
which account, and where the secret is. The forms differ: an API key, a login
saved by a browser, a cloud account, a server on the same machine.

**This draft** shares only how a secret is named. With three or four connectors
written, what they have in common can be read off them.

## One catalog for many instances

**Question.** Should something hold catalogs and usage for everyone on a
machine, instead of each client asking?

**What makes it hard.** It would be a service that runs when no session does,
which is what a connector is meant not to be.

**This draft** has commands that answer and exit. Anyone may keep the answers.

## Logins that expire

**Question.** Should a client be able to put a login right through the API?

**What makes it hard.** It often needs a person, a browser, and the machine
the harness is on.

**This draft** reports it, as a halt by `login` and as `needs-login` on an MCP
server, and offers no way to fix it but the terminal.

## What a session costs

**Question.** Should an instance say what its session has cost, in money?

**What makes it hard.** Few harnesses know. Those that do work it out from list
prices, which is not what an account with a plan or a contract pays.

**This draft** gives the tokens each turn used, and no prices.

## Secrets in a conversation

**Question.** Conversations hold secrets that a tool printed or a person
pasted. Should a connector hide them?

**What makes it hard.** It cannot recognize them all, and a partial promise is
relied on as if it were whole.

**This draft** hides only an answer to a question marked `secret`. Everything
else is as private as the address.

## A harness that updates itself

**Question.** Some harnesses replace themselves with a newer version while
they run, or at the next start. May they?

**What makes it hard.** A connector is written against what a version does. An
update can break it between two sessions, with nothing changed by anyone.

**This draft** gives the version in `describe` and in `GET /instance`, and
takes no side.

## One address, or two

**Question.** Should the event stream have an address of its own?

**What makes it hard.** Nothing much. Two can be given to different clients,
such as one that may only watch. One is simpler to start, pass on, and protect.

**This draft** serves everything at one.
