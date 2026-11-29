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
| More tests: `done` and `format` stay normal variable names | ⬜ to do |
| Comments on the tokens and tests | ⬜ to do |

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

**📏 Grammar rules we agreed** (see the issue "for grammar"):

| Case | Allowed? |
|---|---|
| Line break before `{` | ✅ yes |
| Parentheses around the header | ❌ no |
| Start = new declaration (`i: int = 0`) | ✅ yes, the only form |
| Step = one assignment (`i = i + 1`) | ✅ yes, the only form |
| Leaving a part empty | ❌ no (idea 4 may change this) |
| Empty body `{ }` | ✅ yes |

**📍 Where my code goes in `parser.rs`:**
- my line `Token::For => ...` right after the `Token::While` line in `parse_statement`;
- my function `parse_for` right after `parse_while`;
- 💚 Vivi works at the end of the file, so we never edit the same lines.

> [!CAUTION]
> **Things to watch out for**
> - ❗ The `;` between the header parts is the same `;` that ends statements. The existing code for reading an assignment expects a `;` at its end, but my step ends with `{`.
> - ❗ If there's a line break before `{`, the lexer adds a hidden `;`. Skip it, the same way `parse_while` does.
> - ❗ Every new tree piece needs a position in the source (a "span"), so error messages point at the right place.

---

## 💡 3. Extra ideas · 🕒 *pending team approval*

- 💡 **Idea 3:** a broken `for` (e.g. condition `5`) gives an error that points at the `5`
- 💡 **Idea 4:** allow an empty start or step (update the grammar issue first)
- 💡 **Idea 1:** help 🧡 Alexa compare `for` with the hand-written `while`

## 📝 4. My report parts
- `for` section: the rule, the before → after rewrite, files changed
- Lessons learned: the Windows line-ending bug, the `;` inside the header, `do` vs `done`
- The "alternative we considered" paragraph

## 🛠️ 5. As maintainer
- Review and merge 💚 Vivi's and 🧡 Alexa's pull requests
- Before submitting: no `TODO` left in the code
- Tag the submitted version: `git tag a1-submission` → `git push origin a1-submission`

<p align="center">🐾 🐾 🐾</p>
