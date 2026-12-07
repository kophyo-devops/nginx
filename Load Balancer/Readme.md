# NGINX Load Balancer (Layer 7) — Manual Configuration Guide

> Ubuntu Server / Debian · NGINX Open Source · APT + systemd · HTTP / HTTPS

## 1. ရည်ရွယ်ချက်နှင့် Architecture

<svg viewBox="0 0 800 360" width="100%" height="auto" xmlns="http://w3.org" style="background:#0f172a; border-radius:12px; font-family:system-ui, -apple-system, sans-serif;">
  <defs>
    <!-- Glowing Packet Filter -->
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="blur" />
      <feComposite in="SourceGraphic" in2="blur" operator="over" />
    </filter>

    <!-- Routing Paths -->
    <path id="path-in" d="M 140 180 L 340 180" />
    <path id="path-out-1" d="M 440 180 C 520 180, 520 70, 620 70" />
    <path id="path-out-2" d="M 440 180 L 620 180" />
    <path id="path-out-3" d="M 440 180 C 520 180, 520 290, 620 290" />
  </defs>

  <!-- Static Connection Tracks -->
  <g stroke="#334155" stroke-width="3" fill="none" stroke-dasharray="6 6">
    <use href="#path-in" />
    <use href="#path-out-1" />
    <use href="#path-out-2" />
    <use href="#path-out-3" />
  </g>

  <!-- Animated Incoming Packets -->
  <circle r="6" fill="#38bdf8" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="0s">
      <mpath href="#path-in" />
    </animateMotion>
  </circle>
  <circle r="6" fill="#38bdf8" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="0.5s">
      <mpath href="#path-in" />
    </animateMotion>
  </circle>
  <circle r="6" fill="#38bdf8" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="1.0s">
      <mpath href="#path-in" />
    </animateMotion>
  </circle>

  <!-- Animated Upstream Packets (Round-Robin) -->
  <circle r="6" fill="#22c55e" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="0.5s">
      <mpath href="#path-out-1" />
    </animateMotion>
  </circle>
  <circle r="6" fill="#22c55e" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="1.0s">
      <mpath href="#path-out-2" />
    </animateMotion>
  </circle>
  <circle r="6" fill="#22c55e" filter="url(#glow)">
    <animateMotion dur="1.5s" repeatCount="indefinite" begin="1.5s">
      <mpath href="#path-out-3" />
    </animateMotion>
  </circle>

  <!-- Client Node -->
  <g transform="translate(40, 145)">
    <rect width="100" height="70" rx="10" fill="#1e293b" stroke="#38bdf8" stroke-width="2" />
    <text x="50" y="32" fill="#f8fafc" font-size="14" font-weight="600" text-anchor="middle">Clients</text>
    <text x="50" y="50" fill="#94a3b8" font-size="11" text-anchor="middle">HTTPS / TCP</text>
  </g>

  <!-- NGINX Load Balancer Node -->
  <g transform="translate(340, 130)">
    <rect width="100" height="100" rx="14" fill="#064e3b" stroke="#10b981" stroke-width="2.5" />
    <text x="50" y="45" fill="#ecfdf5" font-size="16" font-weight="700" text-anchor="middle">NGINX</text>
    <text x="50" y="65" fill="#6ee7b7" font-size="11" text-anchor="middle">Load Balancer</text>
    <text x="50" y="82" fill="#a7f3d0" font-size="10" text-anchor="middle">Round Robin</text>
  </g>

  <!-- Upstream Server 1 -->
  <g transform="translate(620, 40)">
    <rect width="130" height="60" rx="8" fill="#1e293b" stroke="#64748b" stroke-width="2" />
    <circle cx="20" cy="30" r="5" fill="#22c55e" />
    <text x="75" y="27" fill="#f8fafc" font-size="13" font-weight="600" text-anchor="middle">Server 01</text>
    <text x="75" y="44" fill="#94a3b8" font-size="11" text-anchor="middle">10.0.0.1:8080</text>
  </g>

  <!-- Upstream Server 2 -->
  <g transform="translate(620, 150)">
    <rect width="130" height="60" rx="8" fill="#1e293b" stroke="#64748b" stroke-width="2" />
    <circle cx="20" cy="30" r="5" fill="#22c55e" />
    <text x="75" y="27" fill="#f8fafc" font-size="13" font-weight="600" text-anchor="middle">Server 02</text>
    <text x="75" y="44" fill="#94a3b8" font-size="11" text-anchor="middle">10.0.0.2:8080</text>
  </g>

  <!-- Upstream Server 3 -->
  <g transform="translate(620, 260)">
    <rect width="130" height="60" rx="8" fill="#1e293b" stroke="#64748b" stroke-width="2" />
    <circle cx="20" cy="30" r="5" fill="#22c55e" />
    <text x="75" y="27" fill="#f8fafc" font-size="13" font-weight="600" text-anchor="middle">Server 03</text>
    <text x="75" y="44" fill="#94a3b8" font-size="11" text-anchor="middle">10.0.0.3:8080</text>
  </g>
