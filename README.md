# merchant-approval

Skill do [Claude Code](https://claude.com/claude-code) para auditoria, correção e aprovação de e-commerce no **Google Merchant Center**.

Cobre políticas oficiais (Misrepresentation, Promotions, Editorial), requisitos técnicos (HTTPS, Core Web Vitals, schema.org), páginas obrigatórias (privacidade LGPD, devolução ≥30 dias, envio, contato), feed de produtos (GTIN, imagens 500×500, match feed↔landing), causas de suspensão e processo de appeal.

## Instalação

Clone dentro do diretório de skills do Claude Code:

```bash
git clone https://github.com/<seu-usuario>/merchant-approval-skill.git ~/.claude/skills/merchant-approval
```

Ou só para o projeto atual:

```bash
git clone https://github.com/<seu-usuario>/merchant-approval-skill.git .claude/skills/merchant-approval
```

## Como usar

A skill é acionada automaticamente quando você fala com o Claude Code sobre:

- "aprovar no Google Merchant", "passar no Google Shopping"
- Conta suspensa por Misrepresentation, Untrustworthy Promotions, Inaccurate Site Info
- Produtos *disapproved* no feed
- Pedidos de appeal / re-review
- Auditoria pré-submissão de e-commerce
- Política de devolução, GTIN, schema Product, política de privacidade LGPD para GMC

## Estrutura

```
merchant-approval/
├── SKILL.md          # Instruções principais da skill
├── checklists/       # Checklists operacionais
├── references/       # Material de referência (políticas, requisitos)
└── templates/        # Templates de páginas, feed, appeal
```
