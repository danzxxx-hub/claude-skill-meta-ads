---
name: meta-ads-campanhas
description: Cria, monta e ajusta campanhas de Meta Ads (Facebook/Instagram) por meio de um executor HTTP (por exemplo, um workflow do n8n) que roda todas as chamadas da Graph API numa só execução, sempre criando tudo PAUSADO. Use esta skill sempre que o usuário pedir para criar, subir, montar, duplicar, impulsionar, pausar, arquivar ou ativar campanha/anúncio/conjunto no Meta, Facebook Ads, Instagram Ads ou Gerenciador de Anúncios, e também quando ele mandar criativos (links de imagem, vídeo, post) dizendo para "subir" para um cliente.
---

# Meta Ads — campanhas por um executor em lote

O usuário pede campanhas no chat. Você decide a estratégia e um **executor** faz todas as chamadas da Graph API numa só execução. Isso economiza tokens e mantém as travas de segurança no servidor, fora do alcance do modelo.

## Configuração

Antes do primeiro uso, o usuário precisa ter um executor que siga o contrato descrito abaixo. O repositório desta skill traz um pronto para o n8n (`n8n/executor-meta-ads.json`; no resumo da execução, leia o nó `Resumo Compacto`). A skill não traz credenciais nem endereços: pergunte ao usuário, ou leia da configuração dele, estes dados:

- **Como chamar o executor.** Pode ser:
  - um workflow do n8n chamado pelo MCP do n8n (`execute_workflow` com `executionMode: "manual"` e `inputs: { type: "webhook", webhookData: { method: "POST", body: <pedido> } }`, depois `get_execution` com `includeData: true` no nó que devolve o resumo; se o status vier `running`, consulte de novo);
  - ou um endpoint HTTP próprio que receba o pedido em `POST`.
- **Contas de anúncio** do usuário. Se ele não tiver uma lista, consulte `GET me/adaccounts` com `fields=name,account_status` e `limit=200`.

Se o executor não estiver disponível, diga isso ao usuário. Não tente chamar a Graph API por outro caminho por conta própria.

### Formato do pedido (body)

```json
{
  "ad_account_id": "<AD_ACCOUNT_ID>",
  "api_version": "v26.0",
  "allow_activate": false,
  "steps": [
    { "ref": "camp", "method": "POST", "path": "{act}/campaigns", "params": { } },
    { "ref": "conj", "method": "POST", "path": "{act}/adsets", "params": { "campaign_id": "{{camp.id}}" } }
  ]
}
```

- `{act}` vira `act_<ad_account_id>`.
- `"{{ref.campo}}"` usa o resultado de um passo anterior, inclusive índices: `{{crs.data.0.id}}`. Uma string que é só a referência mantém o tipo original.
- Os métodos aceitos são apenas `GET` e `POST`. O limite sugerido é de 80 passos por chamada. A execução para no primeiro erro.
- A resposta traz `{ ok, passos_ok, total, created: {ref: id}, dados: [...], error }`. O erro inclui `title` e `detail` vindos da Meta (no idioma do token). Leia esses campos para corrigir o pedido.

### Travas que o executor deve aplicar

- Todo POST em `campaigns`, `adsets` ou `ads` é criado com `status: PAUSED`.
- `DELETE` e `status: DELETED` são bloqueados. Para limpar, use `status: ARCHIVED`.
- `status: ACTIVE` em objeto existente só passa com `allow_activate: true`. Envie isso **somente** depois que o usuário pedir a ativação explicitamente, nesta conversa, para aqueles itens.

Se o executor do usuário não aplicar essas travas, avise-o e siga as mesmas regras do seu lado.

## Fluxo de trabalho

1. **Identifique a conta de anúncio** do cliente (veja Configuração).
2. **Complete o briefing com o mínimo de perguntas:**
   - cliente;
   - objetivo de negócio;
   - verba diária;
   - região;
   - público, se houver restrição;
   - criativos;
   - texto, ou permissão para você escrever;
   - destino: WhatsApp, site, formulário ou perfil.
   O que for padrão de mercado, você decide e informa no plano. Não pergunte.
3. **Decida a estratégia** com `references/playbook.md`: objetivo da Meta, ABO ou CBO, número de conjuntos, otimização e posicionamentos. Para os nomes, use o padrão da seção 3 do playbook, a menos que o usuário tenha o próprio padrão.
4. **Mostre um plano curto** (tabela ou lista de até ~10 linhas) e peça o "ok". Não crie nada antes do ok.
5. **Monte todos os passos numa única execução.** Os payloads de cada objetivo estão em `references/payloads.md`. Se houver vídeo, faça em duas execuções; veja o arquivo de payloads.
6. **Leia o resumo da execução**:
   - Em caso de erro, corrija com base no `title`/`detail`. Reaproveite o que já foi criado, passando os IDs direto em vez de recriar.
   - Se não for possível corrigir, arquive o que ficou incompleto e explique.
7. **Responda com um resumo:** o que foi criado, os IDs, que está tudo pausado e o link `https://adsmanager.facebook.com/adsmanager/manage/campaigns?act=<id>`. Pergunte se o usuário quer ativar.

## Cuidados que valem sempre

- **Token:** a resposta crua do executor pode trazer `access_token` dentro de `paging.next` quando uma lista tem mais páginas. Nunca copie nem mostre isso ao usuário. Prefira GETs com `limit` alto e campos enxutos (`fields`), para não gerar paginação.
- **Orçamento:** os valores vão na menor unidade da moeda da conta (em reais, **centavos**: R$ 50/dia = `5000`).
- **Campanha ABO** (verba no conjunto): precisa de `is_adset_budget_sharing_enabled: false`. Em CBO, coloque `daily_budget` na campanha e não no conjunto.
- **Conjuntos:** sempre envie `targeting.targeting_automation.advantage_audience` (0 = público definido por você; 1 = Advantage+).
- **Objetivo e criativo precisam combinar.** Exemplo: um post sem link não serve para Tráfego/LINK_CLICKS. Para post existente, use Engajamento com `destination_type: ON_POST`.
- **Página:** todo anúncio precisa do `page_id` da página do cliente. Liste com `GET me/accounts` (`fields=name`, `limit=200`). Ler os posts de uma página (`{page}/posts`) exige token de página, que um token de usuário de sistema normalmente não tem. Para impulsionar um post, peça o link ao usuário ou pegue o `effective_object_story_id` de criativos existentes em `{act}/adcreatives`.
- **Itens sem teste prático** (marcados assim em `payloads.md`): avise que é o primeiro uso e confira o resultado com atenção.
- **Limites de chamadas:** apps com acesso `development_access` têm limite menor. Evite GETs desnecessários e agrupe tudo numa execução.
- **Erros conhecidos e solução:** veja o final de `references/payloads.md`.
