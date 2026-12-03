<div align="center">

# 🎓 JMath LMS — Backend

**REST API for a math learning platform: teachers build classes and assignments,<br/>students submit answers, the server checks them as math expressions and scores them.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?logo=typeorm&logoColor=white)
![mathjs](https://img.shields.io/badge/mathjs-answer%20checking-5C2D91)

</div>

## ✨ Features

- **Classes and people:** teachers, students, classes with schedule and place; add and remove students from a class.
- **Curriculum:** topics with numbered problems; each problem stores its correct answer as JSON with one or more answer fields.
- **Assignments:** a set of problems from a topic, given to a class with a deadline.
- **Automatic grading:** answers are compared with [mathjs](https://mathjs.org/), so equivalent expressions count as correct (`1/2`, `0.5` and `2/4` all match). The score is the percentage of correct fields across the assignment.
- **Resubmission:** a student can update a submission, and the score is recalculated.
- **Class performance:** one request returns every student's score on every assignment of a class, ready for a gradebook table.
- **Validation:** all input goes through `class-validator` DTOs, including nested answer structures.

## 🗂️ Data model

```mermaid
erDiagram
    TEACHER ||--o{ CLASS : teaches
    CLASS ||--o{ STUDENT : has
    CLASS ||--o{ ASSIGNMENT : gets
    TOPIC ||--o{ PROBLEM : contains
    TOPIC ||--o{ ASSIGNMENT : covers
    ASSIGNMENT }o--o{ PROBLEM : includes
    ASSIGNMENT ||--o{ SUBMISSION : receives
    STUDENT ||--o{ SUBMISSION : makes
```

## 🔌 API

| Resource | Endpoints |
|---|---|
| Teachers | `GET /teachers/getOne/:id` · `POST /teachers/create` · `POST /teachers/update/:id` · `POST /teachers/delete/:id` |
| Students | `GET /students/getOne/:id` · `POST /students/create` · `POST /students/update/:id` · `POST /students/delete/:id` |
| Classes | `GET /classes/getOne/:id` · `POST /classes/create` · `POST /classes/update/:id` · `POST /classes/delete/:id` |
| Class members | `GET /class-students/:classId/students` · `POST /class-students/:classId/add-student/:studentId` · `POST /class-students/:classId/remove-student/:studentId` |
| Topics | `GET /topics/getAll` · `GET /topics/getOne/:id` · `POST /topics/create` · `POST /topics/update/:id` · `POST /topics/delete/:id` |
| Problems | `GET /problems/getAll` · `GET /problems/getOne/:id` · `POST /problems/create` · `POST /problems/update/:id` · `POST /problems/delete/:id` |
| Assignments | `GET /assignments/getOne/:id` · `POST /assignments/create` · `POST /assignments/update/:id` · `POST /assignments/delete/:id` |
| Submissions | `POST /submissions/:studentId/submit-assignment/:assignmentId` · `POST /submissions/:studentId/update-assignment/:assignmentId/submission-id/:submissionId` · `GET /submissions/student/:studentId` · `GET /submissions/assignment/:assignmentId` |
| Performance | `GET /performances/class/:classId` |

### Example: submitting an assignment

```http
POST /submissions/7/submit-assignment/3
Content-Type: application/json

{
  "studentsId": 7,
  "assignmentId": 3,
  "score": 0,
  "answer": [
    { "problemId": 12, "fields": [ { "index": 0, "value": "2/4" } ] },
    { "problemId": 13, "fields": [ { "index": 0, "value": "3" }, { "index": 1, "value": "-3" } ] }
  ]
}
```

The server ignores the client's `score`, checks each field against the problem's correct answer and stores the computed percentage.

## 🚀 Getting started

**Requirements:** Node.js 18+, PostgreSQL 14+.

```bash
git clone https://github.com/2005sojid/Node.Js-LMS-system.git
cd Node.Js-LMS-system
npm install
```

Create a `.env` file in the project root:

```env
PORT=8000
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=jmath
```

Run it:

```bash
npm run start:dev    # watch mode, http://localhost:8000
npm run build && npm run start:prod
```

The schema is created automatically on start (TypeORM `synchronize`), so an empty database is enough.

## 🧱 Project structure

```
src/
├── entities/            TypeORM entities: teacher, student, class, topic, problem, assignment, submission
├── modules/             one Nest module per resource (controller + service + DTOs)
│   ├── user/            teacher and student
│   ├── class/ class-students/
│   ├── topic/ problem/ assignment/
│   ├── submission/      submitting, resubmitting, listing
│   └── performance/     class gradebook
├── utilities/
│   ├── calculations/    mathjs answer comparison and scoring
│   ├── exceptions/      app-level HTTP exceptions
│   └── repository-utils/
└── database/            PostgreSQL connection
```

## 🛣️ Roadmap

- Authentication (JWT) and password hashing
- TypeORM migrations instead of `synchronize`
- OpenAPI / Swagger docs
- Unit tests for the grading logic

## 👥 Authors

Built as a team by **[Alisher Radjabov](https://github.com/AliNek09)** and **[Sojid Bahronov](https://github.com/2005sojid)**.
