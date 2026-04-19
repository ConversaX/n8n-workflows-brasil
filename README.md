# n8n Workflows Brasil 🤖

Coleção de workflows n8n prontos para uso, focados no mercado brasileiro. Cobre automação de vendas, WhatsApp, IA e logística.

## Estrutura

```
.
├── vendas/          # Qualificação de leads, CRM, follow-up automático
├── whatsapp/        # Chatbots e notificações via Evolution API
├── ia/              # Integração com Claude, OpenAI, Gemini
├── logistica/       # Rastreamento, SLA, alertas de entrega
└── docs/            # Guias de instalação e configuração
```

## Pré-requisitos

- n8n >= 1.40 (self-hosted ou cloud)
- Node.js >= 20
- Conta Supabase (para workflows com banco de dados)
- Evolution API (para workflows WhatsApp)

## Como usar

1. Importe o arquivo `.json` do workflow desejado no n8n
2. Configure as credenciais indicadas no workflow
3. Ative e teste com o payload de exemplo incluído

## Workflows disponíveis

| Workflow | Categoria | Credenciais |
|---|---|---|
| `vendas/lead-qualifier.json` | Vendas | Supabase, Claude API |
| `whatsapp/onboarding-bot.json` | WhatsApp | Evolution API |
| `ia/document-summarizer.json` | IA | Claude API |
| `logistica/sla-alert.json` | Logística | Supabase, Slack |

## Contribuindo

PRs bem-vindos. Siga o padrão: um arquivo `.json` por workflow + um `README.md` na pasta descrevendo credenciais e payload de teste.

## Autor

**Everton Ponciano** — Automation Engineer  
[LinkedIn](https://www.linkedin.com/in/automa%C3%A7%C3%B5esn8n/) · [GitHub](https://github.com/ConversaX)
