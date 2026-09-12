## Notificação e Consulta de BAs Pendentes

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a Central de Atendimento e Despacho (CAD) do Sentry.
2. **Criação da Interface:** A função [`cad.js:inserirButtonNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L891-L923) adiciona um botão no canto superior direito da tela com um ícone de arquivo e um contador.
3. **Polling (Ciclo de Checagem):** É iniciado um intervalo contínuo de 10 segundos chamando a função [`cad.js:verificarNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L925-L955).
4. **Atualização do Contador:** 
   * A função faz requisição ao endpoint de BAs filtrando por "Pendentes".
   * Se houver BAs pendentes, exibe o botão e atualiza a quantidade no badge.
   * Se não houver BAs pendentes, oculta o botão.
5. **Ação do Usuário:** Ao clicar no botão, é aberta a URL `sentry.procempa.com.br/web/bos?pendentes=true`.
6. **Filtragem Automática:** A query `pendentes=true` na URL engatilha a execução da função [`ba.js:pesquisarNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L446-L455), que seleciona o filtro "Pendentes" e executa a busca na página.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Interface | [`cad.js:inserirButtonNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L891-L923) |
| **2** | Polling | [`cad.js:verificarNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L925-L955) |
| **3** | Busca | [`ba.js:pesquisarNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L446-L455) |

```mermaid
graph TD
    A[Acesso ao CAD] --> B["cad.js:inserirButtonNovosBAs()"]
    B --> C["Intervalo (10s)"]
    C --> D["cad.js:verificarNovosBAs()"]
    D -->|Possui Pendentes| E[Exibe botão com contador]
    D -->|Sem Pendentes| F[Oculta botão]
    E -->|Clique do Usuário| G[Abre URL com ?pendentes=true]
    G --> H["ba.js:pesquisarNovosBAs()"]
```