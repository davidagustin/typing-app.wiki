# Lessons and Languages

## Built-In Lessons

TypeCode ships with 12 lessons, each using idiomatic code patterns from the respective language.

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
