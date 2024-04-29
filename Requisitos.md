#  Requisitos
## Requisitos de Usuário
### Must Have

> UR - M1 Como usuário, quero criar eventos, para socializar.

> UR - M2 Como usuário, quero ter sugestões de conexão com pessoas semelhantes comigo, para ter mais chances de desenvolver um relacionamento.

> UR - M3 Como usuário, quero eventos sugeridos com base nos meus interesses, círculo social e localização, para para socializar com pessoas que eu gostar.

> UR - S4 Como usuário, quero poder me cadastrar no aplicativo usando meu e-mail da faculdade para acessar os eventos exclusivos da instituição.

> UR - S5 Como usuário, de eventos, desejo criar e gerenciar eventos dentro do aplicativo, especificando detalhes como data, hora, local e descrição.

> UR - S6 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses e localização.

> UR - S7 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - N8 Como usuário, quero poder criar um perfil ao se inscrever no site, incluindo informações básicas como nome, idade, curso e interesses para facilitar a conexão com outros estudantes.

> UR - N9 Como usuario, quero poder pesquisar e visualizar perfis de outros usuários, com a capacidade de filtrar por curso, interesses e outras características relevantes, para encontrar potenciais amigos ou parceiros de estudo.

> UR - N10 Como usuario, quero poder participar de fóruns e grupos de discussão sobre temas acadêmicos, sociais ou de lazer, para interagir com outros estudantes e construir relações mais profundas.

> UR - N11 Como usuario, quero poder marcar eventos e encontros com outros usuários, facilitando a organização de atividades sociais, grupos de estudo ou eventos culturais dentro da comunidade acadêmica. 

> UR - A12 Como usuario, quero uma área que durante eventos veja pessoas postando foto e já possa dar like, para marcar algo com ela instantaneamente.

### Should Have
> UR - 13 Como usuário, quero ter a opção de desenvolver um relacionamento amoroso ou de amizade, para não decepcionar pessoas.

> UR - 14 Como usuário, quero ver as fotos das pessoas que eu for conversar, para nivelar o meu interesse na pessoa.

> UR - 15 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - 16 Como usuário, quero poder compartilhar meu perfil, para que meus amigos me encontrem com mais facilidade.

> UR - 17 Como usuário, quero poder me cadastrar no aplicativo usando meu e-mail da faculdade para acessar os eventos exclusivos da instituição.

> UR - F20 Como usuário, quero um sistema de avaliação de eventos que me permita compartilhar feedback construtivo e contribuir para a melhoria contínua da qualidade dos eventos disponíveis na plataforma.

### Could Have
> UR - 18 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses, círculo social e localização.

> UR – F21 Como usuário, quero ter a opção de compartilhar mídias como fotos e vídeos nas conversas privadas, para enriquecer as interações e permitir uma comunicação mais visual e pessoal.

> UR – F22 Como usuário, quero poder enviar "emojis" ou adesivos durante as conversas para expressar sentimentos e emoções, tornando as interações mais dinâmicas e envolventes.

### Would Have
> UR - M19 Como usuário, gostaria de trocar de perfil rapidamente, como no Instagram, para não perder muito tempo trocando de conta.

> UR - F23 Como usuário, quero uma lista de quebras de gelo para iniciar conversas de forma eficaz, facilitando o engajamento inicial e a construção de relacionamentos.

## Requisitos de Sistema
### Requisitos Funcionais
|RQF - S1 | Filtragem de eventos |
|-|-|
| Função |Filtragem de eventos por interesses |
|Descrição |Esta função permite aos usuários filtrar eventos com base em seus interesses especificados, garantindo que recebam informações relevantes e personalizadas sobre eventos |
|Entradas | Lista de interesses do usuário - Lista de eventos disponíveis |
|Origem | Interface do usuário ou sistema que solicita a filtragem de eventos |
|Saídas |  Lista de eventos filtrados com base nos interesses do usuário|
|Destino | Interface do usuário que exibe os eventos filtrados |
|Ação |1. Receber lista de interesses do usuário.  2. Receber lista de eventos disponíveis.  3. Comparar interesses do usuário com os interesses associados a cada evento.  4. Selecionar eventos que correspondem aos interesses do usuário.  5. Retornar a lista de eventos filtrados|
|Pré-condição |As listas de interesses do usuário e eventos disponíveis devem estar disponíveis e atualizadas |
|Pós-condição |O usuário recebe uma lista de eventos filtrados com base em seus interesses especificados |
|Efeitos Colaterais |Nenhum significativo.|

|RQF - M2 | Sugestão de conexões |
|-|-|
| Função | Sugerir conexão de pessoas semelhantes |
|Descrição | O aplicativo terá uma aba específica para sugerir conexões com usuários com interesses semelhantes. Disponibilizando a opção de conversa entre os mesmos. |
|Entradas | Lista de interesses do usuário |
|Origem | Aba para criar novas conexões |
|Saídas | Lista de conexões possíveis |
|Destino | Aba de criar conexões possíveis |
|Ação | 1) Enviar lista de interesses do usuário para o backend. 2) Receber lista de usuários com interesses semelhantes. 3) Escolher 1- "Pedir para Conectar" ou 2- "Não quero". 4) Se escolher a 1ª opção, envia a solicitação de conexão. 5) Se o usuário aceitar, cria a opção de conversar por mensagem.  |
|Pré-condição | Nenhuma |
|Pós-condição | Nova conexão |
|Efeitos Colaterais | Consome mais dados móveis, por carregar várias fotos |