</svg>

<!-- <img src="https://external-preview.redd.it/critical-nginx-nginx2root-bugs-let-attackers-hijack-servers-v0-bgqeap4qby98nUB_0sIVI9RttqUuZMgtsXBGUhCPL6Y.jpeg?width=640&crop=smart&auto=webp&s=a8e3105e625b4d3c690c2882d74a00e5c7e51c11" alt="Logo" width="800"> -->

Application replicas များအကြား HTTP/HTTPS request ဖြန့်ဝေရန်။

```text
Clients (HTTPS :443)
         |
   NGINX Load Balancer
         |
   +-----+-----+----------------+
   |           |                |
 APP-01      APP-02           APP-03
 :3000       :3000            :3000
```

ဤ Guide သည် Automation Script မဟုတ်ပါ။ Section တစ်ခုချင်းစီကို အစဉ်လိုက် လုပ်ဆောင်နိုင်ပြီး configuration ကို `nano` ဖြင့် ကိုယ်တိုင်ပြင်နိုင်ပါသည်။ Ubuntu/Debian distribution package ရဲ့ directory layout ကို အသုံးပြုထားပါသည်။ အခြား OS၊ official nginx.org repository သို့မဟုတ် Docker image အသုံးပြုပါက include paths ကွာခြားနိုင်ပါသည်။

**Example values ကို မိမိ၏ server information ဖြင့် အစားထိုးရန် လိုအပ်ပါသည်။** `example.internal` နှင့် `192.0.2.x` တို့သည် နမူနာတန်ဖိုးများသာ ဖြစ်ပါသည်။ ဤ guide သည် အခြား guide နှစ်ခုနှင့် သီးခြားအသုံးပြုနိုင်ပါသည်။ တစ်စက်တည်းတွင် role အားလုံးကို ပေါင်းသုံးနိုင်သော်လည်း domain, upstream name, log format name, port တို့ မတိုက်မိစေရန် လိုအပ်ပါသည်။ Nginx install တစ်ကြိမ်သာ လိုပါသည်။

Layer 7 HTTP load balancing ကို အဓိကထားသည်။ Nginx သည် replica များသို့ request ဖြန့်ပေးသော်လည်း application data synchronization သို့မဟုတ် database leader election မလုပ်ပေးပါ။ Nginx တစ်လုံးတည်းသည် single point of failure ဖြစ်နေသေးသည်။

## 2. Example Configuration Information

| Item | Example value |
|---|---|
| Nginx server IP | `192.0.2.10` |
| Domain / server_name | `lb.example.internal` |
| Site configuration name | `app-lb.conf` |
| Certificate name | `app-lb` |
| HTTPS | TCP 443 |
| HTTP redirect (optional) | TCP 80 |
| Certificate path | `/etc/ssl/local-certs/app-lb/server.crt` |
| Private key path | `/etc/ssl/local-certs/app-lb/server.key` |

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
│   └── app-pool.conf
├── sites-available/
│   └── app-lb.conf
└── sites-enabled/
    └── app-lb.conf -> /etc/nginx/sites-available/app-lb.conf

