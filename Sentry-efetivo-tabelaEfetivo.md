## Customizar Tabela de Efetivo

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a lista de efetivo. A função [`efetivo.js:aguardaInicializacaoTabela()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L125-L133) é chamada. Ela aguarda a renderização da tabela de efetivo padrão do sistema para chamar a função [`efetivo.js:criarTabela(colunas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L302-L417).
2. **Criação de Tabela:** [`efetivo.js:criarTabela(colunas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L302-L417) cria a nova tabela com colunas customizáveis e filtráveis.
3. **Configurações salvas:** Busca no `localStorage` pelo registro `colunasEfetivo` que contém as colunas que o usuário selecionou em acesso anterior, caso haja já ajusta as colunas visíveis conforme o registro, caso não insere uma configuração padrão.
4.  **Atualizar rodapé:** Ao concluir a renderização da nova tabela, é chamada a função [`efetivo.js:atualizarFooter(tabela)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L419-L425) que fica monitorando constantemente e atualizando as informações referentes à contagem de resultados, etc.
5.  **Seletor de colunas:** Também é chamada a função [`efetivo.js:criarSeletorDeCampos(tabela, campos)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L183-L235) que cria um seletor onde o usuário define quais colunas serão visíveis na tabela. Ao alterar a seleção, [`efetivo.js:filtrarColunas(tabela, nomesDasColunas, colunas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L237-L300) exibe/esconde as colunas e salva no `localStorage` a configuração de exibição.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Inicialização | [`efetivo.js:aguardaInicializacaoTabela()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L125-L133) |
| **2** | Criação de tabela | [`efetivo.js:criarTabela(colunas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L302-L417) |
| **3** | Busca de configurações salvas | |
| **4** | Atualizar rodapé | [`efetivo.js:atualizarFooter(tabela)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L419-L425) |
| **5** | Injeção de Seletor de colunas | [`efetivo.js:criarSeletorDeCampos(tabela, campos)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L183-L235) |
| **6** | Usuário seleciona colunas | [`efetivo.js:filtrarColunas(tabela, nomesDasColunas, colunas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L237-L300) |

```mermaid
graph TD
    A[Acesso à Lista de Efetivos] --> B["efetivo.js:aguardaInicializacaoTabela()"]
    B --> C["efetivo.js:criarTabela(colunas)"]
    C --> |Existe uma configuração de colunas salva| D[Baixa a config e atualiza a visualização]
    C --> |Não Existe uma configuração de colunas salva| E[Insere uma configuração padrão]
    D --> F["efetivo.js:atualizarFooter(tabela)"]
    E --> F["efetivo.js:atualizarFooter(tabela)"]
    F --> G["efetivo.js:criarSeletorDeCampos(tabela, campos)"]
    G --> |Usuário seleciona colunas| H["efetivo.js:filtrarColunas(tabela, nomesDasColunas, colunas)"]
```