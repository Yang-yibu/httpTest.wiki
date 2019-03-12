
```bash
# Nginx/conf/nginx.conf
# 其他跟刚下载下的配置不变；在 gzip on 下，引入所有 servers 下的配置

# gzip on;
include servers/*.conf;
```

```bash
# Nginx/conf/servers/test.conf
proxy_cache_path cache levels=1:2 keys_zone=my_cache:10m;

server {
  listen 80 default_server;
  # 使用 IP 情况
  listen [::]:80 default_server;
  server_name aaa.com;
  return 302 https://$server_name$request_uri;
}

server {
  # listen 80;
  listen 443;
  server_name aaa.com;

  ssl on;
  ssl_certificate_key ../certs/localhost-privkey.pem; # 自己本地生成的证书（Chrome 不认非权威机构颁发的证书）
  ssl_certificate ../certs/localhost-cert.pem;

  location / {
    proxy_cache my_cache;
    proxy_pass http://127.0.0.1:8888;

    # modify Header-host info
    proxy_set_header HOST $host;
  }

  access_log logs/test.log;
}

server {
  listen 80;
  server_name aaaa.com;

  location / {
    proxy_pass http://127.0.0.1:8888;

    # modify the Header-host info
    proxy_set_header HOST $host;
  }

  access_log logs/test.log;
}
```