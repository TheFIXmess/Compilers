# Decisions log

Every decision, with the date and the reason. This file feeds the report's
"design decisions" part. **Alexa:** sections 1 and 2 are the rules your tests
follow. Each ✅ row is a program that must work, and each ❌ row is a program that must fail.

---

## 1. `for` grammar (FINAL, 2026-11-30, VA; idea 4 included)

Shape and rewrite:
```
for START; COND; STEP { BODY }   ⟶   { START   while COND { { BODY }   STEP } }
```
No START → the outer block holds only the `while`. No STEP → the while's block holds only `{ BODY }`.

| Question | Decision | ✅ Must work | ❌ Must fail | Why |
|---|---|---|---|---|
| Line break before `{` | Accepted | `for i: int = 0; i < n; i = i + 1` ⏎ `{ ... }` | — | `while` and `if` already accept it |
| Parentheses around the header | Not allowed | `for i: int = 0; i < n; i = i + 1 { }` | `for (i: int = 0; i < n; i = i + 1) { }` | Not in the assignment's form; Eta's `while`/`if` don't use them |
| START | A **new** variable declaration, with or without `= value`, **or empty** (idea 4) | `i: int = 0` · `i: int` · `for ; i < n; i = i + 1 { }` | `i = 0` (not a declaration) · `a: int, b: int = 1, 2` (multi-declaration) | The loop variable belongs to the loop; empty START reuses a variable that already exists |
| COND | **Required**, must be a `bool` | `i < n` | `for i: int = 0; ; i = i + 1 { }` (missing) · `5` (not a bool) | Eta has no `break`: without a condition the loop could never stop |
| STEP | An assignment to something that exists (also multi-assign, also `a[k] = ...`), **or empty** (idea 4) | `i = i + 1` · `i, j = i + 1, j - 1` · `for i: int = 0; i < n; { i = i + 1 }` | `j: int = 0` (a declaration as the step) | Same rules as a normal assignment; a declaration there makes no sense |
| BODY | Must be `{ ... }`, may be empty | `{ }` | a body without braces | Braces mark where the step ends |
| `return` in the body | A body that **always** returns: rejected (known limitation, documented). A conditional return: fine | `if i == 2 { return i; }` inside a multi-line body | `{ return 7; }` → "This statement always returns, so the statements after it are unreachable" | Pure desugaring puts the step after the body. Same as `do/while` (section 2) |
| Loop variable after the loop | Doesn't exist after the loop | two `for i ...` loops one after the other · a `for i` when an outer `i` exists | using `i` after the loop | START lives in the loop's own block (a new scope) |

**Error positions (idea 3), what Alexa checks:**
- a non-bool COND → the error points at the condition itself (line:column of the `5`);
- a missing COND, a wrong START, a declaration as STEP, a body without `{` → our own message, at the offending token. The exact messages are listed just below.

**Exact error messages** (copy them into the snapshot tests):
- no START form: `for loop start must declare a new variable`
- multi-declaration START: `for loop start must be a single variable declaration`
- missing COND: `a for loop needs a condition`
- declaration as STEP: `for loop step must be an assignment, not a declaration`
- `= 5` as STEP: `for loop step must start with an assignment target`
- `i = {` as STEP: `for loop step needs a right-hand side`
- body without `{`: `a for loop body must be a block`

**Writing test programs, a trap:** in Eta, a statement ends with `;` or a
newline. A one-line body like `{ i = i + 1 }` fails with "Expected Semicolon"
for **every** loop, the professor's `while` included. Write bodies on several
lines, or as `{ i = i + 1; }`. Same for a loop that is the last thing inside
another one-line block: `if c { while ... { ...; }; }`.

**Spans rule (all three loops):** pieces the user wrote keep their real
position; pieces we invent (extra blocks, the `while`) get the position of the
loop's keyword (`for`, or Vivi's `do`/`while`), like the professor's `while`.

**Changes from the 2026-11-28 proposal:** empty START/STEP are now allowed
(idea 4); `i: int` without a value is allowed; multi-assign steps are allowed (we reuse the normal assignment reading).

---

## 2. `do / while` (Vivi, from her merged code, PR #12)

Shape and rewrite (the **copy** version, "loop peeling"):
```
do { BODY } while GUARD   ⟶   { { BODY }   while GUARD { BODY } }
```
Needs `#[derive(Clone)]` on the tree types in `ast.rs` (Vivi's change).

| Question | Decision | ✅ Must work | ❌ Must fail |
|---|---|---|---|
| Body | Must be `{ ... }`, may be empty | `do { } while i < 0` | `do i = i + 1` ⏎ `while i < 3` → "Expected LBrace" |
| `}` and `while` on different lines | Accepted | `}` ⏎ `while i < 3` | — |
| `} ; while` (typed `;`) | Accepted, consistent with `if`: `} ; else` already compiles | `} ; while i < 3` | — |
| Parentheses around GUARD | Accepted (they're just a normal expression in brackets) | `} while (i < 3)` | — |
| GUARD | Must be a `bool` | `i < 3` | `} while 5` → error at the `5` (tested: "Guard of While has to have Type bool") |
| `return` in the body | Same limitation as `for` | conditional return | `do { return 7; } while ...` → "This statement always returns…" (tested) |

The parser can't tell a typed `;` apart from one the lexer inserts
(it is a normal `;` either way). Trade-off (Vivi's note): copying the body makes the
output bigger but not slower; the alternative was a hidden flag variable.

---

## 3. Where to desugar: in the parser (AGREED)

Both options are valid desugaring, since the assignment doesn't say *where*.
Option A (in the parser) changes only `token.rs` and `parser.rs` (plus `Clone`
in `ast.rs` for Vivi's copy version) and leaves every other professor file and
test untouched. Option B (new tree nodes plus a separate `desugar.rs` step before
the resolver) is in the report as "alternative considered": cleaner split,
closer to real compilers (rustc), but it changes the resolver, typechecker and
code generator, and some test helpers skip `compile.rs`.

---

## 4. Workflow (AGREED)

- Team repo: private, created by VA from commit `481c766`, first commit `.gitattributes`.
- **One branch per member for all their work:** `vale-for`, `vivi-do-while`, `alexa-tests`. Before each pull request: `git pull origin main` into your branch.
- parser.rs, as it really is now: dispatch lines `Token::While` → `Token::Do` (Vivi) → `Token::For` (Vale) → `Token::Return`. `parse_for` right after `parse_while`; `parse_do_while` right after `parse_if`.
- Don't run `rustfmt` on the whole of `parser.rs`: one line of Vivi's isn't formatted, and the formatter would change it in someone else's commit.
- Reviews: no GitHub Pro, so it's a team rule, not enforced by GitHub.
- AI policy (`AI-statement.pdf`): AI is allowed as a study help and for polishing comments; everyone must be able to explain their own code.

---

## 5. Extra ideas: vote result (2026-11-29)

All approved: idea 1 (the rewrite is exact), idea 2 (count condition checks),
idea 3 (errors point at the right place), idea 4 (empty start/step in `for`),
and the before → after table.
