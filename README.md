# Bloquinho

Chat entre amigos com a cara do Bloco de notas do Windows.

## Baixar

Pegue o instalador `Bloco.de.notas_x.y.z_x64-setup.exe` na [última versão](https://github.com/BySzx/bloquinho-releases/releases/latest). Ele instala só pro seu usuário, sem pedir administrador.

Primeira vez: digite `/nick seu_nome` e depois `/sala codigo`. `/ajuda` mostra todos os comandos.

Já tem instalado? Ajuda > Sobre o Bloco de notas > Atualizar. Dentro do app, `/novidades` mostra o que mudou.

# Changelog

## [0.23.0] - 2026-12-28

### Adicionado
- Termo e termo de geografia agora têm duas rodadas por dia: uma palavra e um país novos às 6h e às 15h.

### Alterado
- A rodada não vira mais à meia-noite. A das 15h vale até as 6h do dia seguinte.
- A sequência só zera se você errar ou deixar passar duas rodadas seguidas sem acertar.
- Se a rodada virar com o jogo aberto, ele avisa e começa a nova.

## [0.22.0] - 2026-12-25

### Adicionado
- Luta 1x1 (`/luta`): 12 personagens, cada um com golpes, ultimate e cena de KO próprios, em 6 arenas.
- Contra alguém online: `/luta nome` chama, `/luta aceitar` entra. Os dois precisam estar nesta versão.
- Contra o computador: fácil, médio ou difícil.
- Arcade (`/luta arcade`): sete lutas seguidas. Dá pra sair e continuar depois, e o seu recorde fica guardado.
- Ajustes da luta: volume, música (vem desligada), cenas de KO e troca de teclas.
- Esc pausa. Esc duas vezes esconde tudo na hora.

## [0.21.1] - 2026-12-24

### Corrigido
- Termo de geografia: as setas agora apontam como no mapa plano. Antes seguiam a rota do avião, que faz curva, e confundiam em distâncias longas.
- Termo de geografia: a seta aponta no ângulo exato, e não só em 8 direções. No modo discreto são 16 (SE, LSE, SSE...).

## [0.21.0] - 2026-12-22

### Adicionado
- Termo do dia (`/termo`): uma palavra de 5 letras por dia, a mesma pra todo mundo, 6 tentativas. O resultado sai no chat sem entregar a palavra.
- Termo de geografia (`/geo`): adivinhe o país do dia. Cada chute mostra a distância, a direção e o quanto você chegou perto.
- 21 (`/21`): mesa de blackjack contra a banca, sozinho ou com até 7 pessoas. Dá pra pedir, parar, dobrar e dividir. As fichas são de mentira.
- Stop (`/stop`): 5 letras sorteadas e 6 temas. Quem termina grita STOP, e a mesa vota no que não vale.
- Forca (`/forca`): direto no chat, por tema ou com a sua palavra. Letra sozinha vira chute, e `/chute palavra` arrisca tudo.
- `/discreto` liga e desliga o modo só texto em todos esses jogos.

### Alterado
- Menu de jogos refeito, com tudo na mesma lista.

## [0.20.0] - 2026-12-22

### Adicionado
- UNO em modo discreto: a partida vira só texto, com cara de anotação, e joga pelo teclado. Liga com `/uno discreto`, no botão Discreto da mesa ou no menu de jogos. `/uno normal` volta. Dá pra misturar: cada um joga no modo que quiser.

### Alterado
- UNO: sem tempo pra jogar. A mesa espera cada um pelo tempo que for. Depois de 2 minutos, o dono da mesa pode pular a vez.
- UNO: agora só existe uma maldição por partida, e só quem está com ela sabe.

### Corrigido
- UNO: na tela de vitória, os botões do topo (Sair, Esconder) não funcionavam.

## [0.19.0] - 2026-12-22

### Adicionado
- UNO Rivals, refeito do zero dentro do Bloquinho: `/uno` abre a mesa da sala, de 2 a 10 jogadores, só online.
- Todas as regras da casa: acumular +2 e +4, corte, cartas iguais juntas, regra do nove, gritar UNO e pegar quem esqueceu, descartar cor, trocar mãos, maldição e taxação. `/uno regras` explica tudo.
- A partida roda de fundo: quem sai continua no jogo e a mesa espera na vez dele. Se todo mundo sair, ela fica guardada por 7 dias e volta de onde parou.
- Avisos no chat pra quem está fora da mesa: sua vez, lembrete de tempos em tempos e quem está ganhando.
- `/uno ranking`: XP, patentes, títulos, sequências, histórico, números e hall da fama por mês. Apostas de XP antes da partida.
- `/uno evento` e `/uno desafio` sorteiam um evento ou desafio.
- Menu de jogos em Arquivo > Configurar Página... (ou `/jogos`), com UNO e pingue-pongue.

## [0.18.2] - 2026-12-21

### Adicionado
- Pong: bola cruzada. Bater com a raquete em movimento manda a bola na diagonal, para o lado do movimento. O bloqueio continua reto.

### Corrigido
- Pong: dá pra acertar a bola com a raquete em movimento rápido. Antes ela passava "através" da bola entre um quadro e outro.

## [0.18.1] - 2026-12-21

### Corrigido
- Pong: a raquete voltou a ficar sempre na mesma distância da mesa, sem mexer pra frente e pra trás, e o corte voltou a só frear no quique.

## [0.18.0] - 2026-12-21

### Adicionado
- Pong: a deixadinha agora finge uma cortada, com a raquete armando o golpe grande antes de largar a bola curta.
- `/pong ranking` agora é da sala inteira na semana (vitórias e partidas), salvo no servidor, mesmo de quem está offline.

### Alterado
- Pong: a área de batida agora bate com o tamanho da raquete desenhada, e a raquete sobe até a altura da bola.
- Pong: o replay mostra os 3 últimos segundos do ponto em câmera lenta, e um clique pula o replay.

## [0.17.1] - 2026-12-21

### Alterado
- Raquetes no estilo retrô: madeira com veios e face de lixa fosca (vermelha a sua, escura a do adversário).
- Mesa com textura fosca e rede com malha de verdade.

## [0.17.0] - 2026-12-21

### Adicionado
- Golpes no pong: botão esquerdo segurado é cortada (carrega com uma barrinha na raquete, e segurar demais sai torto), direito é corte (bola lenta que freia no quique), os dois juntos são topspin (bola que cai rápido e acelera no quique), clique rápido é bloqueio e dois cliques são deixadinha. Clicar fora da hora é raquetada no vento.
- Efeito lateral: mexer o mouse na hora da batida faz a bola fazer curva e espirrar no quique.
- Efeito tem resposta: devolver corte sem cuidado vai pra rede e devolver topspin sem cuidado vai pra fora; bloqueio e o golpe certo neutralizam.
- Saque com efeito: no seu saque, o clique escolhe o tipo (esquerdo segurado rápido, direito corte, os dois topspin).
- Bola mostra o giro com uma faixa colorida e deixa rastro quando está rápida.
- Raquetes de verdade, com cabo e borracha, que inclinam com o movimento e balançam na batida.
- Mesa com reflexo de luz, sombra da rede, chão em volta e marca do quique.
- Câmera acompanha a sua raquete e dá um zoom nos pontos decisivos.
- Replay em câmera lenta depois de pontos bonitos.
- Computador com níveis: `/pong cpu fácil`, `médio` ou `difícil` (o difícil usa efeito).
- Estatísticas no fim da partida: maior troca, pontos de cortada e aces.
- `/pong ranking`: vitórias online da semana de quem está na sala.

## [0.16.0] - 2026-12-21

### Adicionado
- `/pong`: pingue-pongue escondido no Bloquinho, visto de trás da sua raquete, contra o computador ou contra um amigo com `/pong nome` (`/pong aceitar` ou `/pong recusar` pra responder).
- Regras de verdade: o saque quica primeiro do seu lado e depois do outro, a bola tem que quicar uma vez do lado de quem recebe, e é ponto do adversário se ela for pra fora, bater na rede, quicar do lado errado ou quicar duas vezes. Partida até 11, com 2 de vantagem, e o saque troca a cada 2 pontos (a cada ponto no 10 x 10).
- Bola com altura e sombra, quicando na mesa, e sons de quique, raquetada e rede.
- O mouse fica travado dentro do jogo enquanto você joga; Esc solta e fecha, Esc Esc já cai no disfarce.

## [0.13.0] - 2026-12-16

### Adicionado
- Zoom com a roda do mouse na janela de imagem, centrado onde o mouse está (até 10x). Com zoom, arrastar move a imagem; duplo clique volta ao tamanho ajustado.

### Removido
- O clique simples na imagem para ver o tamanho real, substituído pelo zoom com a roda.

## [0.12.0] - 2026-12-16

### Adicionado
- Atualização automática: o app procura versão nova 1 minuto depois de abrir e a cada 6 horas, baixa em segundo plano e instala sozinho quando você fica 10 minutos sem mexer. Se estava no disfarce, volta no disfarce.
- "Lucas" escrito com "c" vira "Lukas" automaticamente, nas mensagens, edições e apelidos (mantém maiúsculas: Lucas → Lukas, LUCAS → LUKAS). Mensagens de quem ainda não atualizou também aparecem corrigidas.

### Alterado
- O instalador das atualizações roda em modo silencioso, sem janela de progresso.

## [0.11.0] - 2026-12-16

### Adicionado
- Clicar num link de imagem abre ela numa janelinha dentro do app; clicar na imagem amplia para o tamanho real. O botão "Abrir no navegador" continua disponível.

## [0.10.0] - 2026-12-16

### Alterado
- Ajuda e Novidades abrem numa janela, igual à do Sobre, em vez de escrever no chat. A janela de Novidades tem o botão "Ver todas".

## [0.9.0] - 2026-12-16

### Adicionado
- `/novidades` mostra o que mudou nas últimas 3 versões; `/novidades tudo` mostra todas.
- Ajuda > Novidades faz o mesmo pelo menu.
- Depois de atualizar, o app avisa a versão nova e lembra do `/novidades`.

## [0.8.0] - 2026-12-15

### Adicionado
- `/mini`: janela pequena no canto inferior direito, sempre por cima, mostrando só as últimas linhas. `/mini` de novo volta ao tamanho e posição anteriores (e maximizada, se estava).
- Ctrl+F abre o "Localizar" no estilo do Bloco de notas. Enter procura de baixo pra cima, Shift+Enter ao contrário, F3 continua, Esc fecha. No disfarce, busca no texto falso.
- `/ponto`: manda pra sala quem chegou primeiro, a lista de chegadas e quem saiu por último no dia. Zera à meia-noite.

## [0.7.1] - 2026-12-15

### Corrigido
- A linha de não lidas não encosta mais no contador `N novas ↓`.

## [0.7.0] - 2026-12-15

### Adicionado
- Contador `N novas ↓` no fim da linha de não lidas; clicar leva pro fim da conversa.
- A linha de não lidas some sozinha após 15 segundos com a janela em foco.

## [0.6.0] - 2026-12-15

### Adicionado
- `/r` sozinho mostra um checkbox em cada mensagem pra escolher qual responder (clique ou setas + Enter, Esc cancela).

## [0.5.0] - 2026-12-15

### Adicionado
- Duplo clique numa mensagem responde citando ela.
- `/r nome texto` cita a última mensagem daquela pessoa.
- `/r 3 texto` cita a 3ª mensagem de baixo pra cima.

## [0.4.0] - 2026-12-15

### Adicionado
- Seta pra cima com o campo vazio edita a sua última mensagem, que ganha `(editado)` pra todos.
- `/apagar` some com a sua última mensagem pra todos.
- `/sigilo texto`: mensagem aparece como `********` e revela com Ctrl+clique por 15 segundos.
- `/sextou [hh:mm]`: manda quanto falta pro fim do expediente (com "SEXTOU!" na sexta).
- Linha preta discreta separando as mensagens lidas das novas.

### Removido
- Reações com `+1`, `kkk` e `^`; voltam a ser mensagens normais.

## [0.3.0] - 2026-12-15

### Adicionado
- `/auto minutos`: entra no disfarce sozinho depois de X minutos sem mexer.
- `/foco`: entra no disfarce ao trocar de janela.
- `/disfarce 1|2|3|auto`: três textos falsos (ticket, ata de reunião, tarefas), fixos ou sorteados.
- `/r texto` responde citando a última mensagem; linhas com `>` viram citação.
- `@nome` e `@todos` tocam o som e piscam o título de quem foi mencionado.
- `/ausente motivo` e `/voltei`; o status aparece no `/quem`.
- Quem entra na sala recebe as últimas 20 mensagens de quem já estava, sem banco.

## [0.2.1] - 2026-12-15

### Alterado
- O som passou a ser o de mensagem instantânea do Windows.
- Com o Bloco de notas em foco, nenhum som toca.

## [0.2.0] - 2026-12-15

### Adicionado
- Som de notificação do Windows a cada mensagem nova, tocando só uma vez por pessoa até você ler ou responder.
- Exibir > Som de Notificação liga e desliga o som.

## [0.1.2] - 2026-12-15

### Adicionado
- Atualização assinada pelo botão em Ajuda > Sobre o Bloco de notas > Atualizar.

## [0.1.1] - 2026-12-15

### Corrigido
- A tecla "f" não digitava.
- Acentos e AltGr no teclado ABNT2.

## [0.1.0] - 2026-12-15

### Adicionado
- Chat em tempo real por salas com código (Supabase Realtime), sem banco de mensagens.
- Visual do Bloco de notas do Windows 10, com menus, barra de status e zoom.
- Comandos `/nick`, `/sala`, `/quem`, `/cutucar`, `/limpar` e `/ajuda`.
- Imagens com Ctrl+V enviadas como link; Ctrl+clique abre links.
- Indicador de digitando (`...`) e `*` no título quando chega mensagem.
- Modo disfarce com Esc duas vezes e atalho global Ctrl+Shift+H.
