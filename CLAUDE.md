# Dashboard Datos Abiertos — Contexto para Claude Code

## Objetivo
Dashboard que consume APIs públicas gratuitas y presenta datos con gráficas interactivas. Sin backend propio — todo fetch del lado del cliente o desde Route Handlers de Next.js.

## Stack
- Next.js 15 App Router
- TypeScript
- Tailwind CSS
- Recharts para gráficas
- shadcn/ui para UI base

## Comandos
```bash
cd site
npm run dev       # http://localhost:3000
npm run build
npx tsc --noEmit
```

## APIs a usar (sin API key, CORS abierto)
- Open-Meteo: `https://api.open-meteo.com/v1/forecast`
- CoinGecko: `https://api.coingecko.com/api/v3/`
- REST Countries: `https://restcountries.com/v3.1/`

## Arquitectura
- `app/page.tsx` — shell del dashboard, composición de widgets
- `app/api/[fuente]/route.ts` — Route Handler que hace proxy a la API externa (evita CORS y esconde la URL)
- `components/widgets/` — un componente por widget (LineChart, BarChart, MetricCard)
- `lib/fetchers.ts` — funciones tipadas para cada API
- `lib/types.ts` — interfaces de datos por fuente

## Reglas
- Usar `skills/data-visualization.md` y `skills/api-integration.md`
- `"use client"` solo en componentes con Recharts o interacción
- Mostrar skeleton loader mientras carga (shadcn `Skeleton`)
- Manejar error state explícitamente — no silenciar errores de fetch
- Recharts siempre dentro de `<ResponsiveContainer width="100%" height={300}>`
