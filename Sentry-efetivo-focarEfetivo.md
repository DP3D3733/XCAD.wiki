## Focar no Campo de Nome de Guerra

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela de efetivo.
2. **Construção da Interface:** A função [`efetivo.js:focarEfetivo()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/efetivo.js#L100-L123) inicia uma escuta que espera uma mensagem vinda do `content_script` com o tipo `focarEfetivo`.
3. **Focar no filtro de nome de guerra:** ao receber a mensagem, aguarda a tabela de efetivo terminar de renderizar e foca no filtro de nome de guerra.