Example: 

```
## Redirects all HTTP traffic to the HTTPS
server {
  listen 80;
  server_name example.com;

  location ^~ /.well-known/acme-challenge/ {
       default_type "text/plain";
       root /var/www/letsencrypt;
  }

  # Strict Transport Security
  # Disable by default because we're still using mixed HTTP with HTTPS
  #add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";

  return 301 https://$server_name$request_uri;
}

## HTTPS
server {
      listen 443 ssl http2;
  
  server_name example.com;
  root /var/www;

  ## Individual nginx logs for each vhost
  access_log  /var/log/nginx/example.com.access.log elk;
  error_log   /var/log/nginx/example.com.error.log;

  ## Increase this if you want to upload large attachments
  ## Or if you want to accept large git objects over http
  client_max_body_size 100m;

    ## Strong SSL Security
  ## https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html & https://cipherli.st/
  ssl on;
  ssl_dhparam /etc/nginx/ssl/dhparams.pem;
    ssl_certificate /etc/nginx/ssl/cert.crt;
  ssl_certificate_key /etc/nginx/ssl/cert.key;
  
    ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  ssl_prefer_server_ciphers on;
  ssl_session_cache shared:SSL:10m;
  ssl_session_timeout 5m;

  # Strict Transport Security
  # Disable by default because we're still using mixed HTTP with HTTPS
  #add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";

  add_header X-Frame-Options SAMEORIGIN; #DENY, SAMEORIGIN, ALLOW-FROM
  add_header X-Content-Type-Options nosniff;
  ssl_session_tickets off;
  ssl_stapling on;
  ssl_stapling_verify on;
  resolver 8.8.8.8 8.8.4.4 valid=300s;
  resolver_timeout 5s;
  
  location /longpolling {
    #    auth_basic "Restricted";
    #auth_basic_user_file /usr/local/var/auth/htpasswd;
        proxy_pass http://192.168.127.4:8072;

    # Force timeouts if the backend dies
    #proxy_intercept_errors on;
    #proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;

    # increase proxy buffer to handle some OpenERP web requests
    proxy_buffers 16 64k;
    proxy_buffer_size 128k;

    # Set headers
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        # Let the Odoo web service know that we're using HTTPS, otherwise
    # it will generate URL using http:// and not https://
    proxy_set_header X-Forwarded-Proto https;

    # Set timeouts
    proxy_connect_timeout   3600;
    proxy_send_timeout      3600;
    proxy_read_timeout      3600;
    send_timeout            3600;

    # By default, do not forward anything
    proxy_redirect          off;
  }

  location / {
    #    auth_basic "Restricted";
    #auth_basic_user_file /usr/local/var/auth/htpasswd;
            proxy_pass http://192.168.127.4:8069;
    
    # Force timeouts if the backend dies
    #proxy_intercept_errors on;
    #proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;

    # increase proxy buffer to handle some OpenERP web requests
    proxy_buffers 16 64k;
    proxy_buffer_size 128k;

    # Set headers
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        # Let the Odoo web service know that we're using HTTPS, otherwise
    # it will generate URL using http:// and not https://
    proxy_set_header X-Forwarded-Proto https;
            
    # Set timeouts
    proxy_connect_timeout   3600;
    proxy_send_timeout      3600;
    proxy_read_timeout      3600;
    send_timeout            3600;

    # By default, do not forward anything
    proxy_redirect          off;
    if ($request_method = 'OPTIONS') {
       add_header 'Access-Control-Allow-Origin' '*';
       add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PATCH, DELETE';
       #
       # Custom headers and headers various browsers *should* be OK with but aren't
       #
       add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization';
       #
       # Tell client that this pre-flight info is valid for 20 days
       #
       add_header 'Access-Control-Max-Age' 1728000;
       add_header 'Content-Type' 'text/plain; charset=utf-8';
       add_header 'Content-Length' 0;
       return 204;
    }
    if ($request_method != 'OPTIONS') {
       add_header 'Access-Control-Allow-Origin' '*' always;
       add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PATCH, DELETE';
       add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization';
       add_header 'Access-Control-Expose-Headers' 'Content-Length,Content-Range';
    }
  }

  # cache some static data in memory for 60mins
  # under heavy load this should relieve stress on the Odoo web interface a bit.
  location ~* /web/static/ {
    proxy_cache_valid 200 60m;
    proxy_buffering on;
    expires 864000;
        proxy_pass http://192.168.127.4:8069;
      }

  # error page
  location ^~ /error-pages/ {
    internal;
    root /var/www;
  }

  location ^~ /.well-known/acme-challenge/ {
     default_type "text/plain";
     root /var/www/letsencrypt;
  }
}

```