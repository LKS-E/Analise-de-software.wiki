#  Requisitos
## Requisitos de Usuário
### Must Have
> UR - 1 Como usuário, quero criar eventos, para organização de atividades sociais, grupos de estudo ou eventos culturais dentro da comunidade acadêmica.

> UR - 2 Como usuário, quero ter sugestões de conexão com pessoas semelhantes comigo, para ter mais chances de desenvolver um relacionamento.

> UR - 3 Como usuário, quero eventos sugeridos com base nos meus interesses, círculo social e localização, para socializar com pessoas que eu gostar.

> UR - 4 Como usuário, quero participar de eventos que me interessar, para socializar.

> UR - 5 Como usuário, quero criar um perfil ao me inscrever no site, incluindo informações básicas como nome, idade, curso e interesses para facilitar a conexão com outros estudantes.

> UR - 6 Como usuário, quero pesquisar e visualizar perfis de outros usuários, com a capacidade de filtrar por curso, interesses e outras características relevantes, para encontrar potenciais amigos ou parceiros de estudo.

> UR - 7 Como usuário, quero participar de fóruns e grupos de discussão sobre temas acadêmicos, sociais ou de lazer, para interagir com outros estudantes e construir relações mais profundas.

> UR - 8 Como usuário, quero marcar encontros com outros usuários, para construir relações mais profundas.

> UR - 9 Como usuário, quero visualizar fotos e vídeos durante eventos, para acompanhar o que meus amigos estão fazendo.

> UR - 10 Como usuário, quero postar fotos e vídeos com tempo limite de visualização de 1 dia, para mostrar aos meus amigos o que estou fazendo.

> UR - 11 Como usuário, quero postar fotos e vídeos durante ou depois dos eventos que eu participar, para marcar memórias com meus amigos.

> UR - 12 Como usuário, quero curtir as fotos e vídeos que foram postados durante e/ou depois do evento, para mostrar que me importo com meus conhecidos.

> UR - 13 Como usuário, quero ver as fotos das pessoas que eu for conversar, para nivelar o meu interesse na pessoa.

> UR - 14 Como usuário, quero poder compartilhar meu perfil, para que meus amigos me encontrem com mais facilidade.

### Should Have
> UR - 15 Como usuário, quero ter a opção de desenvolver um relacionamento amoroso ou de amizade, para não decepcionar pessoas.

> UR - 16 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - 17 Como usuário, quero um sistema de avaliação de eventos que me permita compartilhar feedback construtivo e contribuir para a melhoria contínua da qualidade dos eventos disponíveis na plataforma.

> UR - 18 Como usuário, quero ter a opção de denunciar outros usuários por não estarem cumprindo com as diretrizes do aplicativo, para me sentir seguro dentro do aplicativo.

### Could Have
> UR - 19 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses, círculo social e localização, para ir nos eventos que eu gostar.

> UR - 20 Como usuário, quero receber notificações de sugestão de conexão com pessoas que eu talvez conheça, ou tenha interesse, para encontrar pessoas que eu tenha interesse mais facilmente.

> UR – 21 Como usuário, quero ter a opção de compartilhar mídias como fotos e vídeos nas conversas privadas, para enriquecer as interações e permitir uma comunicação mais visual e pessoal.

> UR – 22 Como usuário, quero poder enviar "emojis" ou adesivos durante as conversas para expressar sentimentos e emoções, tornando as interações mais dinâmicas e envolventes.

### Would Have
> UR - 23 Como usuário, gostaria de trocar de perfil rapidamente, como no Instagram, para não perder muito tempo trocando de conta.

> UR - 24 Como usuário, quero uma lista de quebras de gelo para iniciar conversas de forma eficaz, facilitando o engajamento inicial e a construção de relacionamentos.

## Requisitos de Sistema
### Requisitos Funcionais
|RQF - 1 | Filtragem de eventos |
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

|RQF - 2 | Sugestão de conexões |
|-|-|
| Função | Sugerir conexão de pessoas semelhantes |
|Descrição | O aplicativo terá uma aba específica para sugerir conexões com usuários com interesses semelhantes. Disponibilizando a opção de conversa entre os mesmos. |
|Entradas | Lista de interesses do usuário |
|Origem | Aba para criar novas conexões |
|Saídas | Lista de conexões possíveis |
|Destino | Aba de criar conexões possíveis |
|Ação | 1) Enviar lista de interesses do usuário para o Back-end. 2) Receber lista de usuários com interesses semelhantes. 3) Escolher 1- "Pedir para Conectar" ou 2- "Não quero". 4) Se escolher a 1ª opção, envia a solicitação de conexão. 5) Se o usuário aceitar, cria a opção de conversar por mensagem.  |
|Pré-condição | Nenhuma |
|Pós-condição | Nova conexão |
|Efeitos Colaterais | Consome mais dados móveis, por carregar várias fotos |

|RQF - 3 | Interação entre usuários e eventos |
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

