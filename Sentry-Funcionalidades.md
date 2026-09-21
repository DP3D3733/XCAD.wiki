XCAD atua no Sistema Sentry injetando scripts de automação através de um injetor. Confira abaixo a lista completa por módulos:

### Todo o Sentry
1. [Atualizar Efetivo](./Sentry-sentryjs-AtualizarEfetivo) - Coleta o efetivo para atualizar outros sistemas.

### Sentry CAD
Tela de despacho e acompanhamento de equipes em atividade
1. [Buscar OS](./Sentry-cad-BuscarOS) - Gerencia as demandas da Ordem de Serviço.
2. [Cancelar Despacho](./Sentry-cad-CancelarDespacho) - Cancela um despacho.
3. [Notificação de BAs Pendentes](./Sentry-cad-ConsultaBasPendentes) - Identifica e notifica sobre Boletins de Atendimento pendentes de aprovação.
4. [Notificação de Despachos Sem Sinesp CAD](./Sentry-cad-ConsultaDespachoSemCad) - Identifica e notifica sobre Despachos Prontos Sem Cad.
5. [Copiar Atendimento](./Sentry-cad-CopiarAtendimento) - Cola na área de transferência os dados de um atendimento.
6. [Filtrar Equipes](./Sentry-cad-FiltrarEquipes) - Filtrar os Cards de Equipe.
7. [Pesquisar QTH](./Sentry-cad-PesquisaQTH) - Pesquisa rápida de locais (QTHs).
8. [Ajustar a Tabela de Guarnições Disponíveis](./Sentry-cad-ajusteNomeTabelaGuarnicaoDisponivel) - Ajusta a tabela de guarnições disponíveis para empenho trocando o prefixo da viatura pelo nome da equipe.
9. [Atalho para os Boletins](./Sentry-cad-AtalhoBoletins) - Botão de Atalho para os Boletins de Atendimento.

### Novo Atendimento
1. [Máscara de Telefone](./Sentry-atendimento-MascaraTelefone) - Permite que o campo Contato receba qualquer número, posteriormente aplicando a máscara.
2. [Modelos](./Sentry-atendimento-Modelos) - Salvar e selecionar modelos de Atendimento Pré-preenchidos.
3. [Associar um Local](./Sentry-atendimento-MapaVisivel) - Função auxiliar de associação de um local a outro da OS.

### Boletim de Atendimento
1. [Copiar Boletim de Atendimento](./Sentry-BA-CopiarBA) - Cópia dos dados do boletim para rápida confeção de Sinesp CAD.
2. [Contagem de BAs do Turno Atual](./Sentry-BA-VerificarBAsTurnoAtual) - Contagem rápida de produção de BAs no Turno Atual.
#### Assistente de Correção de BA
3. [Ajuste de Horários do Despacho](./Sentry-BA-ajustarHorariosDespacho) - Conferência e ajuste de horários nos registros de despacho e BA.
4. [Ajuste de Naturezas do BA](./Sentry-BA-gerarBotaoInserirOutraNatureza) - Conferência e ajuste de naturezas do BA.
5. [Ajuste de Envolvidos](./Sentry-BA-Sentry-BA-verificarEnvolvidos) - conferência e ajuste de envolvidos.

### Despacho
1. [Ajuste de horários](./Sentry-despacho-AjustarHorarios) - Função auxiliar para a função de ajustes de horários de despacho acionada presente no Boletim de Atendimento.
2. [Copiar Despacho](./Sentry-despacho-CopiarParaCad) - Cópia dos dados do despacho para rápida confeção de Sinesp CAD.

### Despachos
1. [Filtro de Despachos Pendentes](./Sentry-despachos-FiltrarDespachosPendentes) - Função auxiliar para a funcionalidade de Notificação de Despachos Sem CAD do Sentry CAD.

### Efetivos
1. [Tabela de Efetivos Customizada](./Sentry-efetivo-tabelaEfetivo) - Insere uma tabela de efetivo customizável.
2. [Botão para Atualizar Efetivo](./Sentry-efetivo-inserirBotaoAtualizarEfetivo) - Insere um botão que chama a função atualizar efetivo disponível em todo o Sentry.
3. [Botão para Baixar Efetivo em CSV](./Sentry-efetivo-inserirBotaoBaixarCSV) - Insere um botão que baixa os dados do efetivo em CSV.
4. [Focar na coluna de nome de guerra](./Sentry-efetivo-focarEfetivo) - Caso a janela receba uma mensagem específica vinda do content_script, foca o no botão de .