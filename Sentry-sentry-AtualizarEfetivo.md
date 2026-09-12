## Atualizar Efetivo no Firestore

### Fluxo de Execução

1. **Autenticação:** O usuário faz login no Sentry.
2. **Sincronização de Dados:** A função [`sentry.js:atualizarEfetivo()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L5-L42) faz o download do efetivo atualizado.
3. **Persistência:** A mensagem é enviada ao script de background (`background.js`), que realiza a gravação do efetivo no Firestore.

| Etapa | Ação | Função / Arquivo Chamado |
| :---: | :--- | :--- |
| **1** | Captura do Efetivo | [`sentry.js:atualizarEfetivo()`](https://github.com/DP3D3733/XCAD/blob/main/web_accessible_resources/sentry/sentry.js#L5-L42) |
| **2** | Processamento | `background/background.js` (`message.action == 'atualizar_efetivo'`) |
| **3** | Gravação | Banco de Dados (Firestore) |

```mermaid
graph TD
    A[Login do Usuário] --> B["sentry.js:atualizarEfetivo()"]
    B --> C["Envio para background.js"]
    C --> D[Gravação no Firestore]
```