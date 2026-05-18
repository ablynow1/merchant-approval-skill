# Ferramentas de Diagnóstico

## Oficiais Google

| Ferramenta | URL | Para que serve | Como interpretar |
|---|---|---|---|
| **Rich Results Test** | https://search.google.com/test/rich-results | Valida Schema.org Product, MerchantReturnPolicy, Organization | Erros bloqueiam o rich snippet; warnings só limitam |
| **Schema Markup Validator** | https://validator.schema.org | Valida JSON-LD geral (mais permissivo que Rich Results) | Use para depurar antes de testar no Rich Results |
| **PageSpeed Insights** | https://pagespeed.web.dev | Core Web Vitals (LCP, INP, CLS) + sugestões | "Good" em todas as métricas é o alvo |
| **Mobile-Friendly Test** | https://search.google.com/test/mobile-friendly | Verifica responsividade básica | "Page is mobile friendly" é o alvo |
| **Search Console** | https://search.google.com/search-console | Indexação, sitemap, CWV em produção, erros de rastreamento | Verificar "Coverage" e "Core Web Vitals" |
| **Merchant Center Diagnostics** | https://merchants.google.com → Products → Needs attention | Issues account-level + item-level | Account issues bloqueiam tudo |
| **Safe Browsing Status** | https://transparencyreport.google.com/safe-browsing/search | Malware/phishing flagrados pelo Google | Qualquer flag é crítico |
| **Google Trends Shopping** | https://trends.google.com/trends/?geo=BR | Validar demanda da categoria | Útil em estratégia, não em aprovação |

## Validadores externos

| Ferramenta | URL | Uso |
|---|---|---|
| **SSL Labs** | https://www.ssllabs.com/ssltest/ | Validar certificado SSL — alvo grade A |
| **WhatsMyDNS** | https://www.whatsmydns.net/ | Verificar propagação de DNS globalmente |
| **URLVoid** | https://www.urlvoid.com/ | Reputação multi-blacklist |
| **ScamAdviser** | https://www.scamadviser.com/ | Score de confiabilidade (algoritmo proprietário) |
| **Wayback Machine** | https://web.archive.org/ | Histórico do domínio |
| **WHOIS Lookup** | https://who.is/ | Dados de registro do domínio |
| **TinEye / Google Images Reverse** | https://tineye.com/ | Detectar imagens copiadas/AliExpress |
| **MX Toolbox** | https://mxtoolbox.com/ | Verificar e-mail de domínio (MX, SPF, DMARC) |

## Crawling / Auditoria de site

| Ferramenta | Tipo | Uso |
|---|---|---|
| **Screaming Frog SEO Spider** | Desktop, gratuito até 500 URLs | Encontrar 404, redirects, schemas, meta tags |
| **Sitebulb** | Desktop, pago | Auditoria completa visual |
| **Ahrefs Webmaster Tools** | SaaS, gratuito | Backlinks + auditoria técnica |
| **GTmetrix** | SaaS, freemium | Performance + waterfalls |

## Validadores de feed

| Ferramenta | Uso |
|---|---|
| **GMC Diagnostics** (oficial) | Já dentro do GMC |
| **Productsup Feed Validator** | Validar feed antes de upload |
| **DataFeedWatch** | Validar + transformar feed |
| **GoDataFeed** | Idem |

## Brasil-específicos

| Ferramenta | Uso |
|---|---|
| **Receita Federal — Cartão CNPJ** | https://comprovantecadastral.receita.economia.gov.br/ |
| **Sintegra** | https://www.sintegra.gov.br/ — verificar inscrição estadual |
| **Reclame Aqui (busca)** | https://www.reclameaqui.com.br/ |
| **Procon-SP** | https://www.procon.sp.gov.br/ |
| **Consumidor.gov.br** | https://www.consumidor.gov.br/ |

## Comandos CLI úteis

```bash
# Verificar HTTPS
curl -I https://seudominio.com.br/

# Verificar redirect HTTP → HTTPS
curl -I http://seudominio.com.br/

# Robots
curl https://seudominio.com.br/robots.txt

# Sitemap
curl https://seudominio.com.br/sitemap.xml | head -50

# WHOIS
whois seudominio.com.br

# DNS lookup
dig seudominio.com.br
dig seudominio.com.br MX

# Status code de uma URL
curl -o /dev/null -s -w '%{http_code}\n' https://seudominio.com.br/produto/exemplo

# Headers completos
curl -sIL https://seudominio.com.br/

# Tamanho de imagens (precisa imagemagick)
brew install imagemagick
identify -format "%w x %h %f\n" *.jpg

# Buscar imagens < 500px em uma pasta
find . -type f \( -name "*.jpg" -o -name "*.png" -o -name "*.webp" \) | while read f; do
  w=$(identify -format "%w" "$f" 2>/dev/null)
  h=$(identify -format "%h" "$f" 2>/dev/null)
  if [ -n "$w" ] && [ -n "$h" ]; then
    if [ "$w" -lt 500 ] || [ "$h" -lt 500 ]; then
      echo "PEQUENA: $f ($w x $h)"
    fi
  fi
done

# Procurar Schema.org em páginas (após autenticação se necessário)
curl -sL https://seudominio.com.br/produto/exemplo | grep -oE '<script type="application/ld\+json">[^<]+</script>' | head

# Validar JSON-LD via API do Google (não oficial; usar Rich Results Test no browser)
```

## Como interpretar issues no GMC

### Banner vermelho no topo do GMC
**Account-level issue.** Bloqueia toda a conta. Prioridade absoluta.

### "Limited performance" sem ação
Warning. Produto serve mas com visibilidade reduzida. Resolver em P1.

### "Disapproved" item-level
Produto fora do Shopping. Lista específica de produtos. Corrigir feed e re-review.

### "Suspended" account-level
Conta inteira fora. Ler mensagem exata, mapear para causa raiz, seguir `references/06-appeal-suspensao.md`.

### "Under review"
Aguardar 7 dias úteis. Não mexer no site nesse período.

### Cooldown ativo
Botão de review desabilitado. Use o tempo para auditoria mais profunda.

## Sequência recomendada de validação pré-submissão

```
1. SSL Labs (grade A?)
2. Mobile-Friendly Test (todas as páginas?)
3. PageSpeed Insights (CWV "Good"?)
4. Rich Results Test (Schema sem erros?)
5. Search Console (indexação ok? errors zero?)
6. Screaming Frog (404 zero? canonical correto?)
7. URLVoid + ScamAdviser (sem flags?)
8. Reverse image search (top 5 produtos — imagens originais?)
9. Compra de teste end-to-end
10. Manual: rodapé, políticas, contato em cada página
```

Se qualquer um falhar, **NÃO submeta ainda.**
