# Opus — Deploy Guide

## Estructura del proyecto

```
opus-deploy/
├── api/
│   └── claude.js          # Serverless function — proxy de Anthropic API
├── public/
│   └── index.html         # La app completa
├── vercel.json            # Config de routing Vercel
├── supabase-schema.sql    # Schema para migración futura (v2)
└── README.md
```

---

## Deploy en Vercel (v1 — localStorage)

### Requisitos
- Cuenta en [vercel.com](https://vercel.com) (gratis)
- [Node.js](https://nodejs.org) instalado
- Anthropic API key: [console.anthropic.com](https://console.anthropic.com)

### Pasos

**1. Instalar Vercel CLI**
```bash
npm install -g vercel
```

**2. Entrar a la carpeta y deployar**
```bash
cd opus-deploy
vercel
```
Seguir el wizard:
- Set up and deploy? → `Y`
- Which scope? → tu cuenta
- Link to existing project? → `N`
- Project name? → `opus` (o el que quieras)
- Directory? → `.` (enter)
- Override settings? → `N`

**3. Agregar la API key de Anthropic**

En [vercel.com/dashboard](https://vercel.com/dashboard) → tu proyecto → **Settings** → **Environment Variables**:

| Name | Value |
|------|-------|
| `ANTHROPIC_API_KEY` | `sk-ant-api03-...` |

Opcional (restringe CORS a tu dominio):
| `ALLOWED_ORIGIN` | `https://opus.vercel.app` |

**4. Redeploy con las env vars**
```bash
vercel --prod
```

✓ La app está live en `https://opus-xxxx.vercel.app`

### Dev local
```bash
ANTHROPIC_API_KEY=sk-ant-... vercel dev
# Abre en http://localhost:3000
```

---

## Migración a Supabase (v2 — cuando estés listo)

### Configurar Supabase

1. Crear proyecto en [supabase.com](https://supabase.com)
2. Ir a **SQL Editor** y ejecutar `supabase-schema.sql`
3. En **Authentication** → **Providers** → activar **Email** (o Google)

### Agregar variables en Vercel

| Name | Dónde conseguirla |
|------|-------------------|
| `SUPABASE_URL` | Supabase → Project Settings → API → Project URL |
| `SUPABASE_ANON_KEY` | Supabase → Project Settings → API → anon/public |

### Migrar data local

Cuando implementes la migración v2, la app exportará el localStorage como JSON
y lo importará en Supabase automáticamente en el primer login.

---

## Seguridad

- **HTTPS**: Vercel lo incluye automáticamente
- **API key**: nunca expuesta al browser — solo en la serverless function
- **Supabase RLS**: cada fila está protegida por `user_id = auth.uid()` — ni queries directas devuelven data sin JWT válido
- **Riesgo residual**: token JWT guardado en localStorage del browser — usar en dispositivo personal confiable

---

## Features AI

| Feature | Trigger |
|---------|---------|
| Smart add | Quick add en List view — Claude parsea lenguaje natural |
| AI Triage | Botón `✦ AI Triage` en vista Triage |
| Daily Brief | Botón `✦ Brief` en topbar |
| Notes expand | Botón `✦ Expand` en panel lateral de cada issue |

Requiere `ANTHROPIC_API_KEY` configurada en Vercel.
