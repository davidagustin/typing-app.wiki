# Contributing

Contributions to TypeCode are welcome. This page covers the development workflow, code standards, and how to submit changes.

---

## Getting Started

```bash
git clone https://github.com/davidagustin/typing-app.git
cd typing-app
npm install
npm run dev
```

The dev server starts at `http://localhost:5173`.

---

## Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run type checking: `npx tsc --noEmit`
5. Run a production build to verify: `npm run build`
6. Commit with a clear message
7. Push and open a Pull Request

---

## Code Standards

### TypeScript
- Strict mode is enabled
- All function parameters and return types should be typed
- Prefer interfaces over type aliases for object shapes
- Use `const` assertions where applicable

### React
- Functional components only (no class components)
- Custom hooks for reusable logic
- `useCallback` for event handlers passed to child components
- `useMemo` for expensive derived computations

### Styling
- Tailwind CSS utility classes for layout and styling
- Custom CSS only for animations and character state classes (in `app.css`)
- Dark theme colors use CSS custom properties defined in `@theme`

### File Organization
- Routes in `app/routes/`
- Reusable components in `app/components/`
- Custom hooks in `app/hooks/`
- Static data in `app/data/`

---

## Adding a New Lesson

To add a new built-in lesson:

1. Open `app/data/lessons.ts`
2. Add a new `Lesson` object to the `lessons` array:

```typescript
{
  id: "language-project",
  language: "Language",
  languageSlug: "language",
  project: "Project Name",
  projectSlug: "project",
  description: "Brief description of the code pattern",
  fileName: "filename.ext",
  color: "#hexcolor",  // Use the language's brand color
  code: `your code here`,
}
```

3. The lesson automatically appears on the lessons page
4. No routing changes needed (the dynamic route handles it)

### Guidelines for Lesson Code
- Use idiomatic patterns for the language
- Keep it between 30-70 lines
- Include a variety of syntax (functions, control flow, data structures)
- Avoid very long lines (hard to read in the typing interface)
- Remove any comments (they'll be auto-skipped anyway)

---

## Key Files to Know

| File | Purpose |
|------|---------|
| `app/hooks/useTypingEngine.ts` | Core typing logic -- most changes happen here |
| `app/routes/practice.tsx` | Main typing UI -- rendering and keyboard handling |
| `app/data/lessons.ts` | Lesson content -- add/edit lessons here |
| `app/hooks/useLocalStorage.ts` | Storage layer -- custom lessons and results |
| `app/app.css` | Character state styles and animations |