/etc/ssl/local-certs/app-lb/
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
CERT_NAME="app-lb"
CERT_DNS="lb.example.internal"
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

## 6. Backend Servers စစ်ဆေးခြင်းနှင့် Upstream Configuration

| Backend | IP:Port | Role |
|---|---|---|
| APP-01 | `192.0.2.21:3000` | Replica |
| APP-02 | `192.0.2.22:3000` | Replica |
| APP-03 | `192.0.2.23:3000` | Replica |

Replica သုံးလုံးသည် API version, data access, authentication/session behavior တူရမည်။ UAT နှင့် Production ကို upstream pool တစ်ခုတည်းတွင် မထည့်ပါနှင့်။ Stateful session သုံးလျှင် shared session storage သို့မဟုတ် application-supported sticky routing လိုနိုင်ပါသည်။

Nginx server မှ backend တစ်လုံးချင်း test လုပ်ပါ။ `/health` ကို application မှာ အမှန်တကယ်ရှိသော health path ဖြင့် ပြောင်းပါ။

```bash
curl -i --connect-timeout 3 --max-time 10 http://192.0.2.21:3000/health
curl -i --connect-timeout 3 --max-time 10 http://192.0.2.22:3000/health
curl -i --connect-timeout 3 --max-time 10 http://192.0.2.23:3000/health
```

Expected: application health response (ပုံမှန်အားဖြင့် 200)။ Backend စက်ပေါ်တွင် `sudo ss -lntp | grep ':3000'` စစ်ပါ။ Remote Nginx မှ access လိုပါက backend သည် private IP တွင် listen လုပ်ရမည်။ Firewall မှ Nginx IP များကိုသာ backend port ခွင့်ပြုပါ။

Upstream file ဆောက်ပါ။

```bash
sudo nano /etc/nginx/conf.d/app-pool.conf
```

```nginx
upstream app_pool {
    zone app_pool 64k;
    least_conn;

    server 192.0.2.21:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.23:3000 max_fails=2 fail_timeout=10s;

    keepalive 32;
}
```

| Directive | ရည်ရွယ်ချက် |
|---|---|
| `upstream app_pool` | Replica group name |
| `zone app_pool 64k` | Worker processes များအကြား upstream runtime state မျှဝေခြင်း |
| `least_conn` | Active connections အနည်းဆုံးရှိသည့် backend ကို ရွေးခြင်း (weights ပါထည့်တွက်သည်) |
| `max_fails=2` | သတ်မှတ်ကာလအတွင်း unsuccessful attempts နှစ်ကြိမ်ရပါက peer ကို ခေတ္တ unavailable သတ်မှတ်ရန် |
| `fail_timeout=10s` | Failure counting window နှင့် unavailable period |
| `keepalive 32` | Worker တစ်ခုချင်း၏ idle upstream connection cache; total connection limit မဟုတ် |

Backend hostname/IP ပြောင်းလျှင် config update/test/reload လုပ်ပါ။ Default DNS names ကို config load အချိန် resolve လုပ်တတ်သည်; dynamic DNS အတွက် Nginx version နှင့် resolver configuration စစ်ရမည်။

## 7. HTTPS Load Balancer Virtual Host

```bash
sudo nano /etc/nginx/sites-available/app-lb.conf
```

```nginx
log_format lb_access '$remote_addr $host $request_method $uri $status '
    'bytes=$body_bytes_sent rt=$request_time upstream=$upstream_addr '
    'us=$upstream_status uct=$upstream_connect_time urt=$upstream_response_time';

server {
    listen 80;
    server_name lb.example.internal;
    access_log /var/log/nginx/app-lb-access.log lb_access;
    return 301 https://lb.example.internal$request_uri;
}

server {
    listen 443 ssl;
    server_name lb.example.internal;

    ssl_certificate     /etc/ssl/local-certs/app-lb/server.crt;
    ssl_certificate_key /etc/ssl/local-certs/app-lb/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:LB_TLS:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    server_tokens off;
    access_log /var/log/nginx/app-lb-access.log lb_access;
    error_log  /var/log/nginx/app-lb-error.log warn;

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

    proxy_next_upstream error timeout http_502 http_503 http_504;
    proxy_next_upstream_tries 2;
    proxy_next_upstream_timeout 10s;

    location = /_nginx_health {
        access_log off;
        default_type text/plain;
        return 200 "nginx ok\n";
    }

    location / {
        proxy_pass http://app_pool;
    }
}
```

