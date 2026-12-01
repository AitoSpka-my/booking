# booking.aito.com.my – cara siapkan (sekali sahaja)

Page ini "membalut" link Apps Script supaya customer nampak **booking.aito.com.my** di browser.
Hosting: GitHub Pages (percuma) – akaun GitHub yang sama dengan app technician (aitofireworktexas-bot).

## A. GitHub (±5 minit)
1. Login github.com (akaun aitofireworktexas-bot) > **New repository** > nama: `spka-booking` > Public > Create.
2. **Add file > Upload files** > upload `index.html` dan `CNAME` dari folder ini > Commit.
3. **Settings > Pages** > Source: *Deploy from a branch* > Branch: `main` / root > Save.
4. Masih di Settings > Pages: **Custom domain** = `booking.aito.com.my` > Save.
   (Lepas DNS siap, tick **Enforce HTTPS**.)

## B. DNS (orang yang pegang domain aito.com.my)
Tambah SATU rekod:

| Type  | Name / Host | Value / Target                        | TTL  |
|-------|-------------|---------------------------------------|------|
| CNAME | booking     | aitofireworktexas-bot.github.io       | 3600 |

Rekod lain (emel @aito.com.my, website) TIDAK disentuh.
Biasanya aktif dalam 15 minit – beberapa jam.

## Siapa pegang DNS aito.com.my?
- Semak di https://whois.mynic.my → taip `aito.com.my` → lihat **Registrar** dan **Name servers**.
  - Name server `*.cloudflare.com` → login Cloudflare.
  - `*.exabytes.my`, `*.shinjiru.com`, `*.ipserverone...`, dll → login panel syarikat tersebut.
  - `*.outlook.com` / Microsoft 365 → admin Microsoft 365 (Settings > Domains > aito.com.my > DNS records).
- Atau tanya orang yang setup emel @aito.com.my – biasanya dia juga pegang DNS.

## Mesej sedia untuk dihantar kepada IT / vendor
> Hi, tolong tambah satu rekod DNS untuk domain aito.com.my:
> Type: CNAME, Host: booking, Value: aitofireworktexas-bot.github.io, TTL: 3600.
> Ini untuk page booking SPKA (GitHub Pages). Rekod lain tak perlu diubah. Terima kasih.

## Selepas aktif
- Link untuk customer: **https://booking.aito.com.my**
- Link siap-isi: `https://booking.aito.com.my/?type=Installation&area=Johor`
- Kalau Apps Script di-deploy dengan URL baru, tukar baris `var APP = '...'` dalam index.html sahaja.
