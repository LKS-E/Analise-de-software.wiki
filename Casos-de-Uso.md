# Descrição de Casos de Uso

### UC01 - Criar evento
Campo | Descrição
-- | --
Requisitos Relacionados | UR - 1
Descrição Detalhada | Criar eventos é a forma principal dos usuários se conhecerem e criar laços de amizade. É a função mais fundamental do aplicativo por ser exatamente a sua proposta.
Pré-Condições | O usuário deve preencher as informações: local, horário, objetivo e interesses relacionados ao evento. Os interesses são opcionais.
Pós-Condição de Sucesso | O sistema deve compartilhar o novo evento criado para todos os usuários que estejam relacionados ao usuário criador do evento e com as pessoas participantes, e que tenham interesses em comum com o objetivo do evento.
Pós-Condição de Falha | Se falhar por falta de informações, o sistema deve identificar o problema para o usuário, para que ele corrija e prossiga com a criação do evento.
Atores Principais | Usuário criador do evento.
Atores Secundários | usuário comum, sistema.
Gatilho | Clicar no botão "Criar evento", 
Casos Incluídos | Nenhum

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O usuário entra na página do feed de eventos e fotos.
2 | O usuário clica no botão "+" dentro desta página. 
3 | O aplicativo abre a página de criar novo evento.
4 | O usuário preenche as informações necessárias: local, horário e objetivo.
5 | O usuário clica em "Criar evento".
6 | O sistema compartilha o evento criado para todos os usuários relevantes.

* #### Fluxo Alternativo:
Passo | Ação
-- | --
3.1 | O usuário preenche não preenche de forma correta as informações: horário e objetivo, faltando o local. 
3.2 | O aplicativo emite um erro, mostrando o que o usuário deve corrigir.
3.3 | O usuário volta pro fluxo principal (P5).

### UC02 - Sugestão Personalizada de Eventos
Campo | Descrição
-- | --
Requisitos Relacionados | UR - 3
Descrição Detalhada | Este caso de uso descreve o processo pelo qual um sistema sugere eventos aos usuários com base em seus interesses, círculo social e localização, visando promover a socialização entre pessoas com afinidades semelhantes.
Pré-Condições | O usuário deve estar registrado e autenticado no sistema.
Pós-Condição de Sucesso | O sistema apresenta uma lista de eventos recomendados ao usuário, que são relevantes aos seus interesses, círculo social e localização.
Pós-Condição de Falha | O usuário é notificado sobre a impossibilidade de gerar sugestões e é convidado a atualizar seu perfil ou tentar novamente mais tarde.
Atores Principais | Usuário A pessoa que busca sugestões de eventos para socializar.
Atores Secundários | Organizadores de Eventos: Entidades que criam e gerenciam eventos que podem ser recomendados.
Gatilho | O sistema automaticamente inicia o processo de geração de recomendações de eventos.
Casos Incluídos | Nenhum

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O usuário navega até "Eventos Sugeridos".
2 | O sistema coleta dados do perfil do usuário (interesses, localização)
3 | O sistema analisa os dados e gera uma lista de eventos recomendados.
4 | O usuário vê a lista de eventos, aplica filtros e confirma presença.
5 | O sistema configura notificações para eventos confirmados e novos eventos relevantes.
6 | O usuário conclui a interação, e o sistema salva as ações realizadas.

* #### Fluxo Alternativo:
Passo | Ação
-- | --
5.1 | O sistema informa que o perfil precisa ser atualizado.
5.2 | O usuário atualiza as informações necessárias no perfil.
5.3 | O sistema reprocessa os dados do perfil atualizado.
5.4 | O sistema exibe novas sugestões de eventos, e o usuário interage com elas (aplica filtros, confirma presença, convida amigos).


### UC03 - Ingressar Evento
Campo | Descrição
-- | --
Requisitos Relacionados | Este caso de uso cumpre completamente o requisito funcional, que estabelece que o sistema deve permitir aos responsáveis adicionar novos eventos ao calendário.
Descrição Detalhada |Este caso de uso descreve o processo de integração de um novo evento ao sistema. Ele envolve a coleta de informações do evento, como título, data, localização e descrição, e sua inserção no banco de dados do sistema para que o evento seja exibido corretamente para os usuários. A integração do evento também pode envolver a atualização de calendários, notificação de participantes e sincronização com outros sistemas. A integração garante que os eventos sejam consistentes e acessíveis em toda a plataforma. 
Pré-Condições | O usuário tem permissão para adicionar eventos ao sistema. - As informações do evento a serem integradas estão disponíveis e são precisas.
Pós-Condição de Sucesso | Após a execução bem-sucedida deste caso de uso, o evento é integrado com sucesso ao sistema. As informações do evento são armazenadas no banco de dados e estão disponíveis para visualização e interação pelos usuários. O sistema pode atualizar calendários, notificar participantes e sincronizar informações com outros sistemas conforme necessário.
Pós-Condição de Falha | Se o caso de uso falhar em ser executado com sucesso, o evento não será integrado ao sistema. Nenhuma informação do evento será armazenada e o sistema permanecerá inalterado. O usuário pode ser notificado sobre a falha na integração para que possam tentar novamente ou revisar as informações do evento.
Atores Principais | Administrador do Sistema, Usuário Autorizado (universitários).
Atores Secundários | Sistema de Notificação, Sistema de Calendário.
Gatilho | O gatilho para a execução deste caso de uso é quando um administrador do sistema ou usuário autorizado decide adicionar um novo evento ao sistema. Isso pode ser feito clicando em um botão de "Adicionar Evento" ou acessando uma funcionalidade específica no painel de administração.
Casos Incluídos | O gatilho para a execução deste caso de uso é quando um administrador do sistema ou usuário autorizado decide adicionar um novo evento ao sistema. Isso pode ser feito clicando em um botão de "Adicionar Evento" ou acessando uma funcionalidade específica no painel de administração.

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O sistema externo inicia o processo de integração enviando uma solicitação ao sistema.
2 | O sistema recebe a solicitação de integração de evento.
3 | O sistema verifica a validade dos dados do evento fornecidos pelo sistema externo.
4 | O sistema integra os detalhes do evento ao seu banco de dados interno.
5 | O sistema envia uma confirmação de integração bem-sucedida ao sistema externo.
6 | O sistema atualiza o status do evento para refletir a integração bem-sucedida.
7 | O sistema externo recebe a confirmação e conclui o processo de integração do evento.

