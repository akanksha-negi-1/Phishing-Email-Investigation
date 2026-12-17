# Indicators of Compromise (IOCs)

This file contains indicators identified in the 3 phishing email investigations.

---

## Sample 1 – Mashreq Bank

### Email Addresses

| Indicator | Description |
|---|---|
| `postmaster@mg.demo-salon.ru` | From address |
| `postmaster=mg.demo-salon.ru@mail.red-collar.ru` | Sender address |

### Domains

| Indicator | Description |
|---|---|
| `mg.demo-salon.ru` | Domain used in the From address |
| `mail.red-collar.ru` | Domain used in the Sender address |

### URLs

| Indicator | Description |
|---|---|
| `https://tiktok.com/link/v2?aid=1180&lang=en&scene=bio_url&target=https://bit.ly/3s9UpOq` | KYC update CTA URL |
| `https://bit.ly/3s9UpOq` | Embedded Bitly URL |

---

## Sample 2 – Facebook

### Email Addresses

| Indicator | Description |
|---|---|
| `solutionteam-recognizd23@hotmail.com` | Reply-To address used by the email's action buttons and unsubscribe link |

### Domains

| Indicator | Description |
|---|---|
| `inventorecfety.co.uk` | Sending host domain and Return-Path domain |
| `thebandalisty.com` | Domain hosting the external tracking image |

### URLs

| Indicator | Description |
|---|---|
| `http://thebandalisty.com/track/o36845Apifd18708448SHLH1821750Sga33636mLOQ176` | Tracking image URL |

---

## Sample 3 – Halley Investment

### Email Addresses

| Indicator | Description |
|---|---|
| `halley-investment@daywork123.co.uk` | From address |

### Domains

| Indicator | Description |
|---|---|
| `daywork123.co.uk` | Domain used in the From address |
| `ankofort.com` | Domain hosting the invoice URL |

### URLs

| Indicator | Description |
|---|---|
| `https://ankofort.com/start.php?invoice_number=phnsMjRM3JeF` | URL used by the Download Invoice button |

---
