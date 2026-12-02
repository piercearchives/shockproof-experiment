================================================================================
ANOTAÇÕES DO PROJETO: HERO SECTION ANIMADA (SHOCKPROOF)
Autor: [Seu Nome]
Biblioteca: Tweenwind (v0.2.0 via CDN)
================================================================================

OBJETIVO
Criar uma hero section de tela cheia com animações encadeadas, troca de fotos
(flipbook), um vídeo que se expande (clip-path), mistura de camadas com blend
mode e um título gigante que entra deslizando por máscaras.

ESTRUTURA DO PROJETO
- Um único arquivo HTML, com o CSS dentro de <style>.
- Dependências de internet: Google Fonts, Tweenwind (jsDelivr),
  Lummi.ai (imagens), Mixkit (vídeo).

================================================================================
PARTE 1: VISÃO GERAL DO FLUXO (LEIA ESTA PARTE PRIMEIRO)
================================================================================

IDEIA GERAL
- Existe UMA única timeline, criada no <header> (load:gs-timeline).
  Cada elemento com gs-at-[T] entra nela no segundo T.
- O CSS define o estado inicial "fechado": frame 0x0, nav invisível, textos
  deslocados para fora das máscaras, .shade com scaleY(0), vídeo com
  opacity 0.
- A timeline "abre" tudo em 3 atos. Duração padrão: 0.7s; quem tem
  gs-duration-X usa a sua.

ATO 1 (0.55s a ~3.55s): O QUADRO CRESCE EM 4 SALTOS
  0.55  .photos sobe 25vh até a posição final (1.2s) e a foto 1 é revelada
        por clip-path, de baixo para cima (1s)
  0.75  frame vai a 28vh x 20.3vh | SHOCK sobe e PROOF desce (0.6s)
  1.45  frame vai a 30.8vh x 30.8vh
  2.15  frame vai a 51.1vh x 39.2vh
  2.85  frame vai a 58.8vh x 53.2vh (tamanho final, termina por volta de 3.55)

ATO 2 (1.55s a 4.14s): FLIPBOOK, EM PARALELO AO ATO 1
  As outras 17 fotos "acendem" (opacity 0 -> 1, em 0.01s) uma por cima da
  outra. Os intervalos diminuem (0.25s, 0.35s, depois 0.175s, 0.14s,
  ~0.11s), então a troca de fotos ACELERA até o clímax.

ATO 3 (4.24s a ~5.64s): O CLÍMAX
  4.24  O vídeo aparece e --burst vai de 0 a 1 (1.3s). O recorte inicial
        (--inset-y / --inset-x) tem exatamente o tamanho do frame final,
        então a troca foto -> vídeo é imperceptível. Depois o recorte se
        abre até a tela cheia.
  4.34  TUDO AO MESMO TEMPO:
        - nav aparece; logo e links descem (y:0, 1s)
        - SHOCK e PROOF cruzam o frame em direções opostas (1.3s)
        - .shade sobe (scaleY 0 -> 1, 1s)
        - as 4 palavras do título deslizam para dentro das máscaras (1.3s)

COMO AS PEÇAS SE CONECTAM
1. Os 4 .grow aninhados só carregam classes de animação. Todos miram o mesmo
   .frame (gs-target-[.frame]), cada um com seu tamanho e seu gs-at.
2. As duas camadas (.bottom e .top) usam as MESMAS classes e os MESMOS
   tempos, então ficam sincronizadas. A .top é uma cópia filtrada.
3. Na .top, o fundo preto + invert(1) vira branco, e multiply com branco não
   altera o que está por baixo. Por isso só o texto e o vídeo copiados
   afetam a imagem final.
4. O mobile mantém a mesma lógica: o --inset recalculado (479px) também bate
   com o tamanho final do frame (58.8vw x 84vw).

================================================================================
PARTE 2: DIÁRIO DE CONSTRUÇÃO (ETAPA POR ETAPA)
================================================================================

--------------------------------------------------------------------------------
ETAPA 1: ESQUELETO E BASE
--------------------------------------------------------------------------------
- Criei o HTML5 básico e adicionei as tags <meta> de charset e viewport.
- Importei as fontes do Google: Archivo (400, 500) e Cabin (700).
- Importei a Tweenwind via CDN (@0.2.0), sem defer. Pelo que entendi, isso
  garante que as classes gs-* sejam lidas logo no parse. (Dedução minha
  pelo código, não confirmei na documentação.)
- No CSS, fiz o reset global (* { margin, padding, box-sizing }) e defini a
  cor de fundo do body (#181713), cor do texto e overflow: hidden (para não
  ter barra de rolagem).
