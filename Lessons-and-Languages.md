# Lessons and Languages

## Built-In Lessons

TypeCode ships with 49 lessons across 46 languages, each using idiomatic code patterns from the respective language.

### Core Programming Languages (42 lessons)

| Language | Project | Pattern | File | Lines |
|----------|---------|---------|------|-------|
| JavaScript | Express Server | REST API with middleware | `server.js` | 37 |
| TypeScript | Repository Pattern | Generics, interfaces, type constraints | `repository.ts` | 44 |
| Python | Data Processor | Type hints, comprehensions, defaultdict | `processor.py` | 40 |
| Rust | Config Parser | Result, pattern matching, iterators | `config.rs` | 50 |
| Go | HTTP Handler | sync.RWMutex, JSON encoding, structs | `handler.go` | 49 |
| Java | Stream Processing | Stream API, Collectors, Optional | `Analytics.java` | 44 |
| C | Linked List | void pointers, function pointers, malloc | `list.c` | 54 |
| Ruby | Comparable Class | attr_accessor, spaceship operator, symbols | `product.rb` | 49 |
| Swift | LRU Cache | Protocol-oriented, generics, mutating | `LRUCache.swift` | 50 |
| CSS | Dashboard Layout | Grid, custom properties, media queries | `dashboard.css` | 57 |
| Kotlin | Task Manager | Data classes, enum, functional operations | `TaskManager.kt` | 46 |
| PHP | Cache Manager | Strict types, constructor promotion, readonly | `CacheManager.php` | 68 |
| C++ | Generic Data Structures | Templates, RAII, iterators | Various |
| C# | LINQ Operations | Extension methods, lambdas, generics | Various |
| Scala | Functional Programming | Case classes, pattern matching, collections | Various |
| Haskell | Pure Functions | Type classes, monads, lazy evaluation | Various |
| Lua | Scripting Patterns | Tables, metatables, coroutines | Various |
| R | Statistical Computing | Data frames, vectorized operations | Various |
| Perl | Text Processing | Regular expressions, hashes, references | Various |
| Bash | Shell Scripting | Parameter expansion, pipes, conditionals | Various |
| PowerShell | System Administration | Cmdlets, pipelines, objects | Various |
| Dart | Flutter Development | Async/await, streams, widgets | Various |
| Elixir | Concurrent Programming | Pattern matching, pipelines, OTP | Various |
| Clojure | Immutable Data | Persistent data structures, macros | Various |
| F# | Functional-First | Type providers, computation expressions | Various |
| OCaml | Type Inference | Algebraic data types, modules | Various |
| Julia | Scientific Computing | Multiple dispatch, metaprogramming | Various |
| Zig | Systems Programming | Comptime, error handling, allocators | Various |
| Nim | Metaprogramming | Macros, templates, compile-time evaluation | Various |
| SQL | Database Queries | Joins, subqueries, window functions | Various |
| HTML | Markup Semantics | Semantic tags, accessibility, forms | Various |
| Erlang | Distributed Systems | Actor model, fault tolerance, OTP | Various |
| Groovy | JVM Scripting | Dynamic typing, closures, DSLs | Various |
| Objective-C | iOS Development | Message passing, protocols, categories | Various |
| Assembly | Low-Level Programming | Registers, instructions, memory addressing | Various |
| COBOL | Legacy Systems | Records, paragraphs, file handling | Various |
| Fortran | Scientific Computing | Arrays, subroutines, mathematical operations | Various |
| Prolog | Logic Programming | Facts, rules, unification | Various |
| Scheme | Lisp Dialect | S-expressions, recursion, continuations | Various |
| Ada | Safety-Critical Systems | Strong typing, tasking, contracts | Various |
| Pascal | Structured Programming | Records, procedures, strong typing | Various |
| MATLAB | Numerical Computing | Matrices, plotting, vectorization | Various |

### Frontend Framework Lessons (7 lessons)

| Framework | Project | Pattern | File | Lines |
|-----------|---------|---------|------|-------|
| React | Todo App | Hooks, state management, event handling | `TodoApp.tsx` | ~50 |
| React | Custom Hooks | Hook composition, reusable logic | `useCustomHook.tsx` | ~50 |
| Angular | Auth Service | Services, RxJS, dependency injection | `auth.service.ts` | ~50 |
| Angular | Data Table | Components, directives, lifecycle hooks | `data-table.component.ts` | ~50 |
| Vue | Shopping Cart | Composition API, reactive state | `ShoppingCart.vue` | ~50 |
| Vue | Search Filter | Computed properties, watchers, directives | `SearchFilter.vue` | ~50 |

All lessons feature syntax highlighting powered by a custom tokenizer that supports all 46 languages.

### Lesson Data Structure

Each lesson is defined as a `Lesson` object in `app/data/lessons.ts`:

```typescript
interface Lesson {
  id: string;            // Unique identifier (e.g., "javascript-express")
  language: string;      // Display name (e.g., "JavaScript")
  languageSlug: string;  // URL slug (e.g., "javascript")
  project: string;       // Project name (e.g., "Express Server")
  projectSlug: string;   // URL slug (e.g., "express")
  description: string;   // Brief description
  fileName: string;      // Display filename (e.g., "server.js")
  code: string;          // The actual code to type
  color: string;         // Language brand color (hex)
}
```

---

## Custom Uploads

Users can upload or paste any code to practice with.

### Upload Flow

1. Navigate to `/custom`
2. Select a language from the dropdown (17 options)
3. Either paste code into the textarea or upload a file
4. Optionally set a filename
5. Click "Start Typing"

### Code Cleaning

Before storage, custom code is normalized:

```typescript
function cleanCode(raw: string): string {
  let code = raw.replace(/\r\n/g, "\n").replace(/\r/g, "\n"); // Normalize line endings
  code = code.split("\n").map(line => line.trimEnd()).join("\n"); // Trim trailing whitespace
  code = code.replace(/\n+$/, ""); // Remove trailing newlines
  return code;
}
```

### Storage Format

Custom lessons are stored in `localStorage` under the key `typecode-custom-lessons` as a JSON array:

```typescript
interface CustomLesson {
  id: string;          // Unique ID (e.g., "custom-1707612345678")
  code: string;        // Cleaned code
  language: string;    // Selected language
  fileName: string;    // Display filename
  uploadedAt: string;  // ISO timestamp
}
```

### Migration

The application migrates from the legacy single-lesson format (`typecode-custom-lesson` key) to the new array format automatically on first read. The old key is deleted after migration.

### Management

On the lessons page (`/lessons`), custom uploads appear in a "Your Uploads" section with:

- Cards matching the built-in lesson card style
- Per-file delete button (appears on hover)
- "Delete All" button to clear all custom uploads

### Supported File Extensions

`.js`, `.ts`, `.tsx`, `.jsx`, `.py`, `.rs`, `.go`, `.java`, `.c`, `.cpp`, `.h`, `.rb`, `.swift`, `.css`, `.kt`, `.php`, `.sh`, `.html`, `.sql`, `.txt`, `.md`

---

## Results and Scoring

After completing a lesson, results are displayed with:

| Metric | Calculation |
|--------|------------|
| WPM | `(correctKeystrokes / 5) / (minutes)` |
| Accuracy | `(correctKeystrokes / totalKeystrokes) * 100` |
| Rating | Based on WPM: >80 Excellent, >60 Great, >40 Good, else Keep Practicing |

Results are persisted in localStorage under `typecode-results`. The best WPM for each lesson is shown on the lesson card.
