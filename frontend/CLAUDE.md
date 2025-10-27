# CLAUDE.md — Frontend (Next.js)

## 🧠 Kontekst
Aplikacja frontendowa oparta o Next.js (TypeScript).
Każdy komponent powinien być **mały, kompaktowy i jednozadaniowy**.

---

## 🧱 Zasady tworzenia komponentów

### Struktura i separacja logiki
- Każdy komponent ma trzymać **tylko część HTML/JSX** (widok).
- Cała logika powinna być umieszczona w **dedykowanym hooku `useXyz`**.
- Hook powinien znajdować się w tym samym folderze co komponent.

**Przykład struktury:**
```
/components/UserProfile/
├── UserProfile.tsx
├── useUserProfile.ts
└── index.ts
```

---

### Małe i kompaktowe komponenty
- Komponent powinien mieć maksymalnie **1 odpowiedzialność (Single Responsibility)**.
- Jeśli JSX przekracza 200 linii, rozbij go na mniejsze części.
- Używaj **kompozycji** zamiast dziedziczenia.

---

### Foldery funkcjonalne
- Jeśli funkcjonalność **nie jest generyczna**, trzymaj wszystkie pliki w **jednym folderze**.
- Usunięcie funkcjonalności powinno wymagać **usunięcia tylko jednego folderu**.

**Przykład:**
```
/features/Auth/
├── components/
├── hooks/
├── services/
├── types.ts
└── index.ts
```

---

### Reużywalność
- Komponenty generyczne → `/shared/components/`
- Hooki generyczne → `/shared/hooks/`

---

### Styl i testy
- Stylowanie: **Tailwind CSS**
- Testy: `React Testing Library + Jest`
- Każdy komponent powinien mieć test: `ComponentName.test.tsx`

---

## ⚙️ Build & Run
- Dev: `npm run dev`
- Build: `npm run build`
- Lint: `npm run lint`
- Test: `npm run test`
