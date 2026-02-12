# Architecture

## File Structure

The entire application is 15 source files with clear separation of concerns.

```
app/
├── routes/                    # Page-level components (4 routes)
│   ├── home.tsx               # Landing page with hero, features, language list
│   ├── lessons.tsx            # Lesson grid + custom uploads section
│   ├── custom.tsx             # Custom code upload/paste interface
│   └── practice.tsx           # Main typing practice interface
│
├── components/                # Reusable UI components
│   ├── Header.tsx             # Top navigation bar
│   ├── LessonCard.tsx         # Lesson preview card for the grid
│   ├── StatsBar.tsx           # Fixed bottom bar: WPM, accuracy, time, progress
│   └── ResultsScreen.tsx      # Modal overlay showing final results
│
├── hooks/                     # Custom React hooks
│   ├── useTypingEngine.ts     # Core typing state machine (reducer)
│   ├── useTimer.ts            # Elapsed time tracking with start/stop/reset
│   └── useLocalStorage.ts     # CRUD for custom lessons + result history
│
├── data/
│   └── lessons.ts             # 12 built-in code lessons with metadata
│
├── routes.ts                  # Route configuration (React Router 7)
├── root.tsx                   # Root layout (HTML shell, meta, CSS imports)
├── entry.server.tsx           # SSR entry point for Cloudflare Workers
└── app.css                    # Global styles, character states, animations
```

---

## Design Principles

### 1. Pure Reducer for Core Logic

The typing engine (`useTypingEngine.ts`) is implemented as a pure reducer function. Every keystroke dispatches an action, and the reducer produces a new immutable state. This means:

- **Testable** -- Feed in a state + action, assert on the output. No mocking needed.
- **Predictable** -- Same input always produces the same output.
- **Debuggable** -- You can log every state transition to trace bugs.

### 2. Zero External Dependencies (UI Layer)

The project deliberately avoids UI component libraries (Chakra, Radix, shadcn), state management (Redux, Zustand), and animation libraries (Framer Motion). Everything is built with:

- `useReducer` for the typing engine state machine
- `useState` and `useCallback` for local component state
- `useMemo` for derived computations (line splitting, active line detection)
- `useRef` for DOM access (scroll-into-view, focus management)
- Raw CSS animations for the blinking cursor and fade-in effects

### 3. Separation via Custom Hooks

Each hook encapsulates a single responsibility:

| Hook | Responsibility | State Shape |
|------|---------------|-------------|
| `useTypingEngine` | Character matching, cursor movement, keystroke counting | `chars[]`, `currentIndex`, `isComplete`, keystroke counts |
| `useTimer` | Elapsed seconds, start/stop/reset | `seconds`, `isRunning` |
| `useLocalStorage` | Custom lesson CRUD, result history, best scores | JSON in localStorage |

### 4. SSR with Edge Deployment

React Router 7 enables full server-side rendering. The app is deployed on Cloudflare Workers, which means:

- HTML is rendered at the edge (closest data center to the user)
- First paint includes actual content (not a loading spinner)
- `isbot` middleware detects crawlers and serves optimized responses

---

## Component Hierarchy

```
Root (root.tsx)
└── Routes
    ├── Home
    │   └── Header
    │
    ├── Lessons
    │   ├── Header
    │   ├── LessonCard[] (built-in)
    │   ├── Custom Upload Cards[] (from localStorage)
    │   └── Upload CTA Link
    │
    ├── Custom
    │   └── Header
    │
    └── Practice
        ├── Header
        ├── Lesson Info Bar
        ├── Code Display
        │   └── CodeLine[] (one per line of code)
        │       └── Character Spans[] (one per character)
        ├── StatsBar (fixed bottom)
        └── ResultsScreen (overlay, shown on completion)
```

---

## Data Flow

### Typing Session

```
1. User navigates to /practice/:lang/:project
2. Lesson code is resolved (built-in or custom from localStorage)
3. useTypingEngine initializes: code -> CharState[] array
4. Document-level keydown listener captures all keystrokes
5. Each keystroke dispatches to typingReducer
6. Reducer produces new state (chars, currentIndex, metrics)
7. React re-renders affected CodeLine components
8. StatsBar reads derived metrics (WPM, accuracy, progress)
9. On completion: timer stops, results saved, overlay shown
```

### Custom Lesson Upload

```
1. User navigates to /custom
2. Paste code or upload a file
3. Select language, optionally name the file
4. Click "Start Typing"
5. Code is cleaned (line endings, trailing whitespace)
6. Saved to localStorage array with unique ID
7. Navigate to /practice/custom/{id}
8. Practice page loads lesson by ID from localStorage
```

---

## Routing

Defined in `app/routes.ts` using React Router 7:

| Path | Component | Description |
|------|-----------|-------------|
| `/` | `home.tsx` | Landing page |
| `/lessons` | `lessons.tsx` | Lesson selection grid |
| `/custom` | `custom.tsx` | Custom code upload |
| `/practice/:lang/:project` | `practice.tsx` | Typing practice interface |

For custom uploads, the route becomes `/practice/custom/{custom-id}` where the ID is a timestamp-based unique identifier.
