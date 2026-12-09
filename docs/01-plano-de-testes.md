# Plano de Testes — SIA Bot

**Analista de QA:** Roberta Maisa Silva Sousa  
**Sistema Testado:** SIA Bot (`sia-bot`) — Versão 1.0  
**Data do Ciclo:** Dezembro de 2026  

## 1. Objetivo

Validar as funcionalidades principais de atendimento técnico do SIA Bot no Telegram (inicialização, navegação por menu interativo, abertura de chamados e consulta de códigos de erro cadastrados no Supabase), garantindo que os dados persistidos no banco sejam exibidos corretamente ao operador.

## 2. Escopo

* **Incluído (In-Scope):**
  * Inicialização do bot e carregamento do teclado interativo (`/start`).
  * Listagem de códigos de erro via botão `Erros` e consulta direta por código (`E01` a `E05`).
  * Fluxo conversacional de abertura de registro (`Novo Chamado`).
  * Tratamento de comandos com prefixo (`/erro E01`).

* **Excluído (Out-of-Scope):**
  * Testes de carga/estresse simultâneo e disponibilidade dos servidores do Telegram.

## 3. Ambiente e Massa de Dados

### 3.1 Ambiente de Execução
* **Cliente:** Telegram Desktop (Windows 11)
* **Backend:** Python 3.12 (`python-telegram-bot`, `httpx`)
* **Banco de Dados:** Supabase (`public.erros` com 2 políticas de RLS configuradas)

### 3.2 Massa de Dados Cadastrada (`public.erros`)

| ID | Código | Nome | Causa | Severidade |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `E01` | Falha de comunicação Modbus/RS-485 | Cabo de dados desconectado, polaridade invertida ou ruído na linha | `critico` |
| 2 | `E02` | Sobrecorrente na saída do inversor | Obstrução mecânica no rotor da bomba ou rampa de aceleração curta | `critico` |
| 3 | `E03` | Nível baixo no reservatório de sucção | Sensor de nível atuado por falta de água na entrada da elevatória | `aviso` |
| 4 | `E04` | Temperatura elevada no painel elétrico | Falha no exaustor de ventilação ou filtro obstruído | `aviso` |
| 5 | `E05` | Bateria do CLP/Datalogger com carga baixa | Necessidade de substituição preventiva da bateria de backup | `info` |


## 4. Critérios de Aceitação (Saída)

* 100% dos casos de teste planejados executados.
* Evidências visuais anexadas na pasta `evidencias/`.
* Todos os defeitos bloqueantes ou funcionais registrados formalmente em `03-bug-reports.md` para correção pela equipe de desenvolvimento.