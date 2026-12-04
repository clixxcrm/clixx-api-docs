# Erros e limites

## Códigos de resposta

| Código | Significado |
| --- | --- |
| `200` | Sucesso |
| `201` | Inscrição criada |
| `400` | JSON inválido ou sem dados para atualizar |
| `401` | Token ausente ou inválido |
| `403` | Assinatura bloqueada, Modo Negócios desativado ou requisição sem `User-Agent` |
| `404` | Registro não encontrado |
| `409` | Lead já inscrito no formulário |
| `422` | Dados ou filtros inválidos |
| `500` | Erro interno |

## Formato dos erros

A maioria dos erros traz uma mensagem em `error`:

```json
{
  "success": false,
  "error": "Pipeline não encontrado."
}
```

Nos erros de validação de inscrições e negócios, `errors` traz um item para cada campo:

```json
{
  "success": false,
  "errors": {
    "titulo": "Título é obrigatório."
  }
}
```

## User-Agent

Envie o cabeçalho `User-Agent` em todas as requisições. Sem ele, a requisição é barrada antes de chegar à API e a resposta é `403` com uma página HTML de bloqueio.

n8n, Postman, curl e a maioria das bibliotecas HTTP já enviam esse cabeçalho. O cURL do PHP não envia por padrão:

```php
curl_setopt($ch, CURLOPT_USERAGENT, 'MinhaIntegracao/1.0');
```

## Limite de requisições

Os endpoints `/v1/`, `/form` e `/inscricoes` aceitam até 60 requisições por minuto por IP. Acima disso, a resposta é uma página HTML de desafio em vez de JSON. Espere um pouco antes de tentar de novo.

Para percorrer muitas páginas, espere 1 segundo entre as chamadas. Por exemplo, para baixar todas as conversas em [Listar tickets](../referencia/atendimentos.md) com `mensagens=1`, que traz 20 tickets por página, 5.000 tickets levam 250 chamadas, uns 5 minutos.

{% hint style="info" %}
Quando a requisição é barrada pelo limite ou pela falta de `User-Agent`, a resposta não é JSON. Confira se o `Content-Type` é `application/json` antes de ler o corpo.
{% endhint %}

## CORS

A API aceita requisições de qualquer origem (`Access-Control-Allow-Origin: *`). Mesmo assim, não use o token em código de navegador.

## PUT bloqueado

Se o seu cliente HTTP não permitir `PUT`, use `POST` na mesma URL. Isso vale para `/webhook/leads/{id}`, `/inscricoes/{id}` e `/v1/negocios/{id}`.

## Valores em texto

Em negócios e propostas, os valores monetários vêm como texto, por exemplo `"1500.00"`. Converta para número antes de fazer contas. Nos relatórios, eles vêm como número.
