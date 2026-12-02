# Atividade em Grupo — Multiagents Financeiro

Fluxo de atendimento multiagentes construído no n8n para a atividade da Aula 18.

## Entrega

- **Arquivo do fluxo:** `Atividade em Grupo - Multiagents - Financeiro.json`
- **Workflow no n8n:** https://tiagopaiva93.app.n8n.cloud/workflow/pBBouIY8JJOshBOn
- **Chat público de teste:** https://tiagopaiva93.app.n8n.cloud/webhook/37407d04-00aa-4dc8-bd6b-2167ef0e14fb/chat
- **Planilha usada:** aba `Planos` da planilha compartilhada durante a configuração.

## O que o fluxo faz

1. Recebe a solicitação pelo chat do n8n.
2. O Agente de Triagem classifica a intenção para os caminhos FINANCEIRO, TÉCNICO ou COMERCIAL.
3. O nó Switch encaminha cada categoria ao especialista correspondente.
4. O caminho FINANCEIRO atende dúvidas sobre boletos, notas fiscais e reembolsos com o Google Gemini.
5. A resposta do especialista passa pelo Agente Revisor de Qualidade antes de voltar ao usuário.
6. Para uma categoria fora das opções, o fluxo segue pelo caminho de fallback para uma resposta segura e orientação adequada.

## Teste registrado

Foi testada uma solicitação de segunda via de boleto. A execução terminou com sucesso e o histórico do n8n registrou o caminho FINANCEIRO → Especialista Financeiro → Revisor de Qualidade.

## Como importar

1. No n8n, crie ou abra um workflow e escolha **Importar de arquivo**.
2. Selecione o JSON deste repositório.
3. Reassocie as credenciais do Google Gemini e do Google Sheets na própria instância n8n. O arquivo exportado não contém as chaves secretas.
4. Confira o nome da aba da planilha (`Planos`), salve e faça um teste no chat.
5. Ative o workflow para disponibilizar o chat de produção.

## Segurança e acesso

Este repositório foi criado como **privado**. Só pessoas com acesso concedido pelo proprietário conseguem ver o fluxo e a documentação. As credenciais permanecem guardadas na instância n8n e não foram incluídas no JSON.
