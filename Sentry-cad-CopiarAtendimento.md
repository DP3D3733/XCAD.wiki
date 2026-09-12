## Copiar Atendimento P/ Área de Transferência

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a Central de Atendimento e Despacho (CAD) do Sentry.
2. **Injeção do Botão:** A função [`cad.js:inserirBotaoCopiarAtendimento()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L473-L487) insere uma ação de cópia no menu de contexto dos atendimentos.
3. **Ação de Cópia:** Ao clicar no botão, a função [`cad.js:copiarAtendimentoParaWhatsApp()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L819-L889) consulta os dados via [`sentry.js:buscarAtendimento()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L308-L321), formata o texto e escreve no clipboard do usuário.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Injeção no Menu | [`cad.js:inserirBotaoCopiarAtendimento()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L473-L487) |
| **2** | Disparo da Cópia | [`cad.js:copiarAtendimentoParaWhatsApp()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L819-L889) |
| **3** | Consulta do Atendimento | [`sentry.js:buscarAtendimento()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L308-L321) |

```mermaid
graph TD
    A[Acesso ao CAD] --> B["cad.js:inserirBotaoCopiarAtendimento()"]
    B -->|Clique no botão| C["cad.js:copiarAtendimentoParaWhatsApp()"]
    C --> D["sentry.js:buscarAtendimento()"]
    D --> E[Formatação & Área de Transferência]
```