| Directive | ရည်ရွယ်ချက် |
|---|---|
| `proxy_pass http://app_pool` | Request path/query ကို upstream replica group သို့ ပို့ခြင်း |
| `proxy_http_version 1.1` + `Connection ""` | HTTP upstream keepalive အသုံးပြုနိုင်ရန် |
| `X-Forwarded-*` | Client context ကို backend သို့ ပို့ရန် |
| `client_max_body_size 10m` | Application upload/API body အရွယ်အစား baseline |
| `proxy_connect_timeout 5s` | Backend connection establishment timeout |
| `proxy_read_timeout 60s` | Upstream read operations ကြား timeout; entire request deadline မဟုတ် |
| `proxy_next_upstream ...` | သတ်မှတ်ထားသော network/response failures တွင် အခြား peer ကို စမ်းရန် |
| `proxy_next_upstream_tries 2` | Initial attempt အပါအဝင် အများဆုံး upstream attempts နှစ်ကြိမ် |
| `proxy_next_upstream_timeout 10s` | Next-upstream retry window; end-to-end deadline မဟုတ် |

HTTP/TLS termination သည် Nginx ပေါ်မှာ ဖြစ်ပြီး sample upstream သည် trusted private network HTTP ဖြစ်သည်။ Sensitive traffic သို့မဟုတ် untrusted network တွင် upstream TLS certificate verification လုပ်ပါ (Reverse Proxy Guide ရဲ့ HTTPS backend example ကြည့်ပါ)။

`X-Forwarded-For` ကို `$remote_addr` ဖြင့် overwrite လုပ်ထားသည်မှာ direct edge တွင် client-supplied spoofed header ကို backend က မယုံစေရန် ဖြစ်သည်။ အရှေ့မှာ trusted proxy/Cloudflare ရှိလျှင် Real IP module တွင် trusted source CIDR များကို သီးသန့် သတ်မှတ်ပြီးမှ client IP chain ကို ပြင်ပါ။

Payment/POST/PATCH request များကို မလိုအပ်ဘဲ retry မလုပ်ပါနှင့်။ `non_idempotent` flag ကို မထည့်ထားပါ။ Nginx သည် request ကို upstream သို့ ပို့ပြီးသား non-idempotent methods အတွက် အများအားဖြင့် retry မလုပ်သော်လည်း exactly-once processing ကို အာမမခံနိုင်ပါ။ Critical transaction များအတွက် idempotency key နှင့် application-level safeguards သုံးပါ; လိုအပ်လျှင် ထို location တွင် `proxy_next_upstream off;` သတ်မှတ်ပါ။

HTTP redirect block ကို API client က follow လုပ်မည်ဟု မယူဆပါနှင့်။ Client ကို HTTPS URL တိုက်ရိုက်သုံးစေပါ။ WebSocket/SSE အတွက် သီးခြား location/timeout များ လိုအပ်နိုင်သည်။

## 8. Configuration Enable, Test နှင့် Reload

Domain / backend / certificate paths ကို config ထဲမှာ အကုန်ပြောင်းထားကြောင်း အရင်စစ်ပါ။ ရှိပြီးသား config နှင့် အမည်တူလျှင် overwrite မလုပ်ဘဲ backup ယူပါ။

