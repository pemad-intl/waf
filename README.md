# coraza-waf-final

Final project: **Caddy + Coraza WAF + Filebeat + Elasticsearch + Kibana**  
(Siap di-push ke GitHub; **tidak** termasuk Nginx Proxy Manager — final version sesuai permintaan)

## Struktur
waf-final/
├── docker-compose.yml
├── .gitignore
├── README.md
├── caddy/
│ ├── Caddyfile
│ └── coraza.conf
└── filebeat/
└── filebeat.yml

## Persiapan sebelum deploy
1. Ganti `your.domain.tld` di `caddy/Caddyfile` dengan domain kamu.  
2. Ganti upstream `192.168.45.10:8080` di `Caddyfile` dengan IP:PORT aplikasi target (container server).  
3. Jika ingin gunakan OWASP CRS, letakkan file-rule CRS di `./coraza/rules/` (file `.conf`).  
4. Pastikan port `80` dan `443` diizinkan / diarahkan dari Mikrotik ke VM ini (DNAT/forward).

## Jalankan
```bash
git clone <this-repo-url>
cd waf-final
docker compose up -d

Akses
1. Kibana GUI: http://<vm-ip>:5601
2. Elasticsearch: http://<vm-ip>:9200
3. Aplikasi (melalui WAF): https://your.domain.tld (atau http sesuai TLS)

Mode awal (recommended)
1. Jalankan Coraza pada mode deteksi dulu (SecRuleEngine On, mode detection / set blocking ke false) untuk 1–2 minggu.
2. Pantau audit di Kibana, tune false-positive (gunakan SecRuleRemoveById atau disable rule tertentu).
3. Setelah confident → aktifkan blocking.

Logs
1. Coraza audit logs disimpan di folder host ./coraza/audit/ (dipetakan ke container /var/log/coraza/).
2. Filebeat membaca file di sana dan mengirim ke Elasticsearch.

Tips
1. Backup folder coraza/rules/ (rules CRS + tuning).
2. Update image Coraza & OWASP CRS secara berkala.
3. Pastikan X-Forwarded-For diteruskan agar IP klien tercatat.