- Criei o container .hero (100vh) e defini as variáveis --inset-y e
  --inset-x (usadas depois no clip-path do vídeo).
- No header, adicionei load:gs-timeline, load:gs-duration-0.7 e
  load:gs-ease-[0.44,0.01,0,1]. Pelo que entendi, elas dizem à Tweenwind:
  "crie uma timeline padrão de 0.7s com essa curva de easing". O prefixo
  "load:" parece indicar que isso roda ao carregar a página.

--------------------------------------------------------------------------------
ETAPA 2: NAVEGAÇÃO E CAMADAS
--------------------------------------------------------------------------------
- Adicionei a .nav, o .logo e o .links. O logo e os links começam fora da
  tela (translateY(-300%)) e a nav começa invisível (visibility: hidden).
- No HTML, coloquei gs-to-[autoAlpha:1] e gs-to-[y:0] com gs-at-[4.34], para
  que eles apareçam e desçam no tempo 4.34s.
- Criei as duas camadas de sobreposição: .layer.bottom e .layer.top.
- A camada .top tem filtros (hue-rotate e invert), mix-blend-mode: multiply
  e pointer-events: none (para não bloquear cliques nos botões de baixo).
- IMPORTANTE: o .layer precisa ter position: absolute; senão as camadas não
  se sobrepõem corretamente (isso me causou um bug visual de "metade da
  tela").

--------------------------------------------------------------------------------
ETAPA 3: FRAME, FOTOS E VÍDEO
--------------------------------------------------------------------------------
- Dentro da .layer.bottom, criei uma árvore de 4 divs .grow aninhadas. Cada
  uma tem gs-target-[.frame] e um gs-to-[width:...,height:...] diferente.
  Isso faz o .frame crescer em 4 "saltos" (tempos 0.75, 1.45, 2.15, 2.85).
  O .frame fica dentro do .grow mais interno.
- O .frame usa position: absolute; top: 50%; left: 50%;
  transform: translate(-50%, -50%) para ficar sempre centralizado na tela,
  começando com width: 0 e height: 0.
- Dentro do .frame, coloquei o .photos (com 18 imagens empilhadas). A
  primeira tem clip-path: inset(100% 0 0 0) e um gs-to para revelá-la de
  BAIXO PARA CIMA. As outras 17 ficam com opacity: 0 e vão "acendendo" uma
  por uma (gs-to-[opacity:1] gs-duration-0.01) nos tempos 1.55s, 1.8s, etc.
  Isso cria o efeito de "flipbook".
- O .video tem 100vw x 100vh e opacity: 0. Ele NÃO é o dobro do frame: é o
  clip-path (via --inset) que o reduz ao tamanho do frame. Aparece em 4.24s.
  O .video-clip tem --burst: 0 e um gs-to-[--burst:1].
- O clip-path do vídeo usa a fórmula:
  inset(calc((1 - var(--burst)) * var(--inset-y)) calc((1 - var(--burst)) * var(--inset-x)))
  Quando --burst vai de 0 a 1, o recorte some, fazendo o vídeo "explodir"
  para a tela cheia.

--------------------------------------------------------------------------------
ETAPA 4: PALAVRAS SHOCK/PROOF E GRADIENTE
--------------------------------------------------------------------------------
- Adicionei SHOCK (word-left) e PROOF (word-right) dentro do .frame.
- Elas começam coladas nos cantos do frame (translate(-100%, -50%) e
  translate(100%, 45%)), não fora da tela.
- O container de cada palavra tem gs-to-[xPercent:400,yPercent:500] (e
  valores negativos em PROOF) com gs-at-[4.34], fazendo as duas cruzarem o
  frame em direções opostas.
- O <span> interno tem gs-to-[yPercent:-100] (e 100 para PROOF) em 0.75s.
  Isso apenas afasta as palavras na vertical. Não há overflow: hidden ali,
  então não é efeito de máscara.
- Adicionei o .shade (gradiente escuro no rodapé) como irmão do .grow mais
  externo, dentro da .layer.bottom. Ele começa com scaleY(0) e o
  gs-to-[scaleY:1] em 4.34s faz ele subir (transform-origin: 50% 100%).

--------------------------------------------------------------------------------
ETAPA 5: TÍTULO GIGANTE (CREATE / DESIRE / THROUGH / DISRUPTION)
--------------------------------------------------------------------------------
- Estruturei o título com .headline > .row > .mask > .big.
- O .mask tem overflow: hidden e é inline-block. O .big é o texto gigante.
- O texto começa deslocado 105% para os lados (from-left e from-right). O
  gs-to-[x:0] em 4.34s traz o texto para dentro da máscara.
- Cuidado com a sintaxe do body: font: 14px/20px "Archivo", sans-serif;
  (com a barra e o line-height). Se a fonte não carrega, o texto parece
  errado.
- A sobreposição das linhas do título é proposital: o line-height (6.08vw)
  é menor que o font-size (7.9vw).
- Na camada .bottom, Create e Desire são cinza (classe grey). Through e
  Disruption são brancas.

--------------------------------------------------------------------------------
ETAPA 6: CAMADA TOP COM EFEITO DE MISTURA
--------------------------------------------------------------------------------
- Para criar o efeito final, dupliquei o .headline e o vídeo dentro da
  .layer.top.
- O headline da .top tem opacidades diferentes (0.7 para os cinzas, 0.4 para
  os brancos) para não cobrir tudo de forma agressiva.
- O vídeo da .top é o .top-video, com o mesmo clip-path e --burst do vídeo
  de baixo, mas com mix-blend-mode: multiply. Como a .top tem
  hue-rotate(180deg) e invert(1), o resultado é a mistura de cores estranha.
- Cuidado com o fechamento das tags: o .shade e o .headline da bottom são
  irmãos do .grow mais externo (não filhos do último .grow). A .layer.top é
  irmã da .layer.bottom, não filha. Se estiver errado, quebra o z-index e o
  blend.

--------------------------------------------------------------------------------
ETAPA 7: COMO A TWEENWIND FUNCIONA (MEU RESUMO)
--------------------------------------------------------------------------------
(Tudo abaixo é leitura minha a partir do código.)
- load:gs-timeline cria a linha do tempo no header.
- gs-to-[v]: anima até o valor v (o início é o que está no CSS).
- gs-from-[v]: anima a partir do valor v (o fim é o estado natural do CSS).
- gs-duration-X: duração em segundos (0.01 é quase instantâneo).
- gs-ease-[a,b,c,d]: curva de animação (cubic-bezier de 4 números).
- gs-at-[T]: posiciona a animação no tempo T da timeline. Vários elementos
  usam 4.34s juntos para criar o "clímax".
- gs-target-[.frame]: a animação acontece em outro elemento.
- max-[479px]: breakpoint inline (aplica o valor só em telas pequenas).
- Troca de fotos: as fotos ficam empilhadas, cada uma com opacity:0 e
  gs-to-[opacity:1] gs-duration-0.01 em tempos diferentes. A próxima cobre
  a anterior.
- --burst: variável CSS animada pela Tweenwind. Controla o inset do
  clip-path, fazendo o vídeo expandir.

--------------------------------------------------------------------------------
ETAPA 8: RESPONSIVIDADE
--------------------------------------------------------------------------------
- @media (min-width: 1920px): título e palavras mudam de vw para vh, para o
  texto não ficar gigante em monitores grandes.
- @media (max-width: 991px): logo e botões ganham tamanhos e espaçamentos
  maiores (em vw) para ficarem legíveis em tablets.
- @media (max-width: 479px): o layout se adapta ao celular.
  * A altura usa 100svh (evita o pulo da barra do navegador).
  * --inset-y e --inset-x mudam para recalcular o clip-path.
  * O título ganha font-size: 13.5vw e .create, .desire e .disruption mudam
    de posição (left). SHOCK/PROOF só mudam de tamanho (5.3vw).
  * As linhas 1 e 3 do título viram display: flex. Não sei ao certo o
    motivo; não está evidente no código.

--------------------------------------------------------------------------------
TRUQUES DE CSS QUE APRENDI
--------------------------------------------------------------------------------
- mix-blend-mode: difference no logo inverte a cor dependendo do fundo.
- filter: hue-rotate + invert cria o efeito estilizado na camada de cima.
- overflow: clip vs hidden. O clip não cria barra de rolagem.
- vw, vh, svh: unidades relativas à tela. svh é o "small viewport height",
  útil no mobile.
- O efeito de máscara depende de overflow: hidden no pai (.mask) e um
  translate no filho (.big).
- O body precisa de overflow: hidden, senão a barra de rolagem aparece.
- A versão da Tweenwind importa. Uma mais recente pode mudar a sintaxe, e o
  defer pode causar problemas de timing (a original usa @0.2.0 sem defer).

================================================================================
FIM DO PROJETO. CÓDIGO 100% MONTADO.
================================================================================