# Brasil — LGPD, CNPJ, Procon/CDC

## LGPD — Política de Privacidade

> Lei 13.709/2018 — Lei Geral de Proteção de Dados Pessoais

### Conteúdo obrigatório
1. **Identificação completa do controlador**
   - Razão social, CNPJ, endereço, e-mail de contato
2. **Encarregado (DPO)** com canal de contato direto e dedicado
3. **Lista de dados coletados** por categoria (cadastrais, transacionais, comportamentais, geolocalização, cookies)
4. **Finalidade clara** para cada categoria de dado
5. **Base legal** (Art. 7º LGPD): consentimento, execução contratual, legítimo interesse, cumprimento de obrigação legal, etc.
6. **Compartilhamento com terceiros** (transportadora, gateway, antifraude, ferramentas de marketing)
7. **Tempo de retenção** dos dados
8. **Medidas de segurança** técnica e administrativa (criptografia, firewall, controle de acesso)
9. **Direitos do titular** (Art. 18 LGPD):
   - Acesso aos dados
   - Correção
   - Anonimização, bloqueio ou eliminação
   - Portabilidade
   - Eliminação dos dados tratados com consentimento
   - Informação sobre compartilhamento
   - Revogação de consentimento
10. **Procedimento para exercer direitos** (e-mail/formulário dedicado, prazo máximo 15 dias)
11. **Cookies + opt-in** (banner de consentimento na primeira visita)
12. **Transferência internacional** (se houver)
13. **Histórico de versões** com datas

### Multas LGPD
- Até **2% do faturamento, limitado a R$ 50 milhões por infração**
- Sanções administrativas pela ANPD

---

## Rodapé Brasil — checklist obrigatório

Em **todas as páginas**:
- ✅ Razão social completa
- ✅ CNPJ formatado (`XX.XXX.XXX/0001-XX`)
- ✅ Endereço físico (rua, número, bairro, cidade, UF, CEP)
- ✅ Telefone (preferencialmente fixo + WhatsApp)
- ✅ E-mail de domínio (não Gmail)
- ✅ Links para políticas (privacidade, troca, envio, termos)
- ✅ Selos de pagamento (Visa, Master, Elo, Pix, Boleto)
- ✅ Logos de redes sociais ativas
- ✅ Copyright com ano atual

Template HTML em `templates/footer-brasil.html`.

---

## CDC / Procon — compliance básico

### Direito de arrependimento (Art. 49 CDC)
- **7 dias corridos** a partir do recebimento do produto
- Aplicável a compras fora do estabelecimento físico (e-commerce sempre)
- **Custos de devolução são por conta do FORNECEDOR** (loja paga frete reverso)
- Reembolso integral, incluindo frete original
- Política precisa explicitar este direito

### Garantia legal (Art. 26 CDC)
- **30 dias** para produtos não duráveis
- **90 dias** para produtos duráveis
- Independente de garantia contratual da fabricante (que é ADICIONAL, não substitui)

### Prazo de entrega
- Prazo informado precisa ser cumprido
- Em caso de atraso: comunicar proativamente; cliente pode cancelar com reembolso integral
- Frete grátis: declarar mínimo de pedido em destaque

### Preço claro
- Sem cobrança indevida
- Sem upsell escondido no checkout
- Parcelamento: juros explícitos
- Boleto: valor à vista + valor parcelado claramente separados

### Cláusulas abusivas (Art. 51 CDC)
Não pode:
- Limitar garantia legal
- Transferir responsabilidade para terceiros sem consentimento
- "Não nos responsabilizamos por extravio" (loja é responsável até a entrega)
- Estipular foro de eleição em cidade distante do consumidor

---

## Pagamentos no Brasil — esperado pelo Google

Métodos esperados em e-commerce BR:
- ✅ Cartão de crédito (Visa, Master, Elo, Hipercard, Amex)
- ✅ Cartão de débito
- ✅ **Pix** (instantâneo, padrão de fato)
- ✅ Boleto bancário
- ✅ Carteiras digitais (Mercado Pago, PicPay, PayPal opcional)

Mínimo aceitável para passar trust: **cartão + Pix + boleto**.

Gateway recomendado pelo nível de confiança que adiciona:
- Mercado Pago (alta penetração BR)
- PagSeguro/PagBank
- Stripe (internacional)
- Stone
- Cielo
- Adyen (enterprise)

---

## Notas fiscais

Embora não seja requisito GMC explícito, ter NF-e emitida automaticamente é forte sinal de operação legítima:
- NFC-e ou NF-e por venda
- E-mail de confirmação com link da nota
- Razão social, CNPJ, endereço idênticos aos do site

---

## Reclame Aqui — passo crítico

Desde 2021, integração oficial com Google Shopping (https://exame.com/marketing/google-integra-avaliacoes-do-reclame-aqui-a-plataforma-de-shopping-no-brasil/).

Setup:
1. Cadastrar empresa em https://www.reclameaqui.com.br/empresas/
2. Verificar perfil (envio de docs)
3. Responder TODAS as reclamações em até 7 dias
4. Manter nota ≥ 7
5. Idealmente: selo "RA1000" ou "Reclame Aqui Verificado"

Site sem perfil no Reclame Aqui (em e-commerce com volume razoável) levanta suspeita: significa que ou o site é novo, ou está fora do ecossistema brasileiro de e-commerce normal.

---

## Cookies — banner de consentimento (LGPD)

Obrigatório:
- Aparecer na primeira visita
- Permitir opt-in granular (essenciais / funcionais / analíticos / marketing)
- Botão "rejeitar todos" tão acessível quanto "aceitar todos"
- Link para política de cookies/privacidade
- Salvar preferência

Ferramentas (BR-friendly):
- Cookiebot
- Iubenda
- OneTrust
- LGPDFy (BR-native)
- Self-hosted (HTML+JS simples)

Anti-padrão: banner que só tem "aceitar" como opção visível, com "rejeitar" escondido em link pequeno → violação LGPD.

---

## Documentação para appeal Brasil

Tenha pronto:
- ✅ Cartão CNPJ atualizado (https://comprovantecadastral.receita.economia.gov.br/)
- ✅ Comprovante de endereço (conta de luz, IPTU, contrato de locação) — máx 90 dias
- ✅ RG ou CNH do administrador/sócio
- ✅ Inscrição estadual (se contribuinte de ICMS)
- ✅ Inscrição municipal (se prestar serviço)
- ✅ Comprovante bancário (extrato com cabeçalho da conta PJ)
- ✅ Contrato social ou MEI ativo
- ✅ Nota fiscal de venda (1-2 amostras recentes)

---

## Erros típicos de e-commerce BR que o Google flagra

| Sintoma | Política violada |
|---|---|
| CNPJ ausente do rodapé | Inaccurate Site Info |
| Razão social diferente do nome de fantasia sem disclosure | Misrepresentation §1.a |
| Política de devolução < 30 dias OU não menciona arrependimento de 7 dias | Misrepresentation §1.d (Omission) |
| "Não aceitamos devolução" | Misrepresentation §1.a (Unacceptable) |
| Pix/Boleto ausentes | Trust score baixo (não é violação direta, mas sinaliza site não-BR) |
| E-mail de contato Hotmail/Gmail | Inaccurate Site Info |
| Endereço fictício / coworking não-disclosed | Inaccurate Site Info |
| Sem perfil Reclame Aqui em e-commerce com volume | Trust score baixo |
| Loja "matriz em SP" mas IP do servidor / WHOIS diz outro país | Misrepresentation §1.a |
| Nota fiscal não emitida (declarado em fórum) | Sinal forte de ilegitimidade |
