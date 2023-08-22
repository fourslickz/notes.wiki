```
./mvnw clean package
```

```
[program:spring-boot-wordtopdf]
process_name=%(program_name)s_%(process_num)02d
directory=/var/www/html/qa/ms-pdf
command=/usr/lib/jvm/jdk-20-oracle-x64/bin/java -jar target/wordtopdf-0.0.1-SNAPSHOT.jar
#autostart=true
#autorestart=true
user=pramuka
#numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/spring-boot-wordtopdf.log
```