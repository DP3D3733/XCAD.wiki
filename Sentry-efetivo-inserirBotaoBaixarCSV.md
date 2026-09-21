## Download da lista de efetivo em CSV

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela de efetivo.
2. **Construção da Interface:** A função [`efetivo.js:insereBotaoBaixarCSV()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L84-L98) gera um botão que ao ser clicado:
3. **Criar CSV:** coleta os dados da tabela de efetivo e transforma em CSV com a função [`efetivo.js:criarCSV(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L156-L175); e
4. **Baixar CSV:** baixa o csv gerado com [`efetivo.js:baixarCSVExcel(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L140-L154).

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Construção da Interface | [`efetivo.js:insereBotaoBaixarCSV()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L84-L98) |
| **2** | Criar CSV | [`efetivo.js:criarCSV(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L156-L175) |
| **3** | Baixar CSV | [`efetivo.js:baixarCSVExcel(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L140-L154) |

```mermaid
graph TD
    A[Acesso ao Efetivo] --> B["efetivo.js:insereBotaoBaixarCSV()"]
    B |Usuário clica no botão| --> C["efetivo.js:criarCSV(...)"]
    C --> D["efetivo.js:baixarCSVExcel(...)"]
```