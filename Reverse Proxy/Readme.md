# NGINX Reverse Proxy — Manual Configuration Guide

> Ubuntu Server / Debian · NGINX Open Source · APT + systemd · HTTP / HTTPS

## 1. ရည်ရွယ်ချက်နှင့် Architecture

<img src="https://0a515t3ure77wbvx.public.blob.vercel-storage.com/articles/1782812192552-reverse-proxy.webp" alt="Logo" width="1000">

Client request ကို domain သို့မဟုတ် URL path အလိုက် Backend Service သို့ ပို့ပေးရန်။

```text
Client / Browser / API Consumer
              |
           HTTPS :443
              |
       NGINX Reverse Proxy
              |
        HTTP :3000 (loopback)
              |
        Backend Application
```

ဤ Guide သည် Automation Script မဟုတ်ပါ။ Section တစ်ခုချင်းစီကို အစဉ်လိုက် လုပ်ဆောင်နိုင်ပြီး configuration ကို `nano` ဖြင့် ကိုယ်တိုင်ပြင်နိုင်ပါသည်။ Ubuntu/Debian distribution package ရဲ့ directory layout ကို အသုံးပြုထားပါသည်။ အခြား OS၊ official nginx.org repository သို့မဟုတ် Docker image အသုံးပြုပါက include paths ကွာခြားနိုင်ပါသည်။

**Example values ကို မိမိ၏ server information ဖြင့် အစားထိုးရန် လိုအပ်ပါသည်။** `example.internal` နှင့် `192.0.2.x` တို့သည် နမူနာတန်ဖိုးများသာ ဖြစ်ပါသည်။ ဤ guide သည် အခြား guide နှစ်ခုနှင့် သီးခြားအသုံးပြုနိုင်ပါသည်။ တစ်စက်တည်းတွင် role အားလုံးကို ပေါင်းသုံးနိုင်သော်လည်း domain, upstream name, log format name, port တို့ မတိုက်မိစေရန် လိုအပ်ပါသည်။ Nginx install တစ်ကြိမ်သာ လိုပါသည်။

Single backend, multiple domains နှင့် path-based routing အတွက် အသုံးပြုနိုင်သည်။ Docker container ၏ published port ကို host loopback မှသာ ခေါ်မည့် pattern ကို အဓိကထားသည်။ HTTP public-facing Nginx နှင့် private backend ကြား boundary ကို ရှင်းလင်းထားပါသည်။

## 2. Example Configuration Information

| Item | Example value |
|---|---|
| Nginx server IP | `192.0.2.10` |
| Domain / server_name | `api.example.internal` |
| Site configuration name | `api-rp.conf` |
| Certificate name | `api-rp` |
| HTTPS | TCP 443 |
| HTTP redirect (optional) | TCP 80 |
| Certificate path | `/etc/ssl/local-certs/api-rp/server.crt` |
| Private key path | `/etc/ssl/local-certs/api-rp/server.key` |

Configuration ထဲက Domain, IP, file path များကို ကိုက်ညီအောင် ပြောင်းပါ။ Certificate name နှင့် domain တူရန် မလိုအပ်သော်လည်း certificate SAN ထဲတွင် အသုံးပြုမည့် domain (နှင့် IP တိုက်ရိုက် access လုပ်မည်ဆို IP) ပါရပါမည်။

## 3. Pre-check နှင့် Installation

Server OS၊ IP၊ port အသုံးပြုနေမှု စစ်ပါ။

```bash
cat /etc/os-release
ip -br -4 addr
sudo ss -lntp | grep -E ":(80|443)[[:space:]]"
```

Port 80/443 ကို Apache, Docker, HAProxy သို့မဟုတ် အခြား process က အသုံးပြုနေပါက အရင်စစ်ဆေးပါ။ Running production service ကို အတည်မပြုဘဲ stop မလုပ်ပါနှင့်။

```bash
sudo apt update
sudo apt install nginx curl openssl -y
sudo systemctl enable --now nginx
nginx -v
sudo systemctl status nginx --no-pager
sudo nginx -t
```

Expected: `active (running)` နှင့် `syntax is ok`, `test is successful`။ Installation ပုံမှန်မဟုတ်လျှင် `sudo journalctl -u nginx -n 80 --no-pager` ဖြင့် စစ်ပါ။

## 4. Configuration Layout နှင့် Backup

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
├── sites-available/
│   └── api-rp.conf
└── sites-enabled/
    └── api-rp.conf -> /etc/nginx/sites-available/api-rp.conf

