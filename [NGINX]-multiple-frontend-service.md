server {

    server_name pramuka.ayosatu.id;

    # repo: AUTH
    location /auth/signin {
        proxy_pass http://127.0.0.1:3203;
    }

    # REDIRECT
    location ~ ^/$ {
        return 301 /auth/signin;
    }

    # repo: MAIN
    location / {
        proxy_pass http://127.0.0.1:8080;
    }

    error_log /var/log/nginx/error-server.log;
    access_log  /var/log/nginx/access-server.log;
}