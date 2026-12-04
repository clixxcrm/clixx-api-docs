# Tickets

Conversas dos tickets do Atendimento, somente para leitura.

O token só abre tickets da empresa dona dele. Um ticket de outra empresa responde `404`, com a mesma mensagem de um ticket que não existe.

## Ler conversa do ticket

`GET https://app.clixx.com.br/api/v1/tickets/{id}/conversa`

Retorna a conversa inteira do ticket em JSON: dados do contato, lead vinculado, situação do atendimento e todas as mensagens, da mais antiga para a mais recente.

Vale para tickets de WhatsApp (API Oficial e WhatsApp Lite), Chat do site, Mercado Livre e OLX. Tickets de Instagram Direct e Messenger ainda não estão disponíveis nesta rota.

A resposta não traz link para baixar mídias, só o tipo e o nome do arquivo. Mensagens apagadas ficam de fora. As datas vêm no formato ISO 8601, com o fuso horário.

**Campos do ticket**

| Campo | Descrição |
| --- | --- |
| `canal` | `oficial` (API Oficial), `uazapigo`, `evolution` ou `evolutiongo` (WhatsApp Lite), `webchat` (Chat do site), `mercadolivre` ou `olx`. |
| `contato` | Dados do lead vinculado. Sem lead, traz o nome e o telefone do ticket, e os demais campos vêm `null`. |
| `lead` | Lead vinculado ao ticket, ou `null` quando não há lead. |
| `atendimento.status` | `pendente` (aguardando atendente), `aberto` ou `fechado`. |
| `atendimento.atendente` | Nome do responsável pelo ticket, ou `null`. |

**Remetente de cada mensagem**

| Valor | Quem enviou |
| --- | --- |
| `cliente` | O contato. |
| `atendente` | Um usuário da empresa. Vem com o campo `atendente` (nome). |
| `automatico` | Envio sem usuário: chatbot, agente de IA, mensagem de ausência ou modelo de disparo. |
| `nota_interna` | Nota interna do ticket. O contato não vê. Vem com o campo `atendente`. |

**Tipo e texto de cada mensagem**

| Tipo | O que vem em `texto` |
| --- | --- |
| `text` | O texto da mensagem. |
| `image`, `video`, `document`, `sticker` | A legenda, quando houver. O nome do arquivo vem em `arquivo`. |
| `audio` | A transcrição, quando já foi feita no Atendimento. Sem transcrição, vem `[áudio sem transcrição]`. |
| `template` | O texto do modelo. Sem texto salvo, vem `[modelo: nome_do_modelo]`. |
| `location`, `contacts` | O conteúdo salvo da localização ou do contato. |
| `note` | O texto da nota interna. |

### Parâmetros

| Nome | Onde | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- | --- |
| `id` | URL | integer | Sim | Número do ticket, que aparece como **#123** no Atendimento. |

### Exemplo

```bash
curl -X GET "https://app.clixx.com.br/api/v1/tickets/123/conversa" \
  -H "Authorization: Bearer SEU_TOKEN"
```

### Resposta (200)

```json
{
  "success": true,
  "conversa_id": 123,
  "canal": "oficial",
  "contato": {
    "nome": "Maria Souza",
    "telefone": "5511988887777",
    "email": "maria@exemplo.com",
    "cidade": "São Paulo",
    "estado": "SP"
  },
  "lead": {
    "id": 456,
    "etapa_funil": "Negociação",
    "etiquetas": [
      "Cliente novo",
      "Plano anual"
    ],
    "valor_estimado": 1500,
    "origem": "facebook"
  },
  "atendimento": {
    "status": "aberto",
    "atendente": "Carlos Lima",
    "aberta_em": "2026-12-02T09:14:03-03:00"
  },
  "total_mensagens": 4,
  "mensagens": [
    {
      "data": "2026-12-02T09:14:03-03:00",
      "remetente": "cliente",
      "tipo": "text",
      "texto": "Olá, quero saber o valor do plano anual."
    },
    {
      "data": "2026-12-02T09:14:05-03:00",
      "remetente": "automatico",
      "tipo": "text",
      "texto": "Oi, Maria! Já vou te passar para um atendente."
    },
    {
      "data": "2026-12-02T09:20:41-03:00",
      "remetente": "atendente",
      "atendente": "Carlos Lima",
      "tipo": "document",
      "arquivo": "proposta-plano-anual.pdf",
      "texto": "Segue a proposta."
    },
    {
      "data": "2026-12-02T09:21:10-03:00",
      "remetente": "nota_interna",
      "atendente": "Carlos Lima",
      "tipo": "note",
      "texto": "Cliente pediu desconto à vista."
    }
  ]
}
```

### Erros

| Código | Descrição |
| --- | --- |
| `401` | Token ausente ou inválido. |
| `403` | Assinatura bloqueada. |
| `404` | Ticket não encontrado. Vale também para ticket de outra empresa. |
| `422` | `id` inválido: precisa ser um número inteiro maior que zero. |
