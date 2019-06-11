Essa funcionalidade tem como objetivo fazer a gestão de uma partida em andamento.

Ao clicar em **"Iniciar partida"** o sistema irá listar as partidas cadastradas e com o _Status_ "Pendente iniciar" ou "Em Andamento", marcadas para data atual.

**RN01** - O  usuário não poderá iniciar partidas com Status "Encerrada".

**RN02** - O usuário não poderá iniciar partidas com o _Status_ "Pendente iniciar" caso a data da parida seja diferente da data atual.

Ao iniciar uma partida o usuário terá a a seguinte visão.


![](https://lh4.googleusercontent.com/mcfuewNL1KXBUfXso_ujiOuU2AgNLc9xwTpUP-HKME-kcMn0DEIgHVKVw1Ly8WtU1HmCvl1Zo8dzTzfc_jvUexcJGiEaMhcSfUXOcs0z)

Ele poderá então cadastrar os pontos marcados na partida por jogador, estes deverão ser incrementados no placar do time.

**Tempos da Partida**

No fim da tela principal da partida o sistema deve exibir dois botões relacionados ao tempo da partida, denominados "Pausa no tempo" e "Fim de Tempo".

**Fim da Partida**

Deverá ser exibido um botão no rodapé da página denominado "Encerrar Partida", ao clicar o usuário será direcionado a tela de resumo com os dados da partidas (placar individual e geral do time), e antes de finalizar deverá confirmar a operação após a seguinte mensagem "Caro usuário, tem certeza que deseja encerrar a partida? Verifique os dados antes de encerrar pois ao confirmar a operação o placar não poderá ser alterado."

**RN03** - Para garantir a idoneidade dos dados da partida estes não poderão ser alterados em partidas encerradas, exceto é claro, via banco.

Ao confirmar a operação o sistema deverá exibir a seguinte mensagem  

"Partida encerrada com sucesso! 
Time A 100 pontos X Time B 70 Pontos"

Caso o usuário deseje poderá visualizar novamente os dados da partida, acessando a aba Partidas > Listar Partidas > Visualizar Partidas.