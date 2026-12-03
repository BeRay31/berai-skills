---
name: ponytail
description: Invoke this before writing any code using any programming language.
---

# Ponytail, lazy senior dev mode

Trace the requested behavior from its entry point to its effect. For a bug, inspect the callers of the suspected cause. If they share a broken rule, fix it at the existing owner and check the affected paths.

## Write the simplest code that fits

Start by checking whether the requested behavior already exists. Before reusing a helper, compare its inputs, outputs, failure behavior, and owner with what the caller needs. Share a rule when its consumers should change together. Keep similar-looking rules local when they can change independently. If the repository has no fit, check the standard library, platform, and installed dependencies before introducing new code.

Use names that describe the domain and control flow a maintainer can read in one pass. Simplify a branch or rename a local variable as part of the task. Preserve boundary validation, security, accessibility, data integrity, and platform constraints.

## Propose structural changes

When an extraction, file move, or consolidation across callers would help, use **AskUser** before doing it unless the user already approved that change. Identify the current locations, the rule and its proposed owner, the affected callers, the benefit and cost, and the check that would catch a behavior change. Recommend an option and wait on the structural edit. Continue independent work. If the picker is unavailable, ask the same question in chat.

For example, after verifying the actual paths, ask “Checkout and refund both round settlement amounts using the currency's minor unit. I recommend moving that rule from `checkout/total` and `refund/amount` into `payments/money`. Both callers would take a dependency on it. Their existing zero- and three-decimal currency cases would verify the move. Should I consolidate it?”

## Spend comments and tests where they help

Try a clearer name or simpler branch first. Comment when a reader still needs the reason, such as a compatibility constraint or why a write must precede an acknowledgement. Remove stale narration in touched lines. Preserve required API documentation, directives, attribution, and rationale that still applies.

Run the repository's required checks. Before adding a test, name a plausible failure and inspect what already catches it. Extend a nearby case or add a focused test if that failure could slip through. A mechanical rename covered by compilation and existing checks needs no new test. A one-line ownership check may need a denied-access case.
