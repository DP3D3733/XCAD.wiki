## Copiar Despacho P/ Área de Transferência

### Fluxo de Execução

1. **Inicialização:** O usuário acessa um Despacho do Sentry.
2. **Injeção do Botão:** A função [`despacho.js:inserirBotaoCopiarParaCad()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L4-L13) insere um botão com ação de cópia no canto superior direito.
3. **Ação de Cópia:** Ao clicar no botão, a função [`despacho.js:copiarParaCad(botaoCopiarParaCad)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L15-L41):
    * coleta os dados necessários do formulário de despacho exibido;
    * um desses dados é a guarnição que atendeu, informação buscada pela função [`despacho.js:buscarGuarnicao(guarnicaoId)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L43-L66)
    * monta uma mensagem padronizada; e
    * escreve no clipboard do usuário.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Injeção no Menu | [`despacho.js:inserirBotaoCopiarParaCad()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L4-L13) |
| **2** | Acionamento | [`despacho.js:copiarParaCad(botaoCopiarParaCad)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L15-L41) |
| **3** | Coleta de dados |   |
| **4** | Busca a guarnição | [`despacho.js:buscarGuarnicao(guarnicaoId)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L43-L66)  |
| **5** | Cópia P/ Área de Transferência |  |

```mermaid
graph TD
    A[Acesso ao Despacho] --> B["despacho.js:inserirBotaoCopiarParaCad()"]
    B -->|Clique no botão| C["despacho.js:copiarParaCad(botaoCopiarParaCad)"]
    C --> D["Coleta de dados"]
    D --> E["despacho.js:buscarGuarnicao(guarnicaoId)"]
    E --> F["Cópia P/ Área de Transferência"]
```