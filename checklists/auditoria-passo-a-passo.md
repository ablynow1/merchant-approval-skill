# Auditoria Passo-a-Passo — Roteiro Operacional

> Use este roteiro quando for fazer uma auditoria do zero. Cada passo gera achados que vão para o relatório final.

## Pré-requisitos

Antes de começar, peça ao usuário:
1. **URL do site**
2. **Status no GMC** (nunca submeteu / aguardando / suspenso / cooldown / disapprovals item-level)
3. **Mensagem exata** da última issue do GMC (se aplicável)
4. **País-alvo** (BR, EUA, multi)
5. **Plataforma** (Shopify, WooCommerce, Magento, custom, headless)
6. **Acesso ao admin** (idealmente) ou pelo menos prints

---

## Passo 1 — Reconhecimento externo (sem precisar de acesso)

### 1.1 Identidade do domínio
```bash
# WHOIS público
whois seudominio.com.br | grep -iE "(owner|name|email|created|expir)"

# Idade do domínio
whois seudominio.com.br | grep -iE "(created|registered)"

# Histórico Wayback
open "https://web.archive.org/web/*/seudominio.com.br"

# Reputação
open "https://www.urlvoid.com/scan/seudominio.com.br/"
open "https://www.scamadviser.com/check-website/seudominio.com.br"
open "https://transparencyreport.google.com/safe-browsing/search?url=seudominio.com.br"
```

Achados a registrar:
- Idade do domínio (dias)
- WHOIS público ou privado?
- Histórico Wayback (era o que antes? scam? estacionado?)
- Está em alguma blacklist?

### 1.2 Identidade do negócio
- Nome no rodapé do site
- CNPJ no rodapé
- Endereço no rodapé
- Telefone no rodapé
- E-mail (de domínio próprio?)

Validar:
```
# CNPJ ativo na Receita Federal
open "https://comprovantecadastral.receita.economia.gov.br/comprovante/"
```

Buscar Google Business Profile:
```
open "https://www.google.com/search?q=site:google.com/maps+{{nome+da+empresa}}"
```

### 1.3 Reviews externos
- Reclame Aqui: https://www.reclameaqui.com.br/busca/?q={{nome}}
- Trustpilot: https://www.trustpilot.com/search?query={{nome}}
- Google Reviews (via Maps)

### 1.4 Redes sociais
Cada uma:
- Existe?
- Última postagem é recente (< 30 dias)?
- Bio tem link para o site?
- Dados (telefone, endereço) batem com o site?

---

## Passo 2 — Auditoria técnica

### 2.1 HTTPS / SSL
```bash
# SSL grade
open "https://www.ssllabs.com/ssltest/analyze.html?d=seudominio.com.br&hideResults=on"

# Mixed content check (em produto)
curl -sL https://seudominio.com.br/produto/exemplo | grep -oE "(http://[^\"' ]+)" | head
```

### 2.2 Core Web Vitals
```
# Home + categoria + produto + checkout
open "https://pagespeed.web.dev/report?url=https://seudominio.com.br/"
open "https://pagespeed.web.dev/report?url=https://seudominio.com.br/categoria/exemplo"
open "https://pagespeed.web.dev/report?url=https://seudominio.com.br/produto/exemplo"
```

Anotar para cada página:
- LCP, INP, CLS (mobile)
- LCP, INP, CLS (desktop)

### 2.3 Mobile
```
open "https://search.google.com/test/mobile-friendly?url=https%3A%2F%2Fseudominio.com.br%2F"
```

Testar manualmente em mobile real:
- Header/menu navegável
- Modal/popup com X visível
- Checkout completável
- Sem horizontal scroll

### 2.4 Robots, Sitemap, Indexação
```bash
curl https://seudominio.com.br/robots.txt
curl https://seudominio.com.br/sitemap.xml | head -50

# Search Console (precisa de acesso): verificar
# - Páginas indexadas vs total no sitemap
# - Erros de rastreamento
# - Core Web Vitals
```

### 2.5 Links quebrados
Usar Screaming Frog SEO Spider (gratuito até 500 URLs) ou:
```bash
# Quick check de links no header/footer (pega URLs uniques)
curl -sL https://seudominio.com.br/ | grep -oE 'href="[^"]+"' | \
  sort -u | sed 's/href="//;s/"//' | head -50

# Status code de cada
while read url; do
  case "$url" in
    /*) full="https://seudominio.com.br$url";;
    http*) full="$url";;
    *) continue;;
  esac
  echo "$(curl -o /dev/null -s -w '%{http_code}' "$full") $full"
done < urls.txt | grep -v "^200" | grep -v "^301"
```

### 2.6 Schema.org
```
# Para cada tipo de página (home, categoria, produto, política):
open "https://search.google.com/test/rich-results?url=https%3A%2F%2Fseudominio.com.br%2Fproduto%2Fexemplo"
```

Anotar: zero erro? Quais warnings?

---

## Passo 3 — Auditoria de conteúdo (manual)

