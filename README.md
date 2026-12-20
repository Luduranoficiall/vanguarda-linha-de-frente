# VANGUARDA: Linha de Frente

RTS de guerra moderna da Luduranoficiall, jogável no navegador em um único `index.html`. Inspirado no espírito do POST-16 (o fenômeno Defilade): soldados que se viram sozinhos, prédios que viram posição de combate e desabam, defesas construídas entre ondas e uma linha de frente que se move no mapa. Nome, unidades, mapa, textos e arte são 100% originais da Luduranoficiall; nada foi copiado do jogo de referência.

## A missão

Um bairro inteiro em guerra: grade de ruas e quarteirões de cerca de 210 × 190 metros, com 15 casas ocupáveis. Você comanda 3 esquadrões de infantaria (Alfa, Bravo e Charlie, 4 soldados cada) a partir da Base ao sul. O inimigo desce do QG ao norte em 3 ondas crescentes e tenta tomar os pontos de controle. Capture o Ponto A, depois o Ponto B e por fim o QG para vencer. Se a Base cair ou todos os esquadrões forem eliminados, a missão acaba.

## A autonomia é a mecânica central

O jogador comanda a estratégia; os soldados executam a tática sozinhos:

- Abrigo automático: ao avistar inimigo em alcance (ou ao ser atingido), cada soldado procura sozinho o melhor abrigo próximo (atrás de muros, sacos de areia, casas, trincheiras e escombros), do lado oposto à ameaça, e volta à formação quando o fogo cessa.
- Resgate automático: quando um soldado cai ferido, o companheiro livre mais próximo vai buscá-lo sem nenhuma ordem, arrasta o ferido para trás da linha (abrigo próximo ou em direção à base) e o coloca de volta em combate com parte da vida. O ferido sangra: se o resgate demorar demais ou o socorrista cair, ele morre. Cada retorno deixa o soldado mais frágil: na segunda queda a chance de sobreviver como ferido cai, e na terceira ele não se levanta mais.
- Alvo e posição de tiro: cada soldado escolhe o inimigo visível mais próximo, prefere alvo prioritário marcado pelo jogador e atira de forma contínua enquanto houver linha de tiro. Prédio ocupado conta como posição elevada: quem está dentro atira mais longe e recebe muito menos dano.
- Recuo automático: esquadrão do jogador reduzido a 1 soldado vivo, ou com ferido sem socorrista, recua sozinho em direção à base. O inimigo também recua quando um esquadrão é quase aniquilado.
- Uso das defesas: soldados usam trincheiras e redes antidrones por conta própria; a rede derruba drones sozinha, sem clique.
- Avisos na tela: cada decisão autônoma importante aparece em aviso curto ("Esquadrão Bravo buscou abrigo", "Resgate em andamento", "Esquadrão Charlie recuando: posição insustentável"), para o jogador enxergar a autonomia acontecendo.

## O jogo se explica sozinho (prompts contextuais)

Além da tela de abertura com os comandos, prompts de comando estilo console aparecem durante a partida, no momento em que cada coisa acontece pela primeira vez: fase de preparação, primeiro esquadrão selecionado, início de cada onda, primeiro drone no ar, primeiro ferido, prédio prestes a desabar, ponto capturado com a linha avançando, pausa para construir e o menu de defesas aberto. Cada prompt diz o que está acontecendo e qual comando usar, com o texto adaptado para mouse ou toque.

## Comandos completos

Desktop:
- Clique esquerdo num esquadrão (ou nos cartões Alfa/Bravo/Charlie, ou teclas 1, 2, 3): seleciona.
- Arrastar com o botão esquerdo no chão: caixa de seleção (seleciona o esquadrão com mais soldados na caixa).
- Botão direito no chão: mover. Botão direito numa casa: ocupar o prédio. Botão direito num inimigo: focar fogo nele.
- WASD ou setas: mover a câmera. Segurar nas bordas da tela ou botão do meio arrastando: mover a câmera. Rodinha: zoom.
- Botão "Segurar posição" ou tecla H: o esquadrão para e ocupa os abrigos próximos.
- Botão "Construir defesas": abre a barra de construções; clique na defesa e depois no chão para posicionar (botão direito ou Esc cancela).

Celular (toque):
- Toque num esquadrão seleciona; toque no chão move; toque numa casa ocupa; toque num inimigo foca o fogo.
- Arrastar com um dedo rola a câmera; pinça ajusta o zoom; botões grandes na parte de baixo para Segurar, Construir e iniciar a onda.

## Defesas construíveis (com suprimentos ganhos em combate)

- Trincheira (60): abrigo forte para até 4 soldados.
- Campo de minas (40): 5 minas que explodem sozinhas sob infantaria inimiga.
- Arame farpado (30): faixa que reduz a infantaria inimiga a menos da metade da velocidade.
- Rede antidrones (80): cúpula que derruba qualquer drone inimigo num raio de 24 metros.

Suprimentos: +40 por ponto capturado, +60 por onda repelida, +15 por esquadrão inimigo eliminado.

## Prédios: posição de combate e destruição em estágios

Cada casa tem vida própria e 4 estágios visuais: intacta (com telhado), danificada (sem telhado, textura de concreto), arruinada (paredes pela metade) e escombro (monturo baixo que continua servindo de abrigo). Tiro de fuzil fere a estrutura aos poucos; explosões (minas e drones) ferem muito mais. Esquadrão dentro de prédio que desaba é expulso para o chão. Muros, barricadas e sacos de areia também têm vida e somem quando destruídos, mudando o abrigo do mapa ao longo da partida. A guarnição fica no topo do prédio: é a leitura viável de "andar por andar" nesta versão de navegador (ver Limites).

