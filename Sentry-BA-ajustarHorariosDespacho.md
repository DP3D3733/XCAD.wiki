## Assistente de Correção de Horários de BA

### Fluxo de Execução

1. **Inicialização:** O usuário acessa um BA pendente de aprovação.
2. **Construção da Interface:** A função [`ba.js:inserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) insere os horários relativos à ocorrência em tela buscados pela função [`ba.js:buscarDespacho(somenteHorarios)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L120-L152) e formatados pela função [`ba.js:formatarDataHora(iso)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L154-L169) em uma linha abaixo da linha dos horários presentes no BA com o intuito de o corretor verificar a necessidade de adequação.
3. **Inserção de Botões e Horários:** [`ba.js:inserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) também insere dois botões em cada horário.
4. **Substituir horário no despacho:** O botão com o símbolo ⬆️ chama a função [`ba.js:substituirHorarioDespacho(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L241-L262) que:
    * Insere o horário e o campo a ser alterado (despacho, inicial ou término) no `localStorage`;
    * Cria um Iframe que iniciliza a tela de edição de despacho;
    * Nessa tela de edição a função [`despacho.js:iniciarEscutaInserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L68-L94) percebe o horário inserido no `localStorage` e atualiza o campo correspondente;
    * [`ba.js:inserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L210-L238) atualiza os horários visíveis na tela do BA e fecha o Iframe.
4. **Substituir horário no BA:** O botão com o símbolo ⬇️ chama a função [`ba.js:substituirHorarioBA(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L264-L301) que coleta o horário correto e insere um texto de correção padronizado na caixa de texto da correção.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Construção da Interface | [`ba.js:inserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) |
| **2** | Inserção de Botões e Horários | [`ba.js:inserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) |
| **3** | Substituir horário no despacho | [`ba.js:substituirHorarioDespacho(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L241-L262) |
| **4** | Substituir horário no BA | [`ba.js:substituirHorarioBA(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L264-L301) |

```mermaid
graph TD
    A[Acesso ao BA] --> B["ba.js:inserirHorariosDespacho()"]
    B --> C["ba.js:buscarDespacho(somenteHorarios)"]
    C --> D["ba.js:formatarDataHora(iso)"]
    D --> |Usuário clica num botão com ⬆️| E["ba.js:substituirHorarioDespacho(botao)"]
    E --> F["Dados inseridos no localStorage"]
    F --> G["despacho.js:iniciarEscutaInserirHorariosDespacho()"]
    G --> I["ba.js:inserirHorariosDespacho()"]
    D --> |Usuário clica num botão com ⬇️| J["ba.js:substituirHorarioBA(botao)"]
```