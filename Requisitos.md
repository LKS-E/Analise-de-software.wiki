#  Requisitos
## Requisitos de Usuário
### Must Have

> UR - M1 Como usuário, quero criar eventos, para socializar.

> UR - M2 Como usuário, quero ter sugestões de conexão com pessoas semelhantes comigo, para ter mais chances de desenvolver um relacionamento.

> UR - M3 Como usuário, quero eventos sugeridos com base nos meus interesses, círculo social e localização, para para socializar com pessoas que eu gostar.

> UR - S6 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses e localização. interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - S8 Como usuário, quero criar um perfil ao me inscrever no site, incluindo informações básicas como nome, idade, curso e interesses para facilitar a conexão com outros estudantes.

> UR - S9 Como usuario, quero pesquisar e visualizar perfis de outros usuários, com a capacidade de filtrar por curso, interesses e outras características relevantes, para encontrar potenciais amigos ou parceiros de estudo.

> UR - N10 Como usuario, quero participar de fóruns e grupos de discussão sobre temas acadêmicos, sociais ou de lazer, para interagir com outros estudantes e construir relações mais profundas.

> UR - N11 Como usuario, quero poder marcar eventos e encontros com outros usuários, facilitando a organização de atividades sociais, grupos de estudo ou eventos culturais dentro da comunidade acadêmica. 

> UR - A12 Como usuario, quero visualizar fotos e vídeos durante eventos, para acompanhar o que meus amigos estão fazendo.

> UR - Como usuário, quero postar fotos e vídeos com tempo limite de visualização de 1 dia, para mostrar aos meus amigos o que estou fazendo.

> UR - Como usuário, quero postar fotos e vídeos durante ou depois dos eventos que eu participar, para marcar memórias com meus amigos.

> UR - Como usuário, quero curtir as fotos e vídeos que foram postados durante e/ou depois do evento, para mostrar que me importo com meus conhecidos.

### Should Have
> UR - 13 Como usuário, quero ter a opção de desenvolver um relacionamento amoroso ou de amizade, para não decepcionar pessoas.

> UR - 14 Como usuário, quero ver as fotos das pessoas que eu for conversar, para nivelar o meu interesse na pessoa.

> UR - 15 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - 16 Como usuário, quero poder compartilhar meu perfil, para que meus amigos me encontrem com mais facilidade.

> UR - 17 Como usuário, quero poder incluir meu e-mail da faculdade na minha conta, para acessar os eventos exclusivos da instituição.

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
|Efeitos Colaterais | Nenhum significativo.|

|RQF - A4| Avaliação de eventos |
|-|-|
| Função | Avaliação de eventos pelos os usuários |
|Descrição | Esta função permite o usuário avaliar o evento no qual ele participou, podendo dar o Feedback positivo ou podendo ate mesmo fazer reclamação de algo que poderia melhorar nos próximos eventos|
|Entradas | Pós evento - dar Feedback e avaliação|
|Origem | Após evento constatado que foi finalizado - aba para conclusão e avaliação|
|Saídas |Nenhuma|
|Destino | Finalizado eventos - Feedback vai para armazenamento do app - analisando possíveis melhorias|
|Ação | Se avaliações e Feedback bons - compartilharemos e pessoas verão que festas undixadas realmente batem com oq procuram “ se negativa-  analisar e ver se a melhoria está a nosso alcance ou a dos organizadores de eventos|
|Pré-condição | Haver participado do evento sugerido no app - para após realizar a avaliação|
|Pós-condição | Receber o agradecimento pela avaliação - encontrar mais eventos com as mesmas características|
|Efeitos Colaterais | Nenhum significativo. |

|RQF - 05| Match entre os usuarios |
|-|-|
| Função | Interação entre os usuários |
|Descrição | Esta função permite que dois usuários sejam considerados um "match" quando ambos expressam interesse mútuo um pelo outro. |
|Entradas | Dados dos perfis dos usuários, incluindo interesses, preferências e informações de contato. |
|Origem | Algoritmo de correspondência do aplicativo que analisa os perfis dos usuários em busca de interesses mútuos. |
|Saídas | Indicação de "match" entre dois usuários. |
|Destino | Interface do usuário que exibe a correspondência de "match". |
|Ação | Analisar os perfis dos usuários em busca de interesses mútuos e indicar um "match" quando o interesse é recíproco. |
|Pré-condição | Os perfis dos usuários devem estar completos e atualizados com informações relevantes. |
|Pós-condição | Os usuários recebem notificação e/ou indicativo de "match" na interface do aplicativo. |
|Efeitos Colaterais | Nenhum significativo. |