```bash
sudo ln -s /etc/nginx/sites-available/app-lb.conf /etc/nginx/sites-enabled/app-lb.conf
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

Internal DNS server တွင် `lb.example.internal` ကို Nginx server IP `192.0.2.10` ဖြင့် A record ထည့်ပါ (နမူနာကို actual values ဖြင့် ပြောင်းပါ)။ DNS အဆင်ပြေမပြေ စစ်ရန် —

```bash
getent ahostsv4 lb.example.internal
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
sudo openssl x509 -in /etc/ssl/local-certs/app-lb/server.crt -noout -fingerprint -sha256
```

Client တွင် application-specific trust/CA file (`curl --cacert`) သို့မဟုတ် OS/browser trust policy အတိုင်း ယုံကြည်မှု သတ်မှတ်ပါ။ Browser/OS အချို့တွင် direct self-signed leaf ကို system-wide CA အဖြစ် လက်မခံနိုင်ပါ။ ထိုအခါ Internal Root CA က sign လုပ်ပေးသော server certificate သုံးပါ။ `curl -k` ကို production solution အဖြစ် မသုံးပါနှင့်။

## 10. End-to-end HTTPS Test

Nginx host ပေါ်မှာ local test — example domain နဲ့ SNI ကို မှန်စေရန် `--resolve` သုံးပါ။ Certificate directory mode 700 ဖြစ်သောကြောင့် local test ကို `sudo` ဖြင့် Run ထားပါသည်။

```bash
sudo curl -i --resolve lb.example.internal:443:127.0.0.1 \
    --cacert /etc/ssl/local-certs/app-lb/server.crt \
    https://lb.example.internal/_nginx_health
```

Expected: `HTTP/1.1 200 OK` နှင့် `nginx ok`။ **ဤ endpoint သည် Nginx process/HTTPS အခြေအနေကိုသာ စစ်ခြင်း ဖြစ်သည်။** Backend သို့မဟုတ် website assets အားလုံး healthy ဖြစ်ကြောင်း မပြပါ။

HTTP redirect enable ထားလျှင် —

```bash
curl -I --resolve lb.example.internal:80:127.0.0.1 http://lb.example.internal/
```

Expected: `301 Moved Permanently` နှင့် `Location: https://lb.example.internal/`။

Client machine မှ certificate public file ကို `./server.crt` အဖြစ် copy လုပ်ထားပြီး —

```bash
curl -i --resolve lb.example.internal:443:192.0.2.10 \
    --cacert ./server.crt https://lb.example.internal/
```

DNS record အလုပ်လုပ်ပြီးလျှင် `--resolve` မလိုပါ။ Certificate expiry စစ်ရန် —

```bash
sudo openssl x509 -in /etc/ssl/local-certs/app-lb/server.crt -noout -dates
sudo openssl x509 -in /etc/ssl/local-certs/app-lb/server.crt -checkend 2592000 -noout
```

`2592000` သည် 30 ရက် ဖြစ်သည်။ Expiry နီးပါက certificate renewal/rotation ပြင်ဆင်ပါ။ Self-signed leaf အသစ်ဆိုလျှင် client trust ကိုလည်း update လုပ်ရန် လိုနိုင်ပါသည်။

## 11. Load Balancing နှင့် Failover Test

### 11.1 Distribution test

Backend များတွင် node name/hostname ပြသသော test response ရှိလျှင် output ဖြင့်ကြည့်နိုင်ပါသည်။ မရှိလျှင် access log ထဲက `upstream=` ကို ကြည့်ပါ။

```bash
for i in $(seq 1 12); do
    sudo curl -sS --resolve lb.example.internal:443:127.0.0.1         --cacert /etc/ssl/local-certs/app-lb/server.crt         https://lb.example.internal/health
    echo
done
sudo tail -n 20 /var/log/nginx/app-lb-access.log
```

Expected: healthy replicas များထံ request ရောက်ကြောင်း log တွင် တွေ့ရပါမည်။ `least_conn` သည် 1→2→3 အတိအကျအစဉ်လိုက် ပြန်လာမည်ဟု အာမမခံပါ။

### 11.2 Passive failover test

