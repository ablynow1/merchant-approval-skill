# Checklist Priorizado — Aprovação Google Merchant Center

> Trabalhe **em ordem**. Não submeta ao GMC enquanto P0 não estiver 100%.
> Marcar: ✅ ok / ❌ falta / ⚠️ parcial

---

## P0 — BLOQUEADORES (resolver ANTES de submeter)

Estes são os causadores das suspensões mais frequentes. Falhar em qualquer um = reprovação garantida.

### Identidade do negócio
- [ ] Razão social completa visível no rodapé de TODAS as páginas
- [ ] CNPJ formatado (XX.XXX.XXX/0001-XX) visível no rodapé de TODAS as páginas
- [ ] Endereço físico completo (rua, nº, bairro, cidade/UF, CEP) no rodapé
- [ ] Telefone funcional (formato E.164: +55XXXXXXXXXXX)
- [ ] E-mail de domínio próprio (`contato@dominio.com.br`, **não Gmail/Hotmail/Yahoo**)
- [ ] Os mesmos dados aparecem **idênticos** em: site / GMC Business Info / Google Business Profile / WHOIS (se público) / redes sociais
- [ ] Cartão CNPJ ativo na Receita Federal (verificar)
- [ ] Domínio próprio (não subdomínio gratuito como `.myshopify.com`)

### Páginas obrigatórias linkadas no rodapé
- [ ] Política de Privacidade (LGPD-compliant; com identificação do controlador, DPO, direitos do titular)
- [ ] Política de Devolução com **mínimo 30 dias** + procedimento + custos + prazo de reembolso
- [ ] Política de Envio com prazos e custos por região
- [ ] Termos de Uso
- [ ] Sobre Nós (não-templated, com história real)
- [ ] Página de Contato com **2+ formas verificáveis** (e-mail @ domínio + telefone + endereço físico)

### Match feed ⇄ landing page (causa #1 de disapproval em 2026)
- [ ] Preço idêntico no feed e na landing page (incluindo formato e moeda)
- [ ] `availability` no feed bate com a landing (in_stock vs out_of_stock)
- [ ] Moeda correta (BRL para Brasil)
- [ ] Imagem principal idêntica
- [ ] Variantes (cor/tamanho) refletidas em ambos
- [ ] Custo de envio bate
- [ ] Automatic Item Updates ativado no GMC

### Técnico crítico
- [ ] HTTPS válido em **todas** as páginas (não só checkout)
- [ ] Sem mixed content
- [ ] Checkout end-to-end funcional (compra de teste real concluída)
- [ ] Mobile responsive em iOS Safari + Android Chrome
- [ ] Zero 404 em links críticos (header, footer, navegação principal)
- [ ] robots.txt não bloqueia Googlebot nas páginas de produto
- [ ] sitemap.xml submetido no Search Console

### Feed
- [ ] Imagens ≥ 500×500px
- [ ] Imagens **sem watermark, sem texto promocional, sem logo flutuante**
- [ ] Titles **sem caps abusivo** (FLOWERS), **sem gimmicky** (f@wers), **sem promo text** ("Free shipping")
- [ ] GTIN válido (validado com checksum) OU `identifier_exists: no`
- [ ] Schema.org Product em JSON-LD server-side em todos os produtos
- [ ] Schema valida sem erros no Rich Results Test

### Conteúdo / UX
- [ ] Zero placeholder (Lorem ipsum, "Coming soon", "Add reviews here")
- [ ] Zero countdown timer falso ou scarcity inventada ("apenas 2 restantes!")
- [ ] Não vende conteúdo proibido (counterfeits, armas, drogas, parafernália, hacking)
- [ ] Não tenta vender serviços via GMC (GMC é só para produtos físicos)

### Pagamento
- [ ] Logos de métodos de pagamento visíveis no rodapé/checkout
- [ ] Mín 1 método convencional (cartão / Pix / boleto / COD)
- [ ] Brasil: Pix + boleto + cartão presentes
- [ ] SSL ativo no checkout
- [ ] Sem cobrança indevida pré-entrega

---

## P1 — RISCOS ALTOS (resolver antes ou nos primeiros 7 dias)

### Identidade reforçada
- [ ] Google Business Profile criado e verificado (carta postal/telefone/vídeo)
- [ ] Search Console verificado para o domínio
- [ ] Redes sociais ativas (Instagram BR), com link no rodapé batendo com perfis reais
- [ ] WhatsApp Business configurado (Brasil)

