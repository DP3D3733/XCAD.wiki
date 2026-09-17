## Assistente de Correção de Horários de BA

### Fluxo de Execução

1. **Inicialização:** O usuário acessa um BA pendente de aprovação.
2. **Construção da Interface:** A função [`ba.js:verificarEnvolvidos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L318-L364) verifica se há envolvidos no BA. Se houver,
    * coleta os CPFs;
    * busca os dados cadastrados no Sentry de cada envolvido com a função [`ba.js:buscarEnvolvido(cpf)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L404-L441);
    * para os CPFs não encontrados, injeta um botão escrito "Consultar" ao lado do CPF;
    * para os existentes, compara os dados que o usuário inseriu no BA com o Banco de Dados, e insere em vermelho os dados que diferem, além de um botão para correção do BA
3. **Consultar:** Quando não há dados de um envolvido no banco, ao lado do CPF será inserido um botão para Consultá-lo. Ao clicar a função [`ba.js:consultar(cpf)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L443-L445) é chamada:
    * Envia uma mensagem com o tipo "consultar" e com o cpf ao `content.js`;
    * [`content.js`](https://github.com/DP3D3733/XCAD/blob/main/content/content_script.js#L87-L96) intercepta a mensagem redirecionando-a ao `background.js`;
    * [`background.js`](https://github.com/DP3D3733/XCAD/blob/main/background/background.js#L75-L91) recebe e redireciona a consulta para o fluxo de consulta de indivíduo descrito na rota [`WhatsApp.js`](https://github.com/DP3D3733/XCAD/wiki/WhatsApp-whatsapp), sendo que ao concluir essa rota com êxito, o indivíduo estará cadastrado no banco de indivíduos do Sentry.
4. **Corrigir dados do envolvido no BA:** Se o CPF constar no Banco de Indivíduos do Sentry, ao lado dele [`ba.js:verificarEnvolvidos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L318-L364) insere um botão que ao ser clicado, chamará a função [`ba.js:reinserir(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L366-L378):
    * Coleta o CPF e insere uma mensagem padronizada no campo de texto da correção do BA solicitando que aquele CPF seja reinserido a fim de atualizar os dados.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Construção da Interface | [`ba.js:verificarEnvolvidos()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L404-L441) |
| **2** | Busca de Cadastro no Sentry | [`ba.js:buscarEnvolvido(cpf)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L404-L441) |
| **3** | Consultar indivíduo não cadastrado | [`ba.js:consultar(cpf)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L443-L445) |
| **4** | Corrigir dados do envolvido no BA | [`ba.js:reinserir(botao)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/ba.js#L366-L378) |

```mermaid
graph TD
    A[Acesso ao BA] --> B["ba.js:verificarEnvolvidos()"]
    B --> |Não existe CPFs no BA| C[Encerra o fluxo]
    B --> |Existe CPFs no BA| D["ba.js:buscarEnvolvido(cpf)"]
    D --> |Indivíduo está cadastrado| E["Insere botão de correção"]
    E --> |Usuário Clica no Botão| F["ba.js:reinserir(botao)"]
    D --> |Indivíduo não está cadastrado| G["ba.js:consultar(cpf)"]
```