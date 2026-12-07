# NGINX Web Server — Manual Configuration Guide

> Ubuntu Server / Debian · NGINX Open Source · APT + systemd · HTTP / HTTPS

## 1. ရည်ရွယ်ချက်နှင့် Architecture

<img src="https://linuxcapable.com/wp-content/uploads/2026/05/how-to-configure-nginx-server-blocks-virtual-hosts-feature-image-640x404.png" alt="Logo" width="1000">

HTML, CSS, JavaScript, image နှင့် static build files များကို Nginx က တိုက်ရိုက် serve လုပ်ရန်။

```text
Client / Browser
       |
   HTTPS :443
       |
  NGINX Web Server
       |
 /var/www/web-site/public/
       |
 HTML / CSS / JS / Images
```

ဤ Guide သည် Automation Script မဟုတ်ပါ။ Section တစ်ခုချင်းစီကို အစဉ်လိုက် လုပ်ဆောင်နိုင်ပြီး configuration ကို `nano` ဖြင့် ကိုယ်တိုင်ပြင်နိုင်ပါသည်။ Ubuntu/Debian distribution package ရဲ့ directory layout ကို အသုံးပြုထားပါသည်။ အခြား OS၊ official nginx.org repository သို့မဟုတ် Docker image အသုံးပြုပါက include paths ကွာခြားနိုင်ပါသည်။

**Example values ကို မိမိ၏ server information ဖြင့် အစားထိုးရန် လိုအပ်ပါသည်။** `example.internal` နှင့် `192.0.2.x` တို့သည် နမူနာတန်ဖိုးများသာ ဖြစ်ပါသည်။ ဤ guide သည် အခြား guide နှစ်ခုနှင့် သီးခြားအသုံးပြုနိုင်ပါသည်။ တစ်စက်တည်းတွင် role အားလုံးကို ပေါင်းသုံးနိုင်သော်လည်း domain, upstream name, log format name, port တို့ မတိုက်မိစေရန် လိုအပ်ပါသည်။ Nginx install တစ်ကြိမ်သာ လိုပါသည်။

Static website, React/Vue/Vite/Angular SPA build နှင့် static export များအတွက် ဖြစ်သည်။ Node.js SSR, Next.js server mode, PHP execution တို့သည် static file serving သက်သက်ဖြင့် မရပါ; reverse proxy သို့မဟုတ် FastCGI/PHP-FPM ကို သီးခြား သတ်မှတ်ရမည်။

## 2. Example Configuration Information

| Item | Example value |
|---|---|
| Nginx server IP | `192.0.2.10` |
| Domain / server_name | `web.example.internal` |
| Site configuration name | `web-site.conf` |
| Certificate name | `web-site` |
| HTTPS | TCP 443 |
| HTTP redirect (optional) | TCP 80 |
| Certificate path | `/etc/ssl/local-certs/web-site/server.crt` |
| Private key path | `/etc/ssl/local-certs/web-site/server.key` |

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
│   └── web-site.conf
└── sites-enabled/
    └── web-site.conf -> /etc/nginx/sites-available/web-site.conf

/etc/ssl/local-certs/web-site/
├── server.crt
└── server.key
```

```text
/var/www/web-site/public/
├── index.html
├── assets/
└── images/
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
CERT_NAME="web-site"
CERT_DNS="web.example.internal"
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

## 6. Web Root Directory နှင့် Sample Website

Application files ကို `/etc/nginx/` ထဲတွင် မသိမ်းပါနှင့်။ Static website အတွက် `/var/www/<site>/public` ကို သီးခြားထားပါ။

```bash
sudo install -d -o root -g root -m 755 /var/www/web-site/public
sudo nano /var/www/web-site/public/index.html
```

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Internal Web Server</title>
</head>
<body>
    <h1>NGINX Web Server is running</h1>
    <p>Static website deployment is successful.</p>
</body>
</html>
```

```bash
sudo chown root:root /var/www/web-site/public/index.html
sudo chmod 644 /var/www/web-site/public/index.html
sudo ls -lah /var/www/web-site/public/
sudo -u www-data test -r /var/www/web-site/public/index.html && echo "Readable by nginx worker"
```

Ubuntu/Debian package Nginx worker user သည် `www-data` ဖြစ်တတ်သည် (`sudo nginx -T` မှာ `user` directive စစ်ပါ)။ Website files ကို worker က read လုပ်ရုံသာ လိုသည်။ Web root ထဲတွင် `.env`, `.git`, source code, database backup, private key မထည့်ပါနှင့်။ Permission 777 မပေးပါနှင့်။

## 7. HTTPS Web Server Configuration

```bash
sudo nano /etc/nginx/sites-available/web-site.conf
```

```nginx
log_format web_access '$remote_addr $host $request_method $uri $status '
    'bytes=$body_bytes_sent rt=$request_time';

