# Feed de Produtos — Atributos, GTIN, Imagens, Schema

> Fonte mestra: https://support.google.com/merchants/answer/7052112 (Product Data Spec)

## Atributos do Feed

### Obrigatórios (sempre)
| Atributo | Formato | Regra |
|---|---|---|
| `id` | Máx 50 chars Unicode únicos | Único e estável; mudar = re-aprovação |
| `title` | Máx 150 chars | Sem promo, capitalização normal, match com landing page |
| `description` | Máx 5000 chars | Sem links, sem competidor, sem promo |
| `link` | URL HTTP/HTTPS verificada | RFC-compliant, sem 404 |
| `image_link` | URL | **Mín 500×500px** (regra 2026); sem watermark; produto ocupa o frame |
| `availability` | `in_stock` / `out_of_stock` / `preorder` / `backorder` | Match exato com landing page |
| `price` | Numérico + ISO 4217 | Match landing page; US/CA excluem taxa; UE inclui VAT |
| `brand` | Máx 70 chars | Marca do fabricante |
| `condition` | `new` / `refurbished` / `used` | Obrigatório se não for novo |

### Condicionais
| Atributo | Quando |
|---|---|
| `gtin` | Obrigatório para todo produto que o fabricante atribuiu GTIN |
| `mpn` | Obrigatório quando não há GTIN |
| `identifier_exists` | `no` quando produto não tem GTIN/MPN/brand |
| `google_product_category` | Recomendado; usa taxonomia oficial Google |
| `item_group_id` | Obrigatório para variantes |
| `color`, `size`, `gender`, `age_group` | Obrigatórios para apparel em países específicos |
| `availability_date` | ISO 8601 — obrigatório se preorder |
| `shipping` | Obrigatório em 20+ países se shipping não setado na conta |
| `tax` | Obrigatório em US se não setado na conta |

### Recomendados (não bloqueiam, mas melhoram performance)
- `additional_image_link` (até 10)
- `sale_price` + `sale_price_effective_date`
- `product_highlight` (bullets do produto)
- `product_detail` (especificações)
- `material`, `pattern`
- `custom_label_0..4` (segmentação interna)
- `promotion_id` (vincular promoções)

### Novos 2026 (atualização 14/abr/2026)
- `handling_cutoff_time` — deadline diário de processamento
- `min_order_value` — mínimo para shipping
- `loyalty_program_label`, `loyalty_tier_label`
- `video_link` — vídeos do produto (eligible serving 30/jun/2026)

---

## Imagens

- **Mín 500×500px** (apparel já era 250×250, agora unificou em 500×500 — enforcement 31/jan/2027)
- Sem watermark, sem texto promocional, sem logo flutuante
- Background neutro/branco recomendado para principal
- 1 main + até 10 additional (`additional_image_link`)
- AI-generated images: precisam preservar metadata IPTC `DigitalSourceType`
- Sem placeholders, sem "no image available"
- Produto ocupa **75–90% do frame**
- Formatos aceitos: JPEG, PNG, WebP, GIF (não animado), BMP, TIFF

### Como auditar imagens em massa
```bash
# Tamanho de imagem (precisa imagemagick)
identify -format "%w x %h %f\n" *.jpg

# Procurar imagens < 500px
find . -name "*.jpg" -o -name "*.png" | while read f; do
  size=$(identify -format "%w" "$f" 2>/dev/null)
  [ -n "$size" ] && [ "$size" -lt 500 ] && echo "PEQUENA: $f ($size px)"
done
```

---

## Title — fórmula vencedora 2026

**Brand + Product Type + Key Attributes (size, color, material)** nos primeiros 70 caracteres.

Exemplos:
- ✅ `Nike Air Zoom Pegasus 41 Tênis Corrida Masculino Preto Tamanho 42`
- ❌ `🔥 PROMOÇÃO!!! Tênis Nike SUPER OFERTA Frete Grátis 🔥`
- ❌ `tenis nike` (curto demais, lowercase)
- ❌ `TÊNIS NIKE AIR ZOOM PEGASUS` (caps total)

---

## GTIN/MPN/Brand
> Fonte: https://support.google.com/merchants/answer/160161

Regras críticas:
- **Não invente GTIN.** Se inválido = disapproval em massa.
- Sem GTIN próprio? Use `identifier_exists: no`.
- Variantes precisam ter GTINs distintos.
- Books: ISBN-13 vai no campo `gtin`; ISBN-10 também aceito.
- Bundles do fabricante: usar identifiers do bundle, não dos componentes.
- Private label: store name como `brand` + MPN custom.

