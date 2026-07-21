# 🤝 Contribuindo

Queremos seus workflows! Se tem automação interessante, compartilhe com a comunidade.

## 📤 Adicionando um novo workflow

### Pré-requisitos
- Workflow testado e funcional no n8n
- Credenciais usando variáveis (não hardcoded)
- Documentação clara

### Estrutura

```
vendas/seu-workflow/
├── workflow.json       # Arquivo exportado do n8n
├── README.md          # Documentação
├── payload.example.json # Payload de teste
└── credentials.env     # Variáveis necessárias
```

### Documentação (README.md)

```markdown
# Seu Workflow

## O que faz
[Descrição clara]

## Credenciais necessárias
- [ ] Supabase API Key
- [ ] Claude API Key

## Como usar
1. Importe o `workflow.json` no n8n
2. Configure as credenciais
3. Teste com o payload de exemplo

## Payload de exemplo
[JSON com exemplo real]

## Resultado esperado
[O que o workflow produz]
```

### Processo

1. Fork do repositório
2. Crie uma branch: `git checkout -b add/seu-workflow`
3. Adicione os arquivos na pasta correta
4. Commit: `git commit -m "feat: adiciona workflow de qualificação de leads"`
5. Push e abra um Pull Request

## 🔍 Review

Seu PR será revisado para:
- ✅ Funcionalidade (testamos localmente)
- ✅ Segurança (sem credenciais expostas)
- ✅ Documentação (clara e completa)
- ✅ Padrão (segue a estrutura do repo)

## ❓ Dúvidas?

Abra uma [discussion](https://github.com/ConversaX/n8n-workflows-brasil/discussions) para perguntar!