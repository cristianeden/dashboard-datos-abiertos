# Dashboard de Datos Abiertos

Dashboard interactivo que consume APIs públicas gratuitas y visualiza datos en tiempo real.

## Stack
- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Recharts (gráficas)
- shadcn/ui (componentes UI)

## Setup
```bash
npx create-next-app@latest site --typescript --tailwind --app --src-dir --no-import-alias --yes
cd site
npm install recharts lucide-react
npx shadcn@latest init -y
npx shadcn@latest add card badge select tabs skeleton -y
npm run dev
```

## APIs candidatas (gratuitas, sin auth)
- **Open-Meteo** — clima y pronóstico (https://open-meteo.com)
- **CoinGecko** — precios de criptomonedas (https://www.coingecko.com/api)
- **REST Countries** — datos de países (https://restcountries.com)
- **OpenAQ** — calidad del aire (https://openaq.org)

## Widgets planeados
- Gráfica de línea — evolución temporal (temperatura, precio)
- Gráfica de barras — comparativa entre categorías
- Tarjetas de métricas con indicador de cambio (↑ ↓)
- Selector de fuente/ciudad/moneda
- Actualización automática cada N segundos
