# Typing Engine

The typing engine is the core of TypeCode. It is implemented as a pure reducer function in `app/hooks/useTypingEngine.ts`.

---

## State Shape

```typescript
interface CharState {
  char: string;
  status: "pending" | "correct" | "incorrect" | "active";
  autoCompleted?: boolean;
}

interface TypingState {
  chars: CharState[];
  currentIndex: number;
  isComplete: boolean;
  correctKeystrokes: number;
  incorrectKeystrokes: number;
  totalKeystrokes: number;
  hasStarted: boolean;
  code: string;
}
```

---

## State Transitions

### Initialization

1. Code string is split into individual characters
2. `skipCommentsAndWhitespace()` runs from index 0
3. Leading comment lines and blank lines are marked `autoCompleted`
4. First non-comment, non-whitespace character is marked `active`
5. `currentIndex` is set to that character's position

### Correct Character
```
chars[i].status: "active" -> "correct"
chars[i+1].status: "pending" -> "active"
currentIndex: i -> i+1
correctKeystrokes += 1
```

### Incorrect Character
```
chars[i].status: "active" -> "incorrect"
currentIndex: unchanged (user must backspace)
incorrectKeystrokes += 1
```

### Backspace (on incorrect)
```
chars[i].status: "incorrect" -> "active"
currentIndex: unchanged (user can now retry)
```

### Backspace (go back)
```
chars[i].status: "active" -> "pending"
All autoCompleted chars between previous and current: reset to "pending"
chars[prev].status: -> "active"
currentIndex: i -> prev
```

### Enter (newline)
```
chars[i] ("\n"): "active" -> "correct"
skipCommentsAndWhitespace() runs from i+1:
  - Whitespace (spaces/tabs): marked autoCompleted
  - Comment lines: marked autoCompleted
  - Blank lines: marked autoCompleted
Next non-comment char: marked "active"
```

### Tab
```
chars[i] ("\t"): "active" -> "correct"
chars[i+1]: "pending" -> "active"
currentIndex: i -> i+1
```

### Completion
When `currentIndex >= chars.length`, `isComplete` becomes `true`.

---

## Auto-Completion

The engine auto-completes characters that are not meaningful to type:

| Type | When | What Gets Skipped |
|------|------|-------------------|
| Indentation | After Enter | All leading spaces and tabs on the next line |
| Comments | After indentation skip | Entire comment lines (detected by `isCommentLine()`) |
| Blank lines | During skip loop | Empty lines between comments |
| Initial comments | On initialization | Comment lines at the start of the code |

Backspace reverses auto-completion: the cursor jumps back over all `autoCompleted` characters to the previous manually-typed character.

---

## Visual Rendering

Characters are rendered as individual `<span>` elements with CSS classes:

| Status | CSS Class | Appearance |
|--------|-----------|------------|
| `pending` | `.char-pending` | Dim gray |
| `correct` | `.char-correct` | White |
| `incorrect` | `.char-incorrect` | Red with red background |
| `active` | `.char-active` | Orange with blinking animation |

Special characters:
- **Newline**: Return symbol via CSS `::after`
- **Tab**: 4-character-width inline block
- **Space**: Preserved via `whitespace-pre` on container

---

## Metrics

```
WPM = (correctKeystrokes / 5) / (seconds / 60)
Accuracy = (correctKeystrokes / totalKeystrokes) * 100
Progress = (currentIndex / chars.length) * 100
```

Standard "5 characters = 1 word" convention for WPM.
