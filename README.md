# skaldix-watch
Внешний сторож SKALDIX: GitHub Actions раз в 30 мин проверяет https://api.skaldix.net/api/pub/alive.
Сбой 3 раза подряд → issue с меткой `down` (письмо владельцу от GitHub); восстановилось → issue закрывается.
Секретов нет. Запуск вручную: вкладка Actions → watch → Run workflow.
