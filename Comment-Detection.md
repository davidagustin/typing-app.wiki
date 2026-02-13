# Comment Detection

TypeCode includes a language-aware comment detection system that auto-skips both full-line comments and inline comments during typing practice. This allows users to focus on typing actual code logic rather than comments.

---

## How It Works

### Full-Line Detection

The `isCommentLine()` function in `app/hooks/useTypingEngine.ts` examines a line of code (after leading whitespace has been stripped) and returns `true` if the entire line is a comment.

**Space-After-Marker Heuristic**: For certain comment markers (`#`, `--`, `%`, `(*`), the function requires a space or newline after the marker to distinguish comments from code constructs. This prevents false positives on:
- CSS custom properties (`--primary-color: #000`)
- CSS ID/attribute selectors (`#header`, `[href*="#"]`)
- C pointer dereferences (`*ptr`)
- Ruby operators (`#{}`, `**`, `*`)
- MATLAB operators (`.*`, `*`)

### Inline Detection

The `detectInlineComment()` function checks whether the remaining text on the current line (after the character just typed) is whitespace followed by a comment marker. If detected, the comment portion is auto-completed.

The **whitespace requirement** is critical for avoiding false positives -- it prevents matching URLs (`http://`), modulo operators (`x%2`), and statement terminators (`;`).

**Excluded from inline detection**: `%`, `;`, and bare `#` are NOT treated as inline comment starters to avoid conflicts with modulo operators, statement terminators, and CSS hex colors.

---

## Supported Comment Styles

### Full-Line Comments (`isCommentLine`)

| Pattern | Languages | Example |
|---------|-----------|---------|
| `//` | JavaScript, TypeScript, C, C++, Java, Go, Rust, Swift, Kotlin, PHP, C#, Scala, Dart, Zig | `// This is a comment` |
| `/* ... */` | JavaScript, TypeScript, C, C++, Java, CSS, PHP | `/* Block comment */` |
| `* ...` | Block comment continuation | `* middle of block` |
| `#` | Python, Ruby, Shell, PHP, Perl, R, Nim, PowerShell, YAML | `# This is a comment` |
| `--` | SQL, Lua, Haskell, Ada | `-- This is a comment` |
| `<!--` / `-->` | HTML, XML | `<!-- This is a comment -->` |
| `%` | MATLAB, LaTeX, Erlang, Prolog | `% This is a comment` |
| `(*` / `*)` | OCaml, Pascal, F# | `(* Block comment *)` |
| `{-` / `-}` | Haskell | `{- Block comment -}` |
| `;;` | Lisp, Clojure, Assembly | `;; This is a comment` |
| `REM` | Batch/CMD | `REM This is a comment` |

### Inline Comments (`detectInlineComment`)

These are detected when the remaining text on a line starts with whitespace followed by:

| Pattern | Languages | Example |
|---------|-----------|---------|
| `//` | C-family, Go, Rust, Swift, Kotlin, etc. | `x = 5 // initialize` |
| `/*` | C-family, CSS | `x = 5 /* note */` |
| `--` | SQL, Lua, Haskell, Ada | `x = 5 -- initialize` |
| `<!--` | HTML, XML | `<div> <!-- note -->` |

**Note**: `#`, `%`, and `;` are excluded from inline comment detection to prevent false positives on:
- `#` in CSS hex colors (`color: #fff`)
- `%` as modulo operator (`x % 2`)
- `;` as statement terminator (JavaScript, C, etc.)

---

## Exclusions

The following patterns start with comment-like characters but are NOT treated as comments:

| Pattern | Reason | Example |
|---------|--------|---------|
| `#include` | C/C++ preprocessor directive | `#include <stdio.h>` |
| `#define` | C/C++ preprocessor directive | `#define MAX 100` |
| `#ifdef` / `#ifndef` / `#endif` | Conditional compilation | `#ifdef DEBUG` |
| `#else` / `#elif` | Conditional compilation | `#else` |
| `#pragma` | Compiler directive | `#pragma once` |
| `#undef` / `#error` / `#warning` | Preprocessor commands | `#undef FOO` |
| `#!` | Shebang line | `#!/usr/bin/env python3` |
| `#[` | Rust attribute | `#[derive(Debug)]` |

---

## Skip Behavior

### 1. Initialization
When the code is first loaded, the function runs from index 0. Any comment lines at the very start of the code (e.g., license headers, file documentation) are auto-completed before the user starts typing.

### 2. After Enter
When the user presses Enter to advance past a newline character, the function runs from the next character. It auto-completes:

1. **Leading whitespace** (spaces and tabs) on the next line
2. **Blank lines** (empty or whitespace-only)
3. **Full-line comments** (detected by `isCommentLine()`)
4. Repeats steps 1-3 for consecutive comment/blank lines

The cursor lands on the first character of the next non-comment, non-blank line.

### 3. After Each Correct Character (Inline)
When the user types a correct character, the engine checks if the remaining text on the current line is an inline comment. If detected, all characters from the whitespace through the end of the comment are auto-completed, and the cursor advances to the newline character.

### Example: Full-Line Comments

Given this code:
```javascript
app.get("/api/tasks", (req, res) => {
  const items = [...tasks.values()];
  res.json({ data: items });
});

// Create a new task
// Validates input before saving
app.post("/api/tasks", (req, res) => {
```

After the user types `});` and presses Enter:
- The blank line is auto-completed
- `// Create a new task` is auto-completed
- `// Validates input before saving` is auto-completed
- The cursor lands on `app.post(...)` -- the next real code to type

### Example: Inline Comments

Given this code:
```javascript
triplets.add(triplet.toString()) // Convert to string
```

After the user types `)` (closing the `toString()` call):
- ` // Convert to string` is auto-completed
- The cursor advances to the newline (or end of file)

---

## Limitations

- Multi-line string literals that look like comments (e.g., Python `"""..."""`) may be incorrectly detected if they appear on their own line starting with `#`.
- The detection is syntax-based, not semantics-based. It does not parse the language's AST.
- Inline comment detection requires at least one whitespace character before the comment marker. Comments immediately adjacent to code (e.g., `x=5//rare`) are not detected.
