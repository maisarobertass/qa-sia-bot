# Casos de Teste — SIA Bot

## 1. Cenários em BDD (Gherkin)

```gherkin

Funcionalidade: Operação e consulta técnica no SIA Bot

  Cenário: Inicializar o bot e visualizar o menu principal
    Dado que o usuário acessa o chat do SIA Bot no Telegram
    Quando envia o comando "/start"
    Então o bot deve exibir a mensagem de boas-vindas com instruções de uso
    E apresentar o teclado interativo com as opções de atendimento

  Cenário: Listar códigos de erro cadastrados via botão do menu
    Dado que a tabela "public.erros" no Supabase possui 5 registros ativos ("E01" a "E05")
    Quando o usuário seleciona a opção "Erros" no menu
    Então o bot deve listar os 5 códigos e nomes dos erros cadastrados no banco

  Cenário: Iniciar fluxo de registro de novo chamado
    Dado que o usuário está no menu principal do SIA Bot
    Quando seleciona a opção "Novo Chamado"
    Então o bot deve iniciar o assistente passo a passo solicitando o título do chamado
```

## 2. Matriz de Execução Tabular

| ID | Cenário / Título | Passo a Passo | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **CT-001** | Inicialização do bot (`/start`) | 1. Abrir chat do SIA Bot.<br>2. Enviar `/start`. | `/start` | Exibe saudação *"Olá, Roberta! Eu sou o SIA..."* e exibe os 8 botões do menu. | Saudação e teclado exibidos conforme esperado. | Pass |
| **CT-002** | Listagem de erros via botão `Erros` | 1. Clicar no botão `Erros` no teclado do bot. | Clique em `Erros` | Exibe a lista com os 5 registros (`E01` a `E05`) vindos do Supabase. | Bot retornou *"Nenhum erro cadastrado."* apesar de haver 5 registros ativos no banco (`BUG-001`). | Fail |
| **CT-003** | Início do fluxo `Novo Chamado` | 1. Clicar no botão `Novo Chamado`. | Clique em `Novo Chamado` | Inicia coleta guiada informando opção de cancelar e etapa `1/5`. | Exibiu *"Novo registro de chamado... 1/5 — Informe o título do chamado:"*. | Pass |
| **CT-004** | Consulta de erro usando comando `/erro` | 1. Digitar `/erro E01` no chat.<br>2. Enviar mensagem. | `/erro E01` | Retorna diagnóstico do erro `E01` (*Falha de comunicação Modbus/RS-485*) ou orienta o formato sem barra. | Bot não enviou nenhuma resposta no chat (`BUG-002`). | Fail |
| **CT-005** | Exibição de instruções de uso | 1. Verificar orientações na tela inicial do bot. | `/start` | Informa exemplos claros de entrada (`E01`, `P101`, nome de instalação). | Instruções exibidas claramente na mensagem inicial. | Pass |