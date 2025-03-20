## setup laravel project config
```
mkdir -p /opt/datadog-agent/conf.d/laravel.d
nano /opt/datadog-agent/conf.d/laravel.d/conf.yaml
```

```
logs:
  - type: file
    path: /var/www/html/dev/project1/storage/logs/laravel-*.log
    service: project1-app
    source: laravel
    log_processing_rules:
      - type: multi_line
        name: new_log_start_with_date
        pattern: "^\\[\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}\\]"

  - type: file
    path: /var/www/html/dev/project2/storage/logs/laravel-*.log
    service: project2-app
    source: laravel
    log_processing_rules:
      - type: multi_line
        name: new_log_start_with_date
        pattern: "^\\[\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}\\]"

  - type: file
    path: /var/www/html/dev/project3/storage/logs/laravel-*.log
    service: project3-app
    source: laravel
    log_processing_rules:
      - type: multi_line
        name: new_log_start_with_date
        pattern: "^\\[\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}\\]"
```
## run docker container for datadog-agent
```
docker run -d --name datadog-agent \
              --network datadog \
              --cgroupns host \
              --pid host \
              -v /var/run/datadog/:/var/run/datadog/ \
              -v /var/run/docker.sock:/var/run/docker.sock:ro \
              -v /proc/:/host/proc/:ro \
              -v /etc/passwd:/etc/passwd:ro \
              -v /sys/fs/cgroup/:/host/sys/fs/cgroup:ro \
              -v /var/lib/docker/containers:/var/lib/docker/containers:ro \
              -v /var/run/php-fpm/:/var/run/php-fpm/:ro \
              -v /opt/datadog-agent/conf.d/:/etc/datadog-agent/conf.d/:ro \
              -v /var/www/html/dev/project1/storage/logs/:/var/www/html/qa/project1/storage/logs/:ro \
              -v /var/www/html/dev/project2/storage/logs/:/var/www/html/qa/project2/storage/logs/:ro \
              -v /var/www/html/dev/project3/storage/logs/:/var/www/html/qa/project3/storage/logs/:ro \
              -e DD_API_KEY=<KEY> \
              -e DD_APM_ENABLED=true \
              -e DD_LOGS_ENABLED=true \
              -e DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL=true \
              -e DD_APM_NON_LOCAL_TRAFFIC=true \
              -e DD_PROCESS_CONFIG_PROCESS_COLLECTION_ENABLED=true \
              -e DD_APM_RECEIVER_SOCKET=/var/run/datadog/apm.socket \
              gcr.io/datadoghq/agent:latest
```

## ENV
```
DD_SERVICE=project1-api
DD_ENV=development
DD_VERSION=1.0.0
DD_LOGS_INJECTION=true
```