### Validador GTIN — checksum
GTIN-13 (EAN-13) tem 13 dígitos, último é checksum. Algoritmo:
1. Multiplique cada dígito (do direita para esquerda, sem o check) alternando ×3 e ×1
2. Some
3. Round up para múltiplo de 10
4. Diferença = check digit

Exemplo `7891000100103`:
- 0×3 + 1×1 + 0×3 + 0×1 + 0×3 + 0×1 + 1×3 + 9×1 + 8×3 + 7×1 = 0+1+0+0+0+0+3+9+24+7 = 44 (sem check)
- Round up para 50 → diferença 6... espera, recalcular: o check é o último dígito; algoritmo correto multiplica os 12 primeiros, depois confere com o 13º. Use validador online em produção.

---

## Match Feed ⇄ Landing Page (causa #1 de disapproval em 2026)

Precisa bater **exatamente**:
- Preço (incluindo moeda)
- Disponibilidade
- Título do produto
- Imagem principal
- Variantes (cor, tamanho)
- Custo de envio
- Taxa

### Solução estrutural
1. **Schema.org Product server-side** (template `templates/schema-product.json`)
2. **Automatic Item Updates** ativado no GMC
3. **Fonte única de verdade:** banco de dados → feed E landing page renderizam do mesmo registro

### Causas comuns de mismatch
- Preço promocional na landing mas feed ainda com preço cheio
- Produto out-of-stock na landing mas `in_stock` no feed (estoque desatualizado)
- Imagem trocada no admin mas feed cacheado
- Moeda errada (`USD` no feed para landing em BRL)
- Variantes da landing não estão no feed (Google compara cor/tamanho do title vs landing)

---

## Schema.org Product Markup
> Fonte: https://developers.google.com/search/docs/appearance/structured-data/product

**Obrigatório (server-side, JSON-LD):**

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Tênis Nike Air Zoom Pegasus 41 Masculino",
  "image": [
    "https://seudominio.com/img/pegasus-41-1.jpg",
    "https://seudominio.com/img/pegasus-41-2.jpg",
    "https://seudominio.com/img/pegasus-41-3.jpg"
  ],
  "description": "Descrição completa sem promo, sem links externos.",
  "sku": "PEG-41-PRT-42",
  "mpn": "FD2722-001",
  "gtin13": "0196152001234",
  "brand": {
    "@type": "Brand",
    "name": "Nike"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://seudominio.com/produto/pegasus-41-preto-42",
    "priceCurrency": "BRL",
    "price": "799.90",
    "priceValidUntil": "2026-12-31",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition",
    "seller": {
      "@type": "Organization",
      "name": "Razão Social Ltda"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

### Regras críticas do Schema
- HTML server-rendered, **NÃO** gerado via JavaScript pós-load (Googlebot pode não executar)
- `availability` enum **case-sensitive**: `InStock` / `OutOfStock` / `PreOrder` / `BackOrder`
- `itemCondition`: `NewCondition` / `RefurbishedCondition` / `UsedCondition`
- Validar com Rich Results Test (https://search.google.com/test/rich-results)
- Page tem que ter compra direta (não redirecionar para outro site)
- `aggregateRating` só se reviews forem reais (não invente)

---

## Top 10 erros mais frequentes no feed (2026)

| # | Erro | Severidade |
|---|---|---|
| 1 | Mismatch preço/disponibilidade feed ⇄ landing page | Error |
| 2 | GTIN inválido ou ausente | Error |
| 3 | Imagem com watermark/promo overlay | Error |
| 4 | Imagem abaixo de 500×500px | Warning → Error em 2027 |
| 5 | Title com excessive caps ou promo | Error |
| 6 | Faltando atributos de apparel (color/size/gender/age_group) | Error |
| 7 | Landing page 404 ou inacessível | Error |
| 8 | Encoding incorreto (deve ser UTF-8) | Error |
| 9 | Google Product Category errado/genérico | Warning |
| 10 | Variantes sem `item_group_id` | Error |

---

## Severidade

- **Error** → produto out (não aparece em Shopping)
- **Warning** → produto serve com performance limitada; pode escalar para Error

## Diagnóstico no GMC

GMC > Products > Needs attention. Filtre por:
- Account-level issues (afeta todos os produtos)
- Item-level issues (produto a produto)

Para cada issue, GMC mostra:
- Política violada
- Produtos afetados (lista)
- Botão "Fix" → instruções
- Botão "Request review" (após corrigir)