/etc/ssl/local-certs/api-rp/
├── server.crt
└── server.key
```

- `nginx.conf` သည် main configuration ဖြစ်ပါသည်။ Existing file တစ်ခုလုံးကို overwrite လုပ်ရန် မလိုပါ။
- Ubuntu package တွင် `conf.d/*.conf` နှင့် `sites-enabled/*` ကို `http { ... }` ထဲမှ include လုပ်လေ့ရှိသည်။ `upstream` နှင့် `log_format` တို့သည် `http` context တွင် ရှိရမည်။
- `sites-available/` ထဲမှာ file ရေးပြီး `sites-enabled/` ထဲသို့ symlink လုပ်မှ enable ဖြစ်ပါမည်။

```bash
sudo nginx -T
sudo ls -l /etc/nginx/sites-enabled/
sudo install -d -m 700 /var/backups/nginx-config
sudo cp -a /etc/nginx "/var/backups/nginx-config/nginx-$(date +%Y%m%d-%H%M%S)"
```

`nginx -T` သည် active configuration အားလုံးပြသနိုင်သောကြောင့် output တွင် sensitive information ရှိလျှင် မျှဝေခြင်းမပြုပါနှင့်။ Fresh installation တွင် default welcome site မလိုတော့ပါက default symlink တစ်ခုတည်းကို ဖယ်ရှားနိုင်ပါသည်။ Existing server တွင် default site ကို သုံးနေပါက မဖယ်ပါနှင့်။ ဤအဆင့်က optional ဖြစ်ပါသည်။

```bash
sudo ls -l /etc/nginx/sites-enabled/default
sudo unlink /etc/nginx/sites-enabled/default
```

Default file မရှိလျှင် `unlink` ကို ကျော်ပါ။ Config အသစ်ရေးပြီး စမ်းသပ်ပြီးမှ reload လုပ်ပါ။

## 5. Certificate ကို သီးသန့်ပြင်ဆင်ခြင်း

ယခင် Self-Signed Certificate Manual Guide အတိုင်း certificate ကို အရင်ထုတ်ထားပါ။ Nginx directory ထဲတွင် private key မသိမ်းဘဲ `/etc/ssl/local-certs/` ထဲတွင် သီးသန့်ထားမည်။

```bash
CERT_NAME="api-rp"
CERT_DNS="api.example.internal"
CERT_IP="192.0.2.10"
CERT_DIR="/etc/ssl/local-certs/${CERT_NAME}"
printf "%s\n" "$CERT_NAME" "$CERT_DNS" "$CERT_IP" "$CERT_DIR"
```

Variable များကို same shell တွင် Run ပါ။ `read -rp` မသုံးထားပါ။ ကိုယ်တိုင် certificate ထုတ်ပြီးသားဆိုပါက ပြန်ထုတ်စရာ မလိုပါ။

```bash
sudo ls -lah "$CERT_DIR"
sudo openssl x509 -in "$CERT_DIR/server.crt" -noout -subject -issuer -dates -ext subjectAltName
sudo openssl verify -purpose sslserver -verify_hostname "$CERT_DNS" -CAfile "$CERT_DIR/server.crt" "$CERT_DIR/server.crt"
```

Expected: certificate SAN မှာ domain မှန်ရမည်၊ verify output မှာ `OK` ဖြစ်ရမည်။ IP ဖြင့်လည်း access လုပ်ရန်လိုလျှင် `-verify_ip "$CERT_IP"` ဖြင့် ထပ်စစ်ပါ။ ဤ verification နမူနာသည် direct self-signed leaf အတွက် ဖြစ်သည်။ Internal CA/public CA သုံးလျှင် သက်ဆိုင်ရာ CA chain ဖြင့် verify လုပ်ပါ။

```bash
sudo chown root:root "$CERT_DIR" "$CERT_DIR/server.crt" "$CERT_DIR/server.key"
sudo chmod 700 "$CERT_DIR"
sudo chmod 644 "$CERT_DIR/server.crt"
sudo chmod 600 "$CERT_DIR/server.key"
```

Root အဖြစ် run သော Nginx master process က private key ကို ဖတ်နိုင်ပါသည်။ Non-root Nginx/container deployment အတွက် permission ကို သီးခြားညှိရန်လိုပါသည်။ Private key ကို client သို့ မပို့ပါနှင့်။ Public-facing site အတွက် browser-trusted CA certificate/fullchain အသုံးပြုပါ။

## 6. Backend Service စစ်ဆေးခြင်း

နမူနာတွင် backend service သည် Nginx တင်မည့် host တစ်စက်တည်းပေါ်၌ `127.0.0.1:3000` ဖြင့် run နေပါသည်။ Actual port အစားထိုးပါ။ Remote backend ဖြစ်ပါက private IP နှင့် port သုံးပါ။

```bash
sudo ss -lntp | grep ':3000'
curl -i --connect-timeout 3 --max-time 10 http://127.0.0.1:3000/
# Docker အသုံးပြုထားပါက
sudo docker ps
```

Expected: actual application response (ဥပမာ 200 OK)။ Root `/` မရှိသော API ဆို documented health endpoint ကို သုံးပါ။ Docker Compose ရဲ့ ports ကို host loopback မှသာ publish လုပ်လိုပါက ဥပမာ —

```yaml
ports:
  - "127.0.0.1:3000:3000"
```

Container ထဲတွင် app listener သည် container network interface မှ ခေါ်နိုင်ရမည် (ပုံမှန်အားဖြင့် `0.0.0.0:3000`)။ Host-installed Nginx အတွက် `127.0.0.1:3000` က host port ဖြစ်သည်။ Nginx ကို Docker ထဲ တင်ပါက ၎င်း၏ `127.0.0.1` က Nginx container ကိုယ်တိုင်ဖြစ်ပြီး backend container မဟုတ်ပါ; shared Docker network/service name လိုပါသည်။

## 7. HTTPS Reverse Proxy Configuration

```bash
sudo nano /etc/nginx/sites-available/api-rp.conf
```

```nginx
log_format rp_access '$remote_addr $host $request_method $uri $status '
    'bytes=$body_bytes_sent rt=$request_time upstream=$upstream_addr '
    'us=$upstream_status uct=$upstream_connect_time urt=$upstream_response_time';

server {
    listen 80;
    server_name api.example.internal;
    access_log /var/log/nginx/api-rp-access.log rp_access;
    return 301 https://api.example.internal$request_uri;
}

server {
    listen 443 ssl;
    server_name api.example.internal;

    ssl_certificate     /etc/ssl/local-certs/api-rp/server.crt;
    ssl_certificate_key /etc/ssl/local-certs/api-rp/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:RP_TLS:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    server_tokens off;
    access_log /var/log/nginx/api-rp-access.log rp_access;
    error_log  /var/log/nginx/api-rp-error.log warn;

    client_max_body_size 10m;
    client_header_timeout 15s;
    client_body_timeout 30s;
    send_timeout 30s;
    keepalive_timeout 30s;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_set_header Connection "";
    proxy_set_header Forwarded "";

    proxy_connect_timeout 5s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
    proxy_request_buffering on;
    proxy_buffering on;
    proxy_cache off;

    proxy_next_upstream off;

    location = /_nginx_health {
        access_log off;
        default_type text/plain;
        return 200 "nginx ok\n";
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

| Directive | ရည်ရွယ်ချက် |
|---|---|
| `proxy_pass http://127.0.0.1:3000` | Full path နှင့် query ပါ backend သို့ ပို့ရန် |
| `proxy_http_version 1.1` | Upstream HTTP/1.1 |
| `Host $host` | Client ရဲ့ hostname ကို backend သို့ ပို့ရန် |
| `X-Real-IP` / `X-Forwarded-For` | Nginx တွေ့သော client IP |
| `X-Forwarded-Proto $scheme` | Original scheme (HTTPS) ကို backend သိနိုင်ရန် |
| `proxy_connect_timeout` | Backend connect အတွက် timeout |
| `proxy_read_timeout` / `proxy_send_timeout` | I/O operations ကြား timeout; whole request deadline မဟုတ် |
| `client_max_body_size` | Request body limit; application နှင့် ကိုက်ညီအောင်ညှိရန် |
| `proxy_cache off` | Sensitive/dynamic data ကို Nginx proxy cache မသိမ်းရန် |
| `proxy_next_upstream off` | Backend failover retry ကို မသုံးရန် (single service baseline) |

Client-supplied forwarding headers မယုံစေရန် direct client → Nginx setup တွင် `X-Forwarded-For $remote_addr` သုံးထားသည်။ Trusted upstream proxy ရှိမှ `set_real_ip_from` နှင့် သက်ဆိုင်ရာ `real_ip_header` ကို စီစဉ်ပါ။ App/framework မှ Nginx ကိုသာ trusted proxy သတ်မှတ်ပါ။ `Authorization` နှင့် Cookie headers တို့ကို ပုံမှန် proxy behavior အတိုင်း backend သို့ ပို့နိုင်ပါသည်။ Sensitive headers များကို log မထည့်ပါနှင့်။

TLS termination သည် Nginx တွင် ဖြစ်သည်။ Host loopback မှ Backend HTTP သည် local traffic ဖြစ်သည်။ Remote private backend သို့ sensitive data ပို့မည်ဆိုလျှင် HTTPS upstream verification နည်းလမ်းကို Section 13 တွင် ကြည့်ပါ။

## 8. Configuration Enable, Test နှင့် Reload

Domain / backend / certificate paths ကို config ထဲမှာ အကုန်ပြောင်းထားကြောင်း အရင်စစ်ပါ။ ရှိပြီးသား config နှင့် အမည်တူလျှင် overwrite မလုပ်ဘဲ backup ယူပါ။

```bash
sudo ln -s /etc/nginx/sites-available/api-rp.conf /etc/nginx/sites-enabled/api-rp.conf
sudo ls -l /etc/nginx/sites-enabled/
sudo nginx -t
```

Symlink ရှိပြီးသားဆိုလျှင် `ln -s` ထပ်လုပ်ရန် မလိုပါ။

Expected:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

`nginx -t` OK မှ reload လုပ်ပါ။

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo systemctl is-active nginx
sudo ss -lntp | grep -E ":(80|443)[[:space:]]"
```

`reload` သည် လက်ရှိ worker များကို graceful replacement လုပ်ပေးသည်။ `restart` သည် service ကို ရပ်ပြီး ပြန်ဖွင့်သည့်အတွက် ပုံမှန် config change အတွက် မလိုပါ။ `nginx -t` သည် syntax နှင့် ဖွင့်ဖတ်ရမည့် file များကို စစ်ခြင်းသာ ဖြစ်ပြီး upstream connectivity ကို အာမမခံပါ။

## 9. DNS, Firewall နှင့် Client Trust

Internal DNS server တွင် `api.example.internal` ကို Nginx server IP `192.0.2.10` ဖြင့် A record ထည့်ပါ (နမူနာကို actual values ဖြင့် ပြောင်းပါ)။ DNS အဆင်ပြေမပြေ စစ်ရန် —

```bash
getent ahostsv4 api.example.internal
```

DNS မတည်ဆောက်ရသေးပါက အောက်က `curl --resolve` ဖြင့် အရင်စမ်းနိုင်သည်။ Client တစ်စက်အတွက်သာ `/etc/hosts` (Windows: `C:\Windows\System32\drivers\etc\hosts`) ဖြင့် mapping ထည့်၍ test လုပ်နိုင်သည်။

Firewall: `sudo ufw status verbose` အရင်စစ်ပါ။ UFW သုံးနေသော server တွင် client network ဥပမာ `192.0.2.0/24` ကို **အမှန်တကယ် ခွင့်ပြုမည့် CIDR ဖြင့် ပြောင်းပြီး** သီးသန့် allow လုပ်နိုင်သည်။

```bash
sudo ufw status verbose
sudo ufw allow from 192.0.2.0/24 to any port 443 proto tcp
# Optional: HTTP-to-HTTPS redirect လိုအပ်မှ port 80 allow လုပ်ရန်
sudo ufw allow from 192.0.2.0/24 to any port 80 proto tcp
```

UFW inactive ဖြစ်နေပါက SSH allow rules နှင့် maintenance plan မစစ်ဘဲ remote မှ `ufw enable` မလုပ်ပါနှင့်။ Network firewall/ACL တွင်လည်း client → Nginx TCP 443 (လိုလျှင် 80) ခွင့်ပြုရမည်။ Port 80 မှာ credentials မပို့ပါနှင့်။ HTTPS-only service အတွက် HTTP server block နှင့် firewall rule ကို မသုံးဘဲ ထားနိုင်သည်။

Direct self-signed certificate အတွက် `server.crt` public certificate တစ်ခုတည်းကို authenticated channel ဖြင့် client သို့ copy လုပ်ပြီး fingerprint စစ်ပါ။ Private key ကို မပို့ပါနှင့်။

```bash
sudo openssl x509 -in /etc/ssl/local-certs/api-rp/server.crt -noout -fingerprint -sha256
```

Client တွင် application-specific trust/CA file (`curl --cacert`) သို့မဟုတ် OS/browser trust policy အတိုင်း ယုံကြည်မှု သတ်မှတ်ပါ။ Browser/OS အချို့တွင် direct self-signed leaf ကို system-wide CA အဖြစ် လက်မခံနိုင်ပါ။ ထိုအခါ Internal Root CA က sign လုပ်ပေးသော server certificate သုံးပါ။ `curl -k` ကို production solution အဖြစ် မသုံးပါနှင့်။

## 10. End-to-end HTTPS Test

Nginx host ပေါ်မှာ local test — example domain နဲ့ SNI ကို မှန်စေရန် `--resolve` သုံးပါ။ Certificate directory mode 700 ဖြစ်သောကြောင့် local test ကို `sudo` ဖြင့် Run ထားပါသည်။

```bash
sudo curl -i --resolve api.example.internal:443:127.0.0.1 \
    --cacert /etc/ssl/local-certs/api-rp/server.crt \
    https://api.example.internal/_nginx_health
```

Expected: `HTTP/1.1 200 OK` နှင့် `nginx ok`။ **ဤ endpoint သည် Nginx process/HTTPS အခြေအနေကိုသာ စစ်ခြင်း ဖြစ်သည်။** Backend သို့မဟုတ် website assets အားလုံး healthy ဖြစ်ကြောင်း မပြပါ။

HTTP redirect enable ထားလျှင် —

```bash
curl -I --resolve api.example.internal:80:127.0.0.1 http://api.example.internal/
```

Expected: `301 Moved Permanently` နှင့် `Location: https://api.example.internal/`။

Client machine မှ certificate public file ကို `./server.crt` အဖြစ် copy လုပ်ထားပြီး —

```bash
curl -i --resolve api.example.internal:443:192.0.2.10 \
    --cacert ./server.crt https://api.example.internal/
```

DNS record အလုပ်လုပ်ပြီးလျှင် `--resolve` မလိုပါ။ Certificate expiry စစ်ရန် —

```bash
sudo openssl x509 -in /etc/ssl/local-certs/api-rp/server.crt -noout -dates
sudo openssl x509 -in /etc/ssl/local-certs/api-rp/server.crt -checkend 2592000 -noout
```

`2592000` သည် 30 ရက် ဖြစ်သည်။ Expiry နီးပါက certificate renewal/rotation ပြင်ဆင်ပါ။ Self-signed leaf အသစ်ဆိုလျှင် client trust ကိုလည်း update လုပ်ရန် လိုနိုင်ပါသည်။

## 11. Domain-based နှင့် Path-based Routing

### 11.1 Domain-based routing

| Domain | Backend |
|---|---|
| `api.example.internal` | `127.0.0.1:3000` |
| `portal.example.internal` | `127.0.0.1:4000` |

Domain နှစ်ခုစလုံးကို Nginx IP သို့ DNS resolve လုပ်ပါ။ ဒုတိယ domain အတွက် site file အသစ်တစ်ခု ရေးပြီး `server_name`, certificate paths, upstream port, log filenames ပြောင်းပါ။ `log_format` ကို `http` context တွင် once per unique name သတ်မှတ်ပါ (မူရင်း `rp_access` ကို ပြန်သုံးမည်ဆို duplicate declaration မထည့်ပါနှင့်)။ Domain-specific certificate/SAN နှင့် SNI ကို စစ်ပါ။ `listen 443 ssl` ကို site များစွာတွင် သုံးနိုင်သော်လည်း `default_server` တစ်ခုသာ ရှိသင့်သည် (address:port တစ်ခုလျှင်)။

### 11.2 Path-based routing (UAT / Production example)

Main server block ထဲက `location /` ကို အောက်ပါ block များဖြင့် **အစားထိုးပါ**။ `/_nginx_health` နှင့် server-level proxy header/timeouts များကို ထိန်းထားပါ။ `192.0.2.31` နှင့် `.32` ကို actual isolated UAT/Production addresses ဖြင့် အစားထိုးပါ။

```nginx
location = /uat {
    return 308 /uat/$is_args$args;
}

location /uat/ {
    proxy_pass http://192.0.2.31:3000/;
}

location = /pro {
    return 308 /pro/$is_args$args;
}

location /pro/ {
    proxy_pass http://192.0.2.32:3000/;
}

location / {
    return 404;
}
```

| Client URL path | Backend path |
|---|---|
| `/uat/` | `/` on UAT |
| `/uat/health` | `/health` on UAT |
| `/pro/v1/users?limit=10` | `/v1/users?limit=10` on Production |
| `/uatXYZ` | 404 (not matched) |

`proxy_pass` နောက်ဆုံး `/` က အရေးကြီးပါသည်။

| Configuration inside `location /uat/` | `/uat/health` backend path |
|---|---|
| `proxy_pass http://192.0.2.31:3000/;` | `/health` (prefix strip) |
| `proxy_pass http://192.0.2.31:3000;` | `/uat/health` (prefix preserve) |

Exact `/uat` → `/uat/` redirect မှ 308 သုံးခြင်းသည် method/body ကို preserve လုပ်နိုင်သော redirect ဖြစ်သည်။ Client က redirect မ follow လုပ်နိုင်လျှင် canonical slash URL ကို တိုက်ရိုက်သုံးပါ သို့မဟုတ် exact location ကို backend `/` သို့ proxy လုပ်ရန် သီးခြားရေးပါ။

Path routing သည် environment isolation/security control တစ်ခုတည်းအဖြစ် မလုံလောက်ပါ။ UAT/Production ကို သီးခြား domain, network ACL, credentials, authentication ဖြင့် ခွဲရန် စဉ်းစားပါ။ Frontend app က path prefix, absolute links, redirects, cookie path ကို support လုပ်ရမည်။ မလုပ်နိုင်ပါက separate domain ပိုသင့်တော်ပါသည်။

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo curl -i --resolve api.example.internal:443:127.0.0.1     --cacert /etc/ssl/local-certs/api-rp/server.crt     https://api.example.internal/uat/health
```

## 12. Optional — WebSocket နှင့် SSE

WebSocket အသုံးပြုမှသာ အောက်ပါ configuration ထည့်ပါ။ `map` သည် http context ဖြစ်ရမည်။

```bash
sudo nano /etc/nginx/conf.d/rp-websocket.conf
```

```nginx
map $http_upgrade $rp_connection_upgrade {
    default upgrade;
    '' close;
}
```

Main HTTPS server block ထဲတွင် `/ws/` location ကို ထည့်ပါ။ Backend WebSocket path အမှန်ကို အသုံးပြုပါ။ Location-level `proxy_set_header` ရေးလိုက်လျှင် server-level `proxy_set_header` များကို အလိုအလျောက် inherit မလုပ်တော့သဖြင့် လိုအပ်သည့် headers အားလုံးကို ပြန်ထည့်ထားပါသည်။

```nginx
location /ws/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $rp_connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_set_header Forwarded "";
    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
    proxy_buffering off;
}
```

SSE/streaming response အတွက် WebSocket upgrade မလိုပါ။ သက်ဆိုင်ရာ location တွင် `proxy_buffering off;` နှင့် heartbeat interval ထက်သင့်လျော်သော `proxy_read_timeout` ကို သတ်မှတ်ပါ။ `proxy_cache off` baseline ကို ထိန်းထားပါ။ Browser DevTools/actual app client ဖြင့် WebSocket 101 နှင့် streaming behavior ကို စမ်းပါ။

## 13. Optional — HTTPS Upstream (Backend TLS Verification)

Backend ကို HTTPS ဖြင့် ခေါ်မည့်အခါ frontend TLS certificate နှင့် backend TLS trust သည် သီးခြားဖြစ်သည်။ Backend CA certificate ကို authenticated channel ဖြင့် Nginx server ပေါ်ရှိ သီးသန့် trust file ထဲထားပါ။ Private key မလိုပါ။ DNS name သည် backend cert SAN နှင့် ကိုက်ညီရမည်။

Main `location /` ကို အောက်ပါ block ဖြင့် အစားထိုးနိုင်သည် (sample IP နှင့် TLS name ကို ပြောင်းပါ) —

```nginx
location / {
    proxy_pass https://192.0.2.31:8443;
    proxy_ssl_server_name on;
    proxy_ssl_name backend.example.internal;
    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/ssl/backend-trust/backend-ca.pem;
    proxy_ssl_verify_depth 3;
    proxy_ssl_protocols TLSv1.2 TLSv1.3;
}
```

`backend-ca.pem` သည် trusted issuing CA chain သို့မဟုတ် supported direct self-signed backend certificate ဖြစ်ရမည်။ Backend virtual host က frontend Host ကို မလက်ခံပါက location အတွင်း Host header နှင့် လိုအပ်သည့် forwarded headers အားလုံးကို ပြန်သတ်မှတ်ပါ။ Nginx upstream TLS verification ကို default အားကိုးမနေဘဲ `proxy_ssl_verify on` explicit ထားပါ။

```bash
curl --resolve backend.example.internal:8443:192.0.2.31     --cacert /etc/ssl/backend-trust/backend-ca.pem     https://backend.example.internal:8443/health
sudo nginx -t && sudo systemctl reload nginx
```

Backend TLS verification fail ဖြစ်လျှင် certificate SAN/chain/expiry နှင့် `proxy_ssl_name` ကို စစ်ပါ။ Verification ပိတ်ခြင်းသည် production fix မဟုတ်ပါ။

## 14. လက်တွေ့ Example — OpenBao / Vault Reverse Proxy

အောက်ပါ values သည် သင်ပြထားသော OpenBao deployment အတွက် example ဖြစ်သည်။ Main generic configuration ကို OpenBao အတွက် reuse လုပ်နည်းသာ ဖြစ်ပြီး OpenBao installation guide မဟုတ်ပါ။

| Item | Value |
|---|---|
| Domain | `vault.ceir.gov.local` |
| Nginx LAN IP | `172.20.10.99` |
| Backend | `http://127.0.0.1:8200` |
| Certificate | `/etc/ssl/local-certs/vault/server.crt` |
| Private key | `/etc/ssl/local-certs/vault/server.key` |
| Docker published port | `127.0.0.1:8200->8200/tcp` |

အရင်ဆုံး OpenBao backend နှင့် certificate စစ်ပါ။

```bash
sudo ss -lntp | grep ':8200'
curl -i http://127.0.0.1:8200/v1/sys/health
sudo ls -l /etc/ssl/local-certs/vault/
sudo nano /etc/nginx/sites-available/vault.conf
```

Standalone example ဖြစ်သည်။ Generic `api-rp.conf` ကို မလိုလျှင် enable မလုပ်ပါနှင့်။ Secret Manager အတွက် HTTP redirect မဖွင့်ဘဲ HTTPS-only သုံးထားသည်။

```nginx
log_format vault_access '$remote_addr $host $request_method $uri $status '
    'rt=$request_time upstream=$upstream_addr us=$upstream_status';

server {
    listen 443 ssl;
    server_name vault.ceir.gov.local;

    ssl_certificate /etc/ssl/local-certs/vault/server.crt;
    ssl_certificate_key /etc/ssl/local-certs/vault/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:VAULT_TLS:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    server_tokens off;
    client_max_body_size 10m;
    client_header_timeout 15s;
    client_body_timeout 30s;
    send_timeout 30s;
    keepalive_timeout 30s;

    access_log /var/log/nginx/vault-access.log vault_access;
    error_log /var/log/nginx/vault-error.log warn;

    location / {
        proxy_pass http://127.0.0.1:8200;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header Forwarded "";
        proxy_set_header Connection "";
        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        proxy_cache off;
        proxy_buffering off;
        proxy_next_upstream off;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/vault.conf /etc/nginx/sites-enabled/vault.conf
sudo nginx -t && sudo systemctl reload nginx
sudo curl -i --resolve vault.ceir.gov.local:443:127.0.0.1     --cacert /etc/ssl/local-certs/vault/server.crt     https://vault.ceir.gov.local/v1/sys/health
```

Expected when active + unsealed: 200 OK, `initialized: true`, `sealed: false`, `standby: false`။ 503 ဆို seal state/availability စစ်ပါ; 501 ဆို initialization စစ်ပါ။ UI enable ထားပါက `https://vault.ceir.gov.local/ui/` ဖြင့် သုံးနိုင်ပါသည်။ Domain မှန်အောင် internal DNS တွင် A record ထည့်ပြီး client trust ကို သတ်မှတ်ပါ။

OpenBao config ၏ `api_addr` ကို advertised external URL (`https://vault.ceir.gov.local`) လိုအပ်သလို စစ်ညှိပါ။ HA setup တွင် `cluster_addr` နှင့် cluster communication ကို သီးခြား စီမံရမည်။ HTTP health endpoint အောင်မြင်မှုက API auth, UI enablement, HA readiness အားလုံးကို အာမမခံပါ။

Security: Secret Manager ကို Internet ပေါ် တိုက်ရိုက်မဖွင့်ဘဲ network firewall/VPN/ACL ဖြင့် trusted client subnets ကိုသာ ခွင့်ပြုပါ။ Port 8200 ကို loopback bind အတိုင်းထားပါ။ Audit logs နှင့် nginx logs တွင် sensitive path/data ဖြစ်နိုင်သောကြောင့် access ကို ကန့်သတ်ပါ။ Previously exposed root tokens/unseal keys ရှိပါက revoke/rotate/rekey စီမံပါ။ `tls_disable` ကို Nginx ဖြင့် loopback termination သာသုံးသော deployment ရှိမှ လက်ခံပါ; untrusted network ဖြတ်မည်ဆို backend TLS ပါ လိုအပ်သည်။

## 15. Production Checklist

- [ ] Backend direct health OK, correct protocol/port.
- [ ] Domain resolves to Nginx IP; HTTPS certificate SAN and trust valid.
- [ ] Nginx configuration test passes; correct site enabled.
- [ ] Backend port is private; only authorized client networks reach Nginx.
- [ ] App trusts only Nginx / authorized proxies for forwarded client identity.
- [ ] Request-size limits, timeouts, streaming behavior, auth and redirects tested.
- [ ] Query strings/credentials excluded from access logs; restricted logs and rotation.
- [ ] Certificate expiry, health monitoring, backup and rollback prepared.

## 16. Logs နှင့် Troubleshooting

```bash
sudo tail -F /var/log/nginx/api-rp-access.log
# အခြား terminal မှာ
sudo tail -F /var/log/nginx/api-rp-error.log
sudo journalctl -u nginx -n 80 --no-pager
```

Access log တွင် client IP, host, method, path (`$uri`), response status နှင့် timing ပါသည်။ Query string, authorization header, request body, cookies မပါအောင် custom format သုံးထားပါသည်။ URL path ထဲတွင် sensitive data ပါနိုင်သေးပြီး error log တွင် request detail ပါနိုင်သောကြောင့် logs ကို restricted access ပေးပါ။ Production တွင် `debug` log ကို အမြဲမဖွင့်ထားပါနှင့်။ Log rotation စစ်ရန် `sudo ls -l /etc/logrotate.d/nginx`။

| Symptom | စစ်ဆေးရန် / ဖြေရှင်းရန် |
|---|---|
| Connection refused | `sudo ss -lntp` နှင့် `systemctl status nginx` စစ်ပါ။ |
| Connection timeout | Network route, firewall/ACL, UFW နှင့် listen IP စစ်ပါ။ |
| Address already in use | Port 80/443 ကို သုံးနေသည့် process ကို `ss` ဖြင့်ရှာပါ။ |
| `cannot load certificate` | File path, permission, valid PEM နှင့် certificate/private key pair စစ်ပါ။ |
| Certificate untrusted / name mismatch | Client trust, SAN, correct DNS/SNI, expiry ကို စစ်ပါ။ |
| Default page / wrong site | `server_name`, Host/SNI, DNS, enabled sites နှင့် duplicate config စစ်ပါ။ |
| 502 Bad Gateway | `curl` backend တိုက်ရိုက်ခေါ်ပါ; wrong IP/port/protocol, refused connection, TLS verification စစ်ပါ။ |
| 504 Gateway Timeout | Backend request duration, network, timeout settings စစ်ပါ။ |
| 413 Request Entity Too Large | Nginx `client_max_body_size` နှင့် app body limit စစ်ပါ။ |
| Redirect loop | Backend external URL, HTTPS scheme forwarding, trusted proxy setting စစ်ပါ။ |
| 404 on `/uat/` / `/api/` | `location`, `proxy_pass` trailing slash, backend base path စစ်ပါ။ |
| WebSocket disconnect | Upgrade headers, heartbeat, proxy timeouts စစ်ပါ။ |

Local backend curl 200 ဖြစ်ပြီး HTTPS request 502 ဖြစ်လျှင် Nginx error log ထဲက `connect() failed` သို့မဟုတ် upstream TLS error ကို စစ်ပါ။ Ubuntu AppArmor/permissions နှင့် backend listener ကန့်သတ်ချက်များလည်း စစ်ဆေးနိုင်ပါသည်။

## 17. Routine Operations နှင့် Rollback

```bash
sudo nginx -t
sudo nginx -t && sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
sudo journalctl -u nginx -n 50 --no-pager
```

Configuration ပြောင်းတိုင်း `nginx -t` အောင်မြင်မှ reload လုပ်ပါ။ အရင် backup ကို ပြန်သုံးမည်ဆို `/var/backups/nginx-config/nginx-.../` ထဲမှ **ပြောင်းထားသည့် file များကိုသာ** မူရင်းနေရာသို့ copy ပြန်လုပ်ပြီး test/reload လုပ်ပါ။

Site အသစ်ကြောင့် ပြဿနာဖြစ်ပါက enable link ကိုသာ ဖယ်ပါ (config file နှင့် certificate မပျက်ပါ) —

```bash
sudo unlink /etc/nginx/sites-enabled/api-rp.conf
sudo nginx -t && sudo systemctl reload nginx
```

Existing site များတွင် shared config/reference များကို မဖျက်ပါနှင့်။ Load balancer upstream ကို သီးခြား file ထည့်ထားလျှင် လိုအပ်မှ backup ယူပြီး include directory ပြင်ပသို့ ရွှေ့ပါ။ Nginx ကို uninstall/reinstall လုပ်ရင် `/etc/ssl/local-certs/` နှင့် website deployment files ကို သီးခြားထိန်းသိမ်းပါ။

## 18. References

- [Ubuntu Server — Install Nginx](https://ubuntu.com/server/docs/how-to/web-services/install-nginx/)
- [NGINX Beginner’s Guide](https://nginx.org/en/docs/beginners_guide.html)
- [NGINX — Configuring HTTPS Servers](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [NGINX HTTP Core Module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [NGINX HTTP SSL Module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
- [HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [WebSocket Proxying](https://nginx.org/en/docs/http/websocket.html)
- [HTTP Real IP Module](https://nginx.org/en/docs/http/ngx_http_realip_module.html)
- [OpenBao Documentation](https://openbao.org/docs/)

> Main configuration templates သည် NGINX Open Source အတွက် ဖြစ်သည်။ Version-specific feature မသုံးမီ `nginx -V` စစ်ပါ။ မိမိ server တွင် port, certificate, firewall, application behavior တို့ကို သီးခြား verify လုပ်ရပါမည်။
