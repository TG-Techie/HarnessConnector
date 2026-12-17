# The problem, and the shape of the answer

## The problem

An agent harness is a program that runs a model in a loop, with tools, on
somebody's behalf. There are many, and from a distance they do the same job.
Up close, each has its own way to be started, spoken to, and watched.

Whoever builds on harnesses, such as an editor, a test runner, a chat bridge,
or a system that runs many agents, has to answer the same questions about each
one:

1. **What can I ask for?** Which models, at what effort, and in which approval
   modes. The answer depends on the account as well as on the program.
2. **What is it doing?** Busy and finished are easy to tell apart. Stopped
   halfway is hard: waiting on an approval, out of usage, logged out, and
   crashed can all look like silence.
3. **Did it get my message?** Handed over, queued, and in front of the model
   are three different moments. Harnesses differ on when each one comes.
4. **What is it asking me?** And what will each answer do?
5. **What happened?** What was said, what was done, and by whom.
6. **What does this harness have that the others don't?**

Each integration answers these again, mostly by being wrong first. The answers
then break when the harness changes.

## The shape of the answer

A **harness connector** is one program that answers those questions for one
harness, in the same terms as every other connector. You run it where you
would have run the harness. One running **instance** wraps one **session** of
the harness, and serves it until it ends.

Four ideas carry the rest of this spec.

### One instance is complete by itself

An instance knows its own session, its own config, and nothing else. It does
not know who started it, who else is connected, or whether other instances
exist. All of its config is handed to it whole, when it starts.

So this is the test for every line of the spec: *does it make sense for one
instance, started by hand from a terminal, with nothing else running?*

### Differences are listed, not hidden

Everything a client meets is one of four things:

| | Means | A client |
|---|---|---|
| **Required** | every connector has it, with this meaning | relies on it |
| **Optional** | it has this meaning wherever it is present | asks whether it is there, then relies on it |
| **The harness's own** | only this harness has it, and the connector lists it | may show it, or use it knowing the harness |
| **Unrecognized** | the connector met something it cannot place | is told so, and is given what was there |

The fourth matters because harnesses change without notice. A connector that
guesses turns a new dialog into a wrong answer, or a new failure into "idle".
One that says it does not know leaves the client able to act.

### A fact becomes known at one of three moments

| With | You can know | Read by |
|---|---|---|
| the program | which harness it wraps, what its config looks like, what it can do | `describe` |
| the program and an account | which models, efforts, and modes that account may use, and how much of its usage is left | `catalog`, `usage` |
| a running instance | what is so in this session, now | the REST API |

Approval modes show why all three are needed. The program knows every mode the
harness has. The account decides which of them may be used. The instance knows
which one is on.

### What is true, and what happens

The REST API answers what is true now. The event stream says what happens.
They are joined: every REST answer gives its position in the stream, and the
stream can be followed from any position. So a client can connect late, read
where things stand, and follow from exactly there.

## What a connector is not

- **Not a manager of instances.** Which instances to run, where, for whom, and
  what to do when one ends are decisions for whoever runs them.
- **Not a service.** Nothing runs when no session does.
- **Not a model API.** It wraps a harness, with the harness's own loop, tools,
  and prompts. It does not call models itself.
- **Not a policy.** It reports what the harness asks, and carries out the
  answer it is given. What to allow is in the config or comes from a client.
- **Not a promise that harnesses are equal.** Two connectors given the same
  config run two different agents.
