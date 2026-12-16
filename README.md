# skaldix-watch
Внешний сторож SKALDIX: GitHub Actions раз в 10 мин проверяет https://api.skaldix.net/api/pub/alive.
Сбой 3 раза подряд → тревога в Телеграм (секреты TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID добавляет владелец в Settings → Secrets → Actions) и issue `down`; восстановилось → issue закрывается.
Секретов нет. Запуск вручную: вкладка Actions → watch → Run workflow.
