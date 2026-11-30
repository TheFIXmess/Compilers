<p align="center">
  <img src="assets/banner.svg" alt="Assignment 1 team guide" width="100%">
</p>

> [!IMPORTANT]
> ## 🎯 Main Goal
> Add **`for`** and **`do { } while (e)`** loops to the Eta compiler, by rewriting
> them into the `while` loop it already has. This is called **desugaring**.

⏰ **Tuesday 1 December 2026 · 23:59**

---

## 🐾 Your guides

| Who | Guide |
|---|---|
| 💙 $\color{blue}\textbf{Everyone}$ | [report-notes.md](report-notes.md): what goes in the report |
| 🩷 $\color{magenta}\textbf{Vale}$ | [vale.md](vale.md): tokens + `for` |
| 💚 $\color{teal}\textbf{Vivi}$ | [vivi.md](vivi.md): `do / while` |
| 🧡 $\color{orange}\textbf{Alexa}$ | [alexa.md](alexa.md): tests + report evidence |

---

## 😺 Our main decision

> [!TIP]
> ### We rewrite the new loops inside the parser.
> - Only three files of the compiler change: `rwetac/src/token.rs`, `rwetac/src/parser.rs`, and `rwetac/src/ast.rs` (only `#[derive(Clone)]`, which Vivi's `do/while` needs to copy the body).
> - Every later part of the compiler (resolver, typechecker, code generation) stays exactly as the professor wrote it.
> - The other option (a separate rewriting step) goes in the report as "alternative we considered".

---

## 💡 Extra ideas

> [!NOTE]
> We voted on these on 29/11: **all approved**. Status: 🕒 **Pending** = still to discuss · ✅ **Approved** = we're doing it · ❌ **Dropped**

**💡 1. The rewrite is exact** · ✅ Approved · 🧡 $\color{orange}\textbf{Alexa}$ with 🩷 $\color{magenta}\textbf{Vale}$
We write the same small program twice: once with our new `for`, once by hand
with `{ }` and `while`, in exactly the shape our rewrite produces. Then we ask
the compiler to show its internal translation of both (`--wtac`). If the two
are identical, we've **proven** our `for` becomes exactly the `while` we planned.

**💡 2. Count how many times the condition is checked** · ✅ Approved · 💚 $\color{teal}\textbf{Vivi}$ with 🧡 $\color{orange}\textbf{Alexa}$
The loop condition calls a small function that adds 1 to a counter every time
it's called. When the body runs 3 times, a `do/while` must check the condition
**exactly 3 times** (a normal `while` checks it 4 times: once more at the start).
This proves `do/while` never checks the condition before the first round,
which is the most likely place for a bug.

**💡 3. Errors point at the right place** · ✅ Approved · 🩷 $\color{magenta}\textbf{Vale}$ for `for`, 💚 $\color{teal}\textbf{Vivi}$ for `do/while`
When someone writes a broken loop, for example `for i: int = 0; 5; i = i + 1 { }`
(5 isn't true or false), the error must point at the `5`, at the right line
and column of the user's code. It also gives us a head start on Assignment 2,
which is all about error messages.

**💡 4. Leave out the start or the step in `for`** · ✅ Approved, done in the code · 🩷 $\color{magenta}\textbf{Vale}$, tests by 🧡 $\color{orange}\textbf{Alexa}$Accept loops like `for ; i < n; { }` when the variable already exists. The
condition stays required: Eta has no `break`, so without a condition the
loop would never stop.

---

## 🐈 Git & code rules

> [!WARNING]
> These keep our work safe. Please read them all.

1. $\color{green}\textbf{ALWAYS}$ work in **our** repo, `github.com/TheFIXmess/Compilers`, not the professor's. Check with `git remote -v`.
2. Rust **1.85 or newer**: `rustc --version`.
3. **One branch per person**, named `name-task`: `vale-for`, `vivi-do-while`, `alexa-tests`.
   $\color{green}\textbf{ALWAYS}$ create it from the latest `main`:
   `git switch main` → `git pull` → `git switch -c vivi-do-while`
4. $\color{red}\textbf{NEVER}$ commit straight to `main`. $\color{green}\textbf{ALWAYS}$ go through a pull request.
5. $\color{green}\textbf{DO}$ add files one by one: `git add rwetac/src/parser.rs`.
   $\color{red}\textbf{NEVER}$ use `git add .`: it grabs junk files from your editor (like `.idea/`).
   $\color{green}\textbf{ALWAYS}$ check `git status` before every commit.
6. $\color{red}\textbf{DON'T}$ run `cargo fmt` on the whole project: it rewrites 13 of the professor's
   files that we never touched. To tidy only your file: `rustfmt rwetac/src/parser.rs`.
   ⚠️ On `parser.rs` this also reformats one of Vivi's lines (`body : Box::new(body)`), so
   check `git diff` afterwards and keep only your own changes.
7. Before opening a pull request, `cargo test --workspace` $\color{green}\textbf{MUST}$ be all green.
8. **Pull requests:** 🩷 Vale (repo maintainer) reviews and merges 💚 Vivi's and
   🧡 Alexa's. Vivi or Alexa takes a quick look at Vale's. No answer within a few
   hours → merge, and look at it afterwards.
9. $\color{green}\textbf{ALWAYS}$ start a work session with `git pull` on `main`, and bring `main` into
   your branch, so you see the others' work early.
10. Line endings are already fixed for everyone by the `.gitattributes` file.
    If your editor shows `CRLF` in the corner for a file you made, switch it to `LF`.
11. $\color{green}\textbf{ALWAYS}$ comment your code. Comments must be **clear** and **explain
    everything**: what each part does, and why. Anyone in the team should be
    able to understand your code just by reading it.

---

## 🗂️ Where to find things

| What | Where |
|---|---|
| 📌 Team decisions and tasks | GitHub → **Issues** tab |
| 📏 Final loop rules (what must work, what must fail) | `decisions.md` in this folder |
| 📘 Your personal guide | this folder: `vale.md`, `vivi.md`, `alexa.md` |
| 📝 Things to put in the report | `report-notes.md` (everyone adds to it) |

---

## 📌 How we use GitHub Issues

An **issue** is a small task or decision page on GitHub, with a checklist.

| | |
|---|---|
| 🔎 **See your tasks** | ⟶ repo → **Issues** tab → filter **Assignee: me** |
| ☑️ **Tick a box** | ⟶ click the checkbox directly in the issue |
| 💬 **Discuss** | ⟶ write a comment at the bottom. Write `@name` to notify someone |
| 🔗 **Link your code** | ⟶ in your pull request description, write `Closes #5` (the issue number). When the pull request is merged, the issue closes by itself |
| ✅ **Close by hand** | ⟶ at the bottom of the issue, click **Close issue** when everything is done |

<p align="center">🐱 🐾 🐾 🐾 😸</p>