|RQF - 4| Avaliação de eventos |
|-|-|
| Função | Avaliação de eventos pelos os usuários |
|Descrição | Esta função permite o usuário avaliar o evento no qual ele participou, podendo dar o Feedback positivo ou podendo ate mesmo fazer reclamação de algo que poderia melhorar nos próximos eventos|
|Entradas | Pós evento - dar Feedback e avaliação|
|Origem | Após evento constatado que foi finalizado - aba para conclusão e avaliação|
|Saídas |Nenhuma|
|Destino | Finalizado eventos - Feedback vai para armazenamento do aplicativo- analisando possíveis melhorias|
|Ação | Se avaliações e Feedback bons - compartilharemos e pessoas verão que festas indicadas realmente batem com o que procuram. Se negativa - analisar e ver se a melhoria está a nosso alcance ou a dos organizadores de eventos|
|Pré-condição | Haver participado do evento sugerido no aplicativo - para após realizar a avaliação|
|Pós-condição | Receber o agradecimento pela avaliação - encontrar mais eventos com as mesmas características|
|Efeitos Colaterais | Nenhum significativo. |

|RQF - 5| Conexão entre usuários |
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

|RQF - 6| Notificação de conexão |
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
> RQNF - 1 O aplicativo deve seguir as regulamentações da LGPD. [Segurança]

> RQNF - 2 O aplicativo deve conter testes unitários para todas as funcionalidades. [Segurança]

> RQNF - 3 O servidor deve ter um firewall. [Segurança]

> RQNF - 4 A empresa deve ter os seus termos de uso. [Segurança; Regulamentação]

> RQNF - 5 O aplicativo não deve infringir nenhum direito humano. [Segurança; Ética]

> RQNF - 6 O aplicativo deve ser compatível com iOS e Android. [Portabilidade]

> RQNF - 7 O Back-end deve funcionar nos Sistemas Operacionais: Linux, Mac e Windows. [Portabilidade]

> RQNF - 8 O aplicativo deve ser desenvolvido em Javascript. [Desenvolvimento]

> RQNF - 9 Para o desenvolvimento do aplicativo, deve ter dois programadores front-end. [Organização; Desenvolvimento]

> RQNF - 10 Para o desenvolvimento do aplicativo, deve ter um gerente de projeto. [Organização; Desenvolvimento]

> RQNF - 11 Para o desenvolvimento do aplicativo, deve ter dois programadores Back-end. [Organização; Desenvolvimento]

> RQNF - 12 A empresa deve ter pelo menos um funcionário que estará coletando informações das necessidades dos usuários. [Operacional]

> RQNF - 13 O aplicativo deve ser escalável para lidar com um aumento no número de usuários e eventos, garantindo que a experiência do usuário não seja comprometida. [Escalabilidade]

> RQNF - 14 O aplicativo deve ocupar no máximo 1GB do armazenamento do aparelho. [Espaço]

> RQNF - 15 O servidor do aplicativo deve estar disponível integralmente. [Usabilidade]

> RQNF - 16 O aplicativo não deve consumir mais de 1GB de internet por mês. [Usabilidade]

> RQNF - 17 A empresa deve ter pelo menos uma pessoa para suporte ao usuário por 24 horas. [Usabilidade]

> RQNF - 18 O servidor deve ser reiniciado novamente em menos de 5h caso ocorra alguma falha inesperada. [Eficiência; Usabilidade]

> RQNF - 19 O tempo de resposta do aplicativo deve ser menor do que 10 segundos. [Velocidade; Desempenho]

> RQNF - 20 O software deve ter mais de 50 usuários. [Desempenho; Dependência]

> RQNF – 21 O aplicativo deve ser capaz de lidar com 100 usuários simultâneos com estabilidade e desempenho. [Desempenho]

> RQNF - 22 O design do aplicativo deve ser simples para que qualquer pessoa aprenda a utilizá-lo em 2 dias. [Acessibilidade]

> RQNF - 23 O aplicativo deve ter uma renda bruta mínima de 110 reais por mês. [Contabilidade]

> RQNF - 24 O desenvolvimento do projeto não deve custar mais de 100 reais por mês. [Contabilidade]


## Matriz de rastreabilidade
|| UR - 01 | UR-02 | UR-03 | UR-04 | UR-05 | UR-06 | UR-07 | UR-08 | UR-09 | UR-10 | UR-11 | UR-12 | UR-13 | UR-14 | UR-15 | UR-16 | UR-17 | UR-18 | UR-19 | UR-20 | UR-21 | UR-22 | UR-23 | UR-24 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01  |   |   | X |   |   |   |   |   |   |   |   |   |   |   |   |   |   | X | 
| RQF-02  |   | X |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | X |
| RQF-03  |   |   |   | X |
| RQF-04  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | X |
| RQF-05  |   |   |   |   |   | X | 
| RQF-06  |   |   |   | 
| RQNF-01 |   |   |   |  
| RQNF-02 |   |   |   | 
| RQNF-03 |   |   |   | 
| RQNF-04 |   |   |   |  
| RQNF-06 |   |   |   
| RQNF-07 |   |   |   
| RQNF-08 |   |   | 
| RQNF-09 |   |   | 
| RQNF-10 |   |   | 
| RQNF-11 |   |   | 
| RQNF-12 |   |   |   
| RQNF-13 |   |   | 
| RQNF-14 |   |   | 
| RQNF-15 |   |   | 
| RQNF-16 |   |   | 
| RQNF-17 |   |   | 
| RQNF-18 |   |   | 
| RQNF-19 |   |   | 
| RQNF-20 |   |   | 
| RQNF-21 |   |   | 
| RQNF-22 |   |   | 
| RQNF-23 |   |   | 
| RQNF-24 |   | X |   |   |   | X |   | X |   |   |   |   | X | X |   | X |   |   |   | X |