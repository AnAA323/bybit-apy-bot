# Bybit Liquidity APY Telegram Bot

Бот показывает, где сейчас самый высокий APY в пулах ликвидности Bybit и присылает оповещения в Telegram.

## Что умеет
- `/top` — выводит топ пулов по APY (по данным выбранного источника)
- `/watch ETH-USDT,BTC-USDT` — следить только за указанными пулами
- `/threshold 35` — уведомлять, если APY какого-либо наблюдаемого пула выше порога
- Периодическая проверка каждые `CHECK_INTERVAL_MINUTES` минут

> Важно: официального публичного API для *Liquidity Mining APY* может не быть. В проекте предусмотрены два режима:
>
> 1) **bybit_api** — если у вас есть актуальный путь к API Bybit, укажите его в `BYBIT_LIQUIDITY_ENDPOINT_PATH`.
> 2) **custom_json_url** — укажите собственный URL на JSON-данные (например, ваш прокси/скрейпер). Ожидаемый формат:
>    ```json
>    [
>      {"pool": "ETH-USDT", "apy": 18.5, "tvl": 1234567.89},
>      {"pool": "BTC-USDT", "apy": 12.3, "tvl": 7654321.0}
>    ]
>    ```

## Быстрый старт

1. Склонируйте проект или распакуйте zip.
2. Создайте бота у @BotFather и получите токен.
3. Скопируйте `.env.example` в `.env` и заполните:
   - `TELEGRAM_BOT_TOKEN`
   - Режим источника данных: `DATA_SOURCE_MODE=custom_json_url` **или** `bybit_api`
   - Если `custom_json_url` — задайте `CUSTOM_POOLS_JSON_URL` на свой JSON
   - Если `bybit_api` — укажите `BYBIT_LIQUIDITY_ENDPOINT_PATH` (актуальный путь) и, при необходимости, API-ключи
4. Установите зависимости:
   ```bash
   pip install -r requirements.txt
   ```
5. Запустите:
   ```bash
   python bot.py
   ```

## Примечания по безопасности
- Если вы используете частные эндпоинты Bybit, храните ключи в `.env` и **никому** их не передавайте.
- Ограничьте доступ к боту с помощью `ALLOWED_TELEGRAM_USER_IDS`.

## Docker
```bash
docker build -t bybit-apy-bot .
docker run --env-file .env --name bybit-apy-bot --restart unless-stopped bybit-apy-bot
```

## FAQ
**Откуда берётся APY?**  
- Если нет официального публичного API, используйте `custom_json_url` и подайте данные из вашего скрейпера или прокси (например, скрипт, который раз в N минут забирает APY из интерфейса Bybit и публикует JSON).

**Можно ли подключить Cornix/сигнал-группы?**  
- Этот бот ориентирован на пулы ликвидности. Для сигналов по трейдингу используйте Cornix и канал с сигналами, а этот бот — как индикатор, где APY лучше.
```
