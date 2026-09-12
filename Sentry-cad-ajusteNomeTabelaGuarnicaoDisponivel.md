## Ajustar o nome das equipes disponíveis

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a Central de Atendimento e Despacho (CAD) do Sentry, abre o modal de um atendimento e clica no botão Listar.
2. **Ajuste de Texto:** A função [`cad.js:ajustarNomeGuarniçãoTabelaGuarnicoesDisponiveis()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1137-L1179):
    * captura o prefixo de cada guarnição na tabela que aparecerá;
    * busca por esse prefixo na tabela de OS gerada em outro momento; e
    * altera o texto visível da guarnição trocando o prefixo pelo nome.