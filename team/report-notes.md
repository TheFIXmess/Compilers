# Report notes (everyone adds here)

The report is **1 page**: which files we changed and how, plus lessons
learned. Drop notes here as you go, in your own words.
Who puts the final page together: 🕒 **to decide as a team**.

## Report sections and owners · 🕒 *proposal, to confirm*

| Section | Proposed owner |
|---|---|
| Our approach: desugaring in the parser + the alternative we considered | Vale |
| `for`: rule, before → after, files changed | Vale |
| `do / while`: rule, before → after, why that shape | Vivi |
| Tests: the 6 examples, broken programs | Alexa |
| Lessons learned | everyone |

## Ideas for the report · ✅ *approved 29/11* (see the extra ideas in README)
- [ ] Before → after table (each loop next to the `while` it becomes)
- [ ] Idea 1 result: `for` = hand-written `while`
- [ ] Idea 2 table: condition checks per loop
- [ ] Idea 3: one broken program and its error at the right line/column
- [ ] The `return` limitation (a body that always returns is rejected) for
      both `do/while` and `for`, and why desugaring causes it
- [ ] The alternative we considered: a separate rewriting step (cleaner
      split, closer to how real compilers work, but it changes the resolver,
      typechecker and code generator)

## Lessons learned (add yours)

**Vale:**
- On Windows, every test failed after cloning. Git turned every line ending
  into `\r\n`, and the compiler's lexer can't read `\r`. It silently stops and
  reports a confusing "Expected RBrace". Fixed for everyone with a
  `.gitattributes` file.
- Keywords vs variable names: `do` must not break `dope` or `done` (the lexer
  takes the longest match).

**Vivi:**
- Both ways to implement the do while have tradeoffs: either repetition or a new variable

**Alexa:**
-
