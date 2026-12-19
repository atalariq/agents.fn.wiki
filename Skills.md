# Skills

All 39 skills, grouped as in the repository. Run a skill in Pi with `/skill:<name>`. The skills `ship`, `retro`, and `card-approve` are manual-only. Canonical source: [docs/how-to.md](https://github.com/atalariq/agents.fn/blob/main/docs/how-to.md).

## Design

| Skill | When to use |
| --- | --- |
| `design-ui` | A page, screen, or flow needs a design before code. |
| `ux-design` | A flow, IA, wireframe, research plan or validation needs to be designed before visual UI. |

## Engineering

| Skill | When to use |
| --- | --- |
| `implement` | An agreed brief or small clear change: make the smallest safe edit. |
| `tdd` | Behavior should be driven by a failing test first. |
| `diagnose` | An observed failure needs reproduction and a root cause. |
| `deslop` | A diff carries AI-generated noise; clean it without changing behavior. |
| `verify` | A diff needs acceptance evidence from real entry points. |
| `review-diff` | A patch needs severity-ranked findings against its base and plan; a whole repo can get a ranked read-only audit. |
| `make-pr-easy-to-review` | A branch/PR needs a diff map and a clearer commit story. |

## Product

| Skill | When to use |
| --- | --- |
| `product-brief` | A product idea needs a fundable brief (problem, wedge, pricing, GTM). |
| `product-discovery` | A problem needs user interviews, validation, synthesis or prioritization before a brief. |

## Research

| Skill | When to use |
| --- | --- |
| `research` | A question needs a cited note from primary sources. |
| `source-audit` | Pasted or linked content needs a reliability audit. |
| `adopt-skill` | An external skill should be compared against this library. |
| `benchmark-models` | Cheap `opencode-go` models need a dated, evidence-backed comparison against the baseline. |

## Study

| Skill | When to use |
| --- | --- |
| `distill` | A source should be learned by questions and written into a note. |
| `card` | Manual flashcards from a note (`card-approve` imports to Anki). |
| `card-approve` | Manual flashcards from a note (`card-approve` imports to Anki). |

## Workflow

| Skill | When to use |
| --- | --- |
| `propose` | An idea you are about to commit to; challenge it before building. |
| `decide` | Two or more named options need a trade-off and a pick. |
| `grilling` | A branching request has open decisions; settle them without losing the main question. |
| `triage` | A task, issue, or message needs scope, acceptance, readiness. |
| `pre-mortem` | An agreed plan needs failure modes before execution. |
| `architect` | Boundaries or interfaces need an ADR. |
| `writing-plans` | Settled decisions need the one plan a cheaper builder can follow. |
| `review-plan` | A plan needs a stranger's build-readiness review. |
| `to-spec` | A team or several writers/slices need the decision record and tickets. |
| `orchestrate` | Agreed work needs lanes and writers without file collisions. |
| `herdr-core` | Work should use `hc` sub-agents, background tasks, other machines or the Herdr window. |
| `ship` | Manual. Resume an approved request at its first unfinished step through verify, review, release prep, and handoff. |
| `handoff-read` | Resuming from a handoff file or task note; reconcile before acting. |
| `handoff-write` | Worktree state, evidence, and next action must survive to another session. |
| `retro` | Manual. Record a work item's outcome and one next-run improvement. |
| `standup` | An evidence-based standup report is requested. |

## Writing

| Skill | When to use |
| --- | --- |
| `prose-edit` | Existing prose needs to sound human; also READMEs, PR text, and commit messages. |
| `prose-id` | New Indonesian prose across registers, with an optional evidence-based voice profile. |
| `explain` | A document needs a decision-ready digest, or an idea, code, or error needs explaining at one reader's level. |
| `to-wa` | A passage becomes a WhatsApp message. |
| `writing-skills` | Authoring or reviewing a `SKILL.md`. |
