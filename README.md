# README (MVP SaaS – Task Manager)

## Stack

* Frontend: Vite + React + TypeScript
* Backend: NestJS + TypeScript
* ORM: Prisma 5
* DB: PostgreSQL (Supabase)
* Auth: JWT manual (bcrypt + jsonwebtoken)
* Deploy objetivo:

  * Front → Vercel
  * Back → Render
  * DB → Supabase

---

## Arquitectura

* Single workspace (no multi-tenant)
* Roles: ADMIN / USER
* 1 PrismaService singleton
* Estructura por feature:

  * UsersModule
  * AuthModule
  * PrismaModule

---

## Modelo actual

User:

* id (uuid)
* email (unique)
* password
* role
* createdAt

---

## Fases por feature

1. Funcionamiento
2. Refactorización
3. Debug

Reglas:

* Máx 3 niveles de anidación
* No sobre-refactorizar
* Si bloqueo > 20 min → nota y cortar

---

# Roadmap MVP (Semana 1)

## Auth

* [ ] register
* [ ] login
* [ ] hash password
* [ ] generar JWT
* [ ] guard custom
* [ ] proteger rutas

## Tasks

* [ ] Modelo Task
* [ ] CRUD completo
* [ ] Relación Task → User
* [ ] Filtro por estado

## Roles

* [ ] Guard por rol
* [ ] ADMIN puede ver todo
* [ ] USER solo lo propio

## Dashboard

* [ ] Total tareas
* [ ] Completadas
* [ ] Pendientes

## Deploy

* [ ] Variables entorno producción
* [ ] Deploy backend
* [ ] Deploy frontend

---

# Tareas Bloque 1 Mañana

Orden exacto:

1. Implementar register
2. Implementar login
3. Crear JWT helper
4. Crear AuthGuard básico

Nada más.

No tocar frontend todavía.

---
