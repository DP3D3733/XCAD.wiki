## Ajustar Horários do Despacho

### Fluxo de Execução

1. **Inicialização:** O usuário acessa a tela de despacho por meio de Iframe que faz parte da função de ajuste de horários descrita em [`Sentry-BA-AjustarHorariosDespacho`](./Sentry-BA-ajustarHorariosDespacho). Esse script grava no `localStorage` o registro `inserirHorariosDespacho`. A função [`despacho.js:iniciarEscutaInserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L68-L94) é chamada.
2. **Verificação:** Caso não haja o registro `inserirHorariosDespacho` na `localStorage`, encerra o fluxo.
3. **Ajuste de horários:** [`despacho.js:iniciarEscutaInserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L68-L94) coleta do `localStorage` os campos com os respectivos horários, ajusta na ficha de despacho e salva, removendo o registro do `localStorage`.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Inicialização | [`despacho.js:iniciarEscutaInserirHorariosDespacho()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/despacho.js#L68-L94) |
| **2** | Verificação | Verifica o registro  `inserirHorariosDespacho` |
| **3** | Ajuste de horários |  |

```mermaid
graph TD
    A[Acesso à Tela de Despacho] --> B["despacho.js:iniciarEscutaInserirHorariosDespacho()"]
    B --> |Existe o registro inserirHorariosDespacho| C[Ajuste de horários]
    B --> |Não existe o registro| F[Encerra o fluxo]
```