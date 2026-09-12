### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela de Novo Atendimento. A função [`atendimento.js:tratarModelos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L109-L114) é chamada:
2. **Buscar Modelos Salvos:** [`atendimento.js:buscarModelos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L188-L201) busca os modelos já salvos.
3. **Botão de Salvar Novo Modelo:** [`atendimento.js:inserirBotaoSalvarModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L144-L156) insere um botão no topo da página que ao clicar aciona a função [`atendimento.js:montarObjetoModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L158-L175):
    * Monta um objeto com os dados inseridos nos campos da tela;
    * Limpa e formata esse objeto com [`atendimento.js:limparObjetoModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L177-L186); e
    * Salva dentro do próprio Sentry com [`atendimento.js:salvarModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L203-L235)
4. **Verificação:** Verifica se já há modelos salvos. Caso não, encerra o fluxo.
5. **Seletor de Modelos:** [`atendimento.js:inserirSelectModelos(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L116-L139) insere o seletor de modelos.
6. **Inserir Modelo:** Quando o usuário seleciona um modelo no select, a função [`atendimento.js:selecionarModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L237-L278) é disparada. Ela vai inserir no formulário os dados do modelo.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Inicialização | [`atendimento.js:tratarModelos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L109-L114) |
| **2** | Buscar Modelos Salvos |[`atendimento.js:buscarModelos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L188-L201) |
| **3** | Botão de Salvar Novo Modelo | [`atendimento.js:inserirBotaoSalvarModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L144-L156) |
| **4** | Verificação | Verificar modelos salvos |
| **5** | Seletor de Modelos | [`atendimento.js:inserirSelectModelos(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L116-L139) |
| **6** | Inserir Modelo | [`atendimento.js:selecionarModelo(...)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L237-L278) |

```mermaid
graph TD
    A[Acesso à Tela de Novo Atendimento] --> B["atendimento.js:tratarModelos()"]
    B --> C["atendimento.js:buscarModelos()"]
    C --> D["atendimento.js:inserirBotaoSalvarModelo()"]
    D --> |Usuário clica no botão| E["atendimento.js:limparObjetoModelo(...)"]
    E --> F["atendimento.js:salvarModelo(...)"]
    C --> G[Verificação de modelos salvos]
    G --> |Há modelos| H["atendimento.js:inserirSelectModelos(...)"]
    H --> I["atendimento.js:selecionarModelo(...)"]
    G --> |Não há modelos| J[Encerra o fluxo]
```
