**.env**
```
MAIL_MAILER=smtp
MAIL_HOST=smtp.zoho.com
MAIL_PORT=587
MAIL_USERNAME={zoho-username}
MAIL_PASSWORD={app-password}
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS={email}
MAIL_FROM_NAME="{name-sender}"
```

***

```
php artisan tinker
```
```
Mail::raw('Hello World!', function($msg) {$msg->to('account@gmail.com')->subject('Test Email'); });
```