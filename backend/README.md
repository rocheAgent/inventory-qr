# Backend — Inventory QR

## Estructura

```
backend/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── config/
│   │   └── index.js              # env vars + constants
│   ├── middleware/
│   │   ├── auth.js               # JWT verification
│   │   ├── companyScope.js       # inyecta companyId al req
│   │   ├── rateLimiter.js        # rate limiting público/privado
│   │   └── validator.js           # Joi/zod validation
│   ├── routes/
│   │   ├── public.js             # GET /q/:id, GET /q/:id/info
│   │   ├── auth.js               # register, login
│   │   ├── products.js           # CRUD productos + stock
│   │   └── users.js              # admin: roles, list
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── product.service.js
│   │   └── scan.service.js
│   ├── utils/
│   │   ├── errors.js             # AppError, errorHandler
│   │   └── instagram.js          # fallback product → company url
│   └── app.js                    # Express app + middleware
├── .env.example
├── package.json
└── README.md
```

## Endpoints — Request/Response Examples

### Públicos

**GET /q/:productId** — Redirect a Instagram
```
→ GET /q/abc-123
← 302 Location: https://instagram.com/p/xyz

→ GET /q/notfound
← 404 { "error": "Product not found" }
```

**GET /q/:productId/info** — Info pública
```
→ GET /q/abc-123/info
← 200 { "name": "Camiseta Negra", "company": "Tienda MX" }
```

### Auth

**POST /api/v1/auth/register**
```
→ { "email": "a@b.com", "password": "secret123", "companyName": "Tienda MX" }
← 201 {
    "user": { "id": "u1", "email": "a@b.com", "role": "user", "companyId": "c1" },
    "token": "eyJ..."
  }
```

**POST /api/v1/auth/login**
```
→ { "email": "a@b.com", "password": "secret123" }
← 200 {
    "user": { "id": "u1", "email": "a@b.com", "role": "user", "companyId": "c1" },
    "token": "eyJ..."
  }
```

### Productos (JWT requerido)

**GET /api/v1/products**
```
→ Authorization: Bearer eyJ...
← 200 {
    "products": [
      { "id": "p1", "sku": "SKU-001", "name": "Camiseta", "stock": 50, "instagramUrl": null }
    ]
  }
```

**POST /api/v1/products** (admin/superadmin)
```
→ { "sku": "SKU-002", "name": "Gorra", "stock": 20, "instagramUrl": "https://..." }
← 201 { "product": { ... } }
```

**PATCH /api/v1/products/:id/stock**
```
→ { "action": "increment", "amount": 5 }
← 200 { "product": { "id": "p1", "stock": 55 } }
```

**DELETE /api/v1/products/:id** (superadmin)
```
← 204
```

### Admin

**PATCH /api/v1/users/:id/role** (superadmin)
```
→ { "role": "admin" }
← 200 { "user": { "id": "u2", "role": "admin" } }
```

**GET /api/v1/users** (superadmin)
```
← 200 { "users": [ ... ] }  // solo de misma empresa
```

## Middleware

### auth.js
```js
// Verifica JWT, inyecta req.user = { userId, companyId, role }
// Si no hay token → 401 en rutas /api/v1/*
// En rutas públicas /q/:id → opcional (si hay token, marca isAdmin)
```

### companyScope.js
```js
// En rutas /api/v1/*: filtra todas las queries por req.user.companyId
// En rutas /q/:id: detecta empresa desde el producto automáticamente
```

### rateLimiter.js
```js
// Público: 100 req/min por IP
// Privado: 300 req/min por userId
```

## Security

| Medida | Detalle |
|--------|---------|
| Rate limiting | `express-rate-limit` — 100/min público, 300/min autenticado |
| CORS | `cors` — whitelist de dominios en prod, `*` en dev |
| Helmet | `helmet` — headers de seguridad |
| Validation | `zod` — validar body en todos los endpoints |
| JWT | 24h expiración, secreto en env |
| Password | bcrypt con salt rounds 12 |
| SQL Injection | Prisma parameteriza queries automáticamente |

## Supabase Setup

1. Crear proyecto en [supabase.com](https://supabase.com)
2. Copiar **Connection string** (URI) y **Direct connection** al `.env`
3. Las variables que necesitas:

```env
DATABASE_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres"
DIRECT_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres"
JWT_SECRET="tu-secreto-super-largo-aqui"
PORT=3000
CORS_ORIGIN="http://localhost:19006"
```

4. Ejecutar migración:
```bash
npx prisma migrate dev --name init
```

5. Opcional — RLS policies en Supabase para capa adicional de seguridad:
```sql
-- Ejemplo: Products solo visibles para usuarios de la misma empresa
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users see own company products" ON products
  FOR SELECT USING (companyId IN (
    SELECT companyId FROM users WHERE id = current_setting('request.jwt.claims', true)::json->>'userId'
  ));
```