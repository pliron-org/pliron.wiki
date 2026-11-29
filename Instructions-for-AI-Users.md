# Introduction
AI Agents tend to write verbose and hard-to-read comments.
They also do not, many a times, re-use code, and instead
just write new code (because its cheap). This makes it very
painful to review AI code. So here are some instructions that
you can point your AI agent to to avoid some common patterns
that I've noticed in AI based contributions.

And as already mentioned in pliron's AI policty,
**PLEASE** understand and review all AI contributions before submitting
a PR. It is overwhelming to review and correct/simplify AI generated code
when the contributor themselves do not care to do so. 

# Instructions for AI Agents

## Writing style

- Comments must describe the code as it is. Do not write the history of a change or the
reason for it in a comment. Put that in the PR description or the commit message.
- In noun phrases that describe an item (doc summaries, headings, field comments), use
the participle form: "helpers shared by the lints", not "helpers that the lints share".
- In doc summary lines, do not add articles ("the", "a") that the meaning does not need:
"Promote uses of pointers in `region` to SSA values".

## Tests

- Extend an existing test before you add a new one. Prefer the smallest change: add
or change an operation in an existing test input, then add a function to an existing
input module. Add a new test only when no existing test has a harness that fits.
Keep all the checks that the existing test already makes.
- Do not add tests that only check that the verifier rejects some IR, unless the test
serves a larger purpose.
- Do not add tests that assert that an unsupported feature fails. Add the support,
or report the gap in an issue.
- In tests, each comment must name what the test checks, not state a fact about the
domain. Use "must" or "Check that".
