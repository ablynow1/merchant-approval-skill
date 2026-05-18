# Trust & Credibility Signals

Sinais que aumentam o trust score que o algoritmo do Google avalia. Não são opcionais para domínios novos ou setores sensíveis.

## Tabela de sinais

| Sinal | Como construir | Peso |
|---|---|---|
| **SSL EV/OV** | Certificado válido (Let's Encrypt aceitável; EV opcional) | Alto |
| **Selos de segurança** | Norton, McAfee, Site Blindado (Brasil), Reclame Aqui Verificado | Médio |
| **Reviews 3rd party** | Trustpilot, Google Reviews, Reclame Aqui (BR), TrustVox/RA Reviews | Alto |
| **Store rating Google** | Mín 50 reviews; ≥3.5 estrelas para mostrar | Alto |
| **Reclame Aqui (BR)** | Integrado no Google Shopping desde 2021; nota afeta visibilidade | Alto |
| **Redes sociais ativas** | Instagram/Facebook/TikTok com posts regulares + linkado no rodapé | Médio |
| **Google Business Profile** | Verificado, NAP consistente | Alto |
| **WHOIS público** | Não esconder dados (privacy levanta suspeita em sites novos) | Médio |
| **Domain age** | Idealmente >6 meses; <90 dias precisa de outros sinais fortes | Alto |
| **CNPJ visível (Brasil)** | Rodapé de **todas** as páginas + razão social | Crítico |
| **Histórico de domínio limpo** | Verificar Wayback Machine, blacklists | Médio |
| **Imagens originais** | Fotografia própria (não Aliexpress reverse-search) | Médio |
| **Selos de pagamento visíveis** | Logos Visa, Master, Pix, Boleto no rodapé/checkout | Baixo |

---

## Reviews — onde colocar

### Brasil (peso alto)
- **Reclame Aqui** — obrigatório de fato; integração oficial com Google Shopping desde 2021
  - Cadastrar empresa, ativar perfil verificado
  - Responder reclamações em até 7 dias
  - Manter nota ≥ 7
  - Link: https://www.reclameaqui.com.br/empresas/
- **TrustVox / RA Reviews** — parceiro oficial Google no BR para Product Ratings
  - Coleta automática pós-compra
  - Sync com Google Customer Reviews
- **Google Customer Reviews** (gratuito)
  - Configurar no GMC > Programs > Customer Reviews
  - Opt-in pós-compra

### Internacional
- **Trustpilot** — peso alto para sites globais
- **Yotpo / Stamped / Reviews.io** — alternativas SaaS
- **Google Customer Reviews** (gratuito, integração nativa GMC)

---

## Google Business Profile (GBP) — checklist

Crítico para sinalizar identidade. Crie em: https://www.google.com/business/

Configurações essenciais:
- ✅ Nome do negócio (idêntico à razão social ou nome fantasia legítimo)
- ✅ Endereço físico (mesmo do rodapé do site)
- ✅ Telefone (mesmo do site)
- ✅ Site (URL exata)
- ✅ Categoria principal correta (e-commerce / loja varejista)
- ✅ Horário de atendimento
- ✅ Verificação por carta postal/telefone/vídeo
- ✅ Fotos reais (logo, fachada, produtos, time)
- ✅ Posts regulares
- ✅ Responder reviews

---

## Redes sociais — sinais que importam

Não é só "ter perfil". O algoritmo do Google avalia:
- **Atividade recente** (último post < 30 dias)
- **Consistência de posting** (semanal mínimo)
- **Engajamento real** (comments orgânicos, não só likes)
- **Seguidores qualificados** (não comprados — Google detecta padrões)
- **Bio completa** com link para o site oficial
- **Cross-link** com o site (footer com links sociais batendo com perfis reais)

Mínimo:
- Instagram (BR é forte)
- Facebook (Page, não perfil pessoal)
- WhatsApp Business (Brasil — facilita validação)

Plus:
- TikTok (audiência jovem)
- LinkedIn (B2B + sinaliza empresa real)
- Pinterest (categorias visuais)
- YouTube (review de produtos próprios)

---

## Selos de pagamento — onde mostrar

Logos visíveis no rodapé E no checkout:
- Visa, Mastercard, Elo, American Express
- Pix (Brasil)
- Boleto Bancário (Brasil)
- Mercado Pago / PagSeguro / Stripe (gateway)
- PayPal (se aceitar)

Não invente selos ("100% Safe Site", "Certified Trusted") sem entidade real por trás. Selos genéricos sem link para entidade verificável = suspeita.

---

## Histórico do domínio — verificação

Antes de comprar/usar um domínio existente:

```bash
# WHOIS history (paid)
# https://whois.domaintools.com/

# Wayback Machine (free) — ver o que era antes
open "https://web.archive.org/web/*/seudominio.com"

# Reputation check (free)
open "https://www.urlvoid.com/scan/seudominio.com/"
open "https://www.scamadviser.com/check-website/seudominio.com"

# Google Safe Browsing
open "https://transparencyreport.google.com/safe-browsing/search?url=seudominio.com"
```

Se domínio tem histórico sujo:
- Considerar comprar domínio novo
- Ou contestar limpeza com SC, GBP verificados, longo período de uso ético

---

## Imagens — auditar originalidade

Reverse image search detecta imagens copiadas:
- Google Images: arrastar imagem → ver onde mais aparece
- TinEye: https://tineye.com/

Se imagens aparecem em 50+ sites (típico de produtos AliExpress), é sinal forte de:
- Dropshipping não declarado
- Falta de investimento em fotografia própria
- "Ghost retailer" (pega imagem do fornecedor sem nem ter o produto)

**Fix:** fotografar produtos próprios, ou pelo menos editar/customizar imagens do fornecedor (background, brand watermark sutil).

---

## NAP Consistency — Name, Address, Phone

Isto é a CHAVE do trust score. NAP (nome + endereço + telefone) precisa ser **byte-for-byte idêntico** em:

1. Site (rodapé + página de contato)
2. Google Merchant Center (Business Information)
3. Google Business Profile
4. WHOIS (se possível, público)
5. Redes sociais (Instagram, Facebook bio)
6. Reclame Aqui (Brasil)
7. Marketplaces (se vende em Mercado Livre, Shopee, Amazon)
8. Cartão CNPJ
9. Conta bancária PJ
10. Nota fiscal emitida

Diferenças mínimas (ex.: "Av." vs "Avenida", "Ltda" vs "LTDA") podem disparar Inaccurate Site Info. Padronize.

### Formato canônico recomendado (Brasil)
- Razão Social: `Razão Social Comercial Ltda` (igual ao Cartão CNPJ)
- CNPJ: `XX.XXX.XXX/0001-XX` (com formatação)
- Endereço: `Rua/Avenida [Nome], [Número], [Complemento] — [Bairro], [Cidade]/[UF] — CEP [00000-000]`
- Telefone: `+55 (XX) XXXXX-XXXX` (E.164 com formatação)

---

## Trust score em domínios < 90 dias — receita

Não tem como acelerar artificialmente. Receita comprovada:
1. **Conteúdo real** (Sobre Nós com história, blog com 10+ posts, FAQ extenso)
2. **GBP verificado** com fotos reais
3. **Redes sociais com 30+ dias de posting orgânico**
4. **Reviews iniciais** (Reclame Aqui, Google) — pelo menos 5-10 reviews reais
5. **WHOIS público** (paradoxal mas funciona em domínio novo)
6. **Google Search Console verificado**
7. **CNPJ ativo na Receita há > 12 meses** (se for empresa nova mesmo, apresentar plano operacional ao re-review)
8. **Notícia/release sobre o lançamento** em sites de imprensa local

Submeter ao GMC só depois disso. Submissão prematura → suspensão → cooldown → demora muito mais que ter esperado.
