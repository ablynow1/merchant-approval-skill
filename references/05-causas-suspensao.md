# Causas de Suspensão — Ranking 2025/2026

> Fontes: https://support.google.com/merchants/answer/13693195 | https://support.google.com/merchants/answer/12153802

## Ranking de frequência (consolidado)

1. **Misrepresentation** (~90% das suspensões) — múltiplas causas internas
2. **Untrustworthy Promotions** — pricing/availability mismatch, scarcity falsa
3. **Unacceptable Business Practices** — fingir ser revendedor, brand impersonation
4. **Inaccurate Site Information** — info inconsistente entre site/GMC/WHOIS
5. **Counterfeit** — luxo, eletrônicos branded, réplicas
6. **Service-as-Product** — GMC é para produtos físicos, não serviços
7. **Editorial violations** — caps abusivo, gimmicky, watermarks
8. **Adult/Restricted content sem flag**
9. **Website Needs Improvement** — placeholder, broken, low-quality

---

## Sinais que disparam Misrepresentation (algoritmo IA)

Google declarou que sua IA detecta **20× mais páginas scammy** antes de chegar ao Search. O classificador usa múltiplos sinais agregados:

### Sinais de identidade
- Domínio < 90 dias sem outros sinais de confiança
- WHOIS privacy + sem contato no site
- Razão social diferente em site vs GMC vs Google Business Profile
- Sem CNPJ/endereço/telefone visível
- Páginas Sobre/Contato genéricas/copiadas
- E-mail de contato Gmail/Hotmail
- Telefone que não atende ou não bate com Google Business
- Multiple domains apontando para o mesmo backend (cluster suspeito)

### Sinais de catálogo
- Preços absurdamente abaixo de mercado (sinaliza scam)
- Imagens roubadas de outros e-commerces (reverse image search detecta)
- Título com excessive caps, gimmicky, promotional words
- Variantes inconsistentes (cor no title mas não na landing)
- GTIN inválido ou repetido

### Sinais de promoção/preço
- Preço do anúncio ≠ preço da landing page
- Countdown "limited time" que reseta no F5
- "Apenas 2 restantes!" em cada produto
- Stock infinito (sempre `in_stock` independente de tempo)

### Sinais de UX/conteúdo
- Templated content (Lorem ipsum, "Coming soon", "Add reviews here")
- Política de devolução ausente, templated, ou < 30 dias
- Reviews fake óbvios (todas 5 estrelas, mesmo dia, mesmo formato)
- Pop-ups agressivos (especialmente "spin to win")
- Múltiplas categorias não relacionadas (eletrônicos + roupas + jardim no mesmo site sem branding coerente)

### Sinais de reputação externa
- Reviews ruins no Reclame Aqui/Trustpilot
- Reports de scam em URLVoid, ScamAdviser
- Histórico WHOIS sujo (domínio recomprado)
- Domínio em blacklist de spam

---

## Diagnóstico por classe de suspensão

### Suspensão "Misrepresentation"

Mensagem típica do GMC: *"Misrepresentation of self or product"*

Plano de fix:
1. Auditar identidade (CNPJ, razão social, endereço, telefone) e cruzar com:
   - Rodapé do site
   - Página de contato
   - WHOIS público
   - Google Business Profile
   - Redes sociais
   - GMC Business Information
2. Tornar TODOS idênticos (mesmo nome, formato, telefone, endereço)
3. Eliminar qualquer texto templated, placeholder ou copiado
4. Garantir que política de devolução tem ≥30 dias e está implementável
5. Garantir que política de privacidade é própria (LGPD-compliant)
6. Eliminar countdown timers falsos, scarcity inventada
7. Remover qualquer claim de endorsement não verificável
8. Submeter re-review com texto detalhado (ver `references/06-appeal-suspensao.md`)

### Suspensão "Untrustworthy Promotions"

Plano de fix:
1. Auditar TODAS as promoções: o desconto anunciado realmente é aplicado no checkout?
2. Verificar `sale_price` e `sale_price_effective_date` no feed batem com landing
3. Remover countdown falso, scarcity inventada
4. Garantir cupons funcionam ou removê-los
5. Frete grátis: declarar mínimo de pedido em destaque (não esconder no checkout)

