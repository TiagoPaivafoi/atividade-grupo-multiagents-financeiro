# Atividade em Grupo — Multiagents Financeiro

Fluxo de atendimento multiagentes construído no n8n para a atividade da Aula 18.

## Entrega

- **Arquivo do fluxo:** `Atividade em Grupo - Multiagents - Financeiro.json`
- **Workflow no n8n:** https://tiagopaiva93.app.n8n.cloud/workflow/pBBouIY8JJOshBOn
- **Chat público de teste:** https://tiagopaiva93.app.n8n.cloud/webhook/37407d04-00aa-4dc8-bd6b-2167ef0e14fb/chat
- **Planilha usada:** aba `Planos` da planilha compartilhada durante a configuração.

## O que o fluxo faz

1. Recebe solicitações pelo chat do n8n.
2. O nó **Agente Orquestrador** faz a triagem para os caminhos FINANCEIRO, TÉCNICO ou COMERCIAL.
3. O nó **Roteador (Switch)** encaminha cada categoria ao especialista correspondente.
4. O caminho FINANCEIRO atende dúvidas sobre boletos, notas fiscais e reembolsos com o Google Gemini.
5. A resposta do especialista passa pelo **Agente Revisor de Qualidade** antes de voltar ao usuário.
6. Solicitações fora das categorias seguem pelo caminho de fallback.

## Teste registrado

Foi testada uma solicitação de segunda via de boleto. A execução terminou com sucesso e o histórico do n8n registrou o caminho FINANCEIRO → Especialista Financeiro → Revisor de Qualidade.

## Como importar

1. No n8n, crie ou abra um workflow e escolha **Importar de arquivo**.
2. Selecione o JSON deste repositório.
3. Associe as credenciais do Google Gemini e do Google Sheets na instância n8n; as chaves secretas não são incluídas no arquivo exportado.
4. Confira a aba `Planos`, salve e teste o fluxo.
5. Ative o workflow para disponibilizar o chat de produção.

## Segurança e acesso

Este repositório é **público**. As credenciais permanecem configuradas na instância n8n e não foram incluídas no JSON. Convites de edição foram enviados a três colegas e aguardam aceite.
