Ao acessar a aba **"Partidas"** o usuário poderá fazer o gerenciamento das partidas dos times cadastrados no sistema.

**Cadastro de Partidas**
<p>Ao acessar o caso de uso o usuário terá que fornecer os seguintes dados obrigatórios: </p>

* <p> Nome do  Time 1: Tipo - Autocomplete (Lista de times cadastrados) </p>
* <p> Nome do  Time 2: Tipo - Autocomplete (Lista de times cadastrados) </p>
* <p> Data da Partida: Tipo - Data </p>
* <p> Início da Partida: Tipo - Hora </p>
* <p> Fim da Partida: Tipo - Hora </p>

Ao clicar em avançar o usuário poderá ter uma visão de como será a partida, deverá ser exibida uma tela com os a lista de jogadores de cada time, semelhante a tela que será apresentada ao iniciar a partida, exceto que não deve ser permitido o cadastro dos pontos

![](https://lh3.googleusercontent.com/3GNHZIdX56L17CYR-C33vXwLCKafYrZebKTq7AcwTkBzx2l8E582N-jm9dAlPVSF6ynXkJ7JC37jhQaTp23QCA98LAPJZAcYGpTqIZcxI4HNNQ_DanMnXG3dFYC7Yg_kJC_yGCos1Fs)

**RN01** - O usuário poderá penas adicionar dois adversários que estejam cadastrados como times no sistema.

**RN02** - Caso exista uma partida cadastrada pra um dos times na mesma data ou dentro do mesmo intervalo de tempo o sistema não deve permitir o cadastro da partida.Deverá ser exibida a seguinte mensagem : "Não é possível cadastrar a partida para essa data/horário pois o Time X estará em uma partida em andamento"

Ao clicar no botão "Cadastrar" e o sistema deverá exibir a seguinte mensagem "Partida cadastrada com sucesso!"

O usuário será então redirecionado para a lista de partidas cadastradas no sistema e poderá cadastrar uma no partida  ou ainda alterar, remover ou visualizar as partidas cadastradas

**Listar Partidas**

Este caso de uso deve permitir listar as partidas cadastradas no sistema e deverá conter os seguintes filtros:
* <p> Nome do Time: Tipo - Autocomplete (Lista de times cadastrados) </p>
* <p> Data da Partida: Tipo - Data </p>

Ao buscar por um tipo o sistema deve listar todas as partidas associadas aquele time, no seguinte formato:

* <p> Nome do Time 1: Tipo - String </p>
* <p> Nome do Time 2: Tipo - String </p>
* <p> Data da Partida: Tipo - Data </p>
* <p> Status da Partida: Tipos (Pendente Iniciar, Em andamento, Encerrada) </p>

O usuário poderá ainda na listagem realizar mais duas operações, conforme regras descritas abaixo.

**RN03** - O usuário não poderá remover partidas encerradas ou em andamento.

**RN04** - O usuário só poderá alterar partidas pendente iniciar.

**RN05** - Ao visualizar partidas enceradas ou em andamento o usuário poderá verificar o placar da partida.


