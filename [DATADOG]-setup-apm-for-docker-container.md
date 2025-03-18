## create docker network for datadog
```
docker network create datadog
docker network ls
```
## setup dd-agent container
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
              -e DD_API_KEY=<YOUR-DATADOG-KEY> \
              -e DD_APM_ENABLED=true \
              -e DD_LOGS_ENABLED=true \
              -e DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL=true \
              -e DD_APM_NON_LOCAL_TRAFFIC=true \
              -e DD_PROCESS_CONFIG_PROCESS_COLLECTION_ENABLED=true \
              -e DD_APM_RECEIVER_SOCKET=/var/run/datadog/apm.socket \
              gcr.io/datadoghq/agent:latest
```


## docker-compose.yml
```
networks:
  bridge:
    driver: bridge
  datadog:
    external: true

services:
  be_service_giat:
    container_name: be-service-giat-dev
    image: be-service-giat:latest
    build:
      context: .
    environment:
      - PORT=3203
    networks:
      - bridge
      - datadog
    ports:
      - "3203:3203"
    restart: on-failure
    logging:
      driver: loki
      options:
        loki-url: "http://152.42.235.60:3100/loki/api/v1/push"
        loki-retries: "5"
        loki-batch-size: "400"
        loki-max-backoff: "10s"
        loki-external-labels: "namespace=be,env=dev,service=be-service-giat,container_name=be-service-giat-dev"
```
## PACKAGE.JSON
add package and add --require dd-trace/init for running command
```
"dependencies": {
    "dd-trace": "^5.42.0",
    "express": "^4.21.2",
},
"scripts": {
    "start:dev": "dotenv -e .env.development -- node --require dd-trace/init node_modules/.bin/nest start --watch",
    "start:prod": "dotenv -e .env.production -- node --require dd-trace/init dist/main",
}
```

## curl inside container
```
curl -X POST http://datadog-agent:8126/v0.3/traces -d '[]'
```

## create file at src/traces.ts 
```
import tracer from 'dd-trace';

tracer.init({
  service: 'be-service-giat',
  env: 'development',
  hostname: 'datadog-agent',
  port: 8126,
});

export default tracer;
```

## put into src/main.ts at the first line 
```
import './dd-trace';
```
