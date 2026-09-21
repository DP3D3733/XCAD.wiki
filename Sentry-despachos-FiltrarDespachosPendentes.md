## Filtrar Despachos Pendentes

### Fluxo de Execução

Função auxiliar para a funcionalidade descrita em ["Sentry-cad-ConsultaDespachoSemCad"](./Sentry-cad-ConsultaDespachoSemCad).

**Filtragem Automática:** A query `pendentes=true` na URL engatilha a execução da função [`ba.js:pesquisarNovosBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L446-L455), que seleciona o filtro "Pendentes" e executa a busca na página.