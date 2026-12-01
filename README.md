# Skill de campanhas Meta Ads para o Claude

Uma [skill](https://docs.claude.com/en/docs/claude-code/skills) que ensina o Claude a planejar e montar campanhas de Meta Ads (Facebook e Instagram) com segurança: ele monta o plano, pede o seu "ok" e envia todas as chamadas da Graph API **numa única execução**, com tudo criado **pausado**.

> **English:** A Claude skill (in Brazilian Portuguese) for planning and building Meta Ads campaigns. Claude drafts a plan, waits for your approval, then sends every Graph API call in one batch to an executor you host, which creates everything paused.

## O que ela faz

- Transforma um briefing curto (cliente, objetivo, verba, região, criativos) em uma estrutura de campanha pronta: objetivo da Meta, ABO ou CBO, conjuntos, criativos e anúncios.
- Segue um playbook de agência para pouca verba: tabela de objetivo de negócio → objetivo da Meta, regras de estrutura, nomenclatura padronizada e boas práticas de texto.
- Traz payloads da Graph API v26.0 prontos para Tráfego, Impulsionamento, WhatsApp, Leads, Vendas com pixel, Reconhecimento, vídeo e carrossel, com a indicação do que já foi testado.
- Lista erros comuns da Meta e como resolver cada um.

## Por que um executor em lote

Chamar a Graph API passo a passo pelo modelo gasta muitos tokens e deixa as travas de segurança nas mãos do próprio modelo. Aqui o Claude só monta o pedido; um executor que **você** hospeda faz as chamadas e aplica as travas:

- tudo o que é criado nasce `PAUSED`;
- `DELETE` é bloqueado (use `ARCHIVED`);
- ativar só passa com `allow_activate: true`, enviado apenas quando você pede.

O contrato do executor (formato do pedido e da resposta) está em [`SKILL.md`](skills/meta-ads-campanhas/SKILL.md). Ele pode ser um workflow do n8n ou qualquer endpoint HTTP.

## Instalação

Copie a pasta `skills/meta-ads-campanhas` para:

- `~/.claude/skills/` (todas as sessões do Claude Code), ou
- `.claude/skills/` dentro de um projeto.

Depois, configure o acesso ao seu executor e tenha em mãos os IDs das suas contas de anúncio. A skill não contém credenciais, tokens nem IDs de contas.

## Estrutura

```
skills/meta-ads-campanhas/
├── SKILL.md                # fluxo de trabalho, contrato do executor e cuidados
└── references/
    ├── playbook.md         # estratégia, estrutura e nomenclatura
    └── payloads.md         # payloads por objetivo e erros conhecidos
```

## Aviso

Use por sua conta e risco. Revise sempre o plano antes de aprovar e confira as campanhas no Gerenciador de Anúncios antes de ativar. Este projeto não tem relação com a Meta nem com a Anthropic.

## Contribuições

Issues e pull requests são bem-vindos, principalmente para confirmar os payloads marcados com ⚠️ (ainda não testados).

## Licença

[MIT](LICENSE)
