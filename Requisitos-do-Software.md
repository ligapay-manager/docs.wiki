## Requisitos Funcionais - RFs

| # | Ator| Descrição |
| - | - | - |
| RF01 | Time | Criar uma liga |
| RF02 | Time | Editar uma liga (fora do período vigente do campeonato) |
| RF03 | Time | Remover uma liga (se for time admin e se não houver mais times nela) |
| RF04 | Time | Gerar link de convite para a liga |
| RF05 | Time | Remover times da liga (se for time admin e fora do período vigente do campeonato) |
| RF06 | Time | Travar a entrada de times na liga (se for time admin) |
| RF07 | Time | Cadastrar premiações para a liga (se for time admin) |
| RF08 | Time | Editar os tipos e valores das premiações (se for time admin) |
| RF09 | Time | Remover premiações (se for time admin) |
| RF10 | Time | Visualizar os times inscritos nas liga |
| RF11 | Time | Visualizar detalhes sobre cada time incluindo histórico de pontuações e ligas participantes |
| RF12 | Time | Adicionar dinheiro na carteira via cartão de crédito |
| RF13 | Time | Adicionar dinheiro na carteira virtual via boleto |
| RF14 | Time | Realizar retirada do dinheiro da carteira (premiações ou dinheiro inserido) |
| RF15 | Time | Visualizar o histórico de entradas e saídas da carteira |
| RF16 | Time | Logar com o mesmo login do Cartola FC |
| RF17 | Time | Se inscrever em uma liga |
| RF18 | Time | Sair/desistir de uma liga |

## Requisitos Não Funcionais - RNFs

| # | Ator| Descrição |
| - | - | - |
| RNF01 | Time | Ter acesso todas as ligas e estatísticas no meu celular |
| RNF02 | Time | Ter certificação de segurança nas transações |
| RNF03 | Time | Receber o dinheiro das retiradas em menos de 24 horas |
| RNF04 | Time | O dinheiro das retiradas ir para a conta bancária do usuário |

## Regras de Negócio - RNs

| # | Ator| Descrição |
| - | - | - |
| RN01 | Sistema | Ligas com mais de um time não podem ser removidas automaticamente |
| RN02 | Sistema | Ligas não são removidas após o final da temporada, podendo assim guardar histórico sobre anos anteriores e serem disputadas novamente no ano seguinte |
| RN03 | Sistema | Em caso de remoção de liga (time admin) ou desistência de um time (time comum), o dinheiro antes gasto na inscrição volta para a carteira (apenas fora do período vigente do campeonato) |
| RN04 | Sistema | O Time só poderá entrar em uma liga caso tenha saldo na carteira virtual |
| RN05 | Sistema | Ligas e premiações só podem ser modificadas fora do período vigente do campeonato |

## Histórias de Usuário

...
<br>
...
<br>
...