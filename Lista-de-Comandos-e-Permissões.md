Lista com todos os comandos disponíveis atualmente, como usar e suas permissões.

| Permissão | Descrição | Padrão |
| --- | --- | --- |
| eventmanager.staff | Marca o jogador como um staff | OP |
| eventmanager.mod | Permissões de moderação do evento e de criação | OP |
| eventmanager.admin | Todas as permissões do plugin | OP |
| eventmanager.entrar | Permissão de entrar no evento | sim |
| eventmanager.quiz.criar | Permissão para criar quizzes | OP |
| eventmanager.quiz.responder | Permissão para responder quizzes | sim |
| eventmanager.vouf.criar | Permissão para criar VouFs | OP |
| eventmanager.vouf.responder | Permissão para responder VouFs | sim |
| eventmanager.bolao.criar | Permissão para criar bolões | OP |
| eventmanager.bolao.apostar | Permissão para apostar em bolões | sim |
| eventmanager.loteria.criar | Permissão para criar loterias | OP |
| eventmanager.loteria.apostar | Permissão para apostar na loteria | sim |
| eventmanager.enquete.criar | Permissão para criar uma enquete | OP |
| eventmanager.enquete.votar | Permissão para participar duma enquete | sim |

# /EventManager

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda geral | - |
| info | - | Mostra a versão do plugin | - |
| reload | - | Dá reload nas configurações | eventmanager.admin |

# /Evento

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda do Evento | - |
| entrar | - | Entra no evento | eventmanager.entrar |
| sair | - | Sai do evento | eventmanager.entrar |
| anunciar | - | Anuncia o evento para todos no servidor | eventmanager.mod |
| ban | nick | Bane um jogador do evento | eventmanager.mod |
| unban | nick | Dá unban num jogador do evento | eventmanager.mod |
| bc | mensagem | Envia uma mensagem à todos os participantes do evento | eventmanager.mod |
| criar | nome prêmio | Cria um evento com o nome e o prêmio inserido | eventmanager.admin |
| daritem | [segure o item] | Dá um item especifico à todos os participantes do evento | eventmanager.admin |
| darefeito | [segure o item] | Dá um efeito de poção à todos os participantes do evento | eventmanager.admin |
| tphere | - | Teleporta todos os participantes do evento à sua posição atual | eventmanager.admin |
| trancar | - | Tranca ou destranca um evento, bloqueando ou permitindo a entrada de novos jogadores | eventmanager.admin |
| setspawn | - | Seta o spawn do evento na sua posição atual | eventmanager.admin |
| itemclear | - | Limpa todos os itens dados dos jogadores do evento | eventmanager.admin |
| effectclear | - | Limpa todos os efeitos dados dos jogadores do evento | eventmanager.admin |
| finalizar | nick,nick... | Finaliza o evento atual, dando a vitória à um ou mais jogadores especificados | eventmanager.admin |
| cancelar | - | Cancela o evento atual | eventmanager.admin |
| setpremio | prêmio | Seta o prêmio do evento pro valor especificado | eventmanager.admin |
| gamemode | surv/crea/adv/spec | Altera o gamemode de todos os participantes do evento | eventmanager.admin |
| flags | - | Abre o menu de flags do evento | eventmanager.admin |
| iniciar | - | Inicia o evento | eventmanager.admin |

# /Quiz

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda do Quiz | - |
| resposta | resposta | Responde o quiz com a resposta inserida | eventmanager.quiz.responder |
| criar | pergunta prêmio | Cria um quiz com a pergunta e o prêmio inserido | eventmanager.quiz.criar |
| setresposta | resposta | Seta a resposta do quiz para a resposta inserida e inicia o quiz | eventmanager.quiz.criar |

# /VouF

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda do VouF | - |
| resposta | true/false | Responde um VouF como verdadeiro ou falso | eventmanager.vouf.responder |
| criar | pergunta prêmio | Cria um VouF com a pergunta e o prêmio inserido | eventmanager.vouf.criar |
| finalizar | true/false | Finaliza o VouF atual, marcando a resposta como verdadeira ou falsa | eventmanager.vouf.criar |

# /Bolao

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda do Bolão | - |
| apostar | - | Aposta no bolão atual | eventmanager.bolao.apostar |
| criar | valorMínimo | Cria um bolão com o valor mínimo inserido | eventmanager.bolao.criar |
| finalizar | - | Finaliza o bolão | eventmanager.bolao.criar |

# /Loteria

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda da Loteria | - |
| apostar | número | Aposta na loteria com o número inserido | eventmanager.loteria.apostar |
| criar | prêmio número/random | Cria uma loteria com o prêmio especificado e com o número escolhido ou com um aleatório | eventmanager.loteria.criar |

# /Enquete

| Comando | Argumentos| Descrição | Permissão |
| --- | --- | --- | --- |
| help | - | Mostra o menu de ajuda da Enquete | - |
| votar | [a/b/c/d] | Vota em uma opção da enquete | eventmanager.enquete.votar |
| criar | pergunta | Inicia a criação de uma enquete com a pergunta inserida | eventmanager.enquete.criar |
| add | opção | Adiciona uma opção à ser votada na enquete | eventmanager.enquete.criar |
| iniciar | - | Inicia a enquete com a pergunta e as opções inseridas | eventmanager.enquete.criar |
| finalizar | <-s> | Finaliza a enquete mostrando os resultados no chat. Em -s, o resultado só é enviado para a staff | eventmanager.enquete.criar |