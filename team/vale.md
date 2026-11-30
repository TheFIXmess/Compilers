<p align="center">
  <img src="assets/header-vale.svg" alt="Vale: tokens + the for loop" width="100%">
</p>

🌿 **Branch:** `vale-for` · 📄 **Files:** `rwetac/src/token.rs`, `rwetac/src/parser.rs`
🛠️ **Also:** repo maintainer (reviews and merges pull requests, makes the final tag)

---

## 🔤 1. The tokens (both loops need them)

| Step | Status |
|---|---|
| `For` and `Do` added to `token.rs`, right after `While` | ✅ done |
| Tests: `for` → `For`, `do` → `Do` | ✅ done |
| More tests: `dope`, `forest`, `fort` and `Do` stay normal variable names | ✅ done |
| Comments on the tests | ✅ done |

---

## 🔁 2. The `for` loop

**What the user writes:**
```
for i: int = 0; i < n; i = i + 1 {
    BODY
}
```

**What it becomes (same meaning, only things Eta already has):**
```
{
    i: int = 0
    while i < n {
        { BODY }
        i = i + 1
    }
}
```

> [!NOTE]
> **Why it has this shape**
> - the start runs **once**, before everything;
> - the condition is checked **before every round**;
> - the step runs at the **end of every round**, after the body;
> - the outer `{ }` makes `i` disappear after the loop, so two `for i` loops in a row are fine;
> - the inner `{ }` keeps the body's own variables separate from the step.

**📏 Final grammar rules** (see the issue "for grammar"):

| Case | Allowed? |
|---|---|
| Line break before `{` | ✅ yes |
| Parentheses around the header | ❌ no |
| Start = one new declaration (`i: int = 0`, or `i: int`) | ✅ yes |
| Start = assignment (`i = 0`) or several declarations | ❌ no |
| Start empty (`for ; i < n; ...`) | ✅ yes (idea 4) |
| Condition empty | ❌ no: Eta has no `break`, the loop could never stop |
| Step = assignment, also several at once (`i, j = i + 1, j - 1`) | ✅ yes |
| Step = declaration (`j: int = 0`) | ❌ no |
| Step empty (`for ...; i < n; { ... }`) | ✅ yes (idea 4) |
| Body without `{ }` | ❌ no |
| Empty body `{ }` | ✅ yes |
| Body that **always** returns (`{ return 7 }`) | ❌ known limitation, same as `do/while` (documented in the report) |

**📍 Where my code is in `parser.rs`:**
- dispatch lines in `parse_statement`: `Token::While` → `Token::Do` (Vivi) → `Token::For` (me) → `Token::Return`;
- my function `parse_for` right after `parse_while`;
- 💚 Vivi's `parse_do_while` is right after `parse_if`, so we never edit the same lines.

> [!CAUTION]
> **Things I watched out for** (all handled ✅)
> - ✅ The `;` between the header parts is the same `;` that ends statements. The existing code for reading an assignment expects a `;` at its end, but my step ends with `{`, so the step is read piece by piece.
> - ✅ If there's a line break before `{`, the lexer adds a hidden `;`. It's skipped, the same way `parse_while` does.
> - ✅ Every new tree piece has a position in the source (a "span"): pieces the user wrote keep theirs, invented ones get the `for` keyword's.

---

## 💡 3. Extra ideas · ✅ *approved 29/11*

- ✅ **Idea 3:** a broken `for` (e.g. condition `5`) gives an error that points at the `5` (done)
- ✅ **Idea 4:** allow an empty start or step (done)
- ✅ **Idea 1:** `for` and the hand-written `while` give identical `--wtac` (checked; 🧡 Alexa makes the report evidence)

## 📝 4. My report parts
- `for` section: the rule, the before → after rewrite, files changed
- Lessons learned: the Windows line-ending bug, the `;` inside the header, `do` vs `dope`
- The "alternative we considered" paragraph

## 🛠️ 5. As maintainer
- Review and merge 💚 Vivi's and 🧡 Alexa's pull requests
- Before submitting: no `TODO` left in the code
- Tag the submitted version: `git tag a1-submission` → `git push origin a1-submission`

<p align="center">🐾 🐾 🐾</p>