|RQF - 06| Notificação de match |
|-|-|
| Função | Notificar os usuários |
|Descrição | A plataforma envia notificações aos usuários sempre que um novo "match" é feito, informando sobre a correspondência mútua de interesse entre os dois usuários. |
|Entradas | Dados dos perfis dos usuários com "matches". |
|Origem | Sistema de correspondência e notificação do aplicativo. |
|Saídas | Notificações de novos "matches". |
|Destino | Dispositivo do usuário (ex: smartphone, tablet) para exibir as notificações. |
|Ação | Enviar notificações automáticas sempre que um novo "match" for registrado entre dois usuários. |
|Pré-condição | As configurações de notificações devem estar ativadas para o usuário. |
|Pós-condição | Os usuários são notificados imediatamente sobre novos "matches" na plataforma. |
|Efeitos Colaterais | Nenhum significativo. |


### Requisitos Não-funcionais
> RQNF - S1 O aplicativo deve seguir as regulamentações de proteção de dados. [Proteção]

> RQNF - S2 O aplicativo deve ser compatível com iOS e Android. [Portabilidade]

> RQNF - 0 O tempo de resposta do aplicativo deve ser menor do que 10 segundos. [Velocidade; Desempenho]

> RQNF - 0 O design do aplicativo deve ser simples o suficiente para que qualquer pessoa aprenda a utilizá-lo em 2 dias. [Acessibilidade]

> RQNF - 0 O servidor do aplicativo deve estar disponível integralmente.

> RQNF - 0 O Back-end deve funcionar nos Sistemas Operacionais: Linux, Mac e Windows.

> RQNF - 0 O desenvolvimento do projeto não deve custar mais de 100 reais por mês.

> RQNF - 0 O software deve ter mais de 50 usuários.

> RQNF - 0 O aplicativo deve ser escalável para lidar com um aumento no número de usuários e eventos, garantindo que a experiência do usuário não seja comprometida. [Escalabilidade]

> RQNF – 0 O aplicativo deve ser capaz de lidar com 100 usuários simultâneos mantendo a estabilidade e o desempenho.

> RQNF - 0 Deve ser capaz de recuperar-se automaticamente de falhas e erros, minimizando o impacto na experiência do usuário.

> RQNF - 0 Deve ser acessível para pessoas com diferentes níveis de habilidade técnica e necessidades de acessibilidade

> RQNF - 0 O aplicativo deve ser confiável e livre de falhas, com testes rigorosos de qualidade para garantir uma experiência estável para o usuário.

> RQNF - 0 O aplicativo deve suportar múltiplos idiomas e ser capaz de se adaptar dinamicamente à localização do usuário.

> RQNF - 0 Deve fornecer conteúdo relevante e personalizado com base na região e preferências de idioma do usuário.

> RQNF - 0 Deve oferecer suporte a tecnologias assistivas e fornecer uma experiência inclusiva para todos os usuários.

> RQNF - 0 O aplicativo deve ser capaz de se integrar com outras plataformas e serviços externos, como calendários, sistemas de mensagens e redes sociais, para facilitar a comunicação e interação entre os usuários.

> RQNF - 0 Deve seguir os padrões e protocolos de integração estabelecidos para garantir uma interoperabilidade suave com outras ferramentas e serviços

> RQNF - 0 A interface do usuário deve ser intuitiva e fácil de usar, com navegação clara e instruções compreensíveis.

> RQNF - 0  O APP DEVE OFERECER AO USUARIO A OPÇÃO DE DENUNCIAR OUTROS USUARIOS POR NÃO ESTAR COMPRINDO COM DIRETRIZES INFORMADAS

> RQNF - 0  O APP DEVE TER VEREFICAÇÃO DE USUARIO POR BIOMETRIA CADASTRADA NO APARELHO

> RNF - 0 O app deve ocupar no máximo 1GB do armazenamento do aparelho. [Espaço]
## Matriz de rastreabilidade
|| UR - 01 | UR-02 | UR-03 | UR-04 | UR-05 | UR-06 | UR-07 | UR-08 | UR-09 | UR-10 | UR-11 | UR-12 | UR-13 | UR-14 | UR-15 | UR-16 | UR-17 | UR-18 | UR-19 | UR-20 | UR-21 | UR-22 | UR-23 | UR-24 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01  | X |   | X | X |
| RQF-02  |   | x | x |  
| RQF-03  |   |   |   | X
| RQF-04  |   |   |   | 
| RQF-05  |   |  X |  | X
| RQF-06  |   |   |   | 
| RQNF-01 |   | X |   | X
| RQNF-02 |   |   | X | 
| RQNF-03 | X  |   |  | 
| RQNF-04 |   |  X |  | X
| RQNF-06 | X  | X  |   
| RQNF-07 |   |   |   
| RQNF-08 |   |   |   