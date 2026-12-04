# edu-portifolio

Site estático de portfólio publicado em https://eduardo.portifolio.makerexperts.com/

## Estrutura

- `index.html` — página única do portfólio
- `cv/` — currículos em PDF (PT e EN)
- `deploy/apache-http.conf` — vhost Apache (HTTP → HTTPS); o vhost SSL é gerado pelo certbot

## Deploy

Servidor: host SSH `gpp`, pasta `/var/www/eduardo_portfolio` (dono `www-data`).

```bash
scp -r index.html cv gpp:/var/www/eduardo_portfolio/
ssh gpp 'chown -R www-data:www-data /var/www/eduardo_portfolio'
```
