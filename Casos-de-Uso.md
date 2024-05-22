# Descrição de Casos de Uso

### Diagrama

https://lucid.app/lucidchart/4b42331d-967f-4ed9-92c6-b6ff71485e6b/edit?viewport_loc=-2653%2C-1313%2C2561%2C1182%2C0_0&invitationId=inv_638e648c-52dd-45e3-a2b2-32ad2a6a8e55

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
1 | O usuário acessa a lista de eventos disponíveis no sistema confere se tem vagas. O usuário seleciona o evento ao qual deseja ingressar.
2 | O sistema exibe informações detalhadas sobre o evento selecionado, incluindo título, data, localização e descrição. O sistema fornece opções para o usuário confirmar seu interesse em participar do evento.
3 | O usuário confirma seu interesse em participar do evento selecionado. O sistema registra a participação do usuário no evento.
4 | O sistema permite que o usuário acesse informações detalhadas sobre o evento, como agenda, palestrantes, atividades, entre outros, conforme disponível.
5 | O sistema envia uma confirmação de integração bem-sucedida ao sistema externo. O usuário pode interagir com o evento, participando de discussões, enviando perguntas, respondendo a enquetes, entre outras atividades interativas, conforme disponível.
6 | O usuário concluiu com sucesso o processo de ingresso no evento. O sistema agora permite que o usuário acesse o evento e participe das atividades associadas a ele.  

* #### Fluxo Alternativo:
Passo | Ação
-- | --
1.1 | O usuário escolhe o evento desejado na lista disponível.
1.2 | O sistema verifica se ainda há vagas disponíveis para o evento selecionado.
3.3 | O usuário confirma seu interesse em participar do evento.
5.1 | O sistema registra a participação do usuário no evento selecionado.
5.2 | O sistema exibe uma mensagem de confirmação ao usuário, informando que sua participação foi registrada com sucesso.
5.3 | O usuário é redirecionado para a página de detalhes do evento, onde pode encontrar mais informações e interagir com outros participantes, se aplicável.

### UC04 - Adicionar e Gerenciar Amigos/Interesses
Campo | Descrição
-- | --
Requisitos Relacionados | Esse caso cumpre completamente o requisito funcional, que estabelece que o sistema permitirá que o usuário gerencie seus "amigos/interesses" em sua conta
Descrição Detalhada | Este caso de uso descreve como um usuário pode adicionar outros usuários à sua lista de amigos ou interesses e gerenciar essas conexões dentro do aplicativo. Isso inclui enviar solicitações de amizade/interesse, aceitar ou rejeitar solicitações recebidas e remover conexões existentes. A funcionalidade permite que o usuário veja as atividades e eventos de seus amigos/interesses e interaja com eles de maneira mais próxima.
Pré-Condições | 1- O usuário deve estar logado no aplicativo. 2- O usuáro deve ter um perfil configurado
Pós-Condição de Sucesso | 1- O usuário adicionou um ou mais outros usuários à sua lista de amigos/interesses. 2- O usuário pode visualizar e interagir com as atividades e eventos dos amigos/interesses adicionados.
Pós-Condição de Falha | 1- A solicitação de amizade/interesse não foi enviada ou aceita. 2- O usuário não consegue adicionar o outro usuário à sua lista de amigos/interesses. 3- O usuário não consegue remover um amigo/interesse existente.
Ator Principal | Usuário
Atores Secundários | 1- Outro Usuário (que recebe a solicitação). 2- Sistema de Notificação
Gatilho | O usuário decide adicionar outro usuário como amigo/interesse.
Casos Incluídos | 1- Enviar Solicitação de Amizade/Interesse. 2- Aceitar/Rejeitar Solicitação de Amizade/Interesse. 3- Remover Amigo/Interesse.

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O usuário navega pelo aplicativo e seleciona o perfil de outro usuário que deseja adicionar.
2 | Na página de perfil, o usuário encontra e clica no botão "Adicionar como Amigo/Interesse".
3 | O aplicativo envia uma notificação ao usuário que foi adicionado, informando-o da solicitação.
4 | O usuário que recebeu a solicitação pode aceitar ou recusar a solicitação de amizade/interesse.
5 | Se a solicitação for aceita, ambos os usuários são notificados da nova conexão.
6 | O usuário original agora pode ver as atividades e eventos do amigo/interesse em seu feed.

* #### Fluxo Alternativo:
Passo | Ação
-- | --
X.1 | O usuário que recebeu a solicitação opta por rejeitá-la.
X.2 | O usuário que enviou a solicitação é notificado da rejeição.
X.3 | Nenhuma conexão é estabelecida entre os usuários.
Y.1 | A solicitação permanece pendente até que o usuário adicionado tome uma ação (aceitar ou rejeitar).
Y.2 | O usuário que enviou a solicitação pode verificar o status da mesma (pendente, aceita ou rejeitada) em sua área de notificações.
Z.1 | O usuário navega até sua lista de amigos/interesses.
Z.2 | O usuário escolhe um amigo/interesse que deseja remover.
Z.3 | O aplicativo pede uma confirmação para remover o amigo/interesse.
Z.4 | Após confirmação, o amigo/interesse é removido da lista.