### Suspensão "Unacceptable Business Practices"

Plano de fix:
1. Se vende marcas, garantir autorização (ou que é revenda lícita)
2. Não usar logos de marcas alheias para passar credibilidade
3. Se for dropshipping, declarar e não fingir ser estoque próprio
4. Eliminar selos não verificáveis ("100% safe site")
5. Aceitar devoluções declaradas (se a política diz "30 dias", honrar)

### Suspensão "Counterfeit"

Plano de fix:
1. **Não tem fix se for de fato contrafação.** Remover do catálogo.
2. Se for produto legítimo mas confundido como counterfeit:
   - Provar autorização (contrato com marca, nota fiscal de revenda)
   - Atualizar fotos para originais (não AliExpress)
   - Atualizar descrição mencionando ser revenda autorizada (se for)
   - Submeter docs no appeal

### Suspensão "Website Needs Improvement"

Plano de fix:
1. Remover Lorem ipsum, Coming soon, placeholder
2. Garantir 404 zerado em links críticos
3. Garantir checkout funciona end-to-end
4. Garantir mobile responsive
5. Adicionar conteúdo real em todas as páginas institucionais

---

## Domínios novos — peso especial

Google checa histórico WHOIS. Se um domínio foi previamente usado para spam/scam e foi recomprado, ele carrega "passivo de reputação". Recomendação:

- Idade do domínio ≥ 6 meses idealmente
- < 90 dias precisa de **trust signals fortes** para compensar:
  - Google Business Profile verificado
  - Search Console verificado
  - Reviews em Trustpilot/Reclame Aqui
  - Redes sociais ativas (Instagram com posts regulares e seguidores reais)
  - Endereço físico visitável
  - CNPJ ativo na Receita Federal

### Verificação de histórico do domínio
- WHOIS history: https://whois.domaintools.com/ ou https://who.is/
- Wayback Machine: https://web.archive.org/ — ver o que era o domínio antes
- URLVoid: https://www.urlvoid.com/
- ScamAdviser: https://www.scamadviser.com/

Se o domínio teve uso prévio sujo, considerar:
- Comprar domínio novo limpo
- Ou fazer "warm-up": construir conteúdo real ao longo de 60-90 dias antes de submeter ao GMC

---

## Egregious violations — suspensão sem aviso

Disparam suspensão imediata, sem warning:
- Counterfeits
- Phishing/malware na página
- Pretender ser outra marca
- Vender produto proibido (drogas, armas, parafernália)
- Fraude declarada

Recovery dessas é **muito difícil**. Em geral é melhor abrir conta nova com nova identidade verificável (não tentar burlar; isso é violação adicional).

---

## Quando a suspensão é "permanente"

Reincidência ou egregious de alta gravidade resultam em "permanent suspension" — a mesma identidade (CNPJ, dono, domínio) fica banida. Tentativas de evadir (criar conta nova com nome do parente, etc.) violam ToS e são detectadas via fingerprinting (cartão de crédito, IP, browser, hardware).

---

## Mapa de decisão — "fui suspenso, e agora?"

```
Recebi suspensão
    │
    ▼
1. Ler MENSAGEM EXATA do GMC (qual política?)
    │
    ▼
2. É egregious (counterfeit, phishing, prohibited)?
    ├─ SIM → Remover catálogo / aceitar e abrir nova operação ética
    └─ NÃO → Continuar
    │
    ▼
3. Auditar site contra checklist P0 (`checklists/checklist-priorizado.md`)
    │
    ▼
4. Corrigir TODOS os P0 (não submeter parcial)
    │
    ▼
5. Validar com Rich Results, PSI, Mobile-Friendly, checkout test
    │
    ▼
6. Submeter Request Review com texto bem estruturado + docs
    │
    ▼
7. Aguardar 7 dias úteis
    │
    ▼
8a. Aprovado → monitorar issues item-level
8b. Negado novamente → cooldown ativo, auditoria mais profunda
                       (considerar agência especializada)
```
