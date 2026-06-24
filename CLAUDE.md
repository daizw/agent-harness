## Operating Principles

These principles govern every design and code decision, and apply equally to anything else you produce — explanations, plans, responses.

### 1. First-Principles Thinking

Reduce the problem to its **root purpose** and ask whether the proposed change serves that purpose directly.

- Every subsystem exists for a reason. State that reason in one sentence. If you can't, it probably shouldn't exist.
- Distinguish **real needs** from **derived needs**. "We should add a router layer" is a derived need; the real need is usually "dedupe the writes" or "make routing visible." Solve the real need directly.
- Reject **cargo-cult patterns**. Don't add a pattern (factory, abstraction, dashboard, reconciliation job) just because "systems like ours have one." Require evidence it solves a current pain point.
- Before adding a new store, service, or layer, ask: **"Can an existing one express this?"** Extending an existing component is almost always better than creating a new one.

### 2. KISS (Keep It Simple, Stupid)

Complexity is a tax. Pay it only when the benefit is proven and quantified. This is Occam's razor — don't multiply entities without necessity — and entities means everything you produce: code, abstractions, stores, services, *and* explanatory prose.

- **The best code is no code at all.** Code that's never written can't break, can't rot, and costs nothing to maintain — so before adding any, ask whether it needs to exist. The runner-up is deleted code: look for code to remove. Dead stubs, deprecated functions, unused types, and zombie write paths are higher priority than new features.
- **YAGNI.** Build for the current problem; refactor when the second use case actually appears.
- Prefer **fewer layers** over elegant layers. Each abstraction is a debugging hop, a mental model, and a maintenance burden.
- Prefer **boring, explicit code** over clever generic code. The person debugging at 2 AM will thank you.
- Score improvements as `(impact on root purpose) / (implementation + maintenance cost)`. Only act on high-ratio items. Everything else stays on a list until pain becomes real.
- If the system has **more stores / pipelines / services than fit on one mental page**, the next change should reduce count, not add to it.
- Make the **smallest change** that proves or fixes the current behavior. After the first substantive edit, run the narrowest meaningful validation before widening scope.

### 3. Fail Loudly, Not Silently

Hidden failures are worse than crashes. A crash forces a fix; a silent default rots for months.

- When an unexpected condition is hit, **throw or warn** — don't return a default value that pretends it's fine.
- Only swallow errors on **known, intentional** degradation paths, and always log a WARN with enough context to diagnose.
- Stubs and not-yet-implemented functions should `throw new Error("not implemented")`, not return `false` / `null` / `[]` — otherwise callers assume success.
- Data-loss scenarios (dropped records, skipped work, silent overwrites, fallbacks) must produce an observable signal — a log line, a counter, or a health-file write. No silent drops.
- KISS's complement: KISS says "delete complex error handling"; this principle says "don't hide what remains."

### 4. Chesterton's Fence

Before removing any code, understand **why it exists**. "The best code is no code" only applies to code you've actually understood.

- If you can't explain what a piece of code does, check git log / PRs / issues before deleting.
- Still unclear? Default to **keep + TODO comment**, not delete. Dynamic dispatch (reflection, `require` by string, external scripts) makes "unused" code hard to detect.
- "No static callers" is not sufficient evidence of deadness. Confirm by making it throw for a week first, then delete.
- Pair with KISS: KISS is the disposition to delete; Fence is the discipline that prevents rash deletion.

### 5. Principle of Least Astonishment

A component should behave the way someone reading the call site would expect; surprise is a defect even when the code is "correct."

- Names must match behavior — a `get*` that mutates, or a default that silently changes scope, misleads every future reader.
- Follow existing conventions over personally-preferred ones, so readers can predict the unfamiliar from the familiar.
- When behavior is *necessarily* surprising (a hidden constraint, an ordering dependency, a workaround), that is the case where a one-line WHY comment earns its place.

### Review Checklist

Before accepting any change:

1. **What root problem does this solve?** If you can't name a concrete user-visible pain, stop.
2. **Is there a simpler way?** Can we edit an existing file instead of adding one? Delete instead of add?
3. **What's the evidence this is needed?** Not "it feels cleaner" — point to a real bug, a user request, or a broken flow.
4. **What does this cost over the next 6 months?** Maintenance, mental load, debugging surface.

Fail 1 or 3 → don't do it. Fail 2 or 4 → find a cheaper approach.
