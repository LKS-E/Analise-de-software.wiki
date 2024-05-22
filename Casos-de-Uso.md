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


### UC03 - Ingressar a um Evento
Campo | Descrição
-- | --
Requisitos Relacionados | Este caso de uso cumpre completamente o requisito funcional, que estabelece que o sistema deve permitir aos usuários ingressar em eventos existentes no calendário.
Descrição Detalhada | Este caso de uso descreve o processo de ingressar em um evento existente no sistema. Envolve a seleção do evento desejado pelo usuário e a confirmação do interesse em participar. O sistema registra a participação do usuário no evento, permitindo-lhes acessar informações detalhadas, receber atualizações e interagir com outros participantes, se aplicável.
Pré-Condições |1- O usuário está autenticado no sistema. 2- O evento ao qual o usuário deseja ingressar está disponível no calendário.
Pós-Condição de Sucesso | Após a execução bem-sucedida deste caso de uso, o usuário é registrado como participante do evento. Eles têm acesso às informações do evento e estão aptos a interagir com ele conforme necessário.
Pós-Condição de Falha | Se o caso de uso falhar em ser executado com sucesso, o usuário não será registrado como participante do evento. Eles não terão acesso às informações detalhadas nem poderão interagir com o evento.
Atores Principais | Usuário Autenticado (universitários).
Atores Secundários | Nenhum.
Gatilho | O gatilho para a execução deste caso de uso é quando um usuário autenticado decide ingressar em um evento existente. Isso pode ser feito ao selecionar um evento na lista disponível e clicar em um botão ou link de "Ingressar" associado a esse evento.
Casos Incluídos | Nenhum.

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O usuário acessa a lista de eventos disponíveis no sistema. O usuário seleciona o evento ao qual deseja ingressar.
2 | O sistema exibe informações detalhadas sobre o evento selecionado, incluindo título, data, localização e descrição. O sistema fornece opções para o usuário confirmar seu interesse em participar do evento.
3 | O usuário confirma seu interesse em participar do evento selecionado. O sistema registra a participação do usuário no evento.
4 | O sistema permite que o usuário acesse informações detalhadas sobre o evento, como agenda, palestrantes, atividades, entre outros, conforme disponível.
5 | O sistema envia uma confirmação de integração bem-sucedida ao sistema externo. O usuário pode interagir com o evento, participando de discussões, enviando perguntas, respondendo a enquetes, entre outras atividades interativas, conforme disponível.
6 | O usuário concluiu com sucesso o processo de ingresso no evento. O sistema agora permite que o usuário acesse o evento e participe das atividades associadas a ele.  

* #### Fluxo Alternativo:
Passo | Ação
-- | --
x.1 | O usuário autenticado navega até a página de detalhes do evento ou à lista de eventos disponíveis.
x.2 | Antes de permitir o ingresso, o sistema verifica se ainda há vagas disponíveis para o evento selecionado.
x.3 | Se todas as vagas para o evento estiverem preenchidas, o sistema informa ao usuário que não é possível ingressar no momento devido ao limite de participantes ter sido atingido. O sistema pode sugerir eventos semelhantes ou oferecer a opção de entrar em uma lista de espera, caso haja.
x.4 | Se houver vagas disponíveis, o sistema apresenta ao usuário a opção de ingressar no evento. O usuário confirma o interesse em participar clicando em um botão ou link designado para essa ação.
x.5 | Após o usuário confirmar o interesse em participar, o sistema verifica se o usuário já não está registrado como participante do evento.
x.6 | Uma mensagem de confirmação é exibida para o usuário, informando que eles foram registrados com sucesso como participantes do evento.
x.7 |Após confirmar o ingresso, o sistema redireciona o usuário para a página de detalhes do evento, onde eles podem encontrar informações adicionais sobre o evento, como localização, agenda, palestrantes, etc.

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

