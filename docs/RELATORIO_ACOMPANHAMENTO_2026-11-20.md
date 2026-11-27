**Relatório das Sprints e acompanhamento do LabReserva**

Período acompanhado de 20/10/2026 a 20/11/2026, com complemento operacional em 27/11/2026. Horários de Brasília, no fuso America/Sao_Paulo, UTC−03.

**Relatório elaborado por Filipi Matias, Scrum Master.**

O projeto evoluiu de uma base de aplicação até um sistema publicado de reserva de laboratórios, com administração, autenticação, controle de acesso, agenda, calendário, equipamentos, ocorrências, relatórios e auditoria. Em 19/11, o domínio servia o commit `d76ec7f`; o fechamento deste relatório registra a publicação do commit `915acc1` em 20/11/2026. [Aplicação publicada](https://labreserva.vercel.app)

Este documento reconstrói retrospectivamente as sprints/ciclos a partir de commits, registros de progresso, CI, publicações e testes. Os horários de construção usam o registro do commit; publicações e testes têm horários próprios. O histórico disponível não contém relatos semanais formais para todos os intervalos, atas de todas as cerimônias nem apontamentos de horas, story points ou velocidade. A periodicidade abaixo apresenta os checkpoints que podem ser comprovados e explicita as lacunas, sem inventar reuniões ou relatos ausentes.

**Equipe, funções e avaliação individual**

A divisão de funções foi informada pela equipe. A avaliação é qualitativa e considera as responsabilidades atribuídas e as funcionalidades verificadas. Não há medição individual de horas, story points ou autoria de cada alteração por integrante.

| Integrante | Função | Contribuição observada e avaliação |
| --- | --- | --- |
| Henry Gabriel | Front-end | Interfaces do portal de usuário e do espaço administrativo, navegação, formulários de reserva, painéis e responsividade. As telas e fluxos relacionados foram verificados em desktop e mobile; a atuação está alinhada à função de front-end. |
| Willian | Back-end | Camada de dados e serviços, integração com Supabase, autenticação, regras de acesso e operações de reserva. Banco, autorização e fluxos de reserva contam com testes SQL, de integração e navegador; a atuação está alinhada à função de back-end. |
| Filipi Matias | Scrum Master e autor deste relatório | Acompanhamento do trabalho, organização de prioridades e comunicação da equipe, além da consolidação dos registros neste relatório. A atuação de acompanhamento e autoria está identificada; atas e métricas de cerimônias não foram preservadas integralmente. |
| Cauã | BO (Business Owner) | Representação das necessidades do produto, apoio à priorização e validação das entregas frente aos requisitos. Essa função conecta o escopo às necessidades do sistema; registros de aceite individual por funcionalidade não estão disponíveis. |

**Sprints retrospectivas e periodicidade dos relatos**

Os períodos abaixo são ciclos reconstruídos a partir das evidências datadas do projeto. Os checkpoints documentados são irregulares; não há base para afirmar uma cadência semanal uniforme durante todo o semestre.

| Sprint/ciclo | Período | Relato, entrega e evidência |
| --- | --- | --- |
| 1 - Construção inicial | 20 a 22/10/2026 | Configuração, banco, autenticação, cadastros, reservas e calendário. Evidência em commits de 20 a 22/10, CI e publicação inicial. |
| 2 - Experiência e separação dos espaços | 23/10 a 06/11/2026 | Papel único, formulários, ajustes mobile e divisão entre portal e administração. Checkpoints de progresso em 27/10 e 05/11; commit e validação em 06/11. |
| 3 - Integridade de horários | 09 a 11/11/2026 | Carga completa por laboratório, preservação e remoção explícita de horários e controle de revisão. Evidências de commit, testes, CI e publicação entre 09 e 11/11. |
| 4 - Auditoria e correções | 16 a 17/11/2026 | Correções de login, privacidade, agenda, calendário, catálogo, aprovação e interface. Evidências no commit de 16/11 e nas validações documentadas em 17/11. |
| 5 - Publicação e entrega | 19 a 20/11/2026 | CI, migração, worker, promoção do domínio e smoke test autenticado. Evidências de execução, publicação e validação em 19 e 20/11. |
| Validação complementar | 27/11/2026 | Contas de demonstração, agendamento, aprovação administrativa, cancelamento e conferência do Supabase/Vercel. Evidências registradas no complemento operacional ao final deste relatório. |

O registro mostra acompanhamento por marcos de desenvolvimento e publicação, com intervalos sem relato formal datado. Para próximas sprints, recomenda-se publicar um resumo ao final de cada período, com objetivo, itens concluídos, impedimentos, avaliação por integrante e data da revisão.

**Situação das entregas em 19/11/2026 (linha de base histórica)**

| Frente                    | Situação em 19/11/2026              | Resultado                                                                                                   |
| ------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Aplicação e hospedagem    | Publicada                           | Vercel servindo o commit `d76ec7f`.                                                                         |
| Banco e permissões        | Publicados                          | Supabase com 12 migrações e políticas de acesso por linha.                                                  |
| Reservas e monitoria      | Implementadas e testadas            | Solicitar, aprovar, recusar, cancelar, substituir com motivo, check-in, check-out e recorrência.            |
| Administração e usuário   | Separados                           | Rotas administrativas próprias e botão para alternar os espaços.                                            |
| Horários dos laboratórios | Correção publicada                  | Carga por ID, preservação de horários, remoção explícita e controle de revisão.                             |
| Privacidade               | Correção técnica publicada          | Retorno seguro após login e anonimização do envelope de e-mail. Contato e retenção dependem da instituição. |
| Interface e mobile        | Testados                            | Navegação, teclado, nome acessível, foco e verificações a 320, 360 e 390 px.                                |
| E-mail transacional       | Worker atualizado, operação pausada | Resend e entrega real aguardam homologação. Há 35 mensagens pendentes.                                      |
| Continuidade              | Planejada                           | Restauração integral de banco, Auth e Storage aguarda ensaio comprovado.                                    |

**Ciclo de construção inicial — 20 a 22 de outubro**

O objetivo foi entregar a estrutura funcional do sistema e colocá-la em hospedagem com autenticação e banco. A construção incluiu Next.js, layout, PostgreSQL, regras de integridade, contas, papéis, cadastros, reservas, calendário, monitoria, relatórios e processamento da fila de notificações.

| Data       | Horário do commit | Entrega registrada                                                        | Commit    |
| ---------- | ----------------- | ------------------------------------------------------------------------- | --------- |
| 20/10/2026 | 15:59:52          | Configuração do projeto, ferramentas e layout.                            | `1bb9b9a` |
| 20/10/2026 | 16:14:54          | Banco, migrações, políticas RLS, funções transacionais e dados fictícios. | `15bb2da` |
| 20/10/2026 | 16:15:23          | Autenticação, papéis, controle de acesso, convites e contas.              | `a0308d5` |
| 20/10/2026 | 16:15:43          | Cadastros e configurações administrativas.                                | `d644117` |
| 20/10/2026 | 16:22:52          | Solicitações, calendário e prevenção de conflitos.                        | `b62e941` |
| 20/10/2026 | 16:26:25          | Painel do monitor, check-in, check-out e ocorrências.                     | `8a36a43` |
| 20/10/2026 | 16:28:40          | Reservas recorrentes e aprovação parcial de séries.                       | `6e98b55` |
| 20/10/2026 | 16:30:54          | Fila de e-mail, worker, integração Resend, templates e tarefas agendadas. | `485c23c` |
| 21/10/2026 | 15:43:47          | Relatórios, exportação individual e auditoria.                            | `b33d947` |
| 21/10/2026 | 16:01:22          | Reforço de segurança, primeiro administrador, bloqueios e acessibilidade. | `33c810b` |
| 21/10/2026 | 16:02:16          | Testes ponta a ponta, integração contínua e documentação.                 | `d08e5de` |
| 21/10/2026 | 16:37:55          | Correção do login por e-mail com cadastro público bloqueado.              | `342124f` |
| 21/10/2026 | 16:55:54          | Preparação de uploads e configurações para a Vercel.                      | `8f0b82d` |
| 21/10/2026 | 16:59:36          | Testes autenticados em HTTPS local.                                       | `08d52af` |
| 22/10/2026 | 15:34:15          | Correção da origem HTTPS nos redirecionamentos de convite.                | `558f554` |
| 22/10/2026 | 15:42:57          | Registro da implantação e validação em produção.                          | `f7919f9` |

O primeiro pipeline consolidado aprovado verificou 79 testes unitários, 216 asserções pgTAP, cinco integrações e 50 testes de navegador. Também foram conferidos o bloqueio de acesso anônimo, o login e o transporte de uma imagem sintética para o Storage privado. [CI de 22/10](https://github.com/HenryGabriel7/labreserva/actions/runs/39832599914)

**Ciclo de refinamento da experiência — 23 de outubro a 9 de novembro**

O objetivo foi corrigir os problemas observados no uso e separar as atividades administrativas das reservas pessoais.

| Data       | Horário                | Entrega ou marco                                                                                                                          | Registro                      |
| ---------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| 23/10/2026 | 16:57:32               | Papel único, formulários integrados de laboratório, validações de reserva, notificações e perfil compactos e ajustes mobile.              | Commit `d63a205`.             |
| 27/10/2026 | Horário não registrado | Auditoria e preparação documental da E0. Comparação de versões, levantamento de 20 achados, plano de publicação, reversão e continuidade. | Documentos de acompanhamento. |
| 05/11/2026 | Horário não registrado | Encerramento da E0 e diagnóstico da perda de horários. Validação local da separação dos espaços e das rotas administrativas.              | Registro de progresso.        |
| 06/11/2026 | 14:21:34               | Consolidação da separação entre administração e portal de usuário.                                                                        | Commit `b2af6d6`.             |
| 09/11/2026 | Horário não registrado | Publicação do `b2af6d6` e aprovação de 12 verificações públicas.                                                                          | Registro de implantação.      |

Foram entregues a seleção de um único papel nos formulários e no CSV, erros de duração e alinhamento destacados em vermelho e a confirmação central de solicitação enviada com as ações “Voltar ao início” e “Novo agendamento”. O cadastro do laboratório reuniu funcionamento e equipamentos e passou a oferecer edição.

A navegação passou a permitir alternar entre os espaços de usuário e administração. Foram removidas informações de campus sem utilidade para o fluxo e a busca duplicada do cabeçalho. Notificações e perfil passaram a abrir painéis compactos.

Os testes com cinco papéis cobriram aluno, professor, funcionário, monitor e administrador. As regras impedem decisões sobre a própria solicitação e limitam o monitor aos laboratórios vinculados. O CI da separação dos portais aprovou 115 testes unitários, 259 asserções pgTAP, cinco integrações e 154 cenários Playwright. [CI de 06/11](https://github.com/HenryGabriel7/labreserva/actions/runs/42261163474)

**Ciclo de integridade dos horários — 9 a 11 de novembro**

O diagnóstico mostrou que uma listagem global limitada a 700 horários podia omitir períodos do laboratório editado. A gravação antiga substituía o conjunto e podia perder horários. Também foi reproduzida a sobreposição silenciosa entre duas edições com versões antigas.

| Data       | Horário             | Entrega ou marco                                                                                    |
| ---------- | ------------------- | --------------------------------------------------------------------------------------------------- |
| 09/11/2026 | 19:30:00            | Commit `d50ac15` com carga completa por laboratório, remoções explícitas e revisão de concorrência. |
| 10/11/2026 | 16:00:42 a 16:08:26 | Job do CI executado com sucesso para a E1.                                                          |
| 10/11/2026 | 16h16               | Build de produção da E1 pronto em espera.                                                           |
| 11/11/2026 | 16h30               | Domínio confirmado no `d50ac15`, após aplicação da migração `20261109193448`.                       |

O editor passou a bloquear gravação com carga incompleta, preservar o rascunho diante de falha e recusar uma revisão desatualizada. A edição apenas do nome mantém os IDs e valores dos períodos. O banco confere a revisão sob bloqueio do laboratório e valida alterações contra reservas aprovadas.

Passaram 285 asserções pgTAP, seis integrações e 16 cenários autenticados na validação local, além do CI com 160 testes de navegador. A publicação passou em 13 verificações públicas. [CI da E1](https://github.com/HenryGabriel7/labreserva/actions/runs/42880921315)

**Ciclo de correção da auditoria — 16 e 17 de novembro**

Em 16/11/2026, às 16:19:28, o commit `d76ec7f` consolidou as correções abaixo.

| Item               | Trabalho concluído                                                                                                           | Evidência de validação                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Destino após login | Preservação da rota solicitada, validação do destino no servidor e autorização na página final.                              | Retorno à área de dados pessoais, destino padrão e rejeição de URL externa.                         |
| Contato e retenção | Canal e texto configuráveis em variáveis de ambiente.                                                                        | Testes de configuração válida e ausência de valores. Informações institucionais pendentes.          |
| Papel único        | Validação de exatamente um papel no formulário, CSV e API antes do Auth.                                                     | Cinco papéis válidos, múltiplos papéis rejeitados e recuperação de falha entre identidade e perfil. |
| Edição de horários | Reaproveitamento da E1 publicada.                                                                                            | Mais de 700 janelas, alteração apenas do nome, remoção explícita e duas abas.                       |
| Anonimização       | Redação do envelope preparado, destinatário, payload e identificadores previstos. Proteção contra resposta tardia do worker. | Mensagens pendentes, enviadas e falhas, repetição e concorrência.                                   |
| Agenda do painel   | Filtros de dia, status e escopo aplicados antes do limite de consulta.                                                       | Atividade hoje exibida mesmo com 21 reservas futuras.                                               |
| Calendário mensal  | Navegação por mês civil e bloqueios em todos os dias cruzados, no fuso de São Paulo.                                         | Fevereiro bissexto, virada do ano, mês anterior e término à meia-noite.                             |
| Catálogo e detalhe | Paginação no servidor e busca direta do laboratório por ID.                                                                  | Mais de 100 laboratórios e recusa de registro sem acesso.                                           |
| E-mail             | Plano de configuração e homologação do worker, Resend, Vault e webhook.                                                      | Provedor simulado, convite, recuperação, falha e retry com a mesma chave.                           |
| Interface          | Reprodução do mobile, foco no editor e nome acessível do perfil.                                                             | Testes de largura, teclado e WCAG.                                                                  |
| Aprovação e recusa | Reutilização dos controles da lista no detalhe administrativo da reserva.                                                    | Aprovação e recusa diretamente no detalhe, com motivo e conferência do status.                      |

As verificações locais passaram em lint, typecheck, build, 145 testes unitários, 302 asserções pgTAP, sete integrações e 165 cenários de navegador em rodadas complementares. A revalidação de 17/11 aprovou outros 12 cenários autenticados e 18 cenários mobile.

A tentativa de controlar a janela pessoal do Chrome encontrou falha de conexão. A execução de testes usou a instalação do Google Chrome com perfil temporário e contas fictícias em ambiente isolado. A consulta ao site publicado em 17/11 mostrou que a versão pública ainda era a anterior. [Registro detalhado das correções](REVISAO_2026-11-16.md)

**Ciclo de publicação — 19 de novembro**

| Marco                            | Data e horário registrados                     | Resultado                                                               |
| -------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------- |
| Início do job de qualidade       | 19/11/2026 às 16:12:27                         | Execução do commit `d76ec7f`.                                           |
| Fim do job de qualidade          | 19/11/2026 às 16:18:57                         | CI aprovado.                                                            |
| Migração e worker                | 19/11/2026, sem horário individual consolidado | Migração `20261116190043` aplicada e worker atualizado para a versão 2. |
| Conferência do domínio           | 19/11/2026 às 16h22                            | Vercel confirmada no commit `d76ec7f`.                                  |
| Validação posterior à publicação | 19/11/2026, após a troca do domínio            | 21 verificações públicas aprovadas.                                     |

O build foi preparado a partir do arquivo do commit exato. A publicação respeitou a sequência de CI, build em espera, pausa do cron, migração, atualização do worker, promoção do domínio e validação pública. O worker publicado foi baixado e comparado com o código do commit.

A checagem final confirmou o retorno de login, a rejeição de destinos externos, os bloqueios de acesso sem sessão, a navegação pública sem erros JavaScript e o comportamento das páginas públicas a 320 e 390 px. A implantação vigente é `dpl_C6zpDFEciGh4BBXrXiD9V3HJtbqs`. [Publicação na Vercel](https://vercel.com/henrygabriel7s-projects/labreserva/C6zpDFEciGh4BBXrXiD9V3HJtbqs)

**Indicadores da revisão de 19/11/2026**

| Camada da revisão final | Resultado registrado                   | Ambiente                               |
| ----------------------- | -------------------------------------- | -------------------------------------- |
| Lint, typecheck e build | Aprovados                              | Local e CI.                            |
| Testes unitários        | 145 aprovados                          | Isolado.                               |
| PostgreSQL/pgTAP        | 302 asserções aprovadas em 12 arquivos | Banco isolado e CI.                    |
| Integração              | Sete cenários aprovados                | Auth e PostgREST locais.               |
| Playwright no CI        | 165 cenários aprovados                 | Desktop, mobile e fluxos autenticados. |
| Worker Deno             | Um teste com sete etapas aprovado      | Provedor de e-mail simulado.           |
| Verificação de produção | 21 verificações aprovadas              | Domínio público, sem sessão.           |

As contagens representam camadas e execuções diferentes. Os testes autenticados usaram contas e reservas fictícias. A operação de envio externo de e-mail segue dependente da homologação do provedor. [CI final](https://github.com/HenryGabriel7/labreserva/actions/runs/44595893392)

**Impedimentos, decisões e dependências**

| Situação                                         | Tratamento realizado                                                                                                      | Estado                                                                             |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Ausência de Docker no computador                 | Preparação de PostgreSQL, Auth e PostgREST portáteis, além da execução no CI.                                             | Validação concluída para os cenários registrados.                                  |
| Falha de acesso à janela pessoal do Chrome       | Uso do Chrome instalado com perfil temporário.                                                                            | Testes de navegador concluídos por esse meio.                                      |
| Perda parcial de evidências antigas de auditoria | Recuperação do relatório principal e de parte dos registros, seguida de isolamento dos diretórios de saída do Playwright. | Algumas capturas históricas seguem indisponíveis.                                  |
| Horários reais do laboratório de química         | A administração preferiu configurar depois pelo botão Editar.                                                             | Último registro disponível aguarda confirmação de conclusão.                       |
| Contato institucional e retenção                 | Implementação da configuração e registro da dependência.                                                                  | Aguardando valores aprovados pela instituição.                                     |
| Resend e fila antiga                             | Worker atualizado, cron pausado e 35 mensagens preservadas para revisão.                                                  | Aguardando remetente verificado, destinatário de homologação e disposição da fila. |
| Recuperação integral                             | Procedimento de continuidade documentado.                                                                                 | Ensaio de restauração de banco, Auth e Storage pendente.                           |

**Próximo backlog de acompanhamento**

| Prioridade | Entrega pendente                                                          | Dependência ou critério de aceite                                                             |
| ---------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Alta       | Definir contato e retenção na página pública.                             | E-mail e texto aprovados pela instituição e conferidos no site.                               |
| Alta       | Homologar convites e recuperação por e-mail.                              | Remetente verificado, caixa controlada, confirmação de entrega, falha e retry idempotente.    |
| Alta       | Revisar as 35 mensagens pendentes antes da ativação.                      | Decisão explícita sobre cada classe de evento e conferência das contagens.                    |
| Alta       | Comprovar recuperação integral.                                           | Cópia autorizada, restauração isolada e medições de recuperação.                              |
| Média      | Consolidar o acompanhamento histórico.                                    | Atualização da matriz antiga de achados, considerando as entregas posteriores de novembro.    |
| Média      | Confirmar configuração dos laboratórios reais e revisão das contas de QA. | Administração valida horários, equipamentos e destinação das contas, preservando o histórico. |

No fechamento de 19/11, o incremento técnico estava publicado com as evidências então registradas. A atualização de 20/11 abaixo acrescenta a publicação final e os testes feitos para a apresentação. O aceite institucional completo continua dependendo das informações de privacidade, da operação de e-mail e da recuperação integral.

**Fechamento da entrega — 20 de novembro de 2026**

A entrega para avaliação foi publicada a partir da branch `codex/entrega-professor-2026-11-20`, no commit `915acc1679a7ce4f9cea818dd668c83d499fb54a`. O job do CI aprovou esse commit. A implantação de produção `dpl_7DvUcZiHHi7MNhgMzMND6c3dKtc7` foi confirmada no domínio [labreserva.vercel.app](https://labreserva.vercel.app).

| Marco | Data e horário de Brasília (UTC−03) | Resultado |
| --- | --- | --- |
| Commit final | 20/11, 15:25:03 | Código de entrega registrado na branch de avaliação. |
| CI do commit final | 20/11, 15:26:20–15:32:55 | Job `44792751044` aprovado; etapas de qualidade, navegador e limpeza concluídas. |
| Verificação da implantação | 20/11, 15:37:11 | Vercel informou estado READY, alvo production, commit correspondente e domínio de produção. |
| Conta fictícia Professor | 20/11, 15:36:26 em diante | Conta individual provisionada para avaliação autônoma; acesso entregue em arquivo local separado, ignorado pelo Git e fora deste relatório. |
| Smoke autenticado no Chrome | 20/11, 16:42 | Sete verificações passaram; a sessão foi encerrada sem criar reservas, enviar e-mails ou alterar outras contas. |
| Conferência final do domínio | 20/11, 16:43:30 | Alias de produção confirmado na implantação do commit `915acc1`. |
| Consolidação das evidências | 20/11, 16:47:56 | Relatório de validação final e auditoria de dependências registrados. |

**Validação da versão de entrega**

| Camada | Resultado | Evidência |
| --- | --- | --- |
| Pipeline do commit | Aprovado | GitHub Actions, execução `44792751044`. |
| Testes Playwright locais | 166/166 | 144 cenários de demonstração e 22 autenticados. |
| Testes unitários | 145/145 | Execução isolada. |
| Banco PostgreSQL/pgTAP | 302/302 asserções | Banco isolado. |
| Integração | 7/7 | Auth e PostgREST locais. |
| Lint, typecheck e build | Aprovados | Código do commit final. |
| Worker Deno | Um teste, sete etapas aprovadas | Provedor de e-mail simulado. |
| Auditoria de dependências | Zero vulnerabilidades em 626 dependências | Verificação às 16:47:56. |
| Smoke público anônimo | 27/27 verificações | Site de produção, sem sessão. |
| Smoke com papel Professor | 7/7 verificações | Chrome e conta fictícia isolada. |

A sessão Professor confirmou login e rótulo de papel, bloqueio da rota `/admin`, resposta HTTP 403 na API de gestão de usuários, catálogo e agenda sem rolagem horizontal em 320 px, 24 linhas na agenda, ausência de erros JavaScript e logout. A conta não recebe recuperação por e-mail porque usa endereço fictício sem caixa postal. O arquivo reservado de credenciais não está neste PDF nem no GitHub.

**Estado operacional e limites da avaliação**

| Item | Estado em 20/11/2026 |
| --- | --- |
| E-mails transacionais | Resend ainda não configurado; cron pausado e 35 mensagens pendentes preservadas para revisão. Nenhum e-mail foi enviado nos testes finais. |
| Privacidade institucional | E-mail de contato e prazos de retenção aguardam aprovação da instituição. |
| Continuidade | Ensaio de restauração completa de banco, Auth e Storage ainda pendente. |
| Lab Química | Horários reais aguardam configuração pela administração. |
| Apresentação | A conta Professor pode consultar o portal e demonstrar os fluxos permitidos. Solicitações feitas em produção são gravadas e devem ser canceladas ao fim da avaliação. Aprovação e recusa exigem outra conta autorizada. |

Conclusão: a versão está pronta para apresentação acadêmica nos cenários validados. Isso não equivale à conclusão da operação institucional, que depende dos itens pendentes acima. Os registros de execução são `test-results/entrega-final-2026-11-20.json`, `test-results/publicacao-entrega-2026-11-20.json` e `test-results/smoke-professor-publicado-2026-11-20.json`.

**Complemento operacional - 27 de novembro de 2026**

O Supabase do projeto labreserva estava ativo e saudável. O site publicado na Vercel respondeu com HTTP 200 na página de login. Foram criadas duas contas fictícias pelo painel de administração, cada uma com um papel único. As senhas iniciais foram guardadas em arquivos locais separados, ignorados pelo Git; não constam neste relatório. Os convites por e-mail foram suprimidos porque o Resend ainda não está configurado.

| Data e hora de Brasília | Atividade | Resultado |
| --- | --- | --- |
| 27/11/2026, 16:37:45 | Criação da conta de demonstração Aluno no painel. | Perfil ativo e papel único aluno. |
| 27/11/2026, 16:39:44 | Envio de solicitação de reserva no site publicado. | Reserva fictícia de 30/11/2026, das 09:00 às 10:00, em Lab Quimica; gravada como pendente. |
| 27/11/2026, 16:39:49 | Aprovação administrativa da solicitação. | A interface exigiu motivo e o banco registrou a reserva como aprovada. |
| 27/11/2026, após a aprovação | Cancelamento da reserva pela conta solicitante. | Status final cancelada; o horário de teste não permaneceu ocupado. |
| 27/11/2026, 16:43:49 | Criação da conta de demonstração Administrador no painel. | Perfil ativo e papel único admin. |
| 27/11/2026, após a criação | Login da conta Administrador no Vercel. | Acesso confirmado às áreas Usuários e Solicitações. |

| Conta de demonstração | E-mail de acesso | Papel | Estado |
| --- | --- | --- | --- |
| Aluno QA | qa-aluno-ed45588f-b7b7-447f-860f-50ce22b4f4a7@teste.edu.br | Aluno | Ativa |
| Administrador QA | qa-administrador-1a40dbf0-c6d3-4835-8310-cf1de4676594@teste.edu.br | Administrador | Ativa |

O teste utilizou a configuração já existente de Lab Quimica: segunda-feira, das 08:00 às 18:00, em slots de 60 minutos. A configuração do laboratório não foi alterada. O fluxo de aprovação foi validado com Administrador. Lab Quimica não possui monitor vinculado no momento; para aprovações com papel Monitor, a administração precisa vincular um monitor ao laboratório.

O administrador temporário usado para criar as contas foi desativado. Os registros de convite de teste foram marcados para não envio e tiveram URLs e conteúdo preparado redigidos. Nenhum e-mail externo foi enviado.

**Links para submissão do sistema**

O LabReserva está organizado como um monorepositório full-stack. O código de interface e o código de servidor não foram separados em dois repositórios independentes. As rotas de servidor Next.js são publicadas junto ao site na Vercel; o Supabase hospeda a API de dados e autenticação.

| Entrega solicitada | Link | Observação |
| --- | --- | --- |
| Repositório Front-end | https://github.com/HenryGabriel7/labreserva | Monorepositório público; interface em src/app e src/components. |
| Repositório Back-end | https://github.com/HenryGabriel7/labreserva | Mesmo monorepositório; handlers em src/app/api, serviços em src/lib e funções/migrações em supabase. |
| Deploy Front-end | https://labreserva.vercel.app | Interface web publicada. |
| Deploy Back-end | [API de usuários na Vercel](https://labreserva.vercel.app/api/usuarios) e [API REST do Supabase](https://hvcetcfairwfuyxlyynl.supabase.co/rest/v1/) | Rotas de servidor na Vercel e API/Auth do Supabase; o endpoint de usuários exige autenticação administrativa. |
