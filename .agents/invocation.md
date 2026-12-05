# Model-invoked vs user-invoked

Every `SKILL.md` in this repo is a skill. The one axis that splits them is **invocation**, who can reach it:

- **User-invoked**: reachable **only by the human typing its name**. Set `disable-model-invocation: true` in the frontmatter (Claude Code) and `policy.allow_implicit_invocation: false` in `agents/openai.yaml` (Codex). The `description` is **human-facing**: a one-line summary read by a person browsing slash-commands. Strip trigger lists ("Use when the user says…").
- **Model-invoked**: reachable by **model or user**. The default: omit `disable-model-invocation` and the `policy` block from `agents/openai.yaml`. The `description` is **model-facing** and keeps rich trigger phrasing ("Use when the user wants…, mentions…, asks for…") so auto-invocation fires. The test for whether a skill should stay model-invoked: _could the model usefully reach for this autonomously?_ (Reuse is the reason to extract a skill, not the test.)

Each harness excludes a user-invoked skill from the model's reach in its own way, so nothing but the human can fire it: no other skill can. A user-invoked skill may invoke model-invoked skills, but it can never reach another user-invoked skill.

Every skill also carries an `agents/openai.yaml` beside its `SKILL.md`. It holds Codex UI metadata: `interface.display_name` and `interface.short_description` for the skill picker, and, for user-invoked skills, the `policy.allow_implicit_invocation: false` that pairs with `disable-model-invocation`. Keep the two in sync: a skill is user-invoked in both harnesses or neither.

Bucket `README.md`s and the top-level `README.md` group entries into **User-invoked** and **Model-invoked**.

## Dependencies between them

Dependencies are expressed as an explicit instruction to **load** the named skill (`Load the "grilling" skill`), not deep `../other-skill/FILE.md` cross-references, and not a bare `/skill`-style mention left for the model to interpret. Shared reference docs live inside the skill that owns them; other skills reach that material by loading it, not by linking across folders.

The wording has to work on every model and harness, not only Claude Code. Claude Code exposes skills through a Skill tool; Codex has no such tool and instead lists each skill with the path to its `SKILL.md`, which the model opens itself. An instruction that only says "call the Skill tool" leaves a GPT model in Codex with nothing to call. So the first dependency in each `SKILL.md` carries the fallback once, in this exact form:

> Load the "grilling" skill (with the Skill tool where your harness has one, otherwise by reading its `SKILL.md`)

Later dependencies in the same file say only `load the "<name>" skill`. Repeating the fallback on every mention would spend context for nothing, since the model has already seen it. Dropping the leading `/` keeps the name harness-neutral too: a skill name on its own carries no assumption about which harness's trigger syntax it belongs to.

This is about **operative** instructions: a skill's own steps telling the agent to go run another skill right now. Router prose that just names skills for a human to pick from (`ask-mattia`, bucket `README.md`s) isn't invoking anything, so it keeps `/skill`-style names as plain labels.

A step that needs two skills names both and says there are two (`Load two skills, "grilling" and "domain-modeling"`). In Claude Code that is two Skill tool calls, since the tool takes one skill per call; "load X and Y" without the count reads as a single call taking both.

The same rule applies to any other harness-specific tool. Name the capability, not one harness's tool: "fetch the URL", not "use WebFetch"; "spawn a sub-agent", not "use the Agent tool". Where a step depends on a capability some harnesses lack (sub-agents, background agents), say in one clause what to do without it.

This whole convention only holds when the named skill is **model-invoked**. A user-invoked skill can never be reached this way, full stop: per the invariant above, no other skill can load it, including by naming it to the Skill tool. When a step's precondition is a user-invoked skill (e.g. `setup-tia-skills`), phrase it as an instruction for the human to act on: "tell the user to run `/setup-tia-skills`", never as a load.

## Passive vs active domain work

Merely _reading_ `CONTEXT.md` for vocabulary is a one-line prose pointer, not the `domain-modeling` skill. Only the active build/sharpen discipline (challenge terms, edge-case scenarios, write ADRs, update `CONTEXT.md` inline) is `domain-modeling`.
