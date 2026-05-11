# Mobile — Inventory QR (Expo)

## Estructura

```
mobile/
├── app/
│   ├── _layout.tsx              # Root layout + providers
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── (app)/
│   │   ├── _layout.tsx          # Tab layout ( authenticated)
│   │   ├── dashboard.tsx        # Lista de productos + stock
│   │   ├── scanner.tsx          # Cámara QR
│   │   ├── product/
│   │   │   └── [id].tsx         # Detalle producto + ajustar stock
│   │   └── settings.tsx         # Admin: usuarios, roles
│   └── q/
│       └── [productId].tsx      # Deep link público → redirect Instagram
├── components/
│   ├── ProductCard.tsx
│   ├── StockAdjuster.tsx
│   ├── RoleBadge.tsx
│   └── ScannerOverlay.tsx
├── services/
│   ├── api.ts                   # Axios instance + JWT interceptor
│   ├── auth.ts                  # login, register, logout
│   └── products.ts              # CRUD + stock
├── context/
│   └── AuthContext.tsx           # JWT state + company info
├── hooks/
│   └── useScanner.ts            # Camera + QR parsing
├── .env.example
├── package.json
├── app.json
└── README.md
```

## Mockups

### Login
```
┌─────────────────────────┐
│                         │
│      📦 Inventory QR    │
│                         │
│  ┌───────────────────┐  │
│  │ Email             │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Password          │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │     Iniciar sesión│  │
│  └───────────────────┘  │
│                         │
│  ¿No tienes cuenta?    │
│  Regístrate            │
│                         │
└─────────────────────────┘
```

### Register
```
┌─────────────────────────┐
│                         │
│      📦 Inventory QR    │
│                         │
│  ┌───────────────────┐  │
│  │ Nombre empresa    │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Email             │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Password          │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │     Crear cuenta  │  │
│  └───────────────────┘  │
│                         │
│  ¿Ya tienes cuenta?    │
│  Inicia sesión         │
│                         │
└─────────────────────────┘
```

### Dashboard (lista productos)
```
┌─────────────────────────┐
│ Tienda MX    👤 Admin ▼ │
├─────────────────────────┤
│ 🔍 Buscar producto...   │
├─────────────────────────┤
│ ┌─────────────────────┐ │
│ │ Camiseta Negra       │ │
│ │ SKU-001  │ Stock: 50│ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ Gorra Roja          │ │
│ │ SKU-002  │ Stock: 20│ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ Sudadera Gris       │ │
│ │ SKU-003  │ Stock: 5 │ │
│ └─────────────────────┘ │
├─────────────────────────┤
│  📊 Dashboard │ 📷 QR  │
└─────────────────────────┘
```

### Scanner
```
┌─────────────────────────┐
│                         │
│   ┌─────────────────┐   │
│   │                 │   │
│   │   📷 Cámara     │   │
│   │   Apunta al QR │   │
│   │                 │   │
│   └─────────────────┘   │
│                         │
│   Escanea un código QR  │
│   para ver el producto  │
│                         │
├─────────────────────────┤
│  📊 Dashboard │ 📷 QR  │
└─────────────────────────┘
```

### Product Detail (post-escaneo admin)
```
┌─────────────────────────┐
│ ← Camiseta Negra       │
├─────────────────────────┤
│ Producto: Camiseta Negra│
│ SKU: SKU-001             │
│ Empresa: Tienda MX       │
│                          │
│ Stock actual: 50         │
│                          │
│  ┌────┐      ┌────┐      │
│  │ -5 │      │ +5 │      │
│  └────┘      └────┘      │
│  ┌──────────────────┐    │
│  │  Guardar cambios │    │
│  └──────────────────┘    │
│                          │
│ 📊 Últimos escaneos:    │
│  • Cliente — 2h ago     │
│  • Admin — 1d ago       │
│                          │
│ 🔗 Abrir en Instagram   │
└──────────────────────────┘
```

## Navegación

```
Login → Register
  │
  ▼ (auth OK)
Dashboard ←→ Scanner
  │              │
  ▼              ▼
Product Detail ←┘
  
(Deep link: /q/:productId → si no auth → redirect Instagram)
```

## Flujo QR en App

1. Admin escanea QR → `GET /q/:productId/info` para mostrar datos
2. Si está autenticado → muestra ProductDetail con ajuste de stock
3. Si no está autenticado → deep link → redirect a Instagram
4. Cada escaneo registra `Scan` con `isAdmin: true` y `userId`