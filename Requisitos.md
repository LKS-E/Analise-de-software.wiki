#  Requisitos
## Requisitos de Usuário
### Must Have

> UR - 01 Como usuário, quero criar eventos, para socializar.

> UR - 02 Como usuário, quero colocar minhas informações no meu perfil, para que outros usuários me conheçam.

> UR - 03 Como usuário, quero ter sugestões de conexão com pessoas semelhantes comigo, para ter mais chances de desenvolver um relacionamento.

> UR - 04 Como usuário, quero eventos sugeridos com base nos meus interesses, círculo social e localização, para para socializar com pessoas que eu gostar.

> UR - S5 Como usuário, quero poder me cadastrar no aplicativo usando meu e-mail da faculdade para acessar os eventos exclusivos da instituição.

> UR - S6 Como usuário, de eventos, desejo criar e gerenciar eventos dentro do aplicativo, especificando detalhes como data, hora, local e descrição.

> UR - S7 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses e localização.

> UR - S8 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

### Should Have
> UR - 09 Como usuário, quero ter a opção de desenvolver um relacionamento amoroso ou de amizade, para não decepcionar pessoas.

> UR - 10 Como usuário, quero ver as fotos das pessoas que eu for conversar, para nivelar o meu interesse na pessoa.

> UR - 11 Como usuário, quero poder interagir com outros usuários interessados nos mesmos eventos, facilitando a comunicação e a formação de grupos.

> UR - 12 Como usuário, quero poder compartilhar meu perfil, para que meus amigos me encontrem com mais facilidade.

> UR - 13 Como usuário, quero poder me cadastrar no aplicativo usando meu e-mail da faculdade para acessar os eventos exclusivos da instituição.

### Could Have
> UR - 14 Como usuário, quero receber notificações sobre novos eventos com base nos meus interesses, círculo social e localização.

### Would Have
> UR - 15 Como usuário, gostaria de trocar de perfil rapidamente, como no Instagram, para não perder muito tempo trocando de conta.

## Requisitos de Sistema
### Requisitos Funcionais
|RQF - S1 |  |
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

|RQF - 02 |  |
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

|RQF - 03 |  |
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

|RQF - 04|  |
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

> RQNF - 05 O servidor do aplicativo deve estar disponível integralmente.

> RQNF - 06 O Back-end deve funcionar nos Sistemas Operacionais: Linux, Mac e Windows.

> RQNF - 07 O desenvolvimento do projeto não deve custar mais de 100 reais por mês.

> RQNF - 08 O software deve ter mais de 50 usuários.

## Matriz de rastreabilidade
|| UR - 1 | UR-2 | UR-3 |
|-|-|-|-|
|RQF-01 | X | X  | X 
|RQF-01 | X  |  |  
|RQNF-01 |   | X  |  
|RQNF-02 |   |   |X  
|RQNF-03 |   |   |  
|RQNF-04 |   |   | 