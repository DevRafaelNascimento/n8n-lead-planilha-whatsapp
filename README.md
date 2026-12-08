# n8n: lead do site → Google Sheets → aviso no WhatsApp

Automação pronta para importar no [n8n](https://n8n.io). Ela recebe o contato que chega pelo formulário do site, organiza os dados, salva numa planilha e avisa o dono do negócio no WhatsApp na hora. Assim nenhum lead fica esquecido.

```
Formulário do site ──▶ Webhook ──▶ Normaliza ──▶ Lead válido? ──sim──▶ Google Sheets ──▶ WhatsApp ──▶ Responde OK
                                                     │
                                                     └──não──▶ Responde erro (400)
```

## O que ela faz

- **Recebe** os dados por um webhook `POST /novo-lead`, que funciona com qualquer site ou formulário.
- **Normaliza:** tira espaços, deixa o e-mail em minúsculas, mantém só os números do telefone e adiciona o 55 do Brasil.
- **Valida:** exige nome e telefone com DDD. Se faltar algo, devolve um erro claro para o formulário.
- **Salva** uma linha na planilha com data e hora de Brasília e status "Novo".
- **Avisa** o dono do negócio no WhatsApp pela API oficial (WhatsApp Cloud API).
- **Responde** ao site com uma mensagem de confirmação para o visitante.

## Como usar

1. No n8n: **Workflows › Import from File** e escolha o `workflow.json`.
2. Crie uma planilha com uma aba **Leads** e as colunas `Data, Nome, Telefone, E-mail, Mensagem, Origem, Status`.
3. No nó **Salva na planilha**: conecte sua credencial do Google e cole o ID da planilha.
4. No nó **Avisa no WhatsApp**: crie uma credencial *Header Auth* com `Authorization: Bearer SEU_TOKEN` da WhatsApp Cloud API.
5. Defina as variáveis de ambiente do n8n:
   - `WHATSAPP_PHONE_NUMBER_ID`: ID do número na Meta
   - `WHATSAPP_NUMERO_DONO`: número que recebe os avisos (ex.: `5511999999999`)
6. Ative o workflow e aponte o formulário para a URL do webhook.

### Exemplo de envio

```bash
curl -X POST https://SEU-N8N/webhook/novo-lead \
  -H "Content-Type: application/json" \
  -d '{"nome":"Maria Souza","telefone":"(11) 98888-7777","email":"maria@exemplo.com","mensagem":"Quero um orçamento","origem":"landing page"}'
```

> **Observação:** pela regra da Meta, mensagem de texto livre só chega a quem falou com o número da empresa nas últimas 24 h. Para avisos ao dono, basta ele mandar um "oi" para o número uma vez por dia, ou trocar o envio por um *template* aprovado. Também dá para trocar esse nó por Evolution API, Z-API ou Telegram.

## Ideias de extensão

Resposta automática ao lead no WhatsApp, distribuição entre vendedores (round-robin), envio para CRM (Pipedrive, RD Station, HubSpot) e relatório diário de leads.
