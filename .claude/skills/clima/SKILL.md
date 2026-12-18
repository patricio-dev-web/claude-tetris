---
name: clima
description: Consulta el clima actual y el pronóstico de Colina, Santiago de Chile. Úsala cuando el usuario pregunte por el clima, el tiempo, la temperatura, la lluvia, el viento o si conviene abrigarse, aunque no nombre la ciudad, o cuando invoque /clima. Si nombra otra ciudad, también sirve.
---

# Clima

Ubicación por defecto: **Colina, Santiago de Chile** (latitud -33.20, longitud -70.67).

## Consulta

Usa Open-Meteo (gratis, sin clave). `curl.exe` funciona igual en PowerShell y en Git Bash:

```bash
curl.exe -s --max-time 20 "https://api.open-meteo.com/v1/forecast?latitude=-33.20&longitude=-70.67&current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,uv_index_max&forecast_days=3&timezone=America/Santiago"
```

Para otra ciudad, obtén primero sus coordenadas y úsalas en la consulta anterior. Codifica los espacios del nombre como `%20`:

```bash
curl.exe -s --max-time 20 "https://geocoding-api.open-meteo.com/v1/search?name=Valparaiso&count=5&language=es"
```

Si hay varios resultados plausibles, pregunta cuál es.

## Respuesta

En español y breve:

```
Colina, HH:MM: 24,1 °C (sensación 23,0 °C), despejado
Humedad 35 % · Viento 8 km/h · Lluvia 0 mm
Hoy: mín. 12 °C / máx. 29 °C · Prob. de lluvia 0 % · UV máx. 10
```

- Agrega los próximos días solo si piden el pronóstico.
- Si preguntan solo por la temperatura, responde solo la primera línea.
- La hora es la del campo `current.time`. El dato actual se renueva cada 15 minutos.
- Si la consulta falla, dilo. No inventes valores.

## Códigos `weather_code`

| Código | Estado |
|---|---|
| 0 | despejado |
| 1, 2 | parcialmente nublado |
| 3 | nublado |
| 45, 48 | niebla |
| 51–57 | llovizna |
| 61–67 | lluvia |
| 71–77 | nieve |
| 80–82 | chubascos |
| 85, 86 | chubascos de nieve |
| 95–99 | tormenta eléctrica |
