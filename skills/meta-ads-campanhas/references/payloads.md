# Payloads por tipo de campanha (Graph API v26.0)

Legenda: ✅ = testado de ponta a ponta (nov/2026) · ⚠️ = ainda não testado (confira o resultado no primeiro uso).

## Blocos comuns

**Campanha ABO** ✅
```json
{ "ref": "camp", "method": "POST", "path": "{act}/campaigns", "params": {
  "name": "[AG] [TRAF/SITE] [CLIENTE] [20/11]", "objective": "OUTCOME_TRAFFIC",
  "buying_type": "AUCTION", "special_ad_categories": [], "is_adset_budget_sharing_enabled": false } }
```

**Campanha CBO** ⚠️: troque `is_adset_budget_sharing_enabled` por `"daily_budget": 10000` e `"bid_strategy": "LOWEST_COST_WITHOUT_CAP"`. Nos conjuntos, não envie `daily_budget` nem `bid_strategy`.

**Conjunto, público aberto Brasil** ✅
```json
{ "ref": "conj1", "method": "POST", "path": "{act}/adsets", "params": {
  "name": "[00] [Frio] [Aberto] [Todos] [18/65] [Advantage+]", "campaign_id": "{{camp.id}}", "daily_budget": 2000,
  "billing_event": "IMPRESSIONS", "optimization_goal": "LINK_CLICKS",
  "bid_strategy": "LOWEST_COST_WITHOUT_CAP", "destination_type": "WEBSITE",
  "targeting": { "geo_locations": { "countries": ["BR"] }, "age_min": 18, "age_max": 65,
    "targeting_automation": { "advantage_audience": 0 } } } }
```

**Segmentação local por raio** ⚠️
```json
"geo_locations": { "custom_locations": [ { "latitude": -23.5505, "longitude": -46.6333, "radius": 15, "distance_unit": "kilometer" } ], "location_types": ["home", "recent"] }
```

**Busca de cidade e de interesse** ⚠️: faça antes, no mesmo pedido, e use as referências.
```json
{ "ref": "cid", "method": "GET", "path": "search", "params": { "type": "adgeolocation", "location_types": ["city"], "q": "São Paulo", "country_code": "BR", "limit": 1 } }
{ "ref": "int1", "method": "GET", "path": "search", "params": { "type": "adinterest", "q": "Café", "limit": 1 } }
```
Depois use: `"cities": [ { "key": "{{cid.data.0.key}}", "radius": 10, "distance_unit": "kilometer" } ]` e `"flexible_spec": [ { "interests": [ { "id": "{{int1.data.0.id}}" } ] } ]`.

**Criativo com link e imagem por URL** ✅ (sem imagem testado; com `picture` ⚠️)
```json
{ "ref": "cr1", "method": "POST", "path": "{act}/adcreatives", "params": {
  "name": "00 Ad - Nome do criativo", "object_story_spec": { "page_id": "<PAGE_ID>",
    "link_data": { "link": "https://site.com", "message": "Texto principal", "name": "Título",
      "description": "Descrição", "picture": "https://link-direto/imagem.jpg",
      "call_to_action": { "type": "LEARN_MORE" } } } } }
```
Se `picture` por URL falhar, suba a imagem antes ⚠️:
`{ "ref": "img1", "method": "POST", "path": "{act}/adimages", "params": { "url": "https://link-direto/imagem.jpg" } }`.
A resposta vem em `images.<nome>.hash`. Use `"image_hash"` no lugar de `picture`. Se o `url` também não for aceito, peça um link de outro host.

**Anúncio** ✅
```json
{ "ref": "ad1", "method": "POST", "path": "{act}/ads", "params": {
  "name": "00 Ad - Nome do criativo", "adset_id": "{{conj1.id}}", "creative": { "creative_id": "{{cr1.id}}" } } }
```

## Por objetivo

### Tráfego ✅
- Campanha: `OUTCOME_TRAFFIC`.
- Conjunto: `LINK_CLICKS` (ou `LANDING_PAGE_VIEWS`), `destination_type: WEBSITE`.
- Criativo: `link_data` com o link do site.

### Impulsionar post existente ✅
- Campanha: `OUTCOME_ENGAGEMENT`.
- Conjunto: `optimization_goal: POST_ENGAGEMENT`, `destination_type: ON_POST`, `billing_event: IMPRESSIONS`.
- Criativo: `{ "object_story_id": "<PAGEID>_<POSTID>" }`.
- Para descobrir posts, use `GET {act}/adcreatives` com `fields=effective_object_story_id,name` e `limit=25`.
- Post do Instagram ⚠️: `{ "source_instagram_media_id": "<media_id>", "instagram_user_id": "<ig_id>" }` (ou `object_id` + `instagram_user_id`, conforme a versão).
- **Não** use um post sem link em Tráfego: dá o erro "Incompatibilidade entre criativo e objetivo".