server {
    listen 80;
    server_name web.example.internal;
    access_log /var/log/nginx/web-site-access.log web_access;
    return 301 https://web.example.internal$request_uri;
}

server {
    listen 443 ssl;
    server_name web.example.internal;

    ssl_certificate     /etc/ssl/local-certs/web-site/server.crt;
    ssl_certificate_key /etc/ssl/local-certs/web-site/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:WEB_TLS:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    server_tokens off;
    access_log /var/log/nginx/web-site-access.log web_access;
    error_log  /var/log/nginx/web-site-error.log warn;

    root /var/www/web-site/public;
    index index.html;
    autoindex off;

    client_max_body_size 1m;
    client_header_timeout 15s;
    client_body_timeout 15s;
    send_timeout 30s;
    keepalive_timeout 30s;

    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;

    location = /_nginx_health {
        access_log off;
        default_type text/plain;
        return 200 "nginx ok\n";
    }

    location ~ /\. {
        deny all;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

| Directive | ရည်ရွယ်ချက် |
|---|---|
| `root` | Static files ရှိသော document root |
| `index index.html` | Directory request အတွက် index file |
| `try_files $uri $uri/ =404` | File သို့မဟုတ် directory ရှိမရှိစစ်ပြီး မရှိလျှင် 404 |
| `autoindex off` | Directory listing မပြရန် |
| `location ~ /\.` | Hidden files/directories access deny (ဥပမာ `.env`, `.git`) |
| `X-Content-Type-Options nosniff` | Browser MIME sniffing ကန့်သတ်ရန် |
| `Referrer-Policy` | Cross-origin referrer exposure လျှော့ရန် |

Hidden path rule က `.well-known` လည်း block လုပ်နိုင်သည်။ ACME HTTP-01 challenge လိုအပ်လာပါက ACME client အတွက် သီးခြား `location ^~ /.well-known/acme-challenge/` နှင့် correct root ကို လိုအပ်သလို ပြင်ပါ။ Internal self-signed deployment အတွက် မလိုပါ။

Security headers အနေနဲ့ CSP, framing restriction, HSTS တို့ကို application compatibility နှင့် certificate trust policy စစ်ပြီးမှ ထည့်ပါ။ HSTS ကို self-signed test environment တွင် အလျင်စလို မဖွင့်ထားပါနှင့်။ Nginx `add_header` inheritance အရ location ထဲတွင် header အသစ်တစ်ခုရေးလျှင် server-level headers များကို လိုအပ်သလို ထပ်ရေးရနိုင်ပါသည်။

## 8. Configuration Enable, Test နှင့် Reload

Domain / backend / certificate paths ကို config ထဲမှာ အကုန်ပြောင်းထားကြောင်း အရင်စစ်ပါ။ ရှိပြီးသား config နှင့် အမည်တူလျှင် overwrite မလုပ်ဘဲ backup ယူပါ။

```bash
sudo ln -s /etc/nginx/sites-available/web-site.conf /etc/nginx/sites-enabled/web-site.conf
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

Internal DNS server တွင် `web.example.internal` ကို Nginx server IP `192.0.2.10` ဖြင့် A record ထည့်ပါ (နမူနာကို actual values ဖြင့် ပြောင်းပါ)။ DNS အဆင်ပြေမပြေ စစ်ရန် —

```bash
getent ahostsv4 web.example.internal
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
sudo openssl x509 -in /etc/ssl/local-certs/web-site/server.crt -noout -fingerprint -sha256
```

Client တွင် application-specific trust/CA file (`curl --cacert`) သို့မဟုတ် OS/browser trust policy အတိုင်း ယုံကြည်မှု သတ်မှတ်ပါ။ Browser/OS အချို့တွင် direct self-signed leaf ကို system-wide CA အဖြစ် လက်မခံနိုင်ပါ။ ထိုအခါ Internal Root CA က sign လုပ်ပေးသော server certificate သုံးပါ။ `curl -k` ကို production solution အဖြစ် မသုံးပါနှင့်။

## 10. End-to-end HTTPS Test

Nginx host ပေါ်မှာ local test — example domain နဲ့ SNI ကို မှန်စေရန် `--resolve` သုံးပါ။ Certificate directory mode 700 ဖြစ်သောကြောင့် local test ကို `sudo` ဖြင့် Run ထားပါသည်။

```bash
sudo curl -i --resolve web.example.internal:443:127.0.0.1 \
    --cacert /etc/ssl/local-certs/web-site/server.crt \
    https://web.example.internal/_nginx_health
```

Expected: `HTTP/1.1 200 OK` နှင့် `nginx ok`။ **ဤ endpoint သည် Nginx process/HTTPS အခြေအနေကိုသာ စစ်ခြင်း ဖြစ်သည်။** Backend သို့မဟုတ် website assets အားလုံး healthy ဖြစ်ကြောင်း မပြပါ။

HTTP redirect enable ထားလျှင် —

```bash
curl -I --resolve web.example.internal:80:127.0.0.1 http://web.example.internal/
```

Expected: `301 Moved Permanently` နှင့် `Location: https://web.example.internal/`။

Client machine မှ certificate public file ကို `./server.crt` အဖြစ် copy လုပ်ထားပြီး —

```bash
curl -i --resolve web.example.internal:443:192.0.2.10 \
    --cacert ./server.crt https://web.example.internal/
```

DNS record အလုပ်လုပ်ပြီးလျှင် `--resolve` မလိုပါ။ Certificate expiry စစ်ရန် —

```bash
sudo openssl x509 -in /etc/ssl/local-certs/web-site/server.crt -noout -dates
sudo openssl x509 -in /etc/ssl/local-certs/web-site/server.crt -checkend 2592000 -noout
```

`2592000` သည် 30 ရက် ဖြစ်သည်။ Expiry နီးပါက certificate renewal/rotation ပြင်ဆင်ပါ။ Self-signed leaf အသစ်ဆိုလျှင် client trust ကိုလည်း update လုပ်ရန် လိုနိုင်ပါသည်။

## 11. Static Website Deployment

### 11.1 Plain HTML / CSS / JS

Local build files ကို server ၏ staging directory ဥပမာ `$HOME/web-build/` ထဲသို့ upload လုပ်ပါ။ Deploy လုပ်မည့် directory ထဲတွင် static public files သာ ပါကြောင်း စစ်ပါ။

```bash
ls -lah "$HOME/web-build/"
find "$HOME/web-build" -type l -print
# rsync မရှိပါက
sudo apt install rsync -y
# Existing document root backup
sudo install -d -m 700 /var/backups/web-deploy
sudo cp -a /var/www/web-site/public "/var/backups/web-deploy/web-site-public-$(date +%Y%m%d-%H%M%S)"
```

Symlink ရှိပါက target များကို စစ်ပြီး public build ထဲတွင် မလိုအပ်သော links မပါစေပါနှင့်။ Dry-run ဖြင့် အရင်စစ်ပါ။

```bash
sudo rsync -avn --no-links --exclude='.git/' --exclude='.env*'     "$HOME/web-build/" /var/www/web-site/public/
```

Output မှန်မှ actual copy လုပ်ပါ။ ဤ command သည် stale files များကို အလိုအလျောက်မဖျက်ပါ။ Clean deployment လိုပါက release directory အသစ်အသုံးပြုပါ သို့မဟုတ် backup ပြီးမှ `--delete` ကို dry-run ဖြင့် သီးခြားစစ်ပါ။

```bash
sudo rsync -av --no-links --exclude='.git/' --exclude='.env*'     "$HOME/web-build/" /var/www/web-site/public/
sudo chown -R root:root /var/www/web-site/public
sudo find /var/www/web-site/public -type d -exec chmod 755 {} +
sudo find /var/www/web-site/public -type f -exec chmod 644 {} +
sudo ls -lah /var/www/web-site/public/
```

Static file changes သက်သက်အတွက် Nginx reload လုပ်ရန် မလိုပါ။ Config ပြောင်းလဲမှ `nginx -t && reload` လုပ်ပါ။ Production တွင် versioned release directory + atomic symlink switch က mixed-version asset ပြဿနာ လျော့စေနိုင်သည်။

### 11.2 React / Vue / Vite SPA

Build ကို CI/build server သို့မဟုတ် development environment တွင် လုပ်ပါ။ Node/npm project နမူနာ —

```bash
npm ci
npm run build
ls -lah dist/
```

`npm ci` အတွက် lockfile လိုပါသည်။ Project အလိုက် `dist/`, `build/`, `out/` သို့မဟုတ် framework output directory ကွာနိုင်သည်။ Bun project ဖြစ်ပါက project ရဲ့ package manager/build commands ကို အသုံးပြုပါ။ Build output (source code မဟုတ်) ကို Section 11.1 အတိုင်း deploy လုပ်ပါ။

SPA client-side route ဥပမာ `/dashboard` ကို browser refresh လုပ်သောအခါ Nginx က disk file မတွေ့သော်လည်း SPA index ပြန်ပေးရန် လိုပါသည်။ Main `location /` block ကို အောက်ပါအတိုင်း **အစားထိုးပါ**။

```nginx
location / {
    try_files $uri $uri/ /index.html;
}

location = /index.html {
    add_header Cache-Control "no-cache" always;
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
}

location /assets/ {
    try_files $uri =404;
}
```

SPA route များအတွက် index fallback အလုပ်လုပ်ပြီး missing `/assets/` file ကို 404 ဖြစ်စေပါသည်။ Project asset path ကွာပါက ပြင်ပါ။ `index.html` ကို cache revalidation လုပ်ရန် သတ်မှတ်ထားသည်။

Next.js: static export (`output: 'export'`) ဖြင့် build ထွက်သော `out/` ကိုသာ Nginx static hosting အသုံးပြုပါ။ Next.js file layout အလိုက် `try_files $uri $uri.html $uri/ =404;` လိုနိုင်သည်။ SSR/API routes/server actions လိုလျှင် Node server + Reverse Proxy Guide ကို အသုံးပြုပါ။

## 12. Optional — Static Asset Caching နှင့် Compression

File name hash ပါသည့် immutable assets (ဥပမာ `/assets/app.a1b2c3.js`) အတွက် long-term cache ထားနိုင်သည်။ Filename မပြောင်းဘဲ content ပြောင်းသည့် assets တွင် immutable မသုံးပါနှင့်။

Section 11.2 ၏ `/assets/` location သို့မဟုတ် main config ထဲတွင် ထည့်ထားသည့် တူညီသော location ကို အောက်ပါအတိုင်း အစားထိုးပါ။ `/assets/` အောက်ရှိ files အားလုံး content-hashed ဖြစ်ကြောင်း အရင်စစ်ပါ။

```nginx
location /assets/ {
    try_files $uri =404;
    add_header Cache-Control "public, max-age=31536000, immutable";
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
}
```

`always` ကို cache header မှာ မထည့်ထားသောကြောင့် missing files 404 ကို long-lived cache သတ်မှတ်မထားပါ။ HTML entry point ကို short cache / no-cache ထားပါ။

Compression လိုအပ်လျှင် HTTPS server block ထဲ ထည့်နိုင်သည်။ `text/html` သည် gzip module တွင် default ပါသည်။ Compression ကို static files အတွက်သာ ဦးစားပေးထားပြီး secret-bearing dynamic responses အတွက် သီးခြား security review လိုပါသည်။

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_comp_level 4;
gzip_types text/plain text/css application/javascript application/json image/svg+xml;
```

Main `http` context တွင် `include /etc/nginx/mime.types;` ရှိကြောင်း စစ်ပါ။ Browser JS/CSS MIME error ဖြစ်ပါက missing asset ကို index.html ပြန်ပေးနေခြင်း သို့မဟုတ် MIME type မှားနေခြင်းကို စစ်ပါ။

## 13. Optional — Static Website နှင့် API on Same Domain

Frontend static files ကို Nginx က serve လုပ်ပြီး `/api/` ကို local backend သို့ ပို့လိုပါက HTTPS server block ထဲ အောက်က location ထပ်ထည့်နိုင်သည်။ App backend က `/api/` prefix ကို မျှော်လင့်သည့် ဥပမာဖြစ်သည်။

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_set_header Connection "";
    proxy_set_header Forwarded "";
    proxy_connect_timeout 5s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
    proxy_cache off;
    proxy_next_upstream off;
    client_max_body_size 10m;
}
```

`proxy_pass http://127.0.0.1:3000/;` သို့ ပြောင်းပါက `/api/` prefix ဖြုတ်မည်။ `/api` (slash မပါ) ကို လိုအပ်သလို exact match/redirect ဖြင့် သီးခြားကိုင်တွယ်ပါ။ Backend authentication/authorization ကို application တွင် ဆောင်ရွက်ရမည်။ Static file server ရဲ့ security policy နှင့် API policy ကို သီးခြား review လုပ်ပါ။

## 14. Website Functionality Test

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo curl -i --resolve web.example.internal:443:127.0.0.1     --cacert /etc/ssl/local-certs/web-site/server.crt     https://web.example.internal/
sudo curl -I --resolve web.example.internal:443:127.0.0.1     --cacert /etc/ssl/local-certs/web-site/server.crt     https://web.example.internal/missing-file-test
sudo curl -I --resolve web.example.internal:443:127.0.0.1     --cacert /etc/ssl/local-certs/web-site/server.crt     https://web.example.internal/.env
```

Expected: `/` 200; missing path 404 (plain static) သို့မဟုတ် SPA fallback 200 (SPA); `/.env` 403 (deny rule) ဖြစ်ရမည်။ Browser DevTools မှ HTML, JS, CSS, images, content type, cache headers, failed requests များကို စစ်ပါ။ SPA route refresh test ကိုပါ လုပ်ပါ။

## 15. Production Checklist

- [ ] Public-only build output ကို web root တွင် deploy လုပ်ထားသည်။
- [ ] Web worker ကို read-only permission ပေးထားပြီး directory listing ပိတ်ထားသည်။
- [ ] Secrets, source, backup files နှင့် symlinks မပါရှိကြောင်း စစ်ထားသည်။
- [ ] HTTPS, SAN, client trust နှင့် expiry မှန်သည်။
- [ ] Plain static 404 / SPA fallback ကို လိုအပ်သည့်အတိုင်း ရွေးထားသည်။
- [ ] HTML cache နဲ့ hashed assets cache policy ကို ကိုက်ညီအောင် သတ်မှတ်ထားသည်။
- [ ] Browser asset loading, MIME types, route refresh နှင့် API (ရှိလျှင်) စမ်းသပ်ထားသည်။
- [ ] Deployment backup, log rotation, certificate renewal နှင့် rollback ရှိသည်။

## 16. Logs နှင့် Troubleshooting

```bash
sudo tail -F /var/log/nginx/web-site-access.log
# အခြား terminal မှာ
sudo tail -F /var/log/nginx/web-site-error.log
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
| 403 Forbidden | `root`, index file, path traversal permissions, hidden path deny စစ်ပါ။ |
| 404 Not Found | File path/case sensitivity, document root, `try_files` စစ်ပါ။ |
| SPA refresh 404 | SPA fallback `/index.html` သတ်မှတ်ထားခြင်း စစ်ပါ။ |
| JS MIME error / blank page | Asset base path, missing assets, `mime.types`, browser console စစ်ပါ။ |
| Old content | Browser cache, service worker, deployment directory နှင့် file hashes စစ်ပါ။ |

Permission troubleshooting: `namei -l /var/www/web-site/public/index.html` ဖြင့် parent directories များ၏ execute/traverse permission စစ်ပါ။ `sudo -u www-data test -r /var/www/web-site/public/index.html` ဖြင့် worker read access စစ်နိုင်သည်။ `chmod -R 777` သည် ဖြေရှင်းနည်းမဟုတ်ပါ။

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
sudo unlink /etc/nginx/sites-enabled/web-site.conf
sudo nginx -t && sudo systemctl reload nginx
```

Existing site များတွင် shared config/reference များကို မဖျက်ပါနှင့်။ Load balancer upstream ကို သီးခြား file ထည့်ထားလျှင် လိုအပ်မှ backup ယူပြီး include directory ပြင်ပသို့ ရွှေ့ပါ။ Nginx ကို uninstall/reinstall လုပ်ရင် `/etc/ssl/local-certs/` နှင့် website deployment files ကို သီးခြားထိန်းသိမ်းပါ။

## 18. References

- [Ubuntu Server — Install Nginx](https://ubuntu.com/server/docs/how-to/web-services/install-nginx/)
- [NGINX Beginner’s Guide](https://nginx.org/en/docs/beginners_guide.html)
- [NGINX — Configuring HTTPS Servers](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [NGINX HTTP Core Module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [NGINX HTTP SSL Module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
- [NGINX Serving Static Content](https://nginx.org/en/docs/beginners_guide.html#static)
- [NGINX HTTP Headers Module](https://nginx.org/en/docs/http/ngx_http_headers_module.html)
- [NGINX Gzip Module](https://nginx.org/en/docs/http/ngx_http_gzip_module.html)

> Main configuration templates သည် NGINX Open Source အတွက် ဖြစ်သည်။ Version-specific feature မသုံးမီ `nginx -V` စစ်ပါ။ မိမိ server တွင် port, certificate, firewall, application behavior တို့ကို သီးခြား verify လုပ်ရပါမည်။
