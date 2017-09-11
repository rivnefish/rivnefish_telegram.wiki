# Інлайн бот не працює

1. Перевіряємо статус який запрошуємо у телеграм апі про нашого бота:

команда
`/usr/bin/curl https://api.telegram.org/<token>/getwebhookinfo`

відповідь
`{`
	`"ok": true,`
	`"result": {`
		`"url": "https://telegrambot.rivnefish.com/ччч",`
		`"has_custom_certificate": false,`
		`"pending_update_count": 18,`
		`"last_error_date": 1505134741,`
		`"last_error_message": "SSL error {337047686, error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed}",`
		`"max_connections": 40`
	`}`
`}`

Проблема з SSL сертифікатами.
1. форсанути оновлення сертифікатів
2. перезапустити nginx
