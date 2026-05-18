# Requisitos Técnicos do Site

> Fontes: https://support.google.com/merchants/answer/4752265 (landing page) | https://support.google.com/merchants/answer/14295874 (CWV) | https://support.google.com/merchants/answer/12056511 (functional store)

## Tabela de requisitos

| Requisito | Regra | Como verificar | Como corrigir |
|---|---|---|---|
| **HTTPS** | SSL válido em **todas as páginas** (não só checkout) | Browser mostra cadeado em todas; SSL Labs A ou superior | Instalar certificado válido (Let's Encrypt, AWS, Cloudflare); forçar redirect 301 HTTP→HTTPS |
| **Domínio próprio** | Não pode ser subdomínio gratuito (`.myshopify.com`, `.wixsite.com`, `.webnode.com`) | URL é `seudominio.com` próprio | Comprar domínio e apontar |
| **Core Web Vitals** | LCP < 2.5s ("good"); < 4s = "poor" (reprovação tácita); INP < 200ms; CLS < 0.1 | PageSpeed Insights; Search Console > Core Web Vitals | Otimizar imagens (WebP/AVIF), CDN, lazy loading, defer JS, preload hero |
| **Checkout funcional** | End-to-end sem erros, com guest checkout permitido | Fazer compra de teste em produção | Testar regularmente, fix bugs, manter gateway estável |
| **Mobile responsive** | Layout funciona em devices reais; sem Flash/Silverlight | Mobile-Friendly Test do Google; teste em Android/iOS reais | Tema responsivo, CSS media queries, touch targets ≥48px |
| **Sem 404/links mortos** | Nenhum link no header/footer/produto pode dar 404 | Screaming Frog, ahrefs, Sitechecker, ou `curl -I` em massa | Corrigir ou remover |
| **URLs limpas** | Não pode ter session IDs aleatórios; URL canônica estável | Inspecionar URL em produto | Usar slugs SEO; redirect 301; `<link rel="canonical">` |
| **robots.txt** | Não bloquear Googlebot nas páginas de produto | `seudominio.com/robots.txt` | Permitir `User-agent: Googlebot` em produtos |
| **Sitemap.xml** | Submetido no Search Console | `seudominio.com/sitemap.xml` | Gerar e submeter |
| **Estabilidade** | Site precisa estar disponível durante crawls | UptimeRobot, StatusCake | Hospedagem confiável; CDN; auto-scaling |

## HTTPS — detalhes

- **Cobertura:** TODAS as páginas do site, não só checkout/login.
- **Mixed content** (CSS/JS/imagem em HTTP dentro de página HTTPS) bloqueia trust.
- **Renovação automática:** Let's Encrypt expira em 90 dias. Configure cron de renovação (Certbot) ou use Cloudflare Universal SSL.
- **HSTS:** recomendável (`Strict-Transport-Security: max-age=31536000; includeSubDomains`).
- **Validação:** https://www.ssllabs.com/ssltest/ — alvo é grade A.

## Core Web Vitals — alvos

| Métrica | Good | Needs Improvement | Poor |
|---|---|---|---|
| LCP | ≤ 2.5s | 2.5–4.0s | > 4.0s |
| INP | ≤ 200ms | 200–500ms | > 500ms |
| CLS | ≤ 0.1 | 0.1–0.25 | > 0.25 |

### Otimizações com maior ROI
1. **Imagens:** servir em WebP/AVIF; `<img loading="lazy">` em fold-2; preload do hero
2. **JS:** `defer`/`async` em scripts não críticos; remover JS não usado
3. **CSS:** critical CSS inline, restante async
4. **CDN:** Cloudflare/Fastly/Bunny
5. **Cache HTTP:** `Cache-Control: public, max-age=31536000, immutable` em assets fingerprintados
6. **Server response:** TTFB < 600ms (otimizar DB, cache, hosting)
7. **Layout shifts:** sempre setar `width`/`height` em `<img>` e iframes; reservar espaço para banners dinâmicos

## URL & estrutura

- **URL canônica:** `<link rel="canonical" href="https://seudominio.com/produto/x">` em cada produto. Sem isso, variantes geram conteúdo duplicado.
- **Sem parâmetros voláteis** na URL principal (`?utm_*`, `?session=...`). Use `<link rel="canonical">` para apontar a versão limpa.
- **Slugs:** `/produto/tenis-corrida-xyz` é melhor que `/produto?id=12345`.
- **Redirects:** sempre 301 (permanente), nunca 302 para mudanças permanentes.

## robots.txt — exemplo seguro para e-commerce

```
User-agent: *
Allow: /

# Bloqueia áreas privadas/duplicadas, permite produto/categoria
Disallow: /carrinho
Disallow: /checkout
Disallow: /minha-conta
Disallow: /busca?
Disallow: /*?orderby=
Disallow: /*?filter=

# Sitemap
Sitemap: https://seudominio.com/sitemap.xml

# Googlebot — explícito (defesa)
User-agent: Googlebot
Allow: /
Disallow: /carrinho
Disallow: /checkout
Disallow: /minha-conta
```

## Checagem rápida via curl/CLI

```bash
# HTTPS + headers
curl -I https://seudominio.com/

# Redireciona HTTP para HTTPS?
curl -I http://seudominio.com/

# Robots
curl https://seudominio.com/robots.txt

# Sitemap
curl https://seudominio.com/sitemap.xml | head -50

# Status code de uma lista de URLs (cole as URLs em urls.txt)
while read url; do
  echo "$(curl -o /dev/null -s -w '%{http_code}' $url) $url"
done < urls.txt
```

## Mobile — checagem prática

- Largura mínima de tap target: 48×48px
- Sem horizontal scroll na home/produto/checkout
- Modal/popup precisa ter X visível e tap-acessível
- Sem zoom forçado bloqueado (`user-scalable=no` é problemático)
- Performance mobile (LTE/3G) ≠ desktop — testar em network throttling 4G ou Slow 4G

## Anti-padrões que bloqueiam aprovação

- Site com Flash, Silverlight, Java applets
- Pop-ups intersticiais agressivos no primeiro acesso (especialmente mobile)
- "Spin to win" gigante cobrindo tela inteira
- Conteúdo gerado por JS sem fallback server-side (Googlebot pode não executar)
- Lazy load mal feito que esconde conteúdo do crawler
- Login obrigatório para ver produto
- Geo-fencing pesado que bloqueia Googlebot (que vem dos EUA tipicamente)

## Estrutura mínima de URLs canônicas

```
https://seudominio.com/                                  ← home
https://seudominio.com/categoria/{slug}                  ← categoria
https://seudominio.com/produto/{slug}                    ← produto
https://seudominio.com/sobre                             ← sobre
https://seudominio.com/contato                           ← contato
https://seudominio.com/politica-de-privacidade           ← privacidade
https://seudominio.com/politica-de-devolucao             ← devolução
https://seudominio.com/politica-de-envio                 ← envio
https://seudominio.com/termos-de-uso                     ← termos
https://seudominio.com/faq                               ← FAQ
```

Use slugs em português (BR) quando o público for BR. Não misture idiomas no path.