### Trust externo
- [ ] Perfil no Reclame Aqui criado (Brasil) com selo verificado
- [ ] Reviews em Trustpilot OU Google Customer Reviews OU TrustVox/RA Reviews
- [ ] ≥ 5 reviews reais (não inventados)
- [ ] WHOIS público (paradoxal mas funciona em domínio novo) ou pelo menos com privacy mas com dados de contato consistentes em outros lugares

### Conformidade Brasil
- [ ] Banner de cookies LGPD com opt-in granular
- [ ] Política de privacidade menciona explicitamente: nome do DPO, base legal por finalidade, lista de direitos do titular (Art. 18 LGPD)
- [ ] Política de devolução menciona explicitamente: direito de arrependimento de 7 dias (Art. 49 CDC)
- [ ] Garantia legal mencionada (30/90 dias por CDC)
- [ ] Nota fiscal emitida (verificar fluxo)

### Feed reforçado
- [ ] `google_product_category` setado em cada produto (taxonomia oficial)
- [ ] Apparel: `color`, `size`, `gender`, `age_group` preenchidos
- [ ] `item_group_id` setado em variantes
- [ ] `additional_image_link` com 5-10 imagens por produto
- [ ] `brand` correto (marca real do fabricante)
- [ ] `condition` setado (`new`/`refurbished`/`used`)
- [ ] Encoding UTF-8 no feed

### Schema.org
- [ ] `Organization` (ou `OnlineStore`) na home com NAP completo
- [ ] `MerchantReturnPolicy` na página de devolução E aninhada em cada Offer
- [ ] `ShippingDeliveryTime` em Offer com handlingTime + transitTime
- [ ] `aggregateRating` apenas se reviews forem reais

### Editorial
- [ ] Spelling correto em todos os titles e descriptions
- [ ] Capitalização normal (apenas inicial de palavras + siglas USB/HDMI)
- [ ] Descriptions sem links externos, sem competidor, sem promo

---

## P2 — OTIMIZAÇÃO E PREVENÇÃO DE DEGRADAÇÃO

### Performance
- [ ] LCP < 2.5s (Google PageSpeed Insights)
- [ ] INP < 200ms
- [ ] CLS < 0.1
- [ ] Imagens em WebP/AVIF
- [ ] CDN ativo (Cloudflare/similar)
- [ ] Lazy load em imagens fold-2

### UX avançado
- [ ] Breadcrumbs em produto e categoria
- [ ] Filtros em listagem
- [ ] Reviews/avaliações no produto
- [ ] FAQ extenso
- [ ] Newsletter opt-in com clear consent
- [ ] Chat/WhatsApp button (Brasil)
- [ ] Sem pop-ups agressivos em mobile
- [ ] Touch targets ≥ 48px

### Feed avançado
- [ ] `product_highlight` (bullets do produto)
- [ ] `product_detail` (especificações)
- [ ] `material`, `pattern`
- [ ] `custom_label_0..4` para segmentação
- [ ] `promotion_id` vinculando promoções ativas
- [ ] `video_link` (eligible serving 30/jun/2026)

### GMC config
- [ ] Business information completa
- [ ] Shipping setado (account-level ou no feed)
- [ ] Tax setado
- [ ] Return policy configurado em GMC > Tools > Return Policy
- [ ] Customer support info preenchido
- [ ] Linked accounts: Google Ads, Search Console, Analytics

### Indústria-específicos
- [ ] Healthcare/cosméticos: registro ANVISA visível
- [ ] Alimentos: registro MAPA/ANVISA
- [ ] Importados: NF e DI organizados
- [ ] Marca premium: contrato de revenda autorizada arquivado

---

## VALIDAÇÃO FINAL antes de submeter

- [ ] Rich Results Test: todos os produtos passam sem erros
- [ ] PageSpeed Insights: home + categoria + produto + checkout em "Good"
- [ ] Mobile-Friendly Test: todas as páginas críticas passam
- [ ] Compra de teste real concluída end-to-end
- [ ] E-mail de confirmação chegou
- [ ] Nota fiscal emitida
- [ ] Devolução de teste solicitada (verificar que o fluxo funciona)
- [ ] Documentação da empresa pronta para anexar (CNPJ, comprovantes, RG admin)

Se TUDO acima está ✅, está pronto para submeter ao GMC.

Se está suspenso e vai pedir review, garanta também que:
- [ ] Mensagem exata da suspensão lida e mapeada para fix concreto
- [ ] Mudanças visíveis em produção (cache limpo, CDN purged)
- [ ] Texto do appeal redigido seguindo `references/06-appeal-suspensao.md`
- [ ] Screenshots before/after capturados
- [ ] Site não vai ser mexido nas próximas 7-14 dias
