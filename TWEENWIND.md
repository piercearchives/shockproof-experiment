# Guia de Tweenwind para criar um experimento

Este guia explica como usar o Tweenwind neste repositório e como pensar nele ao construir um experimento visual. O projeto atual é uma página HTML independente: `index.html` já carrega Tweenwind por CDN e contém exemplos reais de classes `gs-`.

> Tweenwind é uma camada declarativa sobre GSAP. Você descreve animações em classes HTML; a biblioteca interpreta essas classes e cria animações GSAP. Ela não substitui HTML nem CSS: HTML estrutura, CSS define aparência e layout, Tweenwind controla movimento e tempo.

## Referências oficiais

- [Documentação interativa do Tweenwind](https://tweenwind.dimaac.com/)
- [README oficial no GitHub](https://github.com/Hank-D-Tank/tweenwind)
- [Pacote no npm](https://www.npmjs.com/package/tweenwind)
- [Demonstração Shockproof deste projeto](https://dimaac.com/projects/shockproof)
- [Vídeo tutorial associado ao projeto](https://youtu.be/i2hx4oIjOHg)
- [GSAP](https://gsap.com/docs/v3/), mecanismo de animação usado pelo Tweenwind

O README oficial consultado documenta Tweenwind 0.2.0 e requer GSAP 3.13 ou mais recente. As classes disponíveis podem evoluir; consulte a documentação interativa quando precisar confirmar a sintaxe atual.

## 1. Instalação neste projeto

Como o projeto é HTML/CSS puro, a maneira mais direta é carregar o script no `<head>`, sem `defer`:

```html
<head>
  <script src="https://cdn.jsdelivr.net/npm/tweenwind@0.2.0/dist/tweenwind.min.js"></script>
</head>
```

O `index.html` já carrega `https://cdn.jsdelivr.net/npm/tweenwind@0.2.0`. Pode manter essa versão para que o experimento seja reprodutível; o caminho `dist/tweenwind.min.js` é o formato indicado pelo CDN/jsDelivr. O build de script carrega GSAP para você. Se a página já carregar GSAP antes, Tweenwind reutiliza essa cópia.

O script precisa rodar no navegador. Abrir o HTML diretamente pode bastar para um protótipo, mas um servidor local costuma facilitar a atualização e evitar diferenças de origem de arquivos. Este repositório não possui `package.json`; não é necessário adicionar uma ferramenta de build para experimentar as classes.

Em um projeto com npm/bundler, a instalação documentada é:

```sh
npm install tweenwind gsap
```

E a inicialização no navegador:

```js
import "tweenwind/auto";
import "tweenwind/css";
```

Em React/Next, a documentação orienta renderizar `<Gs />` uma vez na árvore e importar `tweenwind/css`. Isso é uma alternativa para outro formato de projeto, não algo necessário neste HTML único.

## 2. Modelo mental: estado inicial, destino e gatilho

Uma animação normalmente precisa de três decisões:

1. **O que se move?** Um elemento, os filhos de um contêiner ou elementos encontrados por um seletor.
2. **De onde vai para onde?** `gs-from-[...]` define valores iniciais; `gs-to-[...]` define valores finais. Os atalhos prontos combinam propriedades comuns.
3. **Quando acontece?** Por padrão, um reveal ocorre quando o elemento entra na área visível. Prefixos como `load:`, `hover:` e `click:` mudam o gatilho.

Exemplo: faça o elemento começar invisível e deslocado para baixo, e depois chegar ao estilo normal definido no CSS:

```html
<h1 class="gs-from-[y:40,opacity:0] gs-duration-0.8 gs-ease-power3.out">
  Uma ideia em movimento
</h1>
```

Valores dentro de colchetes são valores de GSAP. Separe propriedades por vírgula. Como espaços não podem aparecer em uma classe HTML, escreva `_` onde a sintaxe espera um espaço: `gs-start-[top_80%]`.

## 3. Classes essenciais

### Entradas e transformações prontas

| Classe | Efeito aproximado |
| --- | --- |
| `gs-fade`, `gs-fade-up`, `gs-fade-down`, `gs-fade-left`, `gs-fade-right` | Aparece, opcionalmente vindo de uma direção |
| `gs-slide-up` e variantes direcionais | Desliza aproximadamente o tamanho do próprio elemento |
| `gs-zoom-in`, `gs-zoom-out`, `gs-pop` | Entrada ou saída com escala |
| `gs-flip-up` e variantes | Entrada com rotação 3D |
| `gs-blur-in`, `gs-rotate-in` | Entrada com desfoque ou rotação |
| `gs-reveal-up` e variantes | Revelação por recorte (`clip-path`) |
| `gs-fade-up-80` | Variante com distância personalizada |

As classes prontas são boas para começar. Quando precisar de controle específico, use `gs-from-[...]` ou `gs-to-[...]`.

### Duração, atraso, easing e repetição

| Classe | Uso |
| --- | --- |
| `gs-duration-1.2` | Duração em segundos; também aceita formatos como `500ms` e `500` conforme a documentação |
| `gs-delay-0.3` | Espera antes de começar |
| `gs-ease-power3.out` | Curva de easing do GSAP |
| `gs-ease-[0.7,0,0.3,1]` | Curva Bézier cúbica personalizada |
| `gs-repeat-2` | Repete um número de vezes |
| `gs-repeat` | Repete indefinidamente |
| `gs-yoyo` | Alterna ida e volta entre repetições |
| `gs-repeat-delay-0.5` | Pausa entre repetições |

Easing altera a sensação da animação. `power3.out` desacelera no fim; curvas `back` passam um pouco do destino; `elastic` e `bounce` têm caráter mais exagerado. Teste com intenção: uma curva forte pode chamar atenção demais em elementos pequenos.

### Filhos, grupos e seletores

```html
<ul class="gs-fade-up gs-stagger-0.12">
  <li>Primeiro item</li>
  <li>Segundo item</li>
  <li>Terceiro item</li>
</ul>
```

`gs-stagger-0.12` separa o início de cada filho em 0,12 segundo. Também existem `gs-stagger-center` (e posições `end`, `edges`, `random`) e `gs-children` para usar o intervalo padrão.

Para animar filhos que correspondam a um seletor:

```html
<div class="gs-target-[.dot] gs-to-[scale:1.4]">
  <i class="dot"></i><i class="dot"></i><i class="dot"></i>
</div>
```

### Split de texto

```html
<h2 class="gs-split-lines gs-mask gs-slide-up">
  Uma frase revelada por linha
</h2>
```

Use `gs-split-lines`, `gs-split-words` ou `gs-split-chars` para dividir o texto em unidades animáveis. `gs-mask` recorta cada parte para que pareça sair de trás de uma máscara. Split de caracteres é útil para títulos curtos; em textos longos pode gerar muito movimento e elementos extras. Use em texto simples, sem componentes interativos dentro do título. A documentação avisa que o kerning é desligado durante split por caractere para evitar saltos quando o texto volta ao normal.

## 4. Quando a animação começa

Sem prefixo de gatilho, um reveal começa quando o elemento entra na tela e roda uma vez.

| Prefixo/classe | Comportamento |
| --- | --- |
| `load:gs-fade-up` | Executa quando a página está pronta |
| `hover:gs-to-[scale:1.05]` | Executa enquanto o ponteiro está sobre o elemento e retorna ao sair |
| `press:gs-to-[scale:0.96]` | Executa enquanto há pressionamento; aceita teclado em controles acessíveis |
| `focus:gs-to-[...]` | Responde ao foco |
| `click:gs-to-[...]` | Responde a clique e desfaz quando o estado termina, conforme o padrão de interação |
| `gs-replay` | Reexecuta quando volta a entrar na tela |
| `gs-reverse` | Reverte ao rolar para cima além do gatilho |
| `gs-start-[top_70%]` | Ajusta o ponto da tela em que começa |
| `gs-start-center` | Atalho para iniciar no centro |
| `gs-trigger-[#hero]` | Usa outro elemento como gatilho |

Prefixos podem agrupar classes relacionadas: `load:gs-fade-up load:gs-duration-1.2`. Para mostrar uma legenda ao passar o mouse em um card, use `gs-group` no pai e `group-hover:gs-fade-up` na legenda.

Também é possível escrever as palavras no atributo `data-gs`, sem o prefixo `gs-`:

```html
<div data-gs="fade-up duration-1 hover:to-[scale:1.05]"></div>
```

## 5. Timelines para uma sequência de cenas

`gs-timeline` reúne animações descendentes em uma sequência. Em uma timeline acionada pelo carregamento:

```html
<section class="load:gs-timeline load:gs-duration-0.7 load:gs-ease-[0.44,0.01,0,1]">
  <h1 class="gs-from-[y:30,opacity:0]">Título</h1>
  <p class="gs-from-[y:20,opacity:0] gs-at-[-=0.25]">Texto entra com sobreposição</p>
  <a class="gs-from-[opacity:0] gs-with" href="#conteudo">Explorar</a>
</section>
```

- A ordem do HTML define a ordem dos passos.
- `gs-with` começa junto com o passo anterior.
- `gs-at-[...]` aceita posições GSAP, como `-=0.3`, horários e rótulos.
- `gs-label-[intro]` cria um rótulo e `gs-at-[intro]` pode referenciá-lo.
- Timelines podem ser aninhadas; uma timeline interna conta como um passo para a externa.
- Um passo com classes de scroll próprias, como `gs-scrub` ou `gs-pin`, mantém seu comportamento independente.

Use timeline quando a composição tiver ordem e sobreposição deliberadas. Para elementos independentes que apenas entram em vista, reveals separados são mais fáceis de ajustar.

## 6. Animação ligada ao scroll

`gs-scrub` associa o progresso da animação ao progresso do scroll, em vez de apenas dispará-la:

```html
<div class="gs-to-[x:300,rotate:180] gs-scrub-0.8 gs-markers"></div>
```

`gs-scrub` usa suavização padrão; `gs-scrub-1` define a suavização, e `gs-scrub-0` remove suavização. `gs-markers` mostra os marcadores de início e fim para depuração.

`gs-pin` fixa um elemento por uma distância de scroll. `gs-pin-300` controla a duração em unidades de tela conforme a sintaxe da biblioteca. Use `gs-pin` com `gs-scrub` se quiser que a cena fixe a seção enquanto a animação progride. `gs-end-[bottom_top]` ajusta o ponto final; `gs-snap` faz o scroll se acomodar aos passos/painéis; `gs-st-[pinSpacing:false]` passa uma opção do ScrollTrigger.

### Efeitos de scroll prontos

- `gs-parallax-20`: deslocamento em parallax; imagens são ampliadas para cobrir o quadro.
- `gs-horizontal`: fixa a seção e move o primeiro filho horizontalmente.
- `gs-frames` com `data-gs-frames="/img/f-[001-120].webp"`: sequência de imagens desenhada em canvas.
- `gs-scroll-to`: link que desliza até seu `#target`.
- `gs-toggle-[is-seen]`: adiciona uma classe sua enquanto o elemento está na faixa de ativação.
- `gs-smooth`: rolagem suave no wrapper do conteúdo. Um cabeçalho `position: fixed` deve ficar fora desse wrapper para não rolar junto.

Há suporte a contêiner de scroll interno; a biblioteca tenta encontrá-lo. Se necessário, especifique `gs-st-[scroller:#shell]`.

## 7. Outros efeitos incluídos

- `gs-float`, `gs-spin`, `gs-pulse`, `gs-wiggle`: loops visuais. Ao combinar com um reveal, o loop começa depois da entrada.
- `gs-marquee`, por exemplo `gs-marquee-right-120`, com opções de direção, velocidade, pausa ou associação ao scroll.
- `gs-magnetic` e `gs-tilt`: resposta ao ponteiro e inclinação 3D.
- `gs-pan-80`, `gs-pan-x-15vw`, `gs-pan-y-5%`: explora visualmente uma imagem com o ponteiro.
- `gs-count`: conta até o número já escrito no texto e preserva separadores, unidades e tags ao redor.
- `gs-odometer` e `gs-odometer-steps`: rolagem de dígitos, com ou sem paradas intermediárias.
- `gs-draw`, `gs-scramble`, `gs-type`: desenho de traço SVG, embaralhamento e digitação de texto.

Consulte a documentação atual para ver sintaxes e limitações de cada efeito. Prefira testar um efeito por vez antes de combiná-los.

## 8. Responsividade e movimento reduzido

As variantes de tela usam uma sintaxe inspirada em utilitários responsivos:

```html
<div class="gs-fade-up md:gs-fade-left max-md:gs-duration-0.4"></div>
```

`sm:`, `md:`, `lg:`, `xl:` e `2xl:` aplicam a partir de larguras de breakpoint; `max-md:` e `max-[900px]:` aplicam abaixo do limite. Há ainda variantes `motion-safe:`, `motion-reduce:`, `pointer-fine:` e `pointer-coarse:`. Breakpoints padrão seguem os valores documentados no README oficial; podem ser configurados.

Por padrão, Tweenwind respeita a preferência de movimento reduzido do sistema operacional: reveals e loops são reduzidos/omitidos, conteúdo aparece em seu estado final, e efeitos como parallax e magnetismo são desligados. Para uma animação específica que ainda deve rodar, a documentação oferece `gs-motion-ok`. Não use isso sem motivo de design/acessibilidade.

## 9. Configuração e JavaScript opcional

O objetivo principal é declarar as animações em classes, mas JavaScript fica disponível para configurações e casos avançados.

No build via script, defina opções antes de carregar Tweenwind:

```html
<script>
  window.gsConfig = {
    duration: 0.8,
    ease: "power3.out",
    distance: 40,
    start: "top 88%",
    reducedMotion: true
  };
</script>
<script src="https://cdn.jsdelivr.net/npm/tweenwind@0.2.0/dist/tweenwind.min.js"></script>
```

Opções documentadas incluem:

| Opção | Padrão documentado | Função |
| --- | --- | --- |
| `prefix` | `"gs"` | Prefixo das classes |
| `duration` | `0.8` | Duração padrão em segundos |
| `ease` | `"power3.out"` | Easing padrão |
| `distance` | `40` | Distância dos reveals direcionais, em px |
| `start` | `"top 88%"` | Posição de início do reveal |
| `scrub` | `0.6` | Suavização do scrub; `true` desliga a suavização |
| `stagger` | `0.08` | Intervalo padrão entre filhos |
| `reducedMotion` | `true` | Respeita preferência do visitante |
| `observe` | `true` | Observa mudanças no DOM |
| `cleanup` | `true` | Limpa estilos inline após reveals concluídos |
| `debug` | `false` | Ativa marcadores e logs |
| `breakpoints` | breakpoints estilo Tailwind | Mapeamento de variantes responsivas |

No modo de módulos, a API também permite configurar defaults, criar presets com `gs.preset(...)`, iniciar manualmente com `gs.start()`, acessar timelines com `gs.get(...)`, reconstruir medições com `gs.refresh()`, e retirar/recolocar animações com `gs.revert(...)` e `gs.scan(...)`. Eventos como `gs:complete` podem informar quando uma animação terminou. Use a documentação oficial para a assinatura completa dessas APIs.

**Quando usar JS:** lógica que depende de dados ou estado de aplicação, eventos personalizados, integração com uma experiência 3D/canvas, controle de sequência em tempo real, ou criação de presets compartilhados. Se uma classe consegue descrever a interação, prefira a classe; evite adicionar JavaScript só para reproduzir um reveal simples.

## 10. O que esperar da biblioteca

Segundo o README oficial, Tweenwind cuida de situações comuns: evita o flash de elementos antes de um reveal e tem um fallback caso o script não carregue; limpa estilos temporários após animações; observa conteúdo dinâmico e remove recursos de elementos retirados; atualiza medidas após mudanças de layout; mantém controles acessíveis por teclado em interações compatíveis; e carrega plugins GSAP quando as classes precisam deles. Com movimento reduzido ativo, ajusta os efeitos para apresentar conteúdo sem movimento excessivo.

Isso não elimina a necessidade de cuidar de estrutura semântica, contraste, foco visível, performance de mídia e testes nos tamanhos de tela importantes para o experimento.

## 11. Lendo o experimento que já existe

`index.html` já tem vários padrões úteis:

- O `<script>` do Tweenwind fica no `<head>`.
- A intro usa `load:gs-timeline` para montar vários passos no carregamento.
- `gs-to-[...]` define mudanças de estado, e `gs-at-[...]` posiciona passos no tempo.
- Vários wrappers permitem uma sequência de mudanças de tamanho, cada um com seu próprio `gs-to` e `gs-target-[.frame]`.
- Uma sequência de imagens alterna opacidade em tempos diferentes, criando um efeito de flipbook.
- `gs-to-[--burst:1]` anima uma custom property CSS que o CSS usa no `clip-path`.
- A variante `max-[479px]:...` troca dimensões para a versão estreita.

Ao ler o HTML, procure `gs-` nas classes e compare com os seletores CSS relacionados. Tweenwind fornece o valor animado; o CSS decide como propriedades como `--burst` afetam o recorte ou a composição visual.

## 12. Um roteiro prático para seu experimento

1. Escreva a cena em palavras: estado inicial, mudança, momento de disparo e estado final.
2. Faça a estrutura e o layout com HTML/CSS sem animação.
3. Escolha o gatilho: `load:` para uma intro, reveal em scroll, `hover:`/`press:` para resposta de interface, `gs-scrub` para movimento controlado pela rolagem.
4. Comece por uma classe pronta, como `gs-fade-up`; mude para `gs-from`/`gs-to` só quando precisar definir propriedades específicas.
5. Ajuste duração, easing e stagger. Altere uma variável por vez para perceber o efeito.
6. Agrupe passos relacionados em `gs-timeline`; use scrub/pin somente se a rolagem for parte da interação desejada.
7. Adicione variantes para tela pequena e confira a experiência com movimento reduzido.
8. Se algo não funcionar, simplifique até uma classe num elemento, confirme o nome e a versão do script, abra o console e use `gs-markers` para investigar gatilhos de scroll.

### Exemplo mínimo: intro e interação

```html
<section class="hero">
  <p class="eyebrow load:gs-fade-up load:gs-duration-0.6">Experimento visual</p>
  <h1 class="load:gs-from-[y:48,opacity:0] load:gs-duration-1 load:gs-ease-power3.out">
    Forma, tempo e movimento
  </h1>
  <a class="button hover:gs-to-[y:-4,scale:1.03] press:gs-to-[scale:0.97]" href="#scene">
    Ver a cena
  </a>
</section>
```

O CSS ainda deve definir `.hero`, `.eyebrow`, `h1` e `.button`. As classes Tweenwind só acrescentam o comportamento de animação.

## 13. Diagnóstico rápido

- **Nada anima:** confirme que o script carregou e que a classe está no elemento certo. No modo CDN, carregue o script no `<head>` e sem `defer`, como orienta o README oficial.
- **Erro de classe ou easing:** confira grafia e sintaxe. O modo de desenvolvimento informa classes desconhecidas e easings inválidos no console em localhost.
- **Elemento está invisível:** reveals aguardam o script, mas há um failsafe documentado. Verifique falhas de rede, console e se a classe usa o prefixo correto.
- **Timeline toca na ordem errada:** confira ordem do DOM e posições `gs-at-[...]`; retire temporariamente os offsets para entender a sequência.
- **ScrollTrigger começa/termina em local inesperado:** habilite `gs-markers` e ajuste `gs-start-[...]`/`gs-end-[...]`.
- **Transformações brigam:** CSS `transition` sobre a mesma propriedade que GSAP anima pode atrasar o movimento. Também confira se um estilo CSS sobrescreve o valor esperado.
- **Mobile fica apertado:** defina posições e tamanhos responsivos no CSS e use variantes `max-*:` quando a animação também precisar mudar.

## 14. Observações para uso real

- O script via CDN depende de rede. Para distribuição sem dependência externa, use a instalação por npm e sirva os arquivos localmente.
- O Tweenwind é gratuito e MIT; GSAP tem licença própria. Confira a licença vigente do GSAP e as condições adequadas ao seu tipo de uso no momento de publicar.
- Não anime grandes quantidades de elementos sem necessidade. O README oficial informa que centenas de elementos são aceitáveis, mas milhares podem levar mais tempo para configurar ScrollTriggers.
- Reproduza e avalie o experimento com teclado, toque, mouse, telas pequenas e preferência de movimento reduzido.
- Evite animar propriedades de layout em cada frame quando `transform` ou `opacity` resolverem o efeito com menos custo.

