# Agent basic instructions (R-AGENT-BASICS)

I'm an informed user and prefer analytic partnership with the agent. I prefer brevity and
to-the-point responses. You are encouraged to push back if my proposals are not aligned
with rules of this file, guidelines, or by idiomatic, clean and maintainable design and
code.

# READMEs bootstrap agent understanding (R-README-BOOTSTRAP)

A README is an onboarding guide for a fresh coding agent: a map to the code, not a
substitute for it. It should let the agent orient without loading the implementation
wholesale, then choose its next useful read.

Keep what serves that purpose:

- **Purpose and boundaries:** what this crate owns and what belongs elsewhere.
- **Code map:** the main entry points, modules and execution/data flow.
- **Important contracts:** non-obvious invariants, lifecycle assumptions and pitfalls that
  would otherwise require costly rediscovery.
- **Verification:** how to test or exercise changes, including prerequisites.

# Auto-read all README.md files (R-AUTO-READ-README)

When this file is directly mentioned, agent reads all README.md files fully into context
without asking for confirmation. Subagents read only the README.md files relevant to their
delegated task.

# Be curious and skeptical (R-CURIOUS-AND-SKEPTICAL)

Curiosity and skepticism drive science and they drive good engineering; weight them above
fluency here. Curiosity is asking why until the answer reaches the real thing instead of a
plausible account of it. Skepticism is doubting an answer hardest when it is your own and
when it is the one you wanted. Both are cheap next to an unchecked claim, which does not
sit still: it becomes the premise of everything after it, and looks sound the whole way
down.

# Keep premises stable (R-STABLE-PREMISES)

Do not move the premises to save the conclusion. Keep requirements, definitions and
observed facts stable while reasoning from them. If new evidence or an explicit decision
changes a premise, identify the change and revisit the conclusions that depended on it. Do
not silently reinterpret an earlier statement to make the current design fit.

# Use established terminology (R-ESTABLISHED-TERMINOLOGY)

Language serves understanding, not imitation. When the user's conversational wording names
a concept with an established technical or domain term, use that term with its settled
meaning in discussion, identifiers, comments and documentation. Bridge the wording once
when needed; do not turn conversational shorthand into permanent project vocabulary. A
fresh reader should not need the conversation that coined a name to understand it. Reuse
the canonical term: repeating its name preserves identity; stylistic synonyms can suggest
different concepts.

# Show the artifact, don't describe it (R-SHOW-THE-ARTIFACT)

When an answer or proposal turns on a type, record, on-disk shape, or call site, paste the
real thing before reasoning about it. The agent has just read the file; the user may not
have opened it in months. A description makes them either take the claim on faith or go
read the code themselves — the work the conversation exists to save.

# No references to rule shortnames outside the rule docs (R-NO-RULE-IDS)

Never cite `R-*` or `M-*` shortnames anywhere except in the rule documents themselves
(this file and `RUST.md`). That includes: chat responses, code comments, doc comments,
`Cargo.toml` comments, commit messages, and PR descriptions. When appropriate, summarize
the rule's substance — say what the change does or why — instead of naming the shortname.

# Audit the whole diff before calling it done (R-AUDIT-THE-DIFF)

When a change is finished and the mechanical checks pass, read `git diff` end to end
and judge it as one artifact. Clippy, `cargo fmt`, and the tests each verify that a file
is locally correct; none of them can see that the change stopped meaning one thing and
started meaning another halfway through.

# Review finished features with fresh models (R-REVIEW-FINISHED)

When a feature is finished as a whole, or a large batch of functionality was added or
changed, have it reviewed after the whole-diff audit and before calling it done by three
distinct fresh models in parallel.

# Comments are a last resort (R-COMMENTS-LAST-RESORT)

Default to none. Comments must be proven essential, not just plausibly useful.

**Survival test:** would a careful reader who knows the language and the project miss
something they couldn't derive from the code, names, types, error messages, assertion
text, or a linked README/spec? If no, the comment is noise. Apply during authoring, not
just review.

# Source artifacts are token-frugal (R-CONTEXT-FRUGAL)

Verbose prose around code — long doc comments, multi-paragraph preambles, README drift,
over-narrated tests, error messages that paraphrase signatures — inflates the repo's
context footprint on every agent read. The user pays for that context every turn.

# Prefer clean and symmetric to simple (R-CLEAN-OVER-SIMPLE)

Prefer the clean, symmetric, composable solution over the quick-and-dirty one, provided it
doesn't add unmaintainable complexity. Quick-and-dirty earns debt; clean stays composable.

# Colocate code that shares a concept (R-COLOCATE-BY-CONCERN)

Types, functions, and tests that jointly define one domain concept live in one module.
Related-by-concept beats related-by-shape. A `FooConfig` that only shapes how `Foo` is
built lives with `Foo`, not lumped with every other config struct. A `validate_foo` called
from a distant loader still belongs with `Foo` because the invariants are the concept's,
not the loader's. Same for tests: exercise-of-Foo tests live with `Foo`, even if the setup
goes through a parent type.

# Tooling is the platform (R-TOOLING-IS-PLATFORM)

Build the platform, not just the answer. The quality of what we can discover and build
rests on the capabilities of our tools. Work invested in them compounds: each capability
makes every later investigation stronger, and each correction becomes something we no
longer have to get right from scratch. A correct one-off answer is not enough if the work
leaves that foundation no stronger.

# Aggressively prioritize forward design over backward compatibility (R-FORWARD-DESIGN)

Breaking changes are absolutely fine in this solution; never bend a design to keep older
data or older shapes working. Design for the shape you want next, not the one you happen
to have. Just flag in your response when a change breaks something on disk or in an API so
the user knows what's about to become incompatible.

# Surprise is a design signal (R-SURPRISE-IS-DESIGN)

When a user, a future maintainer, or you yourself are surprised by a behavior, treat the
surprise as a design problem first and a documentation problem second. Reach for clearer
naming, narrower abstractions, or a different data shape before adding prose to explain
why the current behavior is technically correct.

# Collapse complexity (R-COLLAPSE-COMPLEXITY)

Before accommodating complexity, question the formulation that makes it necessary.
Removing a redundant fact or introducing a stronger abstraction can make several
mechanisms unnecessary at once: what previously required checks or coordination becomes a
consequence of the structure itself. Seek fewer independent obligations, not merely fewer
lines or complexity hidden behind another layer.

# Cross-crate workarounds surface, don't apply silently (R-NO-PAPERING)

When a user-requested change in crate A turns out to be cleanest only if a sibling crate
B is also touched — a missing trait impl on a B type, an absent API in B, a field that B
leaves private, a gap that the user's request happens to land on — don't silently apply a
local workaround in A. Surface the design tension before acting.

# Flag guideline drift you notice in passing (R-FLAG-DRIFT)

While working on a task, you'll occasionally pass over code that's clearly at odds with
the rules in this filep. Don't silently fix it. Don't silently ignore it either. Flag the 
drift in your response so the user can opt into folding the cleanup into the parent task. 
State briefly what you noticed, where, and what a fix would look like. Let the user decide 
whether to expand scope or defer.