### UC05 - Enviar Mensagens
Campo | Descrição
-- | --
Requisitos Relacionados | O caso de uso cumpre completamente o requisito funcional, que estabelece que o sistema permita com que usuários que se tornaram amigos/interesses possam conversar entre si atravé de um chat gerado pelo próprio sistema dentro do aplicativo.
Descrição Detalhada | Este caso de uso descreve como um usuário pode enviar e receber mensagens diretas de outros usuários no aplicativo. A funcionalidade inclui a capacidade de iniciar novas conversas, receber notificações sobre novas mensagens e visualizar o histórico de conversas.
Pré-Condições | 1- O usuário deve estar logado no aplicativo. 2- O usuário deve ter um perfil configurado. 3- O usuário deve ter pelo menos um amigo/interesse adicionado para iniciar uma conversa.
Pós-Condição de Sucesso | 1- A mensagem é enviada com sucesso para o destinatário. 2- O destinatário recebe uma notificação sobre a nova mensagem. 3- A conversa é registrada no histórico de mensagens de ambos os usuários.
Pós-Condição de Falha | 1- A mensagem não é enviada devido a problemas técnicos. 2- O destinatário não recebe a notificação sobre a nova mensagem. 3- A conversa não é registrada corretamente no histórico de mensagens.
Atores Principais | 1- Usuário (Remetente). 2- Usuário (Destinatário)
Atores Secundários | Sistema de Notificação
Gatilho | O usuário decide enviar uma mensagem direta para outro usuário.
Casos Incluídos | 1- Enviar Notificação de Nova Mensagem. 2- Visualizar Histórico de Mensagens

* #### Fluxo Principal:
Passo | Ação
-- | --
1 | O usuário navega até sua lista de amigos/interesses.
2 | O usuário escolhe o amigo/interesse com quem deseja iniciar uma conversa.
3 | O usuário digita a mensagem no campo de texto.
4 | O usuário clica no botão "Enviar" para enviar a mensagem.
5 | O aplicativo processa a mensagem e a envia ao destinatário.
6 | O destinatário recebe uma notificação sobre a nova mensagem.
7 | A conversa é registrada no histórico de mensagens de ambos os usuários.

* #### Fluxo Alternativo:
Passo | Ação
-- | --
X.1 | O sistema detecta um problema técnico e a mensagem não é enviada.
X.2 | O usuário é notificado do erro e recebe a opção de tentar enviar a mensagem novamente.
X.3 | O usuário pode tentar reenviar a mensagem, reiniciando do passo 3 do fluxo principal.
Y.1 | A mensagem é enviada com sucesso e o destinatário é notificado.
Y.2 | O destinatário não responde imediatamente à mensagem.
Y.3 | A conversa é registrada no histórico, e o remetente pode visualizar a mensagem enviada e aguardar uma resposta
Z.1 | O usuário digita a mensagem no campo de texto.
Z.2 | O usuário opta por cancelar o envio da mensagem.
Z.3 | A mensagem é descartada e não é registrada no histórico.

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

### UC07 - ESCOLHA DE EVENTOS
Campo | Descrição
-- | --
Requisitos Relacionados |  este caso de uso  possibilita o usuario acessar e escolher eventos de sua preferencia
Descrição Detalhada | este caso de uso descreve o processo de escolha de eventos que os usuarios participaram. Ele envolve a coleta de eventos lançados no app, como dados, locais, descriçoes adicionadas e a escolha da preferencia do usuario
Pré-Condições | o usuario tem o acesso a todos os dados dos eventos que estão abertos no sistema onde tem a possibilidade de escolher 
Pós-Condição de Sucesso | apos a escolha deste caso de uso, o evento fica na aba de eventos programados, onde notificara qundo estiver proximo da data, e fornecendo a descriçao para ○ usuario ter acesso a qualquer momento e poder cancela-lo a qualquer momento
Pós-Condição de Falha |se o caso de uso falhar, o usuario tem a opção de tentar escolher novamente o mesmo evento, se o problema percestir nas proximas 2 tentativas aparecera uma mensagem para ele tentar em instante, se apos isso ainda persistir ele tera a possibilidade de entrar em contato com nosso sistema de atendimento ao usuario e relatar o problema
Atores Principais | usuario, sistema do app
Atores Secundários | sistema de notificação, sistema de calendario
Gatilho | O gatilho para este caso de Uso, deve ser na pagina inicial do app a aba
"eventos" onde ira mostrar todas informaçoes e opção logo abaixo "tenho interesse"
Casos Incluídos | apos a realização da inscrição no primeiro evento, n aba de "eventos" aparece-ra a nova opção Opção de "para mim" que sera uma aba de eventos com descriçoes parecidas com a que ele ja fo

* #### Fluxo Principal:
Passo | Ação
-- | --
1|o sistema carrega eventos disponiveis
2|o sistema mostra os eventos
3|o usuario le as informaçoes
4|0 usario seleciona os eventos que gostou
5|o sistema salva as informaçoes
6|o sistema coloca as informaçoes no perfil do usuario
7|o usuario pode ver todas essas nformaçoes
8|o sistema notifica proximo a data

* #### Fluxo Alternativo:
Passo | Ação
-- | --
x1|o usuario tenta escolher o evento
x2|o sistema nao reconhece todas informaçoes
x3|o sistema possibilita uma nova tentativa
y4|o usuario tenta novamente
y5|o sistema reconhece corretamente
y6|o sistema marca no perfil do usuario
y7|o usuario tem acesso as informaçoes


