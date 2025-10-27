# CLAUDE.md — Root Project Context

## 🏗️ Projekt
Monorepo złożone z:
- `frontend/` → Next.js (TypeScript)
- `backend/` → NestJS (TypeScript)

Każdy podprojekt posiada własny plik `CLAUDE.md` z zasadami implementacyjnymi.

---

## 🔧 Konwencje wspólne

- Styl kodu: **TypeScript strict mode**
- Formatowanie: **Prettier + ESLint** (spójne reguły w całym repo)
- Komentarze: Zwięzłe, tylko tam, gdzie logika nie jest oczywista.
- Nazewnictwo: `camelCase` dla funkcji i zmiennych, `PascalCase` dla komponentów i klas.

---

## 🧪 Testy
- Używaj `jest` dla jednostkowych i integracyjnych.
- Każdy nowy moduł / komponent powinien posiadać test w tym samym folderze (`*.spec.ts` / `*.test.tsx`).

---

## 🧭 Workflow
- Branch główny: `main`
- Feature branches: `feature/<opis>`
- Commit messages: używaj konwencji [Conventional Commits](https://www.conventionalcommits.org/)
- Pull Requesty muszą przechodzić testy i linting przed merge.

---

## ⚠️ Nie modyfikować
Nie zmieniaj bez potrzeby konfiguracji w `.github/`, `.husky/` ani wspólnych narzędzi CI/CD bez uzgodnienia z zespołem.

---

## 📚 Lokalna dokumentacja
- `frontend/CLAUDE.md` → szczegóły frontendu
- `backend/CLAUDE.md` → szczegóły backendu