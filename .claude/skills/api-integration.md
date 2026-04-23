# Skill: API Integration — Fetch de APIs públicas en Next.js

## Patrón recomendado: Route Handler como proxy
Nunca llamar a APIs externas directamente desde el cliente cuando sea posible.
Usar un Route Handler en `app/api/[fuente]/route.ts` para:
- Evitar problemas de CORS
- Centralizar el manejo de errores
- Poder agregar caché server-side fácilmente

```ts
// app/api/clima/route.ts
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const ciudad = searchParams.get('ciudad') ?? 'monterrey';

  const res = await fetch(
    `https://api.open-meteo.com/v1/forecast?latitude=25.67&longitude=-100.31&current=temperature_2m,wind_speed_10m`,
    { next: { revalidate: 300 } } // cache 5 min
  );

  if (!res.ok) return Response.json({ error: 'Error al obtener datos' }, { status: 502 });
  const data = await res.json();
  return Response.json(data);
}
```

## APIs gratuitas sin auth

### Open-Meteo (clima)
```
GET https://api.open-meteo.com/v1/forecast
  ?latitude=25.67&longitude=-100.31
  &current=temperature_2m,wind_speed_10m,weathercode
  &hourly=temperature_2m
  &timezone=America/Monterrey
```

### CoinGecko (criptomonedas)
```
GET https://api.coingecko.com/api/v3/coins/markets
  ?vs_currency=usd&ids=bitcoin,ethereum,solana
  &order=market_cap_desc&sparkline=false
```

### REST Countries
```
GET https://restcountries.com/v3.1/all?fields=name,population,area,flags
```

## Fetcher tipado (lib/fetchers.ts)
```ts
export async function fetchClima(): Promise<ClimaData> {
  const res = await fetch('/api/clima');
  if (!res.ok) throw new Error('Error de red');
  return res.json();
}
```

## Manejo de estados en el componente
```tsx
'use client';
import { useState, useEffect } from 'react';

export function WeatherWidget() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchClima()
      .then(setData)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <Skeleton />;
  if (error) return <p className="text-red-400">Error: {error}</p>;
  return <WeatherDisplay data={data} />;
}
```

## Actualización automática
```ts
useEffect(() => {
  const interval = setInterval(() => fetchData().then(setData), 30_000); // 30 seg
  return () => clearInterval(interval);
}, []);
```
