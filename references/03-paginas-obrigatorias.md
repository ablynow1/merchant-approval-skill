# Páginas Obrigatórias (Trust Pages)

Todas as páginas abaixo devem estar **linkadas no rodapé** e acessíveis em ≤2 cliques de qualquer página. Templates prontos em `templates/`.

## 1. Política de Privacidade
> Template: `templates/politica-privacidade-lgpd.md`

Conteúdo mínimo (LGPD/GDPR):
- Identificação do controlador: nome empresa, CNPJ, endereço, e-mail de contato
- Encarregado de dados (DPO) com canal de contato dedicado
- Quais dados são coletados (cadastro, navegação, transações, geolocalização, cookies)
- Finalidade de cada coleta
- Base legal (consentimento, execução contratual, legítimo interesse)
- Compartilhamento com terceiros (processadores, transportadoras, anti-fraude)
- Tempo de retenção
- Medidas de segurança (criptografia, firewall, controle de acesso)
- **Direitos do titular:** acesso, correção, exclusão, portabilidade, anonimização, revogação, oposição
- Como exercer cada direito (formulário/e-mail dedicado, prazo de resposta)
- Política de cookies + opt-in
- Transferência internacional de dados (se aplicável)
- Histórico de versões com datas

**Erro comum:** copiar política genérica da internet. Google detecta — e a falta de CNPJ/contato real = Misrepresentation.

---

## 2. Termos de Uso / Termos e Condições
> Template: `templates/termos-uso.md`

Conteúdo mínimo:
- Identificação completa da empresa (CNPJ, razão social, endereço)
- Objeto do site (o que o site faz)
- Cadastro e responsabilidades do usuário
- Regras de uso aceitável
- Propriedade intelectual (textos, imagens, marca)
- Limitação de responsabilidade
- Foro/lei aplicável (Brasil: foro do consumidor)
- Disputa e mediação
- Política de modificações dos termos

---

## 3. Política de Devolução e Reembolso ⚠️ CRÍTICA
> Template: `templates/politica-devolucao.md`

### Regras Google (desde 2024, reforçadas em 2026)
- Página dedicada obrigatória + configuração ativa no GMC
- **Mínimo 30 dias** a partir da entrega para aceitar devolução (exceto categorias de exceção)
- Conteúdo obrigatório:
  - Janela de devolução (em dias)
  - Procedimento concreto (passos para iniciar)
  - Custos da devolução (free, cliente paga, dividido)
  - Método de reembolso (estorno, crédito, troca)
  - Prazo de processamento do reembolso
  - Condições do produto (lacre, embalagem original)
  - Categorias não-elegíveis (perecíveis, íntimos, etc.)
- Disponível no idioma do país-alvo
- **Use keywords explícitas: "30 dias", "devolução grátis", "custo da devolução"** — automated system precisa parsear
- Adicionar `MerchantReturnPolicy` schema (https://developers.google.com/search/docs/appearance/structured-data/return-policy) — template em `templates/schema-return-policy.json`

### Brasil — adicionalmente
- Direito de arrependimento de **7 dias** (Art. 49 CDC) — explícito
- Garantia legal: 30 dias para não duráveis, 90 dias para duráveis
- Modo de devolução: presencial vs Correios vs transportadora

---

## 4. Política de Envio/Entrega
> Template: `templates/politica-envio.md`

Conteúdo:
- Prazos por região (formato: "X a Y dias úteis após postagem")
- Custos por região e modalidade
- Restrições geográficas (ex.: não enviamos para X)
- Transportadoras (Correios, transportadora própria, Mercado Envios)
- Procedimento em caso de extravio/avaria
- Handling cutoff time (deadline diário; novo atributo 2026)
- Schema `ShippingService` quando aplicável (https://developers.google.com/search/docs/appearance/structured-data/shipping-policy)

**Erro comum:** "frete grátis acima de X" sem deixar claro o X — vai como Misrepresentation §1.d (Omission).

---

## 5. Página Sobre / Quem Somos
> Template: `templates/sobre-nos.md`

- História real da empresa (não template)
- Missão/valores
- Quem está por trás (founders, time)
- Endereço físico
- Sinais de longevidade (anos no mercado, achievements)
- Foto da loja física, se houver — aumenta trust drasticamente

**Anti-padrão:** "Nossa empresa nasceu da paixão por X..." em texto genérico que poderia ser de qualquer e-commerce. Google detecta templated content.

---

## 6. Página de Contato
> Template: `templates/contato.md`

**Mínimo: 2 formas de contato verificáveis.** Recomendado:
- E-mail de domínio próprio (`contato@seudominio.com`, **não Gmail/Hotmail**)
- Telefone funcional (formato E.164: `+5511999999999`)
- Endereço físico (não-PO Box, ou PO Box declarado)
- Formulário de contato funcional
- Horário de atendimento (ex.: "Seg-Sex 9h–18h")
- WhatsApp Business (Brasil — facilita validação)
- Redes sociais ativas linkadas

---

## 7. FAQ / Perguntas Frequentes

Não-obrigatório oficialmente, mas reduz Misrepresentation §1.d (Omission). Cobre:
- Prazo de entrega
- Formas de pagamento
- Política de troca
- Como rastrear pedido
- Diferença entre produtos similares
- Garantia
- Atendimento

---

## 8. Política de Pagamento

- Métodos aceitos (com logos)
- Parcelamento (juros, mín/máx parcelas)
- Cobrança recorrente (se aplicável) com transparência total
- Segurança (PCI-DSS, gateway)
- Política de fraude

---

## Linking obrigatório no rodapé

Todas as páginas acima precisam ter link no rodapé do site, em **todas as páginas**. Veja `templates/footer-brasil.html` para o esqueleto.

Estrutura recomendada do rodapé (4 colunas):

```
┌───────────────┬───────────────┬───────────────┬───────────────┐
│ INSTITUCIONAL │ ATENDIMENTO   │ POLÍTICAS     │ CONTATO       │
├───────────────┼───────────────┼───────────────┼───────────────┤
│ Sobre nós     │ Como comprar  │ Privacidade   │ contato@dom.. │
│ Lojas         │ Trocas/Devol. │ Termos de uso │ +55 11 9...   │
│ Trabalhe conosco│ FAQ         │ Cookies       │ WhatsApp      │
│ Blog          │ Rastrear      │ Envio         │ Endereço fís. │
└───────────────┴───────────────┴───────────────┴───────────────┘
                  Razão Social Ltda — CNPJ XX.XXX.XXX/0001-XX
                  Rua X, 123 — Bairro — Cidade/UF — CEP 00000-000
                       © 2026 Marca. Todos os direitos reservados.
```

## Quando uma página dispara Misrepresentation

| Sintoma | Diagnóstico | Fix |
|---|---|---|
| Página de contato só tem formulário, sem e-mail/telefone/endereço | Insuficiente — Google quer 2+ formas | Adicionar e-mail de domínio + telefone + endereço |
| E-mail de contato é Gmail/Hotmail | Trust score baixo | Configurar e-mail @ domínio próprio |
| Sobre Nós tem "Lorem ipsum" ou texto template | Inaccurate Site Info | Reescrever com história real |
| Política de devolução diz "no returns" | Misrepresentation §1.a | Reescrever com janela ≥30 dias |
| Política existe mas não está linkada no rodapé | Omission | Adicionar link em todas as páginas |
| Privacidade copiada de outro site (encontrável no Google) | Inaccurate Site Info | Reescrever, customizada para o negócio |
| CNPJ aparece em uma página mas não no rodapé global | Inaccurate Site Info | Adicionar no rodapé de TODAS as páginas |
