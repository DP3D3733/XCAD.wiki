## Cancelar um Despacho

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a Central de Atendimento e Despacho (CAD) do Sentry.
2. **Criação da Interface:** A função [`cad.js:criarBotaoCancelarDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L96-L120) espera haver botões de contexto de equipe na barra superior da tela. Quando houver, insere um botão.
3. **Ativação:** Ao clicá-lo:
   * **Gerar BA:** Verifica se aquele despacho já possui BA, caso não possuir, gera o BA utilizando a função [`cad.js:gerarBA(idDespacho)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1451-L1474);
   * **Cancelar BA:** [`cad.js:cancelarBA(idBA)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1476-L1491) cancela o BA; e
   * **Encerrar Despacho:** [`cad.js:encerrarDespacho(idDespacho)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1493-L1531) encerra o Despacho com a natureza Teste de Sistema.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Interface | [`cad.js:criarBotaoCancelarDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L96-L120) |
| **2** | Ativação | Clique no botão |
| **3** | Gerar BA | [`cad.js:gerarBA(idDespacho)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1451-L1474) |
| **4** | Cancelar BA | [`cad.js:cancelarBA(idBA)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1476-L1491) |
| **5** | Encerrar Despacho | [`cad.js:encerrarDespacho(idDespacho)`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/cad.js#L1493-L1531) |

```mermaid
graph TD
    A[Acesso ao CAD] --> B["cad.js:criarBotaoCancelarDespacho()"]
    B --> C[Usuário clica no botão]
    C -->|Não havia BA| D["cad.js:gerarBA(idDespacho)"]
    C --> |Havia BA| E["cad.js:cancelarBA(idBA)"]
    D --> E
    E --> F["cad.js:encerrarDespacho(idDespacho)"]
```