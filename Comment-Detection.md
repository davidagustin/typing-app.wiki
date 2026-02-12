# Comment Detection

TypeCode includes a language-aware comment detection system that auto-skips comment lines during typing practice. This allows users to focus on typing actual code logic rather than comments.

---

## How It Works

The `isCommentLine()` function in `app/hooks/useTypingEngine.ts` examines a line of code (after leading whitespace has been stripped) and returns `true` if the entire line is a comment.

```typescript
function isCommentLine(lineContent: string): boolean {
  const trimmed = lineContent.trim();
  if (!trimmed) return false;

  // C-style single-line: //
  if (trimmed.startsWith("//")) return true;

  // Block comment markers: /* and */
  if (trimmed.startsWith("/*") || trimmed.startsWith("*/")) return true;
  // Block comment continuation: * (space) or lone *
  if (/^\*(\s|$)/.test(trimmed)) return true;

  // Hash comments — but NOT preprocessor directives or Rust attributes
  if (trimmed.startsWith("#")) {
    if (trimmed.startsWith("#!") || trimmed.startsWith("#[")) return false;
    if (/^#\s*(include|define|ifdef|ifndef|endif|else|elif|pragma|undef|error|warning)\b/.test(trimmed))
      return false;
    return true;
  }

  // SQL / Lua / Haskell double-dash (but not HTML -->)
  if (trimmed.startsWith("--") && !trimmed.startsWith("-->")) return true;

  return false;
}
```

---

## Supported Comment Styles

| Pattern | Languages | Example |
|---------|-----------|---------|
| `//` | JavaScript, TypeScript, C, C++, Java, Go, Rust, Swift, Kotlin, PHP | `// This is a comment` |
| `/* ... */` | JavaScript, TypeScript, C, C++, Java, CSS, PHP | `/* Block comment */` |
| `* ...` | Block comment continuation | `* middle of block` |
| `#` | Python, Ruby, Shell, PHP | `# This is a comment` |
| `--` | SQL, Lua, Haskell | `-- This is a comment` |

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
| `-->` | HTML comment closing | `-->` |

---

## Skip Behavior

The `skipCommentsAndWhitespace()` function runs in two contexts:

### 1. Initialization
When the code is first loaded, the function runs from index 0. Any comment lines at the very start of the code (e.g., license headers, file documentation) are auto-completed before the user starts typing.

### 2. After Enter
When the user presses Enter to advance past a newline character, the function runs from the next character. It auto-completes:

1. **Leading whitespace** (spaces and tabs) on the next line
2. **Blank lines** (empty or whitespace-only)
3. **Full-line comments** (detected by `isCommentLine()`)
4. Repeats steps 1-3 for consecutive comment/blank lines

The cursor lands on the first character of the next non-comment, non-blank line.

### Example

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

---

## Limitations

- Only detects **full-line** comments. Inline comments (e.g., `x = 5 // init`) are not detected; the user types the entire line.
- Multi-line string literals that look like comments (e.g., Python `"""..."""`) may be incorrectly detected if they appear on their own line starting with `#`.
- The detection is syntax-based, not semantics-based. It does not parse the language's AST.
