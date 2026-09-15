## Assistente de Correção de Naturezas de BA

### Fluxo de Execução

1. **Inicialização:** O usuário acessa um BA pendente de aprovação.
2. **Construção da Interface:** A função [`ba.js:gerarBotaoInserirOutraNatureza()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) gera um seletor que é abastecido pela função [`ba.js:baixarNaturezas()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L59-L92) com todas as naturezas passíveis de escolha.
3. **Seleção:** O usuário altera o seletor selecionando as naturezas que achar conveniente para aquele BA. A seleção dispara a função [`ba.js:alterarNaturezas(naturezasSelecionadas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L94-L118).
4. **Montagem do Texto de Correção:** A função [`ba.js:alterarNaturezas(naturezasSelecionadas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L94-L118) quais naturezas corretas conforme a seleção do usuário e escreve no campo de texto de correção o texto padrão.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Construção da Interface | [`ba.js:gerarBotaoInserirOutraNatureza()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L9-L57) |
| **2** | Seleção |  |
| **3** | Montagem do Texto | [`ba.js:alterarNaturezas(naturezasSelecionadas)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L94-L118) |

```mermaid
graph TD
    A[Acesso ao BA] --> B["ba.js:gerarBotaoInserirOutraNatureza()"]
    B --> C["ba.js:baixarNaturezas()"]
    C --> |Usuário seleciona naturezas| D["ba.js:alterarNaturezas(naturezasSelecionadas)"]
```