### 3.1 Navegar como cliente novo
1. Abrir home em janela anônima
2. Clicar em produto qualquer
3. Adicionar ao carrinho
4. Ir para checkout
5. Tentar finalizar (parar antes de pagar de verdade)
6. Voltar e procurar pelas páginas obrigatórias no rodapé

### 3.2 Para cada página obrigatória
- [ ] Existe link no rodapé?
- [ ] Link funciona (não 404)?
- [ ] Conteúdo é específico (não template)?
- [ ] Tem CNPJ/dados da empresa?

Especifico de cada:
- **Privacidade:** menciona LGPD? DPO? Direitos? Cookies?
- **Devolução:** ≥ 30 dias? Procedimento claro? Custos? Prazo reembolso?
- **Envio:** prazos por região? Custos? Rastreamento?
- **Sobre:** história real? Endereço? Time?
- **Contato:** ≥ 2 formas? E-mail @ domínio? Telefone?
- **Termos:** completos? CNPJ? Foro?

### 3.3 Olhar o catálogo
Pegar 5-10 produtos amostra:
- Title sem caps abusivo, sem promo text?
- Imagem ≥ 500×500px?
- Imagem sem watermark?
- Descrição sem competidor, sem links externos?
- Schema.org Product no view-source?
- Variantes consistentes (cor/tamanho do title bate com landing)?
- Preço da landing bate com o preço do feed (se tiver acesso ao feed)?
- Disponibilidade visível e bate com o estoque?

### 3.4 Promoções
Buscar:
- Countdown timers (são reais? Resetam no F5?)
- "Apenas X restantes" (é dinâmico ou fake?)
- Cupons de desconto (funcionam no checkout?)
- Frete grátis (mínimo declarado em destaque?)

### 3.5 Anti-padrões
Caçar:
- [ ] Lorem ipsum em qualquer canto
- [ ] "Coming soon" em links
- [ ] Categorias com 0-1 produtos
- [ ] Pop-ups agressivos
- [ ] Selos sem entidade verificável
- [ ] Reviews fake óbvios (todos 5★, mesmo dia, mesmo formato)
- [ ] Imagens em qualidade muito diferente entre produtos (sinaliza copy/paste)

---

## Passo 4 — Auditoria do GMC (se tiver acesso)

### 4.1 Account-level
GMC > Products > Needs attention > "Account issues"

Anotar cada issue:
- Política violada
- Severidade
- Status (warning, disapproval, suspension)
- Botão disponível (Fix, Request Review, Disagree)

### 4.2 Item-level
GMC > Products > Needs attention > "Item issues"

Filtrar por:
- Severidade (Error vs Warning)
- Política

Anotar top 3 issues por contagem de produtos afetados.

### 4.3 Business Information
GMC > Settings > Business information

Verificar:
- Business name bate com rodapé do site?
- Address bate?
- Phone bate?
- Customer service info preenchido?

### 4.4 Programs habilitados
GMC > Programs

Ver:
- Free listings ativo?
- Shopping ads ativo?
- Customer Reviews ativado?
- Return policy configurado em Tools > Return Policy?

### 4.5 Linked accounts
GMC > Settings > Linked accounts

- Google Ads vinculado?
- Search Console vinculado?
- Google Analytics 4 vinculado?

---

## Passo 5 — Compilar relatório

Para o usuário, devolva um relatório estruturado:

```markdown
# Auditoria Google Merchant Center — {{nome_loja}}

**Data:** {{DD/MM/AAAA}}
**URL:** https://seudominio.com.br
**País-alvo:** Brasil
**Status GMC atual:** {{nunca submeteu / suspensa / etc}}

## Resumo executivo
- {{N}} bloqueadores P0 identificados
- {{N}} riscos altos P1
- {{N}} otimizações P2
- Status geral: {{🔴 Crítico / 🟡 Atenção / 🟢 Pronto}}

## P0 — Bloqueadores (resolver antes de submeter)

### 1. {{nome do problema}}
- **Política violada:** {{Misrepresentation §1.b - Untrustworthy Promotions}}
- **Evidência:** {{print, URL, citação}}
- **Fix proposto:** {{passo a passo}}
- **Template/arquivo:** {{templates/...}}

### 2. ...

## P1 — Riscos altos
...

## P2 — Otimizações
...

## Próximos passos sugeridos
1. Resolver P0 #{{1, 2, 3}} esta semana
2. Validar com Rich Results Test após cada fix
3. Após P0 limpo, executar P1
4. Submeter ao GMC quando P0 e P1 críticos estiverem 100%
```

---

## Passo 6 — Plano de execução

Após o relatório, proponha ao usuário:
1. Vamos atacar P0 nesta ordem: {{lista}}
2. Templates a usar para cada um: {{lista}}
3. Estimativa de tempo: {{X horas}}
4. Ações que precisam de acesso ao admin/painel
5. Ações que podem ser executadas direto no código

Espere aprovação antes de começar a editar arquivos.
