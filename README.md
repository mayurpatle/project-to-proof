# Project to Proof

Turn your code project into interview material you can defend.

Most AI resume tools write impressive bullets that fall apart at the first follow-up question. This Claude Code skill works the other way round: **no file or commit, no claim.** If it needs a number only you know, it asks.

## What you get

One `proof-pack.md` with:

- a 30-second project summary
- resume bullets, each with its proof
- STAR interview stories
- likely interview questions about *your* code, with answer notes
- weak spots an interviewer may attack, and how to discuss them honestly
- a LinkedIn post
- claims it left out, and why

It works with any language, with extra depth for Java and Spring Boot.

## Install

In Claude Code:

```text
/plugin marketplace add mayurpatle/project-to-proof
/plugin install project-to-proof@project-to-proof
```

## Use

Open your project in Claude Code and ask:

```text
Make an interview pack for this project. I'm applying for backend developer roles.
```

You can also ask for one part, such as "write resume bullets for this repo".

See [a sample pack](examples/sample-proof-pack.md) made from a small test project.

## Privacy and safety

- The skill is plain instructions. It has no scripts, no extra network calls and needs no keys.
- It reads your code through Claude Code, so that code goes to your AI provider as usual.
- It is told not to change your code, and to ask before running builds or tests.
- For employer code, it is told to leave out confidential details. Check your company's rules and read the result before sharing it.

## Limits

Git shows who committed code, not who designed it. AI can still make mistakes, so check every line before you use it.

## Licence

MIT
