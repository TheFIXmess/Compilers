<p align="center">
  <img src="assets/header-alexa.svg" alt="Alexa: tests + report evidence" width="100%">
</p>

🌿 **Branch:** `alexa-tests` · 🎯 **Your role:** prove the new loops work, and collect the evidence for the report.

This page is an **outline + reminders**. The choices are **yours**: look
for the 🤔 sections. Good news: you can start **now**, without our code. The
examples and the hand-written versions only need pen, paper and an editor.

---

## 🧰 0. What you need installed

| Tool | Why |
|---|---|
| **Rust** (1.85 or newer, check with `rustc --version`) | ❗ Needed to **run** the tests: `cargo` comes with Rust |
| **VS Code**, or any editor | ✅ Fine for **writing** the `.eta` files. Optional: the "rust-analyzer" extension, for reading the Rust code |

So: write in VS Code, but run the commands with Rust installed.

---

## 🧪 1. The 6 examples (deliverable 1)

📁 **Where:** in our repo, folder `runtime/tests/integration_tests/`, one `.eta` file each.
That folder comes from the **professor's code** (our repo is a copy of it), and
it already holds his examples. Use his
`runtime/tests/integration_tests/loop_never_runs.eta` as a model.

⚙️ **How it works:** the **first line** of each file says the expected result:
```
// EXPECT: 10
```
`cargo test` then compiles the file, runs it (with and without optimization),
and checks that `main` returns 10. `main` must return an `int`.

**Our suggestion** (you can change it):

| # | File | What it shows | Expected |
|---|---|---|---|
| 1 | `for_basic.eta` | sum of 0 + 1 + 2 + 3 + 4 | 10 |
| 2 | `for_zero.eta` | condition false from the start: the body never runs | 0 |
| 3 | `for_nested.eta` | a loop inside a loop (2 × 3 rounds) | 6 |
| 4 | `do_basic.eta` | count up from 0 until 4 | 4 |
| 5 | `do_false.eta` | condition false: the body still runs **once** | 1 |
| 6 | `mixed_loops.eta` | a `for` with a `do/while` inside, plus a variable with the same name outside the loop that must stay unchanged | 6 |

> [!TIP]
> 🧮 Work out every expected number **on paper first**, round by round. If the computer
> later disagrees, either our code or the math is wrong, and that's exactly what we want to find.

> [!WARNING]
> ❗ **No loops that never end.** Eta has no `break`, so an endless loop freezes the test.

---

## 📏 2. The `for` rules (so your examples match our code)

The only accepted shape:
```
for  START ;  CONDITION ;  STEP  {
    BODY
}
```

| Rule | ✅ Accepted | ❌ Rejected |
|---|---|---|
| **START** must create a **new** variable | `for i: int = 0; ...` | `for i = 0; ...` (reusing an existing `i`) |
| **CONDITION** must be true/false | `... ; i < 3; ...` | `... ; 5; ...` |
| **STEP** is **one** assignment | `... ; i = i + 1 {` | `... ; i, j = i + 1, j - 1 {` |
| All **3 parts** are required | `for i: int = 0; i < 3; i = i + 1 { }` | `for ; i < 3; { }` |
| **No parentheses** around the header | `for i: int = 0; i < 3; i = i + 1 { }` | `for (i: int = 0; i < 3; i = i + 1) { }` |
| A **line break** before `{` is fine | `for i: int = 0; i < 3; i = i + 1` ⏎ `{ }` | |
| An **empty body** is fine | `{ }` | |
| The variable **disappears** after the loop | | using `i` after the loop's `}` is an error |

---

## ✍️ 3. How to write a `for` "by hand" (for idea 1)

"By hand" means: a **real Eta program** that does the same thing **without**
`for`, using only `{ }` and `while`. It's exactly what our compiler does
internally.

**Recipe:**
1. Open a `{ }` around everything.
2. Inside it, put the **START** as a normal line.
3. Then write `while CONDITION {`.
4. Inside the `while`, put the **BODY** in its own `{ }`.
5. After the body, still inside the `while`, put the **STEP**.
6. Close the `while` and the outer `{ }`.

