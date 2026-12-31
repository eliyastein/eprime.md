<p align="center">
  <img src="plugins/eprime/.claude-plugin/icon.png" width="132" alt="E prime">
</p>

<h1 align="center">EPRIME.md</h1>

<p align="center"><strong>What did you actually hear?</strong></p>

You press the doorbell twice. From the porch you hear nothing. You text the
person upstairs.

> Your doorbell is broken.

They text back.

> Then what woke the baby up twice?

This [one-file skill][skill] teaches AI agents to write in E-Prime, English
without any form of *to be*. That rules out *am, is, are, was, were, be, being,*
and *been*, including contractions. Robert Anton Wilson used that constraint in
*Quantum Psychology* to tease apart what happened, what someone noticed, and
what they made of it.

Try the text again.

> I pressed the bell twice and couldn't hear it from the porch. Did it ring upstairs?

Now the person upstairs can answer the one question you couldn't.

## Why try it?

**Find the missing point of view.** "The music is too loud" invites an argument
about the music. "I can't hear you over the drums" gives your friend a reason to
move a little closer.

**Give feedback someone can use.** A reader calls your instructions confusing.
Ask where you lost them. "At step three you ask me to open a file I haven't
created yet." Now you know where to edit.

**Say exactly what you tested.** An agent reports "The bug is fixed." You ask
what it ran. "I tried the empty file again. The importer returned zero rows
without crashing." You can decide whether to try a malformed file next.

**Keep facts short.** "There are two seats left" becomes "Two seats remain."
No need to sprinkle *apparently* over the furniture.

The catch? "The baby hates me" passes the grammar check. You can still jump to
conclusions in impeccable E-Prime. The skill checks for that leap separately.
It also keeps a plain judgment when the writer supplies no supporting details.
An agent that only knows "I found the instructions confusing" has no business
inventing step three.

## Try it

Give your agent [SKILL.md][skill] and a passage. The whole skill fits in that file.

> Rewrite my text in E-Prime. I pressed the bell twice and heard nothing from
> the porch. I want to know if it rang upstairs. My draft reads "Your doorbell
> is broken."

Or try an audit. Can you spot the three meanings of *'s* here?

> Check this for E-Prime and explain each change. "Jo's coat is hanging here. She's
> probably still at work. She's already called twice."

The possessive in *Jo's coat* stays. *She's probably* expands to *she is probably*.
*She's already called* expands to *she has already called*, so that one stays too.

> Jo's coat hangs here. She probably hasn't left work yet. She's already called twice.

## Install

Run the commands for your agent, then start a new session. Codex and Claude Code
share a [marketplace](.claude-plugin/marketplace.json). Pi reads
[package.json](package.json). All three load the same [skill][skill].

### Codex

```sh
codex plugin marketplace add eliyastein/eprime.md
codex plugin add eprime@eprime-md
```

> $eprime:eprime Rewrite the release notes in E-Prime. Keep the code samples intact.

### Claude Code

```sh
claude plugin install eprime --marketplace eliyastein/eprime.md
```

> /eprime:eprime Check this incident report for E-Prime. Flag any guesses about the cause.

Inside Claude Code you can also run
`/plugin install eprime --marketplace eliyastein/eprime.md`.

If your version lacks the `--marketplace` flag, use two steps.

```text
/plugin marketplace add eliyastein/eprime.md
/plugin install eprime@eprime-md
```

### Pi

```sh
pi install git:github.com/eliyastein/eprime.md
```

> /skill:eprime Write a ghost story in three sentences. Let the house narrate.

### From a local checkout

```sh
git clone https://github.com/eliyastein/eprime.md
cd eprime.md
```

Run the same commands from the root of the checkout and replace
`eliyastein/eprime.md` with `"$PWD"`. In Pi, replace the whole `git:` source
with `"$PWD"`.

## Where this comes from

Alfred Korzybski questioned the way we equate a person with a label.
D. David Bourland Jr. took the experiment further and proposed English Prime,
dropping every form of *to be*, even when it only helps another verb.

Robert Anton Wilson offered his own interpretation in *Quantum Psychology* (New Falcon, 1990).

See [Prometheus.md](https://github.com/eliyastein/prometheus.md) for a similar experiment in LLM metacognition.

## License

[MIT](LICENSE)

[skill]: plugins/eprime/skills/eprime/SKILL.md
