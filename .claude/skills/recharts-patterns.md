# Skill: Recharts Patterns Avanzados

## Múltiples líneas en un solo gráfico
```tsx
<LineChart data={data}>
  <Line dataKey="temperatura" stroke="#60a5fa" name="Temperatura (°C)" />
  <Line dataKey="humedad" stroke="#34d399" name="Humedad (%)" />
  <Legend />
</LineChart>
```

## Área bajo la curva
```tsx
import { AreaChart, Area } from 'recharts';

<AreaChart data={data}>
  <defs>
    <linearGradient id="colorTemp" x1="0" y1="0" x2="0" y2="1">
      <stop offset="5%" stopColor="#60a5fa" stopOpacity={0.3} />
      <stop offset="95%" stopColor="#60a5fa" stopOpacity={0} />
    </linearGradient>
  </defs>
  <Area type="monotone" dataKey="temperatura" stroke="#60a5fa" fill="url(#colorTemp)" />
</AreaChart>
```

## Referencia horizontal (umbral)
```tsx
import { ReferenceLine } from 'recharts';
<ReferenceLine y={30} stroke="#f87171" strokeDasharray="4 4" label="Límite" />
```

## Metric Card con indicador de cambio
```tsx
interface MetricCardProps {
  label: string;
  value: number | string;
  change?: number; // positivo = subió, negativo = bajó
  unit?: string;
}

export function MetricCard({ label, value, change, unit }: MetricCardProps) {
  return (
    <div className="bg-zinc-900 border border-zinc-800 rounded-xl p-4">
      <p className="text-sm text-zinc-400">{label}</p>
      <p className="text-2xl font-semibold mt-1">{value}{unit && <span className="text-base text-zinc-400 ml-1">{unit}</span>}</p>
      {change !== undefined && (
        <p className={`text-sm mt-1 ${change >= 0 ? 'text-emerald-400' : 'text-red-400'}`}>
          {change >= 0 ? '↑' : '↓'} {Math.abs(change).toFixed(1)}%
        </p>
      )}
    </div>
  );
}
```

## Tabs para cambiar fuente de datos
```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from '@/components/ui/tabs';

<Tabs defaultValue="clima">
  <TabsList>
    <TabsTrigger value="clima">Clima</TabsTrigger>
    <TabsTrigger value="crypto">Crypto</TabsTrigger>
  </TabsList>
  <TabsContent value="clima"><WeatherChart /></TabsContent>
  <TabsContent value="crypto"><CryptoChart /></TabsContent>
</Tabs>
```
