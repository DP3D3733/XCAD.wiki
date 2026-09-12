## Buscar OS (Ordem de Serviço)

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a Central de Atendimento e Despacho (CAD) do Sentry.
2. **Construção da Interface:** A função [`cad.js:criarBotaoVisualizarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L12-L94) gera o botão e o modal da OS, chamando [`cad.js:criarTabelaOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L224-L384) para estruturar a tabela e [`cad.js:buscarNumerosOSCadastradas()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L386-L422) para popular o seletor.
3. **Seleção:** O usuário clica no botão e escolhe uma OS no seletor.
4. **Montagem dos Dados:** A função [`cad.js:montarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L122-L222) executa as consultas necessárias:
   * Busca as atividades da OS via [`sentry.js:buscarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L207-L231).
   * Detalha cada atividade via [`sentry.js:buscarAtividadeProgramada()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L113-L127).
   * Mapeia as guarnições via [`cad.js:buscarGuarnicoes()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L424-L455).
   * Checa o cumprimento via [`cad.js:buscarAtendimentoAtividadeProgramada()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L457-L471) e popula a tabela.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Criar Botão/Modal | [`cad.js:criarBotaoVisualizarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L12-L94) |
| **2** | Estruturar Tabela | [`cad.js:criarTabelaOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L224-L384) |
| **3** | Popular Seletor | [`cad.js:buscarNumerosOSCadastradas()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L386-L422) |
| **4** | Processar OS | [`cad.js:montarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L122-L222) |
| **5** | Consultar Atividades | [`sentry.js:buscarOS()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L207-L231) |
| **6** | Detalhar Atividades | [`sentry.js:buscarAtividadeProgramada()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L113-L127) |
| **7** | Guarnições Ativas | [`cad.js:buscarGuarnicoes()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L424-L455) |
| **8** | Verificar Cumprimento | [`cad.js:buscarAtendimentoAtividadeProgramada()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L457-L471) |

```mermaid
graph TD
    A[Acesso ao CAD] --> B["cad.js:criarBotaoVisualizarOS()"]
    B --> C["cad.js:criarTabelaOS()"]
    B --> D["cad.js:buscarNumerosOSCadastradas()"]
    D -->|Seleção da OS| E["cad.js:montarOS()"]
    E --> F["sentry.js:buscarOS()"]
    F --> G["sentry.js:buscarAtividadeProgramada()"]
    G --> H["cad.js:buscarGuarnicoes()"]
    H --> I["cad.js:buscarAtendimentoAtividadeProgramada()"]
```