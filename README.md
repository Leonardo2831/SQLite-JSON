# �️ SQLite JSON Saver - Base de Dados de Cursos

Este projeto gerencia a persistência de dados estruturados para uma plataforma de cursos, salvando um estado base (seed) definido em JSON diretamente em tabelas SQLite fortemente tipadas.

## 📋 Sobre o Projeto

O **SQLite** foi usado para criação das tabelas para a armazenamento dos dados referentes ao site que oferece cursos, com certificados, definição de aulas completas...
Foi um projeto muito importante para consolidar meu conhecimento em banco de dados.

## 🛠️ Tecnologias Utilizadas

- **SQLite**: Banco de dados relacional leve e embutido.

## 🏗️ Estrutura do Banco de Dados

O projeto utiliza as seguintes tabelas com validação `STRICT`:

### 📊 Tabelas do Banco de Dados

Abaixo detalhamos a estrutura de cada tabela persistida no SQLite.

#### 👤 users

<table width="100%">
  <thead>
    <tr>
      <th>id</th>
      <th>name</th>
      <th>password</th>
      <th>email</th>
      <th>created</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Leonardo</td>
      <td>test123</td>
      <td>leo@gmail.com</td>
      <td>2026-01-31 12:37:33</td>
    </tr>
  </tbody>
</table>

<br>

#### 📚 courses

<table width="100%">
  <thead>
    <tr>
      <th>id</th>
      <th>slug</th>
      <th>title</th>
      <th>description</th>
      <th>aulas</th>
      <th>horas</th>
      <th>created</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>html-iniciantes</td>
      <td>HTML para Iniciantes</td>
      <td>Esse curso é focado em HTML 5 para iniciantes</td>
      <td>20</td>
      <td>12</td>
      <td>2026-01-31 12:39:35</td>
    </tr>
  </tbody>
</table>

<br>

#### 📹 lessons

<table width="100%">
  <thead>
    <tr>
      <th>id</th>
      <th>course_id</th>
      <th>slug</th>
      <th>title</th>
      <th>materia</th>
      <th>materia_slug</th>
      <th>seconds</th>
      <th>video</th>
      <th>description</th>
      <th>lesson_order</th>
      <th>free</th>
      <th>created</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>1</td>
      <td>html-semantico</td>
      <td>HTML Semântico</td>
      <td>HTML 5</td>
      <td>html-5</td>
      <td>480</td>
      <td>semantico.mp4</td>
      <td>Nesta aula iremos ver sobre os fundamentos das tags semânticas adicionadas na versão 5 do HTML.</td>
      <td>5</td>
      <td>1</td>
      <td>2026-01-31 12:55:18</td>
    </tr>
  </tbody>
</table>

<br>

#### ✅ lessons_completed

<table width="100%">
  <thead>
    <tr>
      <th>user_id</th>
      <th>course_id</th>
      <th>lesson_id</th>
      <th>completed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>1</td>
      <td>1</td>
      <td>2026-01-31 12:58:22</td>
    </tr>
  </tbody>
</table>

<br>

#### 🏆 certificates

<table width="100%">
  <thead>
    <tr>
      <th>id</th>
      <th>user_id</th>
      <th>course_id</th>
      <th>completed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ksjak124akasj</td>
      <td>1</td>
      <td>1</td>
      <td>2026-01-31 13:02:27</td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>📐 Ver Query SQL Completa</strong></summary>