UAT သို့မဟုတ် maintenance window မှာသာ ပြုလုပ်ပါ။ Backend သုံးလုံးထဲမှ APP-01 တစ်လုံးကို actual service manager ဖြင့် ခေတ္တ stop လုပ်ပါ (ဥပမာ systemd service အမည်ကို သိရှိထားမှ သို့မဟုတ် သက်ဆိုင်ရာ Docker container ကို သိရှိထားမှ)။ Production server ကို စမ်းသပ်ရန်အတွက် အလွယ်တကူ မရပ်ပါနှင့်။

1. APP-01 direct health check က fail ဖြစ်ပြီး APP-02/03 က 200 ဖြစ်ကြောင်း စစ်ပါ။
2. အထက်ပါ HTTPS test ကို ထပ်လုပ်ပါ။
3. Access log မှ `upstream` နှင့် `us` တန်ဖိုးများ စစ်ပါ။ Failure ပထမပိုင်းတွင် retry သို့မဟုတ် failed response တချို့ ဖြစ်နိုင်သည်။
4. APP-01 ကို ပြန် start လုပ်ပါ။ Direct health check ပြန်အောင်မြင်ရမည်။
5. `fail_timeout` ကာလပြီးနောက် live requests အောက်တွင် recovered node ထံ traffic ပြန်ဝင်လာကြောင်း စစ်ပါ။

Open Source Nginx တွင် ဤ config သည် **passive health checks** ဖြစ်သည်။ Background မှ `/health` ကို ပုံမှန်စစ်နေခြင်း မဟုတ်ပါ။ Native periodic active HTTP health check directive `health_check` ကို NGINX Plus လိုအပ်သည်။ External monitoring (ဥပမာ Zabbix/Prometheus) ဖြင့် health alerting ထပ်ထည့်နိုင်ပါသည်။ `max_fails`/`fail_timeout` သည် upstream တစ်လုံးတည်းရှိလျှင် သက်ရောက်မှုမရှိနိုင်ပါ။

## 12. Load Balancing Methods — လိုအပ်သည့် တစ်မျိုးကိုသာ ရွေးပါ

`/etc/nginx/conf.d/app-pool.conf` ထဲက `upstream` block ကို လိုအပ်သလို ပြောင်းပါ။ Methods များကို အတူတူ မထည့်ပါနှင့်။

### Round Robin (default)

```nginx
upstream app_pool {
    zone app_pool 64k;
    server 192.0.2.21:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.23:3000 max_fails=2 fail_timeout=10s;
    keepalive 32;
}
```

### Weighted Round Robin (capacity မတူလျှင်)

```nginx
upstream app_pool {
    zone app_pool 64k;
    server 192.0.2.21:3000 weight=2 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:3000 weight=1 max_fails=2 fail_timeout=10s;
    server 192.0.2.23:3000 weight=1 max_fails=2 fail_timeout=10s;
    keepalive 32;
}
```

### Active / Backup (traffic ကို primary များသို့ ဦးစားပေးရန်)

```nginx
upstream app_pool {
    zone app_pool 64k;
    server 192.0.2.21:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.23:3000 backup;
    keepalive 32;
}
```

### IP hash

```nginx
upstream app_pool {
    zone app_pool 64k;
    ip_hash;
    server 192.0.2.21:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:3000 max_fails=2 fail_timeout=10s;
    server 192.0.2.23:3000 max_fails=2 fail_timeout=10s;
    keepalive 32;
}
```

IP hash သည် client IP အပေါ်မူတည်၍ peer ကို ရွေးသည်။ NAT/proxy နောက်တွင် client အများစု IP တူနိုင်ပြီး load မညီနိုင်ပါ။ Session persistence ကို အပြည့်အဝ မအာမခံပါ။ `backup` ကို `ip_hash` နှင့် မပေါင်းပါနှင့်။

## 13. Optional — Layer 4 TCP Load Balancing

