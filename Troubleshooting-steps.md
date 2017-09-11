# Інлайн бот не працює
Приблизно це виглядає ось так
![](http://i.imgur.com/M0idaeh.png)

1. Перевіряємо статус який запрошуємо у телеграм апі про нашого бота:

команда
```bash
/usr/bin/curl https://api.telegram.org/<token>/getwebhookinfo
```

відповідь

```json
{
	"ok": true,
	"result": {
		"url": "https://telegrambot.rivnefish.com/botччч",
		"has_custom_certificate": false,
		"pending_update_count": 18,
		"last_error_date": 1505134741,
		"last_error_message": "SSL error {337047686, error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed}",
		"max_connections": 40
	}
}
```

Проблема з SSL сертифікатами. Це можна перевірити ще по такому простому URL https://telegrambot.rivnefish.com/

Вирішення:
1. форсанути оновлення сертифікатів
2. перезапустити nginx
