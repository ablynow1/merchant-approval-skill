# Appeal / Re-review Request

> Fonte: https://support.google.com/merchants/answer/13585221

## Onde clicar

### Account-level
GMC > Products > **Needs attention** > **View setup and policy issues** > clicar na issue > **"I fixed the issue"** ou **"I disagree with the issue"** > Request review

### Item-level
GMC > Products > **Needs attention** > clicar no produto específico > **Fix** > Request review

## Timeline

- Decisão em **até 7 dias úteis** (pode demorar mais em casos complexos)
- Status muda para "Under review"
- Após aprovação, produtos voltam ao Shopping em até 24h

## Quantas tentativas

- **Warning period:** 1 review de cortesia (durante warning, antes de virar suspension)
- **Após:** até 2 tentativas antes do cooldown agressivo
- Cada review fail aumenta o cooldown
- "Disagree" tem apenas 1 chance — só use se tiver certeza absoluta de que o Google errou

---

## Estrutura do texto do appeal — fórmula vencedora

Use esta estrutura no campo de texto do request review:

```
Olá equipe Google Merchant Center,

Identificamos as causas da suspensão por [POLÍTICA EXATA, ex.: "Misrepresentation of self or product"]
e implementamos as seguintes correções:

1. IDENTIDADE DO NEGÓCIO
   - Adicionamos no rodapé de TODAS as páginas:
     * Razão Social: [RAZÃO SOCIAL COMPLETA LTDA]
     * CNPJ: XX.XXX.XXX/0001-XX
     * Endereço: Rua X, 123 — Bairro — Cidade/UF — CEP 00000-000
     * Telefone: +55 XX XXXXX-XXXX
     * E-mail: contato@dominio.com.br
   - Estes dados são consistentes com:
     * Google Business Profile (verificado)
     * WHOIS (público)
     * Redes sociais oficiais
     * Cartão CNPJ anexado nesta solicitação

2. POLÍTICAS
   - Política de Devolução em /politica-de-devolucao com janela de 30 dias
     a partir da entrega, processo passo-a-passo, custos da devolução,
     prazo de reembolso e condições do produto.
   - Política de Privacidade em /politica-de-privacidade compatível com LGPD,
     com identificação do controlador, DPO, base legal, direitos do titular.
   - Política de Envio em /politica-de-envio com prazos e custos por região.
   - Termos de Uso em /termos-de-uso.
   - Todas linkadas no rodapé de todas as páginas.

3. CATÁLOGO E FEED
   - Garantimos match exato entre feed e landing page para preço,
     disponibilidade, moeda (BRL), imagem principal e variantes.
   - Removidas imagens com watermark/texto promocional.
   - Imagens agora ≥ 500×500px, fundo neutro, produto centralizado.
   - Schema.org Product (JSON-LD) implementado server-side em todos os produtos
     com price/priceCurrency/availability/itemCondition. Validado em Rich Results Test.
   - GTINs revisados: [N produtos com GTIN válido | M com identifier_exists: no].

4. PROMOÇÕES
   - Removidos countdown timers e mensagens de scarcity falsa.
   - Promoções ativas refletem desconto real aplicado no checkout.

5. UX / CONTEÚDO
   - Removido todo conteúdo placeholder (Lorem ipsum, "Coming soon").
   - Página "Sobre Nós" reescrita com história real da empresa.
   - Página de Contato com 3 formas: e-mail @ domínio próprio, telefone com WhatsApp,
     formulário e endereço físico.
   - Checkout testado end-to-end (compra real concluída em 30/04/2026).

6. EVIDÊNCIAS ANEXADAS
   - Cartão CNPJ
   - Comprovante de endereço (conta de luz)
   - Documento do administrador (RG)
   - Comprovante bancário em nome da PJ
   - Screenshots before/after do rodapé, política de devolução e produto
   - Validação Rich Results Test

Estamos comprometidos com as políticas do Google Merchant Center e disponíveis
para qualquer informação adicional.

Atenciosamente,
[NOME] — [CARGO]
[E-mail @ domínio]
```

