## Deixar somente o mapa visível

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela de Atendimento por meio de Iframe que faz parte de outra função. Esse script grava no `sessionStorage` o registro `associarLocal`. A função [`atendimento.js:deixarSoOMapaVisivel()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L4-L29) é chamada.
2. **Verificação:** Caso não haja o registro `associarLocal` na `sessionStorage`, encerra o fluxo.
3. **Limpeza de Tela:** Retira todos os elementos da tela que não sejam os campos relativos à seleção de local.
4. **Botões:** Insere os botões de Concluir Associação e Cancelar.
5. **Finalizar Associação:** O botão Concluir Associação chama a função [`atendimento.js:finalizarAssociarLocal()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L31-L50) que altera o registro `associarLocal` inserindo os dados do local e fechando o Iframe.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Inicialização | [`atendimento.js:deixarSoOMapaVisivel()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L4-L29) |
| **2** | Verificação | Verifica o registro  `associarLocal` |
| **3** | Limpeza de Tela | Retira elementos |
| **4** | Botões | Concluir Associação e Cancelar |
| **5** | Finalizar Associação | [`atendimento.js:finalizarAssociarLocal()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/atendimento.js#L31-L50) |

```mermaid
graph TD
    A[Acesso à Tela de Atendimento] --> B["atendimento.js:deixarSoOMapaVisivel()"]
    B --> |Existe o registro associarLocal| C[Limpa a Tela]
    B --> |Não existe o registro| F[Encerra o fluxo]
    C --> D[Botões são criados]
    D --> |Usuário seleciona um local e clica em Concluir| E["atendimento.js:finalizarAssociarLocal()"]
```