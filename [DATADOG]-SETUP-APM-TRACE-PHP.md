## install datadog trace library for php
```
curl -LO https://github.com/DataDog/dd-trace-php/releases/latest/download/datadog-setup.php
php datadog-setup.php --php-bin=all
```


## configure www.conf
nano /etc/opt/remi/php74/php-fpm.d/www.conf
```
request_slowlog_timeout = 5s
slowlog = /var/log/php-fpm/slow-php74.log

env[DD_AGENT_HOST] = 10.130.249.148
env[DD_SERVICE] = 'php74-fpm-1'
env[DD_ENV] = 'production'
env[DD_VERSION] = '1.0'
env[DD_LOGS_INJECTION] = true
env[DD_TRACE_ENABLED] = true
```


## configure 98-ddtrace.ini
nano /etc/opt/remi/php74/php.d/98-ddtrace.ini
```
datadog.trace.enabled = On
datadog.trace.cli_enabled = On
datadog.trace.agent_url = http://127.0.0.1:8126
datadog.logs_injection = On
```