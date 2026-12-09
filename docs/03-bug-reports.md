# Relatório de Defeitos (Bug Reports)

## BUG-001 — Listagem de erros retorna "Nenhum erro cadastrado" com 5 registros ativos no Supabase

* **Caso de Teste Relacionado:** `CT-002`
* **Severidade:** Alta (Funcionalidade principal indisponível)
* **Prioridade:** Alta
* **Status:** Aberto (Aguardando correção)
* **Ambiente:** Telegram Desktop | Python 3.12 | Supabase REST API

### Descrição
Ao acionar o botão `Erros` no menu principal, o bot consulta a tabela `public.erros` via endpoint REST (`/rest/v1/erros?order=codigo.asc`) e retorna a mensagem `"Nenhum erro cadastrado."`, embora a tabela possua 5 registros técnicos válidos (`E01` a `E05`) persistidos no banco de dados e políticas de RLS configuradas.

### Massa de Dados Existente no Banco (`public.erros`)
* `E01` — Falha de comunicação Modbus/RS-485 (`critico`)
* `E02` — Sobrecorrente na saída do inversor (`critico`)
* `E03` — Nível baixo no reservatório de sucção (`aviso`)
* `E04` — Temperatura elevada no painel elétrico (`aviso`)
* `E05` — Bateria do CLP/Datalogger com carga baixa (`info`)

### Passos para Reproduzir
1. Iniciar sessão no SIA Bot enviando `/start`.
2. Clicar no botão `Erros` no teclado interativo.

### Resultado Atual
O bot responde: `Nenhum erro cadastrado.`

### Resultado Esperado
O bot deve listar os 5 códigos e descrições cadastrados na tabela `public.erros` (`E01` a `E05`).

### Análise Técnica Preliminar (Causa Raiz Provável)
Incompatibilidade no formato da chave de autenticação `SUPABASE_KEY` no arquivo `.env` de execução (chaves `sb_secret_` / `sb_publishable_` no cabeçalho `Authorization: Bearer`) ou apontamento de ambiente fazendo com que a requisição `httpx` receba retorno vazio `[]`.

### Evidências
* **Resposta no Telegram:** `![Evidência Telegram](evidencias/Evidência 2.1 — Falha de Leitura na Listagem de Erros.png)`
* **Registros no Supabase:** `![Evidência Supabase](evidencias/Evidência 2.2 — Falha de Leitura na Listagem de Erros.png)`

## BUG-002 — Comando `/erro E01` ignorado silenciosamente sem feedback ao usuário

* **Caso de Teste Relacionado:** `CT-004`
* **Severidade:** Baixa (Usabilidade / UX)
* **Prioridade:** Média
* **Status:** Aberto
* **Ambiente:** Telegram Desktop | Python 3.12

### Descrição
Embora o bot instrua o usuário a digitar apenas o código (`E01`), usuários habituados a comandos de Telegram tendem a enviar `/erro E01`. Quando enviado com o prefixo `/erro`, o bot não possui `CommandHandler` registrado e não fornece nenhuma resposta ou orientação.

### Passos para Reproduzir
1. Abrir o chat do SIA Bot.
2. Enviar a mensagem `/erro E01`.

### Resultado Atual
Nenhuma mensagem é retornada pelo bot.

### Resultado Esperado
O bot deve processar o parâmetro `E01` (*Falha de comunicação Modbus/RS-485*) ou responder informando que o código deve ser enviado sem a barra `/erro`.