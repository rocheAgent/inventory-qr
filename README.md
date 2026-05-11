# Inventory QR — Arquitectura Multi-Tenant

Sistema de gestión de inventario con códigos QR, multi-empresa.

## Stack

| Capa | Tecnología |
|------|-----------|
| Mobile | React Native (Expo) |
| Backend | Node.js + Express |
| DB | Supabase (PostgreSQL) |
| ORM | Prisma |
| Auth | JWT (email/password) |

## Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTES                             │
│  ┌──────────────┐              ┌──────────────────────┐      │
│  │  Cliente QR  │              │   App Mobile (Expo)  │      │
│  │  (público)   │              │  Admin / Superadmin  │      │
│  └──────┬───────┘              └──────────┬───────────┘      │
│         │                                 │                  │
└─────────┼─────────────────────────────────┼──────────────────┘
          │ 302 redirect                    │ JWT + companyId
          ▼                                 ▼
┌─────────────────────────────────────────────────────────────┐
│                    EXPRESS SERVER                            │
│  ┌──────────────────────┐  ┌────────────────────────┐      │
│  │  Public Routes       │  │  Protected Routes       │      │
│  │  GET /q/:id           │  │  /api/v1/*              │      │
│  │  GET /q/:id/info     │  │  (auth + companyScope)  │      │
│  └──────────┬───────────┘  └───────────┬──────────────┘      │
│             │                          │                     │
│  ┌──────────▼──────────────────────────▼──────────────┐      │
│  │              Middleware Pipeline                    │      │
│  │  rateLimit → cors → helmet → json → auth → scope   │      │
│  └─────────────────────────┬──────────────────────────┘      │
└────────────────────────────┼────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                     SUPABASE (PostgreSQL)                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Company  │  │  User    │  │ Product  │  │  Scan    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│           RLS: todas las tablas filtradas por companyId      │
└─────────────────────────────────────────────────────────────┘
```

## Flujo Multi-Tenant

```
Registro:                    QR Público:
────────                     ──────────
POST /register               GET /q/:productId
  │                              │
  ▼                              ▼
Crear Company                  Buscar Product
Crear User (rol user)            │
  │                              ▼
  ▼                            Product.instagramUrl?
JWT { userId, companyId }       ├─ Sí → 302 redirect
                                └─ No → Company.defaultInstagramUrl
                                          │
                                          ▼
                                       302 redirect
                                       + Crear Scan log
```

## QR Público vs Privado

| Aspecto | QR Público | QR Privado (App) |
|---------|-----------|-----------------|
| URL | `/q/:productId` | `/q/:productId` |
*Quien escanea* | Cualquier persona | Admin logueado en la app |
Resultado | 302 → Instagram | Mostrar info + ajustar stock |
Autenticación | No | JWT requerido |
Registro | Sí (Scan con isAdmin=false) | Sí (Scan con userId, isAdmin=true) |

El **mismo QR** (`/q/:productId`) sirve para ambos casos. Si el escaneo viene desde la app, el middleware auth detecta el JWT y habilita funciones admin. Si viene sin auth, solo redirige.

## Setup Rápido

```bash
# Backend
cd backend
cp .env.example .env  # editar con credenciales Supabase
npm install
npx prisma migrate deploy
npm run dev

# Mobile
cd mobile
cp .env.example .env  # API_URL
npm install
npx expo start
```

Ver detalles en:
- [`backend/`](./backend/) — API, Prisma schema, middleware
- [`mobile/`](./mobile/) — App Expo, pantallas, navegación