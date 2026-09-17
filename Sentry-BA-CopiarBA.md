## Copiar Boletim de Atendimento P/ Área de Transferência

### Fluxo de Execução

1. **Inicialização:** O usuário acessa um Boletim de Atendimento do Sentry.
2. **Injeção do Botão:** A função [`ba.js:inserirBotaoCopiarParaCad()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L552-L559) insere um botão com ação de cópia no cantosuperior direito.
3. **Ação de Cópia:** Ao clicar no botão, a função [`ba.js:copiarParaCad(botaoCopiarParaCad)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L561-L594):
    * consulta os dados via [`sentry.js:buscarBA(id)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L323-L335);
    * cria um objeto com os dados do BA;
    * formata o objeto e escreve no clipboard do usuário com [`ba.js:inserirNaAreaDeTransferencia(texto)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L596-L603).

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Injeção no Menu | [`ba.js:inserirBotaoCopiarParaCad()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L552-L559) |
| **2** | Acionamento | [`ba.js:copiarParaCad(botaoCopiarParaCad)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L561-L594) |
| **3** | Consulta do Boletim | [`sentry.js:buscarBA(id)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L323-L335) |
| **4** | Cópia P/ Área de Transferência | [`ba.js:inserirNaAreaDeTransferencia(texto)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L596-L603) |

```mermaid
graph TD
    A[Acesso ao BA] --> B["ba.js:inserirBotaoCopiarParaCad()"]
    B -->|Clique no botão| C["ba.js:copiarParaCad(botaoCopiarParaCad)"]
    C --> D["sentry.js:buscarBA(id)"]
    D --> E["ba.js:inserirNaAreaDeTransferencia(texto)"]
```