TCP connection ကို ဖြန့်ဝေခြင်းသည် HTTP request ကို ဖြန့်ဝေခြင်းနှင့် မတူပါ။ ဤ section သည် **ထပ်တိုး ရွေးချယ်နိုင်သော TCP example** ဖြစ်ပြီး Layer 7 main config အတွက် မလိုအပ်ပါ။ TCP protocol တူသော replicas နှစ်လုံးကို ဥပမာယူထားသည်။ PostgreSQL primary/replica write traffic အတွက် generic TCP round robin မသုံးပါနှင့်။ Patroni-aware routing/HAProxy စသည့် role-aware solution လိုပါသည်။

Ubuntu/Debian package တွင် stream module ရှိမရှိစစ်ပါ။ Dynamic module မရှိလျှင် distro package ဖြင့် ထည့်ပါ။

```bash
nginx -V 2>&1 | grep -- --with-stream
ls -l /etc/nginx/modules-enabled/
apt-cache policy libnginx-mod-stream
# Module လိုအပ်မှ
sudo apt install libnginx-mod-stream -y
sudo nginx -t
```

`stream` block သည် `http` block အပြင်၊ main context တွင် ရှိရမည်။ `/etc/nginx/conf.d/` သည် http context ဖြစ်သောကြောင့် stream config ကို ထိုထဲတွင် မထားပါနှင့်။ `/etc/nginx/nginx.conf` ကို backup ယူထားပြီး `stream` block ရှိပြီးသားဆို duplicate မလုပ်ပါနှင့်။

```bash
sudo install -d -m 755 /etc/nginx/stream.d
sudo nano /etc/nginx/nginx.conf
```

```nginx
stream {
    include /etc/nginx/stream.d/*.conf;
}
```

Main context (ဥပမာ http block အပိတ် brace ပြီးနောက်) တွင် ထည့်ပါ။

```bash
sudo nano /etc/nginx/stream.d/tcp-app.conf
```

```nginx
upstream tcp_app_pool {
    zone tcp_app_pool 64k;
    least_conn;
    server 192.0.2.21:9000 max_fails=2 fail_timeout=10s;
    server 192.0.2.22:9000 max_fails=2 fail_timeout=10s;
}

server {
    listen 9000;
    proxy_pass tcp_app_pool;
    proxy_connect_timeout 5s;
    proxy_timeout 60s;
    proxy_next_upstream on;
    proxy_next_upstream_tries 2;
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo ss -lntp | grep ':9000'
# Client side (netcat installed ဖြစ်မှ)
nc -vz 192.0.2.10 9000
```

TCP port ကို လိုအပ်သော source များအတွက်သာ firewall allow လုပ်ပါ။ `nc` သည် TCP connection တည်ဆောက်နိုင်မှုကိုသာ စစ်သည်။ Application protocol test ထပ်လုပ်ပါ။ Existing connection ကို backend တစ်လုံးမှ အခြား backend သို့ seamless migration မလုပ်ပေးနိုင်ပါ။ Main example သည် TCP passthrough ဖြစ်ပြီး Nginx က TLS terminate မလုပ်ပါ။ TLS လိုပါက backend service က TLS ကို စီမံရမည်။

## 14. Production Checklist နှင့် Nginx HA

- Replica များတွင် same release, shared state, correct health endpoint ရှိရမည်။
- Backend port များကို LB nodes မှသာ ခွင့်ပြုပါ။ Sensitive data အတွက် upstream TLS ကို verify လုပ်ပါ။
- Worker processes/worker connections, OS file descriptor limits, upstream connection capacity တို့ကို load test ဖြင့် tune လုပ်ပါ။ `keepalive 32` သည် worker တစ်ခုချင်း၏ idle cache ဖြစ်သည်။
- `worker_processes auto;` က Ubuntu default တွင် ရှိတတ်သည်။ `sudo nginx -T` နှင့် `systemctl show nginx -p LimitNOFILE` စစ်ပါ။
- Load balancer တစ်လုံးပျက်လျှင် service တစ်ခုလုံး မပျက်စေရန် Nginx nodes နှစ်လုံး + Keepalived VIP (network supports VRRP) သို့မဟုတ် managed redundant LB အသုံးပြုပါ။
- VIP ကို client domain တွင် resolve လုပ်ပြီး nodes နှစ်လုံး၌ TLS/config တူညီစွာ စီမံပါ။ Keepalived health check မှ Nginx listen/HTTPS health ကို စစ်ပါ; backend readiness ကို သီးခြားစောင့်ကြည့်ပါ။
- Change window, backup, monitoring နှင့် rollback plan ရှိရမည်။

