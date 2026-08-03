# ModSecurity CRS Reverse Proxy

OWASP Core Rule Set (CRS) 기반 Reverse Proxy WAF

## Features

- OWASP ModSecurity CRS
- Reverse Proxy Mode
- HTTPS Termination
- Custom Block Page
- Docker Compose Deployment
- False Positive Tuning Support

## Architecture

```text
Internet
    ↓
ModSecurity CRS
    ↓
Nginx Proxy Manager
    ↓
Backend Applications
```

## Deployment

Start

```bash
docker compose up -d
```

Stop

```bash
docker compose down
```

Logs

```bash
docker compose logs -f
```

## Ports

| Service | Port |
|----------|----------|
| HTTP | 8081 |
| HTTPS | 4443 |

## TLS Certificates

Mounted from:

```text
/volume1/docker/modsec-certs
```

## Files

```text
modsec/
├── docker-compose.yml
├── proxy_backend.conf
├── default.conf.template
├── exclusions.conf
└── custom-error/
    └── waf-blocked.html
```

## Custom Block Page

Custom block page:

```text
custom-error/waf-blocked.html
```

## False Positive Tuning

Custom CRS exclusions:

```text
exclusions.conf
```

Example:

```apache
SecRuleUpdateTargetById 941390 "!ARGS:q"
```

URI-specific example:

```apache
SecRule REQUEST_URI "@beginsWith /api/search" \
"id:100001,\
phase:1,\
pass,\
nolog,\
ctl:ruleRemoveTargetById=941390;ARGS:q"
```

## Auto Start

Docker restart policy:

```yaml
restart: unless-stopped
```

## Notes

- Backend proxy configuration is maintained in `proxy_backend.conf`
- TLS certificates are externally mounted
- CRS tuning is maintained in `exclusions.conf`