### Tom
- **Profissional, factual, sem emoção, sem desculpas longas.**
- Evite "por favor nos ajudem", "por favor reconsiderem", "estamos perdendo dinheiro".
- Evite acusar o Google de erro, mesmo se for o caso. Foque em "o que mudou".
- Não cole o template literal — adaptar ao caso real.

---

## Documentação a anexar (Brasil)

Tenha pronto antes de submeter:
- ✅ **Cartão CNPJ atualizado** (Receita Federal — comprovantecadastral.receita.economia.gov.br)
- ✅ **Comprovante de endereço** (conta de luz, IPTU, contrato de locação)
- ✅ **Documento do administrador** (RG ou CNH do responsável legal)
- ✅ **Inscrição municipal/estadual** se aplicável
- ✅ **Comprovante bancário** em nome da PJ (extrato com cabeçalho da conta jurídica)
- ✅ **Contratos com fornecedores** (se dropshipping ou revenda)
- ✅ **Certificado SSL info** (print da validade no painel do hosting)

## Documentação adicional para casos específicos

| Caso | Documento extra |
|---|---|
| Vende marca premium | Contrato de revenda autorizada com a marca |
| Healthcare/cosméticos | Registro ANVISA dos produtos |
| Alimentos | Registro MAPA (se animal) ou ANVISA |
| Importados | DI (Declaração de Importação), nota fiscal |
| Dropshipping | Contrato com fornecedor + amostras de pedidos reais |

---

## Se o appeal for negado

Cooldown ativo (botão de review desabilitado por dias-semanas). Use o tempo para:

1. **Auditoria completa** (passar TODO o `checklists/checklist-priorizado.md` de novo)
2. **Buscar terceiros** especializados (agência com track record em GMC reinstate)
3. **Contactar suporte humano** (link no GMC: "Contact us" — disponível em alguns países)
4. **Considerar reset** (domínio novo) se houver multiple denials e não conseguir identificar o que está errado
5. **Verificar Google Ads policy** também — suspensão pode ser cruzada (Ads ↔ Merchant)

### Reset estratégico (último recurso)

Se a operação está bloqueada e nada mais funciona:
- **NÃO** abrir conta nova com mesmo CNPJ/domínio (vai ser detectada e suspensa de novo)
- **NÃO** evadir colocando conta no nome do parente (violação adicional, banimento permanente)
- **SIM:**
  1. Resolver o problema raiz (não cosmético)
  2. Esperar 60-90 dias
  3. Demonstrar mudança estrutural (novo branding, novo conteúdo, novo time)
  4. Resubmeter

---

## Suspensão item-level vs account-level

| Tipo | Impacto | Fix |
|---|---|---|
| **Account-level** | Conta inteira fora do Shopping | Re-review único após corrigir |
| **Item-level** | Só produto específico fora | Corrigir produto e re-review por produto |

Account-level é prioridade absoluta. Não adianta resolver item-level se a conta está suspensa.

---

## Checklist pré-appeal

Antes de clicar "Request review", confirme:

- [ ] Mensagem exata da suspensão lida e entendida
- [ ] Causa raiz identificada (não fix cosmético)
- [ ] Todos os itens P0 do `checklists/checklist-priorizado.md` resolvidos
- [ ] Mudanças visíveis em produção (cache limpo, CDN purged)
- [ ] Cross-source identity verificado (site / GMC / WHOIS / Google Business / redes batem)
- [ ] Documentos da empresa prontos para anexar
- [ ] Texto do appeal redigido e revisado
- [ ] Screenshots before/after capturados
- [ ] Validação técnica feita (Rich Results, PSI, checkout test)
- [ ] Ninguém vai mexer no site nas próximas 7-14 dias (estabilidade do review)

Se algum item está em ❌, **não submeta ainda**. Cada review fail aumenta cooldown.