```sql
CREATE TABLE "users" (
  "id" INTEGER PRIMARY KEY,
  "name" TEXT NOT NULL,
  "password" TEXT NOT NULL,
  "email" TEXT NOT NULL COLLATE NOCASE UNIQUE,
  "created" TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
) STRICT;

CREATE TABLE "courses" (
  "id" INTEGER PRIMARY KEY,
  "slug" TEXT NOT NULL COLLATE NOCASE UNIQUE,
  "title" TEXT NOT NULL,
  "description" TEXT NOT NULL,
  "aulas" INTEGER NOT NULL,
  "horas" INTEGER NOT NULL,
  "created" TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
) STRICT;

CREATE TABLE "lessons" (
  "id" INTEGER PRIMARY KEY,
  "course_id" INTEGER NOT NULL,
  "slug" TEXT NOT NULL COLLATE NOCASE,
  "title" TEXT NOT NULL,
  "materia" TEXT NOT NULL,
  "materia_slug" TEXT NOT NULL COLLATE NOCASE,
  "seconds" INTEGER NOT NULL,
  "video" TEXT NOT NULL,
  "description" TEXT NOT NULL,
  "lesson_order" INTEGER NOT NULL,
  "free" INTEGER
    NOT NULL
    DEFAULT 0
    CHECK ("free" IN (0, 1)),
  "created" TEXT NOT NULL
    DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY("course_id")
    REFERENCES "courses" ("id"),
  UNIQUE("course_id", "slug", "materia_slug")
) STRICT;

CREATE TABLE "lessons_completed" (
  "user_id" INTEGER NOT NULL,
  "course_id" INTEGER NOT NULL,
  "lesson_id" INTEGER NOT NULL,
  "completed" TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY ("user_id", "course_id", "lesson_id"),
  FOREIGN KEY("user_id")
    REFERENCES "users" ("id")
    ON DELETE CASCADE,
  FOREIGN KEY("course_id")
    REFERENCES "courses" ("id")
  FOREIGN KEY("lesson_id")
    REFERENCES "lessons" ("id")
) STRICT;

CREATE TABLE "certificates" (
  "id" TEXT PRIMARY KEY,
  "user_id" INTEGER NOT NULL,
  "course_id" INTEGER NOT NULL,
  "completed" TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE("course_id", "user_id"),
  FOREIGN KEY("user_id")
    REFERENCES "users" ("id")
    ON DELETE CASCADE,
  FOREIGN KEY("course_id")
    REFERENCES "courses" ("id")
) STRICT;

INSERT INTO "users"
  ("name", "password", "email")
VALUES
  ('Leonardo', 'test123', 'leo@gmail.com');

INSERT INTO "courses"
  ("slug", "title", "description", "aulas", "horas")
VALUES
  ('html-iniciantes', 'HTML para Iniciantes',
  'Esse curso é focado em HTML 5 para iniciantes.',
  20, 12);

INSERT INTO "lessons"
  ("course_id", "slug", "title",
  "materia", "materia_slug", "seconds", "video",
  "description", "lesson_order", "free")
VALUES
  (1, 'html-semantico', 'HTML Semântico',
  'HTML 5', 'html-5', 480, 'semantico.mp4',
  'Nesta aula iremos ver sobre os fundamentos das tags semânticas adicionadas na versão 5 do HTML.',
  5, 1);

INSERT INTO "lessons_completed"
  ("user_id", "course_id", "lesson_id")
VALUES
  (1, 1, 1);

INSERT INTO "certificates"
  ("id", "user_id", "course_id")
VALUES
  ('ksjak124akasj', 1, 1);
```

</details>

## � Exemplo de JSON Base

Os dados são estruturados em JSON para facilitar a leitura e versionamento. Abaixo segue um exemplo de como os dados de inserção são representados com dados fictícios:

```json
{
    "users": [
        {
            "id": 1,
            "name": "Leonardo",
            "password": "test123",
            "email": "leo@gmail.com"
        }
    ],
    "courses": [
        {
            "id": 1,
            "slug": "html-iniciantes",
            "title": "HTML para Iniciantes",
            "description": "Esse curso é focado em HTML 5 para iniciantes.",
            "aulas": 20,
            "horas": 12
        }
    ],
    "lessons": [
        {
            "course_id": 1,
            "slug": "html-semantico",
            "title": "HTML Semântico",
            "materia": "HTML 5",
            "materia_slug": "html-5",
            "seconds": 480,
            "video": "semantico.mp4",
            "description": "Explicação sobre tags semânticas.",
            "lesson_order": 5,
            "free": 1
        }
    ]
}
```