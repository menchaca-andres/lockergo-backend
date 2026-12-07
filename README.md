# LockerGo Backend

API REST y servidor de eventos en tiempo real (**SSE**) para el ecosistema de casilleros inteligentes **LockerGo**. Construida con **Express 5**, **TypeScript**, **Prisma ORM 7** y **PostgreSQL 16** (gestión y scripts con **Bun**).

## Ecosistema LockerGo

| Repositorio | Rol |
| :--- | :--- |
| **[lockergo-firmware](https://github.com/menchaca-andres/lockergo-firmware)** | Firmware ESP32 (MicroPython), 5 sensores, kiosco TFT y cola offline. |
| **[lockergo-backend](https://github.com/menchaca-andres/lockergo-backend)** | API REST, ingesta IoT, seguridad y streaming SSE. |
| **[lockergo-frontend](https://github.com/menchaca-andres/lockergo-frontend)** | Dashboard web y PWA instalable para iPhone (Angular 22). |
| **[lockergo-app-movil](https://github.com/menchaca-andres/lockergo-app-movil)** | App móvil multi-rol (React Native + Expo). |

## Inicio rápido

Requisitos: **Bun 1.3+**, **Node.js 22+** y **Docker** (PostgreSQL 16 en puerto `5433`).

1. Instala dependencias y prepara el entorno:
   ```bash
   bun install
   cp .env.example .env
   ```
2. Levanta PostgreSQL desde la raíz del workspace:
   ```bash
   docker compose up -d postgres
   ```
3. Aplica migraciones, carga catálogo de sensores (`hc-sr04`, `fc-51`, `mc-38`, `sw-420`, `tcs-3200`) + admin inicial e inicia la API:
   ```bash
   bun run prisma:generate
   bun run prisma:deploy
   bun run db:seed
   bun run dev
   ```
4. Verifica salud del servicio en `http://localhost:4000/api/health`.

> Para bases heredadas con esquema anterior (`id`), ejecuta `bunx prisma migrate resolve --applied 20261014122000_legacy_baseline` antes de `bun run prisma:deploy`. No uses `migrate resolve` en una base nueva.

## Protocolos de comunicación

| Flujo | Protocolo | Detalles | Código |
| :--- | :--- | :--- | :--- |
| **ESP32 → API** | **HTTP/1.1 REST + JSON** | `GET /api/devices/:code/config` y `POST /api/ingest/v1/readings` (lotes con respuesta `202 Accepted`, deduplicación y debounce de puerta). | `src/modules/ingest/ingest.routes.ts`, `src/modules/devices/devices.routes.ts` |
| **API → Frontend Web** | **Server-Sent Events (SSE)** | `text/event-stream` con cursor `Last-Event-ID`, replay de eventos y *heartbeat* cada 20 s. | `src/modules/lockers/locker-stream.routes.ts`, `src/modules/packages/package-stream.routes.ts` |
| **Web / App Móvil → API** | **HTTP REST + JSON** | Gestión de usuarios, casilleros, dispositivos, componentes, paquetes y métricas del dashboard. | `src/app.ts` |

## Arquitectura de seguridad

| Capa | Mecanismo implementado | Código |
| :--- | :--- | :--- |
| **Autenticación IoT** | Clave aleatoria de 256 bits (`x-device-key`) almacenada únicamente como hash **SHA-256** y validada con `crypto.timingSafeEqual`. Prohibido desactivarla cuando `NODE_ENV=production`. | `src/modules/devices/devices.service.ts`, `src/config/env.ts` |
| **Autenticación de usuarios** | Contraseñas con **bcrypt** (12 rondas), **JWT `HS256`** de 15 min (`issuer` + `audience` estrictos) y **Refresh Token rotativo** guardado como **HMAC-SHA256** en cookie `HttpOnly` + `SameSite=Lax` (`Secure` en producción). | `src/modules/auth/auth.service.ts`, `src/modules/auth/auth.routes.ts` |
| **Autorización (RBAC)** | Control de roles (`ADMIN`, `CLIENTE`, `DEPOSITANTE`) con validación en cada ruta y scoping por casillero asignado. | `src/modules/auth/auth.middleware.ts`, `src/modules/auth/require-role.middleware.ts` |
| **SSE seguro** | Tickets efímeros emitidos vía Bearer (sin exponer JWT en la URL) y revalidación de permisos cada 20 s durante la conexión. | `src/modules/lockers/locker-stream.routes.ts` |
| **Defensa perimetral** | `helmet()`, `CORS` restringido, límite de payload `1mb`, validación estricta **Zod**, consultas parametrizadas **Prisma** y **rate limiting** (10 req/15 min en auth; 120 req/15 min en ingesta). | `src/app.ts`, `src/modules/auth/auth.routes.ts`, `src/modules/ingest/ingest.routes.ts` |

## Endpoints principales

| Grupo | Rutas |
| :--- | :--- |
| **Auth** | `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `GET /api/auth/me` |
| **IoT** | `GET /api/devices/:code/config`, `POST /api/ingest/v1/readings` |
| **Operación** | `/api/lockers`, `/api/packages`, `/api/dashboard`, `/api/users`, `/api/devices`, `/api/components`, `/api/catalog` |
| **Tiempo real** | `POST /api/lockers/:id/stream-ticket`, `GET /api/lockers/:id/stream`, `/api/packages/stream` |

## Scripts

| Comando | Descripción |
| :--- | :--- |
| `bun run dev` | Servidor de desarrollo con recarga automática (`tsx watch`). |
| `bun run build` / `bun run start` | Compila TypeScript en `dist/` y ejecuta con Node.js. |
| `bun run typecheck` | Verificación de tipos sin emitir archivos. |
| `bun run prisma:generate` | Genera el cliente Prisma. |
| `bun run prisma:deploy` | Aplica migraciones en producción/desarrollo. |
| `bun run db:seed` | Crea administrador inicial y catálogo de 5 sensores (idempotente). |
| `bun run test` | Ejecuta las pruebas unitarias (`bun test src`). |
