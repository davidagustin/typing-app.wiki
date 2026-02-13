# TypeCode Wiki

Welcome to the TypeCode wiki -- the complete documentation for the typing practice application built for programmers.

**Live Demo:** [typing-app.app-production.workers.dev](https://typing-app.app-production.workers.dev/)

---

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System design, file structure, and design patterns |
| [Typing Engine](Typing-Engine) | Deep dive into the core state machine |
| [Lessons & Languages](Lessons-and-Languages) | Built-in lessons and custom upload system |
| [Comment Detection](Comment-Detection) | Language-aware comment skipping algorithm |
| [Deployment](Deployment) | Cloudflare Workers deployment guide |
| [Contributing](Contributing) | How to contribute to the project |

---

## Overview

TypeCode is a precision typing practice application designed specifically for programmers. Unlike general-purpose typing tools that use random English words, TypeCode uses real programming syntax -- curly braces, arrow functions, generics, pattern matching, and all the characters developers type daily.

### What Makes It Different

- **Real code, not random words.** Every lesson is a functional code snippet from a real-world pattern (Express server, LRU cache, linked list, stream processing, etc.)
- **49 lessons across 46 languages.** JavaScript, TypeScript, Python, Rust, Go, Java, C, Ruby, Swift, CSS, Kotlin, PHP, C++, C#, Scala, Haskell, Lua, R, Perl, Bash, PowerShell, Dart, Elixir, Clojure, F#, OCaml, Julia, Zig, Nim, SQL, HTML, Erlang, Groovy, Objective-C, Assembly, COBOL, Fortran, Prolog, Scheme, Ada, Pascal, MATLAB, React, Angular, Vue
- **Framework support.** Dedicated lessons for React (hooks, custom hooks), Angular (services, components), and Vue (Composition API, directives)
- **Syntax highlighting.** Custom tokenizer supporting all 46 languages with accurate color-coding
- **Smart auto-completion.** Indentation and comment lines are auto-skipped so you focus on typing actual logic
- **Zero sign-up, zero backend.** Everything runs client-side with localStorage. No accounts, no tracking
- **Edge-deployed.** Runs on Cloudflare Workers for sub-50ms response times globally

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | React 19 + React Router 7 (SSR) |
| Language | TypeScript 5.9 |
| Styling | Tailwind CSS 4 + custom CSS |
| Build | Vite 6 |
| Hosting | Cloudflare Workers |
| State | React useReducer (no external libraries) |
| Storage | Browser localStorage |

### Production Dependencies

The entire application has only **4 production dependencies**: react, react-dom, react-router, and isbot. Zero UI libraries, zero state management packages, zero animation libraries. Every feature is built from scratch.
