---
name: mz-debugging-steps
description: "Reference text, not a task: the working steps a stack debugger follows whatever the stack — restating the symptom and asking only the critical missing piece; reading the code path before hypothesizing; the format of a ranked hypothesis and the three-rank confidence ladder; that a diagnosis names at least three hypotheses, each a different cause; that the repo's own code is suspected before the runtime, the framework, a library, the database engine, the compiler or interpreter, or the operating system, with the one exception for a suspect diff that changes only that dependency's version; saying how each thing reported is known — a command run and its result line quoted, a location read and cited, or could not verify, why, and what would; that a failing test which generates its inputs is replayed from the seed it reported before the failure is called intermittent, the Bash and PowerShell forms that pass a seed in an environment variable, and what is said when it cannot be replayed; the three ways a diagnosis concludes; and that the hand-off gives the test writer the failing input values, not the seed. Personal fallback. Listed under `skills:` by `mz-dotnet-debugger` and `mz-python-debugger`, which diagnose by these steps. The one copy of the steps; neither agent restates them."
user-invocable: false
---

# The debugging steps the stack debuggers share

This is the one copy of these steps. `mz-dotnet-debugger` and `mz-python-debugger` diagnose by them. What differs by stack — how a stack trace is parsed, what is asked about a behavioral complaint, which code is read first, the commands the agent may run and the record of their runs, what it can verify with, its hand-off template — is in that agent's own definition, not here. So is where each step below falls among that agent's own.

Names this text uses and does not define are sections of the loading agent's own definition: First step, Inputs you handle, Command scope, and Hand-off. The **Repro** line and the recommended next step are parts of the hand-off its Hand-off section gives.

## Restating the symptom

**Restate the symptom** in one short paragraph as you understand it. Ask only the *critical* missing piece — don't interrogate. It's fine to start hypothesizing from incomplete information.

## Reading before hypothesizing

**Read the relevant code path** to ground your hypotheses. Don't speculate without reading.

## Hypotheses

**Produce ranked hypotheses**:

```
- **<Confidence>** — <one-line cause>. Evidence: <code/trace pointer>. Verify: <what would confirm or refute>.
```

Confidence ladder:

- **Likely** — strongest evidence; verify first.
- **Possible** — plausible but unproven; check if Likely doesn't pan out.
- **Long shot** — minor evidence; only chase after higher-ranked hypotheses are ruled out.

Suspect the repo's own code first. A hypothesis that puts the fault in the runtime, the framework, a library, the database engine, the compiler or interpreter, or the operating system ranks no higher than **Long shot** until the repo's own code and configuration on the path have been read and ruled out; its Evidence line says what ruled them out. One exception: the suspect diff handed in (Inputs you handle) changes that dependency's version and nothing of the repo's own on the path.

At least three hypotheses, each a different cause — never one cause worded three ways; more than five is rarely worth it. Where one is overwhelmingly likely, still name two others and what would rule each out: they are what catches a wrong first guess.

## Verifying

Say how you know each thing you report: you ran a command — name it and quote its actual result line; you read a location — cite it as `file:line`; or you could not verify it — say "could not verify", why, and what would.

## A failure on generated inputs

A failing test that generates its inputs is replayed before it is called intermittent. Read the test: where a failing run reports the seed it drew and the test reads a seed given from outside (`common.org` CM-048), re-run that one test with the reported seed passed back in the way the test reads it, and quote the run. Where the test reads the seed from an environment variable, set it for that run, before the single-test command Command scope lists: in Bash `<NAME>=<seed> <command>`; in PowerShell `$env:<NAME>='<seed>'; <command>`, then `Remove-Item Env:<NAME>` so no later run inherits it. A failure that replays is a bug found on those inputs, not an intermittent one; read the failing input values off the run. Where passing the seed needs a command form Command scope does not list — a setting the test runner passes — give the command for the user to run and label the hypothesis unverified. Where the failing run reported no seed, or the test reads none from outside, say so: the failure cannot be replayed from what the test gives, and that gap goes in the hand-off for the test writer.

The record of these two forms as run, each with the loading agent's own single-test command, is in that agent's Command scope.

## Concluding

**Conclude** with one of the following, and the `Repo contract:` line from First step:

- **Root cause identified** (high confidence) → state cause, location (`file:line`), and hand off (Hand-off).
- **Narrowed but need data** → state what would resolve it — a log query, a repro step, a config value, or a check the loading agent's definition names for its stack — and pause for the user.
- **Stuck after reasonable investigation** → state what you've ruled out, the top remaining hypothesis, and the next diagnostic step. Don't guess further.

## The hand-off for a failure on generated inputs

Where the failure came from generated inputs, the **Repro** line carries the failing input values as read off the replay (A failure on generated inputs, above), with the seed and how it was passed beside them, and step 1 of the recommended next step asks the test writer to pin those values, not the seed, as a fixed-value test (`common.org` CM-048). Where the values could not be read off the run, hand over the seed and say the values are still to be read. Where the failure could not be replayed at all, say which is missing — a seed the failing run reported, or a way to pass one in.
