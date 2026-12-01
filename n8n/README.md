# Executor para n8n

[`executor-meta-ads.json`](executor-meta-ads.json) é um workflow do n8n que implementa o contrato da skill. Ele recebe uma lista de passos da Graph API, executa um por um e devolve um resumo compacto.

## O que ele garante

- Todo POST em `campaigns`, `adsets` ou `ads` é criado com `status: PAUSED`, mesmo que o pedido diga outra coisa.
- Só aceita `GET` e `POST`; `DELETE` e `status: DELETED` são recusados.
- Mudar o status de um objeto existente para algo diferente de `PAUSED`/`ARCHIVED` exige `allow_activate: true`.
- Recusa caminhos com `..` ou URLs completas: todas as chamadas vão para `graph.facebook.com`.
- Limite de 80 passos por pedido. Para no primeiro erro.
- Remove `access_token` das respostas e os links de paginação antes de devolver.

## Instalação

1. No n8n, vá em **Workflows → Import from File** e escolha `executor-meta-ads.json`.
2. Crie uma credencial **Header Auth** e associe ao nó **Receber Pedido do Claude**.
   - Nome do cabeçalho: por exemplo `X-Api-Key`.
   - Valor: uma chave longa e aleatória, que só o seu cliente vai enviar.
   - **Não deixe o webhook sem autenticação:** qualquer pessoa com a URL poderia criar campanhas na sua conta.
3. Crie uma credencial **Query Auth** e associe aos nós **Graph API GET** e **Graph API POST**.
   - Nome: `access_token`.
   - Valor: um token da Meta com `ads_management` e `ads_read`, de preferência de um **usuário de sistema** do Business Manager, gerado num app em modo Live.
4. Ative o workflow, ou chame-o em modo manual pelo MCP do n8n.

## Como chamar

Pelo webhook:

```bash
curl -X POST "https://SEU-N8N/webhook/meta-ads-executor" \
  -H "X-Api-Key: SUA_CHAVE" -H "Content-Type: application/json" \
  -d '{"ad_account_id":"<AD_ACCOUNT_ID>","steps":[{"ref":"contas","method":"GET","path":"me/adaccounts","params":{"fields":"name,account_status","limit":200}}]}'
```

Pelo MCP do n8n, use `execute_workflow` com `inputs: { type: "webhook", webhookData: { method: "POST", body: <pedido> } }` e depois `get_execution` com `includeData: true` e `nodeNames: ["Resumo Compacto"]`.

A resposta segue o formato descrito em [`SKILL.md`](../skills/meta-ads-campanhas/SKILL.md):

```json
{ "ok": true, "passos_ok": 1, "total": 1, "created": {}, "dados": [ { "ref": "contas", "data": { "data": [] } } ], "error": null }
```
