# CLAUDE.md — Backend (NestJS + TypeORM + MySQL)

## 🧠 Kontekst
Aplikacja backendowa oparta o **NestJS (TypeScript)** z architekturą modularną.

Baza danych: **MySQL**
ORM: **TypeORM**

---

## 📦 Struktura
Każdy moduł (`Module`) zawiera swoje kontrolery, serwisy, encje, DTO i testy.
Foldery modułów znajdują się w `/src/modules/`.

**Przykład:**
```
/src/modules/users/
├── users.controller.ts
├── users.service.ts
├── users.module.ts
├── dto/
│   ├── create-user.dto.ts
│   └── update-user.dto.ts
├── entities/
│   └── user.entity.ts
```

---

## 🗄️ Baza danych — MySQL + TypeORM
- ORM: **TypeORM**
- Baza danych: **MySQL**
- Konfiguracja: `src/config/database.config.ts`
- Połączenie w `.env`:
  ```bash
  DB_TYPE=mysql
  DB_HOST=localhost
  DB_PORT=3306
  DB_USERNAME=root
  DB_PASSWORD=password
  DB_DATABASE=gra_medyczna
  ```

### Migracje:
```
npm run typeorm migration:generate -- -n MigrationName
npm run typeorm migration:run
npm run typeorm migration:revert
```

**Przykład encji:**
```ts
@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  email: string;

  @Column()
  password: string;
}
```

---

## 🔐 Bezpieczeństwo
- Walidacja: `class-validator` + `class-transformer`
- Autoryzacja i autentykacja: JWT + Guards (do implementacji)
- Hasła: `bcrypt` (do implementacji)
- Dane dostępowe do bazy muszą pochodzić z `.env`.

---

## 🧪 Testy i uruchamianie
- Test: `npm run test`
- Start dev: `npm run start:dev`
- Build: `npm run build`
- Lint: `npm run lint`

---

## 🛠 Narzędzia
- ORM: **TypeORM**
- Baza: **MySQL**
- Logger: `Logger` NestJS
- Konfiguracja: `.env` + `ConfigModule`
- Docker Compose (opcjonalnie)

**Przykład `docker-compose.yml` dla MySQL:**
```yaml
services:
  db:
    image: mysql:8
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: gra_medyczna
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
volumes:
  mysql_data:
```

---

## 🚫 Nie modyfikować
Nie zmieniaj bez potrzeby `main.ts`, `app.module.ts`, ani konfiguracji globalnych.