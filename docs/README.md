# API do Clixx CRM

A API do Clixx permite integrar o CRM a chatbots, automações e sistemas próprios, usando ferramentas como WhatsApp, n8n e Zapier.

## URL base

```
https://app.clixx.com.br/api
```

Todas as respostas são em JSON.

{% hint style="info" %}
Para **enviar mensagens de WhatsApp** a partir do seu sistema, use a [API-Service](api-service/README.md). Ela tem URL e token próprios, gerados em **Configurações > API-Service**.
{% endhint %}

## O que você pode fazer

| Recurso | Para quê |
| --- | --- |
| [Formulários](referencia/formularios.md) | Listar formulários ativos e gerar links de WhatsApp |
| [Inscrições](referencia/inscricoes.md) | Criar, consultar e atualizar inscrições |
| [Leads](referencia/leads.md) | Consultar leads e movê-los no pipeline |
| [Negócios](referencia/negocios.md) e [propostas](referencia/propostas.md) | Gerenciar oportunidades de cada lead |
| [Messenger](referencia/messenger.md) | Guardar o estado da conversa de um chatbot |
| [Relatórios](referencia/relatorios.md) | Ler origens, metas, kanban e negócios |
| [Tickets](referencia/tickets.md) | Listar os tickets do Atendimento e ler as conversas |

## Primeiros passos

1. No Clixx, abra **Configurações > API** e gere seu token.
2. Faça sua primeira chamada:

```bash
curl https://app.clixx.com.br/api/form \
  -H "Authorization: Bearer SEU_TOKEN"
```

## Como encontrar os IDs

| Você precisa de | Onde encontrar |
| --- | --- |
| ID do negócio | [Listar negócios](referencia/negocios.md) |
| ID do lead | [Listar negócios](referencia/negocios.md), [Listar inscrições](referencia/inscricoes.md) ou [Buscar lead](referencia/leads.md) pelo celular |
| ID da inscrição | [Listar inscrições](referencia/inscricoes.md) |
| Hash do formulário | [Listar formulários](referencia/formularios.md) |
| Número do ticket | [Listar tickets](referencia/tickets.md), ou no Atendimento, onde aparece como **#123** |

Veja também [Autenticação](guias/autenticacao.md) e [Erros e limites](guias/erros-e-limites.md).
