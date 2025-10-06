# Установка и запуск

## Требования
- Raspberry Pi 5 с Ubuntu 24.04
- KrakenSDR + GPSDO
- Python 3.11+
- Библиотеки: numpy, scipy, asyncio, websockets, fastapi

## Инструкция
1. Клонировать репозиторий:
   ```bash
   git clone https://github.com/Stanislav-sipiko/passive-sdr-radar.git
   cd passive-sdr-radar
   ```
2. Установить зависимости:
   ```bash
   pip install -r requirements.txt
   ```
3. Запустить узел сбора данных:
   ```bash
   python -m passive_radar.capture
   ```
4. Запустить сервер:
   ```bash
   python -m passive_radar.server
   ```
