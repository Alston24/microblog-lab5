# Microblog – Lab 5: RDS PostgreSQL Deployment

## 1. Project Overview

This project is a Flask-based Microblog application deployed on an
Amazon EC2 instance.

For Lab 5, the application's PostgreSQL database was migrated from
the local EC2 PostgreSQL database to Amazon RDS PostgreSQL.

The application demonstrates all required CRUD operations:

- Create – Create a new post
- Read – View posts
- Update – Edit an existing post
- Delete – Delete an existing post

---

## 2. Architecture

```text
Internet
    |
    | HTTP :80
    v
+----------------------+
| Amazon EC2           |
| Ubuntu Linux         |
|                      |
| Nginx :80            |
|       |              |
|       v              |
| Gunicorn :8000       |
|       |              |
|       v              |
| Flask Microblog App  |
+----------+-----------+
           |
           | PostgreSQL :5432
           |
           v
+----------------------+
| Amazon RDS           |
| PostgreSQL           |
|                      |
| Database: microblog  |
+----------------------+

