Tutorial de como usar os comandos do plugin, para ver a lista completa de permissões, [clique aqui](https://github.com/HenriqueNapimo1/EventManager/wiki/Lista-de-Comandos-e-Permissões).

# Eventmanager
Tutorial sobre o comando /eventmanager

### /eventmanager info
Mostra informações sobre o plugin. Não requer permissões

### /eventmanager config
Um jeito de ver e modificar as configurações do plugin. Precisa da permissão `eventmanager.admin`  
**Subcomandos:**
#### /eventmanager config list
Mostra uma lista com todas as configurações
#### /eventmanager config info [config]
Vê a descrição dessa configuração e o valor atual
#### /eventmanager config set [config] [valor]
Modifica o valor da configuração desejada para o valor inserido


### /eventmanager reload
Recarrega as configurações. Precisa da permissão `eventmanager.admin`  
Esse comando recarrega o arquivo `mensagens.yml` e o arquivo `config.yml`, ele também cancela todos os eventos ativos no momento, então, tenha cuidado antes de usar!

# Evento
Tutorial sobre o comando /evento

### /evento criar [nome] [prêmio]
Comando para criar um evento. Precisa da permissão `eventmanager.admin`  
O nome se refere ao nome do evento, podendo ser qualquer coisa; E o prêmio precisa ser um número, ele será a quantidade de dinheiro dado ao ganhador (ou aos ganhadores) no fim do evento. Esse valor pode ser limitado nas configurações.

### /evento entrar
Entra no evento. Precisa da permissão `eventmanager.entrar`  
O inventário do jogador será limpo, mas será salvo, e quando o jogador sair do evento, ele será restaurado.  
Caso o jogador tenha a permissão `eventmanager.staff`, o jogador entrará no evento no modo espectador, não podendo participar.  

### /evento sair
Sai do evento. Precisa da permissão `eventmanager.entrar`  
Caso o jogador não tenha a permissão `eventmanager.staff`, o seu inventário e sua posição serão restaurados. Caso tenha, somente sua posição será restaurada.

### /evento anunciar
Anuncia o evento para todos os jogadores online. Precisa da permissão `eventmanager.mod`  
Esse comando anuncia o evento para os jogadores, independente do anúncio automático, e pode ser usado a qualquer hora.

### /evento iniciar
Inicia o evento. Precisa da permissão `eventmanager.admin`  
Esse comando tranca o evento, não permitindo a entrada de mais nenhum jogador e teletransporta todos os jogadores atuais para o spawn.

### /evento bc [mensagem]
Envia a mensagem inserida à todos os jogadores participando do evento. Precisa da permissão `eventmanager.mod`  
Essa mensagem pode ser qualquer coisa, não tendo limitações. Os jogadores também receberão um aviso sonoro.

### /evento flags
Abre um menu visual para modificar informações. Precisa da permissão `eventmanager.admin`  
Nesse menu, você pode alterar o gamemode dos jogadores, ativar ou desativar o PvP, ativar ou desativar o fly, ativar ou desativar a invencibilidade e ativar ou desativar o renascimento dos jogadores. Para alterar, basta clicar nos corantes, que ficam abaixo dos símbolos.

### /evento ban [nick]
Bane um jogador de entrar no evento. Precisa da permissão `eventmanager.mod`  
O nick precisa ser de um jogador que esteja online no momento, esse comando não permitirá mais a entrada desse jogador no evento, só podendo ser permitida com o comando de unban

### /evento unban [nick]
Dá unban em um jogador do evento. Precisa da permissão `eventmanager.mod`
O nick precisa ser de um jogador que esteja online no momento e que esteja banido do evento. Isso voltará a permitir a entrada desse jogador no evento.

### /evento daritem
Dá um item específico aos jogadores do evento. Precisa da permissão `eventmanager.admin`  
Você precisa segurar o item que você quer dar na sua mão principal, esse item será dado à todos os jogadores atuais e à todos os jogadores que entrarem futuramente no evento.

### /evento darefeito
Dá um efeito de poção aos jogadores do evento. Precisa da permissão `eventmanager.admin`  
Você precisa segurar a poção onde estão os efeitos na sua mão principal, os efeitos dela serão aplicados à todos os jogadores atuais e à todos os jogadores que entrarem futuramente no evento.

### /evento itemclear
Limpa todos os itens dados aos jogadores do evento. Precisa da permissão `eventmanager.admin`  
Retira todos os itens dados aos jogadores do evento anteriormente, e não dará mais esses itens aos jogadores que entrarem futuramente no evento.

### /evento effectclear
Limpa todos os efeitos de poções dados aos jogadores do evento. Precisa da permissão `eventmanager.admin`  
Retira todos os efeitos de poção dados aos jogadores do evento anteriormente, e não dará mais esses efeitos aos jogadores que entrarem futuramente no evento.

### /evento trancar
Tranca ou destranca o evento. Precisa da permissão `eventmanager.admin`
Bloqueia ou permite a entrada de novos jogadores ao evento. Caso o evento esteja destrancado, esse comando irá trancá-lo, caso o evento esteja trancado, o comando irá destrancá-lo.

### /evento tphere
Teleporta todos os jogadores do evento à você. Precisa da permissão `eventmanager.admin`  
Teletransporta todos os jogadores participando do evento à sua posição atual. Não alterando o spawn original dos jogadores.

### /evento setspawn
Seta o spawn do evento na sua posição atual. Precisa da permissão `eventmanager.admin`  
Esse comando não teletransporta todos os jogadores no spawn novamente, mas altera o lugar onde novos jogadores que entrarão no evento irão nascer.

### /evento setpremio [prêmio]
Altera o valor do prêmio. Precisa da permissão `eventmanager.admin`  
Muda o valor do prêmio final dado aos jogadores. O prêmio precisa ser um número, esse valor pode ser limitado nas configurações.

### /evento gamemode [1/2/3/4]
Muda o gamemode dos jogadores. Precisa da permissão `eventmanager.admin`  
Altera o gamemode de todos os jogadores participantes do evento para o modo de jogo inserido. Ele pode ser: survival, creative, adventure ou spectator.

### /evento cancelar
Cancela o evento. Precisa da permissão `eventmanager.admin`  
Cancela o evento para todos, teletransportando todos os jogadores para as suas posições originais e restaura o inventário de todos. Ninguém ganha o prêmio final.

### /evento finalizar [nick] [nick]...
Finaliza o evento. Precisa da permissão `eventmanager.admin`  
Você pode colocar um ou mais jogadores para serem os ganhadores do evento, esses jogadores não podem ter a permissão `eventmanager.staff` e precisam estar participando do evento. O prêmio final será dado à eles.

# Quiz
Tutorial sobre o comando /quiz  
Quiz é um questionário de pergunta e resposta, onde os jogadores tem que acertar a resposta, tendo apenas um vencedor.

### /quiz criar [pergunta] [prêmio]
Cria um quiz. Precisa da permissão `eventmanager.quiz.criar`  
A pergunta será a pergunta feita no quiz, para que os jogadores acertem a resposta, ela pode ser qualquer coisa. E o prêmio precisa ser um valor em dinheiro que o ganhador (a pessoa que acertar a resposta) irá ganhar.  
Para o quiz ser iniciado, uma resposta precisa ser configurada usando /quiz setresposta. Não é possível criar um quiz enquanto há outro acontecendo.

### /quiz setresposta [resposta]
Seta a resposta do quiz. Precisa da permissão `eventmanager.quiz.criar`  
Seta a resposta correta do quiz e inicia o quiz para todos. A resposta pode ser qualquer coisa.

### /quiz resposta [resposta]
Responde o quiz. Precisa da permissão `eventmanager.quiz.responder`  
Só responde caso o jogador não tenha a permissão `eventmanager.staff`. Caso a resposta inserida seja igual a resposta setada na criação, o jogador irá ganhar o quiz e irá ganhar o prêmio.

### /quiz finalizar
Finaliza o quiz. Precisa da permissão `eventmanager.quiz.criar`  
Finaliza o quiz atual sem dar o prêmio para ninguém e anunciando o a resposta correta no chat

# VouF
Tutorial sobre o /vouf
É feita uma pergunta na qual a resposta pode ser verdadeira ou falsa, e os jogadores terão que responder o que acharem correto, todos os jogadores que acertarem a resposta correta ganharão o prêmio.

### /vouf criar [pergunta] [prêmio]
Cria um VouF. Precisa da permissão `eventmanager.vouf.criar`  
A pergunta será a pergunta feita no VouF, e precisa ser uma pergunta de verdadeiro ou falso. O prêmio precisa ser um valor em dinheiro que as pessoas que selecionarem a resposta correta irão ganhar. Não é possível criar um VouF enquanto há outro acontecendo.

### /vouf responder [true/false]
Responde um VouF. Precisa da permissão `eventmanager.vouf.responder`  
Responde um VouF, jogadores com a permissão `eventmanager.staff` não podem responder. O jogador precisa escolher entre true, se achar que a pergunta seja correta, ou false, se achar que a pergunta seja errada. A opção selecionada pelo jogador será salva, e ele não conseguirá trocar. No final do VouF, caso ele acerte, o prêmio será dado à ele e à todos os jogadores que marcaram a opção correta.

### /vouf finalizar [true/false]
Finaliza o VouF. Precisa da permissão `eventmanager.vouf.criar`  
O VouF deverá ser finalizado com true, caso a resposta seja verdadeira, ou false, caso a resposta seja falsa. Todos os jogadores que marcaram a opção correta irão ganhar o prêmio.

# Bolão
Tutorial sobre o /bolao  
Os jogadores podem apostar uma quantidade de dinheiro inicial, que será somada à um valor total. No final do bolão, um jogador que apostou no evento ganhará toda a quantia acumulada no valor final. O bolão pode ocorrer automaticamente (caso marcado nas configurações) ou pode ser feito manualmente.

### /bolao criar [valorInicial]
Cria um bolão com o valor inicial. Precisa da permissão `eventmanager.bolao.criar`  
O valor inicial precisa ser um número, e será a quantidade que cada jogador precisa gastar para participar do bolão. Não é possível criar um bolão enquanto há outro acontecendo.

### /bolao apostar
Aposta num bolão. Precisa da permissão `eventmanager.bolao.apostar`  
Para apostar no bolão, o jogador precisa ter pelo menos a quantia mínima do valor inicial, caso contrário, ele não poderá apostar. Cada jogador só pode apostar uma vez. Jogadores com a permissão `eventmanager.staff` só podem apostar caso a configuração `staff-apostar` seja verdadeira.

### /bolao finalizar
Finaliza um bolão. Precisa da permissão `eventmanager.bolao.criar`  
Força a finalização de um bolão, sorteando um jogador como o vencedor.

# Loteria
Tutorial sobre /loteria  
A loteria irá iniciar com um número premiado, e os jogadores precisarão acertar esse número usando /loteria apostar [número]. Caso o jogador acerte, ele será o vencedor. Cada jogador possui um número específico de tentativas para acertar o número, que por padrão é `5` mas pode ser configurada na configuração `loteria-max-apostas`. Os jogadores com a permissão `eventmanager.admin` conseguem ver qual é o número sorteado passando o mouse por cima da mensagem de anúncio da loteria.

### /loteria criar [prêmio] [número/random]
Cria uma loteria. Precisa da permissão `eventmanager.loteria.criar`  
O primeiro argumento é o prêmio, que precisa ser um número válido de dinheiro para o vencedor. E o segundo argumento pode ser tanto o número sorteado, quanto "random", que faz o próprio plugin criar o número sorteado. Uma loteria não pode ser criada enquanto há outra acontecendo.

### /loteria apostar [número]
Aposta na loteria. Precisa da permissão `eventmanager.loteria.apostar`  
Aposta em um número na loteria, consumindo uma tentativa do jogador. O número máximo de tentativas pode ser configurado, mas no padrão, é 5. Quando o jogador atinge esse número de tentativas, ele é bloqueado de tentar apostar novamente. Jogadores com a permissão `eventmanager.staff` não podem participar da loteria.

### /loteria finalizar
Finaliza a loteria. Precisa da permissão `eventmanager.loteria.criar`  
Finaliza a loteria atual sem dar o prêmio para ninguém e anunciando o número premiado no chat