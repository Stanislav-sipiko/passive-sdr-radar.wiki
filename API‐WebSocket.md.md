# API / WebSocket

Сервер предоставляет API на основе **WebSocket**, отправляя клиентам обновления треков в формате JSON.

## Формат JSON
```json
{
  "type": "track_update",
  "timestamp": 1733342231.042,
  "unit_id": "unit_3",
  "tracks": [
    {"id": 101, "lat": 45.1123, "lon": 9.4432, "snr": 27.4, "velocity": 35.2}
  ]
}
```

## Подписки и фильтрация
Клиенты могут подписываться на зоны интереса:
```json
{"action": "subscribe", "area": {"lat_min": 45.0, "lat_max": 46.0, "lon_min": 9.0, "lon_max": 10.0}}
```

Фильтры по качеству и типу:
```json
{"action": "filter", "min_snr": 20, "unit_id": ["unit_1", "unit_2"]}
```