### Mensagens no WhatsApp ⚠️
- Campanha: `OUTCOME_ENGAGEMENT`.
- Conjunto: `optimization_goal: CONVERSATIONS`, `destination_type: WHATSAPP`, `promoted_object: { "page_id": "<PAGE_ID>" }`, `billing_event: IMPRESSIONS`. A página precisa ter um WhatsApp Business vinculado.
- Criativo: `link_data` com `"link": "https://api.whatsapp.com/send"` e `"call_to_action": { "type": "WHATSAPP_MESSAGE", "value": { "app_destination": "WHATSAPP" } }`. Opcional: `page_welcome_message` com a mensagem inicial.

### Leads com formulário instantâneo ⚠️
- Campanha: `OUTCOME_LEADS`.
- Conjunto: `optimization_goal: LEAD_GENERATION`, `destination_type: ON_AD`, `promoted_object: { "page_id": "<PAGE_ID>" }`.
- Criativo: `call_to_action: { "type": "SIGN_UP", "value": { "lead_gen_form_id": "<FORM_ID>" } }`.
- Para criar um formulário (`{page}/leadgen_forms`), é preciso token de página; com token de usuário de sistema, provavelmente vai falhar. Peça o ID de um formulário existente ou para o usuário criar o formulário no Gerenciador.

### Vendas ou leads no site com pixel ⚠️
- Campanha: `OUTCOME_SALES` (ou `OUTCOME_LEADS`).
- Conjunto: `optimization_goal: OFFSITE_CONVERSIONS`, `destination_type: WEBSITE`, `promoted_object: { "pixel_id": "<PIXEL>", "custom_event_type": "PURCHASE" }` (ou `"LEAD"`).
- Pixels da conta: `GET {act}/adspixels` com `fields=name,last_fired_time`.

### Reconhecimento ⚠️
- Campanha: `OUTCOME_AWARENESS`.
- Conjunto: `optimization_goal: REACH`, `billing_event: IMPRESSIONS`, sem `destination_type`.

## Vídeo (duas execuções) ⚠️

1. `{ "ref": "vid1", "method": "POST", "path": "{act}/advideos", "params": { "file_url": "https://link-direto/video.mp4", "name": "CR01" } }`
2. Aguarde de 30 s a alguns minutos. Confira com `GET <video_id>` e `fields=status`, até `status.video_status = "ready"`.
3. Segunda execução, com o criativo: `"object_story_spec": { "page_id": "...", "video_data": { "video_id": "<id>", "image_url": "<thumbnail>", "message": "...", "title": "...", "call_to_action": { "type": "LEARN_MORE", "value": { "link": "https://..." } } } }`.
   - Para pegar a thumbnail: `GET <video_id>` com `fields=picture`.

## Carrossel ⚠️

Use `link_data` com `"child_attachments": [ { "link": "...", "picture": "...", "name": "Card 1", "description": "..." } ]`, de 2 a 10 cards, e `"multi_share_optimized": true`.

## Links de criativos enviados pelo usuário

- **Google Drive** "qualquer pessoa com o link" `https://drive.google.com/file/d/<ID>/view` → `https://drive.google.com/uc?export=download&id=<ID>`. Não confirmado se a Meta aceita: se falhar, peça outro host.
- **Dropbox:** troque `dl=0` por `dl=1`.

## Erros já vistos e solução

| Erro (title/subcode) | Causa | Solução |
|---|---|---|
| "criado por um app que está em modo de desenvolvimento" (1885183) | Token de um app em modo Dev | Gere o token a partir de um app da Meta em modo Live |
| "Incompatibilidade entre criativo e objetivo" (1815159) | Por exemplo, post sem link em Tráfego | Use o objetivo que combina com o criativo (post → Engajamento/ON_POST) |
| "token de acesso à Página" (190/2069032) | Leitura de `{page}/posts` | Não dá com token de usuário de sistema. Peça o link do post ou use `{act}/adcreatives` |
| Lista de páginas vazia | Página não atribuída ao usuário de sistema | Atribua a página ao usuário de sistema no Business Manager |
| Versão "deprecated" (aviso) | Versão antiga da Graph API | Use a versão atual (v26.0 nestes exemplos) |