|RQF - N3 | Interação entre usuarios/eventos |
|-|-|
| Função | Participar |
|Descrição |Usuário expressa interesse em participar de um evento específico.|
|Entradas |ID do evento|
|Origem |Página do evento |
|Saídas |Confirmação de inscrição|
|Destino |Banco de Dados|
|Ação |Registra a intenção do usuário de participar.|
|Pré-condição |O evento está aberto para inscrições.|
|Pós-condição |O usuário é registrado como um participante do evento.|
|Efeitos Colaterais |Não aplicável|

|RQF - A4|Avaliação de eventos |
|-|-|
| Função |Avaliação de eventos pelos os usuários |
|Descrição |esta função permite o usuário avaliar o evento no qual ele participou, podendo dar o Feedback positivo ou podendo ate mesmo fazer reclamação de algo que poderia melhorar nos próximos eventos|
|Entradas |Pós evento - dar Feedback e avaliação|
|Origem | após evento constatado que foi finalizado - aba para conclusão e avaliação|
|Saídas |Nenhuma|
|Destino |finalizado eventos - Feedback vai para armazenamento do app - analisando possíveis melhorias|
|Ação |se avaliações e Feedback bons - compartilharemos e pessoas verão que festas undixadas realmente batem com oq procuram “ se negativa-  analisar e ver se a melhoria está a nosso alcance ou a dos organizadores de eventos|
|Pré-condição |haver participado do evento sugerido no app - para após realizar a avaliação|
|Pós-condição | receber o agradecimento pela avaliação - encontrar mais eventos com as mesmas características|
|Efeitos Colaterais |Nenhuma|

|RQF - 05|  |
|-|-|
| Função |  |
|Descrição |  |
|Entradas |  |
|Origem |  |
|Saídas |  |
|Destino |  |
|Ação |  |
|Pré-condição |  |
|Pós-condição |  |
|Efeitos Colaterais |  |

|RQF - 06|  |
|-|-|
| Função |  |
|Descrição |  |
|Entradas |  |
|Origem |  |
|Saídas |  |
|Destino |  |
|Ação |  |
|Pré-condição |  |
|Pós-condição |  |
|Efeitos Colaterais |  |


### Requisitos Não-funcionais
> RQNF - S1 O aplicativo deve seguir as regulamentações de proteção de dados. [Proteção]

> RQNF - S2 O aplicativo deve ser compatível com iOS e Android. [Portabilidade]

> RQNF - S3 O tempo de resposta do aplicativo deve ser menor do que 10 segundos. [Velocidade; Desempenho]

> RQNF - S4 O design do aplicativo deve ser simples o suficiente para que qualquer pessoa aprenda a utilizá-lo em 2 dias. [Acessibilidade]

> RQNF - M5 O servidor do aplicativo deve estar disponível integralmente.

> RQNF - M6 O Back-end deve funcionar nos Sistemas Operacionais: Linux, Mac e Windows.

> RQNF - M7 O desenvolvimento do projeto não deve custar mais de 100 reais por mês.

> RQNF - M8 O software deve ter mais de 50 usuários.

> RQNF - N9 O aplicativo deve ser responsivo e capaz de lidar com picos de tráfego durante eventos e períodos de alta atividade sem queda de desempenho significativa.[Desempenho]

> RQNF - N10 Deve ser implementado um alto nível de segurança para proteger os dados dos usuários, incluindo informações de perfil e mensagens, contra acesso não autorizado. [Segurança] 

> RQNF - N11 O aplicativo deve ser escalável para lidar com um aumento no número de usuários e eventos, garantindo que a experiência do usuário não seja comprometida. [Escalabilidade]

> RQNF - N12 O aplicativo pode oferecer recursos baseados em localização para permitir que os usuários descubram eventos próximos a eles e se conectem com pessoas que estão participando desses eventos. [Localização]

## Matriz de rastreabilidade
|| UR - 01 | UR-02 | UR-03 | UR-04 | UR-05 | UR-06 | UR-07 | UR-08 | UR-09 | UR-10 | UR-11 | UR-12 | UR-13 | UR-14 | UR-15 | UR-16 | UR-17 | UR-18 | UR-19 | UR-20 | UR-21 | UR-22 | UR-23 | UR-24 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01  | X |   | X 
| RQF-02  |   | x |  
| RQF-03  |   |   |  
| RQF-04  |   |   |  
| RQF-05  |   |   |  
| RQF-06  |   |   |  
| RQNF-01 |   | X | 
| RQNF-02 |   |   | X  
| RQNF-03 |   |   |   
| RQNF-04 |   |   |   
| RQNF-05 |   |   |   
| RQNF-06 |   |   |   
| RQNF-07 |   |   |   
| RQNF-08 |   |   |   