* #### Fluxo Alternativo:
Passo | Ação
-- | --
2.1 | O usuário tenta adicionar um evento ao sistema.
2.2 | O sistema detecta que as informações do evento estão incompletas.
2.3 | Em vez de rejeitar a integração, o sistema oferece ao usuário a opção de preencher as informações em falta.
2.1 | O usuário fornece as informações necessárias para o evento.
2.2 | O usuário corrige as informações e o processo de integração continua.
5.3 | O evento é integrado com sucesso ao sistema.

### UC04 - Nome do caso de uso
Campo | Descrição
-- | --
Requisitos Relacionados | Alguma indicação de quais requisitos este caso de uso cumpre parcial ou completamente.
Descrição Detalhada | O que o detalhe significa e por que é útil
Pré-Condições | O que precisa acontecer antes que o caso de uso possa ser executado.
Pós-Condição de Sucesso | Qual deve ser a condição do sistema se o caso de uso for executado com sucesso.
Pós-Condição de Falha | Qual deve ser a condição do sistema se o caso de uso falhar em ser executado com sucesso.
Atores Principais | Os principais atores que participam do caso de uso. Geralmente inclui os atores que desencadeiam ou recebem diretamente informações da execução de um caso de uso.
Atores Secundários | Atores que participam, mas não são os principais jogadores na execução de um caso de uso.
Gatilho | Evento disparado por um ator que faz o caso de uso ser executado
Casos Incluídos | Outros casos de uso mencionados neste caso

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | Passo 1
2 | Passo 2
3 | Passo 3
4 | Passo 4
5 | Passo 5
6 | Passo 6

* #### Fluxo Alternativo:
Passo | Ação
-- | --
X.1 | Passo X.1
X.2 | Passo X.2
X.3 | Passo X.3
Y.1 | Passo Y.1
Y.2 | Passo Y.2
Y.3 | Passo Y.3

### UC05 - Nome do caso de uso
Campo | Descrição
-- | --
Requisitos Relacionados | Alguma indicação de quais requisitos este caso de uso cumpre parcial ou completamente.
Descrição Detalhada | O que o detalhe significa e por que é útil
Pré-Condições | O que precisa acontecer antes que o caso de uso possa ser executado.
Pós-Condição de Sucesso | Qual deve ser a condição do sistema se o caso de uso for executado com sucesso.
Pós-Condição de Falha | Qual deve ser a condição do sistema se o caso de uso falhar em ser executado com sucesso.
Atores Principais | Os principais atores que participam do caso de uso. Geralmente inclui os atores que desencadeiam ou recebem diretamente informações da execução de um caso de uso.
Atores Secundários | Atores que participam, mas não são os principais jogadores na execução de um caso de uso.
Gatilho | Evento disparado por um ator que faz o caso de uso ser executado
Casos Incluídos | Outros casos de uso mencionados neste caso

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | Passo 1
2 | Passo 2
3 | Passo 3
4 | Passo 4
5 | Passo 5
6 | Passo 6

* #### Fluxo Alternativo:
Passo | Ação
-- | --
X.1 | Passo X.1
X.2 | Passo X.2
X.3 | Passo X.3
Y.1 | Passo Y.1
Y.2 | Passo Y.2
Y.3 | Passo Y.3

### UC06 - Nome do caso de uso
Campo | Descrição
-- | --
Requisitos Relacionados | Alguma indicação de quais requisitos este caso de uso cumpre parcial ou completamente.
Descrição Detalhada | O que o detalhe significa e por que é útil
Pré-Condições | O que precisa acontecer antes que o caso de uso possa ser executado.
Pós-Condição de Sucesso | Qual deve ser a condição do sistema se o caso de uso for executado com sucesso.
Pós-Condição de Falha | Qual deve ser a condição do sistema se o caso de uso falhar em ser executado com sucesso.
Atores Principais | Os principais atores que participam do caso de uso. Geralmente inclui os atores que desencadeiam ou recebem diretamente informações da execução de um caso de uso.
Atores Secundários | Atores que participam, mas não são os principais jogadores na execução de um caso de uso.
Gatilho | Evento disparado por um ator que faz o caso de uso ser executado
Casos Incluídos | Outros casos de uso mencionados neste caso

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | Passo 1
2 | Passo 2
3 | Passo 3
4 | Passo 4
5 | Passo 5
6 | Passo 6

* #### Fluxo Alternativo:
Passo | Ação
-- | --
X.1 | Passo X.1
X.2 | Passo X.2
X.3 | Passo X.3
Y.1 | Passo Y.1
Y.2 | Passo Y.2
Y.3 | Passo Y.3

