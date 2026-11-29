<p align="center">
  <img src="assets/header-vivi.svg" alt="Vivi: the do / while loop" width="100%">
</p>

🌿 **Branch:** `vivi-do-while` · 📄 **File:** `rwetac/src/parser.rs`

This page is an **outline + reminders**. The design choices are **yours**:
look for the 🤔 sections.

---

## 🔁 1. What `do / while` means

```
do {
    BODY
} while (GUARD)
```
Run BODY **first**, then check GUARD. If it's true, run again.
So BODY **always runs at least once**. That's the only difference from a normal `while`.

Your job: read this new form in the parser, and rewrite it into things Eta
already has (`{ }` blocks, declarations, assignments, `while`).

---

## 🧭 2. A starting idea (from our team plan, not final)

Our plan PDF suggests a hidden yes/no variable (a "flag"):
```
{
    #do0: bool = true
    while #do0 {
        { BODY }
        #do0 = GUARD
    }
}
```
- the flag starts `true`, so the first round always happens;
- GUARD is checked once, at the end of each round;
- `#do0` can't clash with user names, because Eta names can't contain `#`.

> [!NOTE]
> It's a suggestion. You can use it, change it, or choose something else.
> Just be ready to explain **why** in the report.

---

## 📍 3. Where your code goes (agreed with 🩷 Vale)

| What | Where |
|---|---|
| Your line `Token::Do => ...` | in `parse_statement`, right **after** the `Token::Return` line |
| Your function | at the **end of the file**, after `parse_string_literal`, but **before the very last `}`** (that `}` closes `impl Parser`, and all parser functions must be inside it) |

`Token::Do` already exists in `token.rs`.

---

## 🤔 4. You decide

| Question | Things to think about |
|---|---|
| Which rewrite shape? | The flag version above, or another one. What does each cost? |
| Must the guard have parentheses `while (e)`? | The assignment writes them, but Eta's `while` doesn't need them |
| Can `}` and `while` be on **different lines**? | The lexer then adds a hidden `;` after the `}` |
| How do you name the hidden variable? | One fixed name, or a counter (`#do0`, `#do1`, …)? What about a `do` inside a `do`? |
| `return` inside the body | Write it down as a known limitation, or handle it? (decide with 🧡 Alexa) |
| Positions (spans) for the new tree pieces | Which part of the user's code should an error point at? |

Write your decisions in the issue for your part, so 🧡 Alexa can test them.

---

## ❗ 5. Watch out

> [!CAUTION]
> - ❗ **`} while` on the same line:** the normal code that reads a `{ ... }` block expects a `;` after the `}` (unless `else` follows), but `} while` has none. So the usual block reading can't be reused unchanged.
> - ❗ **Don't combine a flag with `|`:** in this compiler, `|` (or) **always** evaluates both sides, so the guard would run before the first round.
> - ❗ **Check the hidden name survives:** compile a `do/while` all the way to `.wat` and run it.
> - ❗ **`return` inside the body:** the typechecker treats every `while` as "might not run", so a function whose only `return` is inside a `do` body may be rejected.

---

## 🔔 6. Reminders

> [!IMPORTANT]
> - 💬 $\color{green}\textbf{ALWAYS}$ **comment your code**, clearly: what each part does and why.
> - 📦 $\color{red}\textbf{NEVER}$ `git add .`, it also adds your editor's files (like `.idea/`). Add your file by name: `git add rwetac/src/parser.rs`, and check `git status` before committing.
> - 🧹 $\color{red}\textbf{DON'T}$ run `cargo fmt`: it reformats the **whole** project, including 13 of the professor's files we never touched, so your pull request would look like you changed them. To tidy only your file: `rustfmt rwetac/src/parser.rs`.
> - ✅ $\color{green}\textbf{ALWAYS}$ run `cargo test --workspace` before a pull request: all green.
> - 🔗 Write `Closes #<issue number>` in your pull request description.

---

## 💡 7. Extra ideas · 🕒 *pending team approval*

- 💡 **Idea 2** with 🧡 Alexa: the condition calls a function that counts its calls. For a body that runs 3 times, the condition must be checked exactly 3 times.
- 💡 **Idea 3:** a broken `do/while` gives an error at the right place in the user's code.

## 📝 8. Your report parts
- `do/while` section: the rule, the before → after rewrite, and why you chose that shape
- The `return` limitation, if it applies (with 🧡 Alexa)
- Lessons learned from your part

## ✅ 9. Done when
- [ ] your decisions are written in your issue
- [ ] `cargo test --workspace` all green
- [ ] 🧡 Alexa's `do/while` examples give the right results
- [ ] pull request opened with `Closes #<issue number>`

<p align="center">🐾 🐾 🐾</p>
