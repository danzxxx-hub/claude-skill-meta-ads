# Playbook de estrutura (padrão de agência)

O objetivo deste playbook é chegar ao melhor cenário com pouca verba e a leitura de resultado mais rápida possível. Use estas regras como ponto de partida e adapte ao briefing, explicando a escolha no plano.

## 1. Objetivo de negócio → objetivo da Meta

| O cliente quer… | Objetivo | Otimização do conjunto | destination_type |
|---|---|---|---|
| Conversas no WhatsApp (negócio local, orçamento, agendamento) | OUTCOME_ENGAGEMENT | CONVERSATIONS | WHATSAPP |
| Cadastros sem sair do Facebook/Instagram | OUTCOME_LEADS | LEAD_GENERATION | ON_AD |
| Cadastros na landing page (com pixel) | OUTCOME_LEADS | OFFSITE_CONVERSIONS (evento LEAD) | WEBSITE |
| Vendas no site / e-commerce (com pixel) | OUTCOME_SALES | OFFSITE_CONVERSIONS (evento PURCHASE) | WEBSITE |
| Visitas ao site / página sem pixel | OUTCOME_TRAFFIC | LINK_CLICKS ou LANDING_PAGE_VIEWS | WEBSITE |
| Impulsionar post / prova social | OUTCOME_ENGAGEMENT | POST_ENGAGEMENT | ON_POST |
| Alcance local, lembrança de marca | OUTCOME_AWARENESS | REACH | (nenhum) |
| Instalação de app | OUTCOME_APP_PROMOTION | APP_INSTALLS | (precisa de app_id/loja) |

Quando o cliente só tem WhatsApp e não tem site nem pixel, o padrão é **Mensagens no WhatsApp**. Use Vendas ou Leads com pixel apenas se o evento estiver disparando; na dúvida, pergunte.

## 2. Estrutura (ABO × CBO)

- **Verba até ~R$ 50/dia ou teste de públicos:** **ABO**, verba em cada conjunto.
  - 2 a 3 conjuntos: Aberto/Advantage+, Interesses e Remarketing/Lookalike (este só quando existir público personalizado).
  - Use os mesmos criativos em todos, para comparar os públicos.
- **Verba maior, escala ou público já validado:** **CBO**, verba na campanha.
  - 1 a 2 conjuntos, sendo o principal com Advantage+ audience.
  - 3 a 6 criativos, e a Meta distribui.
- **Criativos por conjunto:** de 2 a 5. Com 1 só criativo, o aprendizado é pior; avise o usuário.
- **Verba mínima prática:** cerca de R$ 15/dia por conjunto. Abaixo disso, sugira reduzir o número de conjuntos.
- **Negócio local:** raio de 5 a 20 km em torno do endereço (`custom_locations` com latitude, longitude e radius em km). Para delivery ou cobertura de cidade, use a cidade. Faixa etária padrão: 18 a 65, salvo indicação do briefing.
- **Posicionamentos:** Advantage+ (automático) por padrão. Restrinja a Feed/Stories/Reels apenas se o criativo for de um único formato, como um vídeo vertical.
- **Lances:** `LOWEST_COST_WITHOUT_CAP`. Use custo-alvo apenas se o usuário pedir.

## 3. Nomenclatura (padrão sugerido)

Um padrão fixo ajuda a equipe a reconhecer a campanha no Gerenciador e permite que os relatórios agrupem por cliente e objetivo. Se o usuário já tiver um padrão próprio, use o dele.

**Campanha:** `[SIGLA] [OBJETIVO/DESTINO] [CLIENTE] [DD/MM] - descrição opcional`
- `[SIGLA]`: sigla da agência ou do anunciante. Pergunte uma vez e reutilize.
- `[OBJETIVO/DESTINO]`: objetivo da Meta abreviado, uma barra e o destino ou resultado esperado. Exemplos: `[ENG/VENDA]` (engajamento por mensagem para vender), `[ENG/VISITA]` (engajamento para visita ao perfil/loja), `[ENG/WPP]`, `[LEAD/FORM]`, `[LEAD/SITE]`, `[VENDAS/SITE]`, `[TRAF/SITE]`, `[ENG/POST]` e `[REC/ALCANCE]`. Na dúvida, mostre o nome no plano e deixe o usuário corrigir.
- `[CLIENTE]`: nome curto do cliente em maiúsculas, por exemplo `[PADARIA CENTRAL]`.
- `[DD/MM]`: data de criação.
- `- descrição`: opcional, para indicar teste ou variação (`- Teste de Novos Ads`).

**Conjunto:** `[00] [Temperatura] [Público] [Gênero] [Idade] [Posicionamentos]`
- A numeração começa em `[00]` e segue com `[01]`, `[02]`…
- Temperatura: `[Frio]` (público novo), `[Morno]` (envolvimento/visitantes) ou `[Quente]` (clientes/remarketing).
- Público: `[Aberto]`, `[Interesses]`, `[LAL 1%]`, `[Envolvimento 60D]` etc.
- Gênero: `[Todos]`, `[Homens]` ou `[Mulheres]`. Idade: `[18/55]`.
- Posicionamentos: `[Stories,Feed,Reels]` ou `[Advantage+]`.

**Anúncio:** `00 Ad - Nome do criativo`
- A numeração começa em `00`, por conjunto: `00 Ad - Pão de Fermentação Natural`, `01 Ad - Café da Manhã`.

Exemplo completo:
```
[AG] [ENG/VENDA] [PADARIA CENTRAL] [17/11] - Teste de Novos Ads
  [00] [Frio] [Aberto] [Todos] [18/55] [Stories,Feed,Reels]
    00 Ad - Pão de Fermentação Natural
    01 Ad - Café da Manhã
```

## 4. Textos

Quando você escrever os textos, faça assim:
- **texto principal:** gancho na primeira linha, benefício, prova e CTA, com até ~125 caracteres visíveis;
- **título:** até ~40 caracteres;
- português do Brasil com acentuação correta (ou o idioma do público);
- nada de promessa enganosa nem de atributo pessoal ("você está acima do peso?"), que a política da Meta reprova.

Mostre os textos no plano antes de criar.

## 5. O que nunca fazer sem pedir

- Ativar campanhas.
- Aumentar a verba de algo já rodando.
- Mexer em campanhas que não foram criadas nesta conversa, exceto pausar ou arquivar a pedido.
- Usar categoria especial (crédito, emprego, moradia, política) sem confirmar. Se o negócio se encaixar numa delas, `special_ad_categories` é obrigatório e limita a segmentação.
