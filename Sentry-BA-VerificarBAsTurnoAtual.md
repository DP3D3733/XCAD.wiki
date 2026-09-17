## Contar Produção de BAs no Turno Atual

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela da lista de Boletins de Atendimento.
2. **Acionamento:** A função [`ba.js:verificarBAsTurnoAtual()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L506-L542):
3. **Definição de tempo:** ajusta o intervalo de tempo para o turno atual;
4. **Busca de dados:** recebe o número dos BAs com [`ba.js:buscarNumeroBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L471-L504) e o conteúdo de cada BA com [`sentry.js:buscarBA(id)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L323-L335);
5. **Filtragem:** filtra os BAs mantendo somente aqueles com data de criação dentro turno atual; e
6. **Apresentação:** escreve na tela a quantidade.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Acionamento | [`ba.js:verificarBAsTurnoAtual()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L506-L542) |
| **2** | Definição de tempo |  |
| **3** | Busca de dados | [`ba.js:buscarNumeroBAs()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L471-L504) |
| **4** | Filtragem | |
| **5** | Apresentação | |

```mermaid
graph TD
    A[Acesso à lista de BA] --> B["ba.js:verificarBAsTurnoAtual()"]
    B --> C["Definição de tempo"]
    C --> D["ba.js:buscarNumeroBAs()"]
    D --> E["Filtragem e Apresentação"]
```