**Example:**

<table>
<tr><th>With <code>for</code></th><th>By hand</th></tr>
<tr><td>

```
for i: int = 0; i < 3; i = i + 1 {
    total = total + i
}
```

</td><td>

```
{
    i: int = 0
    while i < 3 {
        {
            total = total + i
        }
        i = i + 1
    }
}
```

</td></tr>
</table>

> [!CAUTION]
> ❗ Put every statement on **its own line**. A one-liner like `{ total = total + i }`
> fails, because the compiler only adds the hidden `;` at a line break.

---

## 🚫 4. Broken programs (must be rejected)

📁 **Where:**
- `rwetac/tests/inputs/invalid/` for **writing** mistakes (e.g. a missing `;` in the header, or `do { }` without `while`)
- `rwetac/tests/inputs/invalid_semantic/` for **meaning** mistakes (e.g. a condition that's a number, or using `i` after the loop)

⚙️ **How it works:** the test runs each file and saves the error message in a
"snapshot" file. The first time, you check the message makes sense and accept
it. Install the tool once with `cargo install cargo-insta`, then run
`cargo insta test` and `cargo insta review`.

---

## 🤔 5. You decide

| Question | Things to think about |
|---|---|
| Which 6 programs exactly? | The table above is a suggestion. Each one should test **a different thing** |
| Which broken programs? | Which mistakes would a real person make with `for` and `do/while`? |
| The `do/while` cases | Ask 💚 Vivi what she decided (parentheses? `}` and `while` on different lines?) |
| How to show results in the report | A table? Before → after? |

---

## 🔔 6. Reminders

> [!IMPORTANT]
> - 💬 $\color{green}\textbf{ALWAYS}$ **comment your test files**: what each program checks, and why the expected number is correct.
> - 📦 $\color{red}\textbf{NEVER}$ `git add .`, it also adds your editor's files (like `.idea/` or `.vscode/`). Add files by name, e.g. `git add runtime/tests/integration_tests/for_basic.eta`, and check `git status` before committing.
> - 🧹 $\color{red}\textbf{DON'T}$ run `cargo fmt`: it reformats the **whole** project, including the professor's files we never touched.
> - 📄 Save new files with **LF** line endings (bottom-right corner of VS Code: click `CRLF` → choose `LF`).
> - ✅ $\color{green}\textbf{ALWAYS}$ run `cargo test --workspace` before a pull request: all green.

🛠️ **Useful commands:**
```
cargo run --bin rwetac -- --parse  FILE.eta      shows the tree
cargo run --bin rwetac -- --validate FILE.eta    silence = OK
cargo run --bin rwetac -- --wtac FILE.eta        shows the internal translation (idea 1)
cargo run --bin rwetac -- FILE.eta               makes FILE.wat
cargo run --bin runtime -- FILE.wat              runs it, prints the result
cargo test -p runtime --test compiler_tests      runs only the examples
```

---

## 💡 7. Extra ideas · 🕒 *pending team approval*

- 💡 **Idea 1:** a `for` program and its hand-written version (section 3) give the same `--wtac` output → proof our rewrite is exact
- 💡 **Idea 2** with 💚 Vivi: a global counter counts how many times the loop condition is called. Body runs 3 times → 3 checks for `do/while`
- 💡 **The `return` limitation** with 💚 Vivi: a function whose only `return` is inside a `do` body. What happens?
- 💡 **Before → after table** for the report

## 📝 8. Report · 🕒 *to decide as a team*
- Who puts the final page together is **not decided yet**
- Your parts: the tests, the examples' results, and whichever extra ideas we approve

## ✅ 9. Done when
- [ ] 6 examples pass
- [ ] broken programs give sensible errors
- [ ] fresh-download check: clone our repo into a new folder, build, run the examples using only our own instructions
- [ ] a short "how to run" section written

<p align="center">🐾 🐾 🐾</p>