Keepalived configuration ကို ဤ Nginx guide ထဲတွင် မထည့်ထားပါ။ Actual topology, VIP, VRRP interface နှင့် failover policy အပေါ်မူတည်၍ သီးခြားတည်ဆောက်ရန် ဖြစ်သည်။

## 15. Logs နှင့် Troubleshooting

```bash
sudo tail -F /var/log/nginx/app-lb-access.log
# အခြား terminal မှာ
sudo tail -F /var/log/nginx/app-lb-error.log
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
| 502 Bad Gateway | Backend IP/port, listen address, protocol, upstream TLS နှင့် error log စစ်ပါ။ |
| 504 Gateway Timeout | Backend latency, network loss, `proxy_read_timeout` စစ်ပါ။ |
| `no live upstreams` | Backends အားလုံး unavailable ဖြစ်မဖြစ်၊ fail settings စစ်ပါ။ |
| Load မညီ | `least_conn`, weights, workload duration, persistent session နှင့် actual upstream log စစ်ပါ။ |

Access log တွင် `upstream=192.0.2.21:3000` နှင့် `us=200` ကဲ့သို့ ပြရမည်။ Retry ဖြစ်လျှင် upstream addresses/status များစွာ ပါနိုင်သည်။ `/_nginx_health` 200 ဖြစ်သော်လည်း upstream အားလုံးပျက်နေနိုင်ကြောင်း သတိပြုပါ။

## 16. Routine Operations နှင့် Rollback

```bash
sudo nginx -t
sudo nginx -t && sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
sudo journalctl -u nginx -n 50 --no-pager
```

Configuration ပြောင်းတိုင်း `nginx -t` အောင်မြင်မှ reload လုပ်ပါ။ အရင် backup ကို ပြန်သုံးမည်ဆို `/var/backups/nginx-config/nginx-.../` ထဲမှ **ပြောင်းထားသည့် file များကိုသာ** မူရင်းနေရာသို့ copy ပြန်လုပ်ပြီး test/reload လုပ်ပါ။

Site အသစ်ကြောင့် ပြဿနာဖြစ်ပါက enable link ကိုသာ ဖယ်ပါ (config file နှင့် certificate မပျက်ပါ) —

```bash
sudo unlink /etc/nginx/sites-enabled/app-lb.conf
sudo nginx -t && sudo systemctl reload nginx
```

Existing site များတွင် shared config/reference များကို မဖျက်ပါနှင့်။ Load balancer upstream ကို သီးခြား file ထည့်ထားလျှင် လိုအပ်မှ backup ယူပြီး include directory ပြင်ပသို့ ရွှေ့ပါ။ Nginx ကို uninstall/reinstall လုပ်ရင် `/etc/ssl/local-certs/` နှင့် website deployment files ကို သီးခြားထိန်းသိမ်းပါ။

## 17. References

- [Ubuntu Server — Install Nginx](https://ubuntu.com/server/docs/how-to/web-services/install-nginx/)
- [NGINX Beginner’s Guide](https://nginx.org/en/docs/beginners_guide.html)
- [NGINX — Configuring HTTPS Servers](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [NGINX HTTP Core Module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [NGINX HTTP SSL Module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
- [HTTP Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [HTTP Upstream Module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Stream Proxy Module](https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html)
- [Stream Upstream Module](https://nginx.org/en/docs/stream/ngx_stream_upstream_module.html)

> Main configuration templates သည် NGINX Open Source အတွက် ဖြစ်သည်။ Version-specific feature မသုံးမီ `nginx -V` စစ်ပါ။ မိမိ server တွင် port, certificate, firewall, application behavior တို့ကို သီးခြား verify လုပ်ရပါမည်။
