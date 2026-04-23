# Skill: Data Visualization con Recharts

Referencia para construir gráficas con Recharts en Next.js.

## Instalación
```bash
npm install recharts
```

## Regla fundamental
Recharts requiere `"use client"` y siempre debe ir dentro de `<ResponsiveContainer>`:
```tsx
'use client';
import { ResponsiveContainer, LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid } from 'recharts';

<ResponsiveContainer width="100%" height={300}>
  <LineChart data={data}>
    <CartesianGrid strokeDasharray="3 3" stroke="#222" />
    <XAxis dataKey="date" tick={{ fontSize: 12 }} />
    <YAxis tick={{ fontSize: 12 }} />
    <Tooltip />
    <Line type="monotone" dataKey="value" stroke="#4af" strokeWidth={2} dot={false} />
  </LineChart>
</ResponsiveContainer>
```

## Gráfica de barras
```tsx
import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer } from 'recharts';

<ResponsiveContainer width="100%" height={300}>
  <BarChart data={data}>
    <XAxis dataKey="name" />
    <YAxis />
    <Tooltip />
    <Bar dataKey="value" fill="#4af" radius={[4, 4, 0, 0]} />
  </BarChart>
</ResponsiveContainer>
```

## Tooltip personalizado
```tsx
function CustomTooltip({ active, payload, label }) {
  if (!active || !payload?.length) return null;
  return (
    <div className="bg-zinc-900 border border-zinc-700 rounded px-3 py-2 text-sm">
      <p className="text-zinc-400">{label}</p>
      <p className="text-white font-medium">{payload[0].value}</p>
    </div>
  );
}

<Tooltip content={<CustomTooltip />} />
```

## Skeleton mientras carga
```tsx
import { Skeleton } from '@/components/ui/skeleton';

{loading ? (
  <Skeleton className="w-full h-[300px] rounded-lg" />
) : (
  <ResponsiveContainer>...</ResponsiveContainer>
)}
```

## Colores recomendados para dashboards oscuros
- Primario: `#60a5fa` (blue-400)
- Secundario: `#34d399` (emerald-400)
- Terciario: `#f59e0b` (amber-400)
- Peligro: `#f87171` (red-400)

## Formato de datos esperado por Recharts
Array de objetos planos:
```ts
const data = [
  { date: '2026-04-01', temperature: 22.5, humidity: 65 },
  { date: '2026-04-02', temperature: 24.1, humidity: 58 },
];
```