## Linha de frente viva

Uma faixa amarela atravessa o mapa na altura calculada pelos pontos de controle (Base, A, B e QG, ponderados por quem os possui), com os territórios de cada lado em cores translúcidas. Capturar um ponto empurra a linha para o norte; perder esquadrões e pontos a faz recuar. Pontos têm anel de captura, barra de progresso e bandeira que muda de cor. A captura é contestada: vale a presença num raio de 12 metros em volta da bandeira, e o lado com mais soldados na zona avança o progresso; defensores abrigados por perto bloqueiam a tomada mesmo sem pisar no círculo central.

## Ondas

- Onda 1: 3 esquadrões inimigos de 4 soldados.
- Onda 2: 4 esquadrões + 3 drones explosivos (mergulham no esquadrão mais próximo; explosão em área).
- Onda 3: 3 esquadrões + 8 drones, chegando espaçados. É a onda dos drones: sem rede antidrones cobrindo a base e sem empurrar a linha, ela sufoca a defesa. Depois dela, o caminho para o QG está aberto.

## Arquitetura

- Um único `index.html` com um módulo ES. Three.js r170 local em `lib/` (sem CDN), loaders GLTF e SkeletonUtils locais.
- Soldados: modelos humanos licenciados do Microsoft Rocketbox (licença MIT em `assets/LICENSE-Microsoft-Rocketbox-MIT.md`), 3 variantes clonadas com SkeletonUtils, repintados por cor de material (jogador em verde-azulado, inimigo em tom quente) com capacete (meia-esfera) e fuzil (caixas) presos aos ossos da cabeça e da mão direita. Animações idle/walk/run dos próprios modelos; o "tiro" é um traçante instantâneo com clarão, e a postura de tiro usa a pose de corrida/idle do modelo (ver Limites).
- Texturas fotográficas CC0 (ambientCG) em `texturas/`: asfalto, grama, terra, concreto sujo, parede descascada, tijolo e telha.
- IA em duas camadas: decisão por esquadrão (objetivo, avanço por abrigos, captura, recuo) e decisão por soldado (abrigo, resgate, alvo, formação), rodando em ciclos curtos escalonados para não pesar.
- Colisão simples por caixas (AABB) com deslize e saneamento de destino: destinos dentro de prédios são empurrados para fora, e soldado preso dentro de obstáculo sai em linha reta. Sem motor de física.
- Som sintetizado via WebAudio (tiros, explosões, captura, vitória e derrota), sem arquivos de áudio. Começa após o primeiro toque/clique, por regra dos navegadores.
- Pílula de WhatsApp da Luduranoficiall fixa no topo, padrão da casa.
- Modo de teste: abrir com `?teste=1` desliga sombras e antialias e expõe `window.__VANGUARDA` (estado, selecionar, mover, guarnecer, construir, iniciar onda, danificar prédio, derrubar soldado, câmera, acelerar o tempo), usado pela suíte automática em `trabalho/teste.js` (Puppeteer).

## Como rodar

Servir a pasta por HTTP (módulos ES não abrem via file://):

    python3 -m http.server 8931

E abrir http://localhost:8931/index.html no navegador.

## Testes

Suíte automática com navegador headless (desktop 1280×800 e celular emulado 390×844), cobrindo: carregamento sem erros de console, selecionar e mover esquadrão, abrigo autônomo, ocupar prédio, prédio desabando até virar escombro, soldado ferido e resgate autônomo concluído, construir as defesas, prompts contextuais aparecendo, e as três ondas jogadas até o fim sem derrota. Nas ondas, a suíte joga como um jogador: defende nas posições iniciais e, quando sobram poucos inimigos, avança os esquadrões sobre eles para fechar a onda. Resultado da última rodada completa: 18 de 18 verificações OK, ver `trabalho/resultado-teste17.txt`. O ambiente de teste renderiza por software (poucos quadros por segundo), por isso a suíte usa o modo `?teste=1` e acelera o relógio do jogo; em hardware real o jogo roda na velocidade normal.

## Limites honestos

- As animações são os clipes que acompanham os modelos Rocketbox (idle, walk, run) com poses procedurais para ferido e arrasto; não há captura de movimento própria nem animação de tiro dedicada: o disparo é representado por traçante, clarão e recuo mínimo do tronco.
- A ocupação de prédio coloca a guarnição no topo (posição elevada), não sala por sala em vários andares internos; é a leitura viável de "andar por andar" para esta versão.
- A repintura dos soldados é por cor de material sobre o modelo inteiro (uniforme e pele recebem o mesmo tom), com capacete e fuzil geométricos simples; não é textura de uniforme desenhada por peça.
- Dano em prédios por tiro de fuzil é propositalmente lento; quem derruba prédio de verdade são as explosões.
- A IA inimiga avança por abrigos em direção ao objetivo e captura pontos, mas não constrói defesas nem usa drones antes da onda 2.
- Testado em Chromium headless (desktop e celular emulado). Celular físico e Safari não foram provados nesta rodada.
- O balanceamento foi provado com o jogador em postura defensiva simples (posições iniciais, uma trincheira, minas e rede cobrindo a base) avançando só no fim de cada onda e reforçando a base na última: as três ondas são vencíveis sem microgerenciar soldado por soldado, que é exatamente a proposta da autonomia. A onda 3 é dura de propósito: na rodada de prova, 7 dos 12 soldados terminaram de pé. Jogar de forma agressiva desde o início, ou deixar a base com um esquadrão só na onda final, muda o resultado, como deve ser num RTS.

## Créditos

- Modelos humanos: Microsoft Rocketbox (MIT).
- Texturas: ambientCG (CC0).
- Three.js (MIT).
