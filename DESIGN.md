# DESIGN.md · Oficina do Pensamento

Guia visual do site oficinadopensamento.com.br. Vale para todas as páginas. Os valores abaixo estão em `styles.css`, como variáveis no `:root`. Use sempre o nome da variável, nunca o código da cor solto.

**Direção (dezembro de 2026):** o clássico encontra Brasília. Há colagens de papel com fotos em preto e branco, bustos, colunas e arquitetura da cidade (UnB, Congresso, Teatro de Arena), tudo sobre papel bege. A paleta saiu das próprias colagens, que usaram a colagem do Davi diante do Congresso como referência de estilo. Ela fica perto da paleta quente dos slides (Urban Classical).

A versão anterior do site está no ramo `versao-anterior-2026-12-15`.

## Cor

| Variável | Valor | Papel |
|---|---|---|
| `--paper` | `#d9cfbb` | Fundo do site. |
| `--paper-2` | `#f4efe4` | Fundo de molduras e botões claros (PDF, Drive). |
| `--ink` | `#141312` | Texto, menu, faixa das turmas, rodapé, botões principais. |
| `--ocre` | `#cd9127` | Destaque sobre fundo escuro: sublinhado do menu, foco no escuro, selo PAS. Não usar em texto sobre o papel (contraste 1,8:1). |
| `--ferrugem` | `#ab4c1c` | Elementos grandes e imagens. Para texto sobre o papel, use `--ferrugem-tx`. |
| `--ferrugem-tx` | `#8f3f17` | Texto e foco sobre o papel (4,7:1). Também é o hover de links. |
| `--oliva` | `#7a6b4a` | Elementos grandes. Para texto, use `--oliva-tx`. |
| `--oliva-tx` | `#61553b` | "mundo." no título, φ e fios de destaque sobre o papel (4,7:1). |
| `--ardosia` | `#445663` | Azul-ardósia das colagens. Usar em elementos grandes. |
| `--mute` | `#4f4a42` | Texto secundário sobre o papel. |
| `--mute-dk` | `#b3ad9f` | Texto secundário sobre fundo escuro (8,3:1). |
| `--line` / `--line-dk` | `rgba(20,19,18,.24)` / `#3a3733` | Fios divisórios no papel e no escuro. |

**Cor de cada turma** (a etiqueta "1º ano", "2º ano" e "3º ano" sobre o escuro acompanha a cor da imagem da série):

| Turma | Classe | Variável | Valor | Contraste no escuro |
|---|---|---|---|---|
| 1º ano · Clássica | `.c1` | `--oliva-cl` | `#92866b` | 5,2:1 |
| 2º ano · Medieval e Moderna | `.c2` | `--ardosia-cl` | `#8fa2b1` | 7,0:1 |
| 3º ano · Contemporânea | `.c3` | `--ferrugem-cl` | `#bd734e` | 5,1:1 |

Regras de contraste: texto com pelo menos 4,5:1, texto grande com 3:1. O ocre nunca entra em texto sobre o papel.

## Tipografia

- **Playfair Display** (400, 700, 800, itálico 400 e 700): títulos, o φ, a frase do rodapé e os números das aulas.
- **Jost** (400, 500, 600): texto corrido, menu, etiquetas e botões.
- Carregadas do Google Fonts, com `display=swap`.

| Uso | Tamanho / altura de linha |
|---|---|
| H1 da home | Playfair 800, `clamp(64px,7vw,100px)` / .9, em caixa alta. No celular, até 56px. |
| H1 das séries | Playfair 800, `clamp(40px,6vw,76px)` / .95 |
| H2 de seção | Playfair 700, 36 a 52px / 1.02 |
| Título das turmas | Playfair 400, 34px. No celular, 25px. |
| Texto | Jost 400, 17px / 1.6. No "Sobre", 18px / 1.75. |
| Etiqueta (`.cap`) | Jost 600, 13px, espaçamento .14em, caixa alta |
| Botão | Jost 600, 14px, espaçamento .12em, caixa alta |

## Espaço e forma

- A largura de conteúdo é de 1240px. `--gutter` alinha as faixas cheias com o texto.
- Seções têm de 56 a 96px de respiro vertical (48 a 52px no celular), com margem lateral de 20px no celular.
- Sem cantos arredondados. As únicas sombras são duras e deslocadas (6px nas molduras do Drive, 3 a 5px nos botões de PDF), lembrando papel recortado.
- Alvos de toque de pelo menos 44px. O menu, os links da lista e os botões já seguem isso.

## Componentes

- **Menu:** faixa escura fixa no topo, com 64px de altura (87px no celular, em duas linhas). O item ativo e o hover ganham um sublinhado ocre de 2px. Nas páginas das séries, "Turmas" fica marcado.
- **Topo da home:** a colagem ocupa 64% da largura, à direita. O bloco de texto fica sobre o papel e se sobrepõe a ela. No celular, a colagem desce para depois das turmas.
- **Turmas:** em cada cartão, a imagem 4:5, a etiqueta colorida, o título, a frase e o botão com contorno "Entrar na sala". O cartão inteiro é um link. No celular, viram linhas com miniatura de 80×100.
- **Botão principal (`.btn`):** fundo `--ink` e texto `--paper`. No hover, sobe 2px.
- **Lista de pastas:** linhas de 52px em caixa alta, com ↗ e um fio de separação.
- **Páginas das séries:** cabeçalho escuro com a imagem à direita, abas de seção fixas, molduras do Drive e botões de PDF.
- **Rodapé:** a colagem da pipa à esquerda e, à direita, a frase "O que significa ser livre?" com Sobre o professor e Contato.

## Imagens

Todas as imagens são colagens de papel. As que estão em uso:

| Arquivo | Lugar | Tema |
|---|---|---|
| `topo.jpg` | Topo da home (no celular, faixa acima do título) | Pavilhão redondo inspirado no Beijódromo (UnB), árvore do cerrado e duas colunas |
| `ano1.jpg` | 1º ano | Corredor do ICC (UnB) com ipês roxos e busto grafitado |
| `ano2.jpg` | 2º ano | Igreja barroca, cúpula de planetário e órbitas em volta do Sol |
| `ano3.jpg` | 3º ano | Teatro de Arena da UnB como coliseu, com o chão grafitado |
| `materiais.jpg` | Central de materiais | Junção das imagens antigas do site: cabeça de mármore, prédios, coluna e mão de pedra |
| `brasilia.jpg` | Sobre | Davi diante do Congresso |
| `rodape.jpg` | Rodapé | Pipa, fios e ipê-amarelo numa rua do DF |

**Regras para novas imagens** (Midjourney):

- Pedir uma "paper collage on warm beige paper" e usar `--sref https://oficinadopensamento.com.br/imagens/brasilia.jpg --sw 25-35`.
- Usar poucos elementos e bastante papel vazio. Os elementos têm de parecer parte da cena, nunca colados por cima.
- Fotos em preto e branco, com cor só em ocre, ferrugem, oliva amarronzado e um recorte de papel azul-ardósia.
- Sempre `--no people, hands, crowd, text, neon, smoke`. Se precisar de figura humana, usar estátua ou desenho no estilo de vaso grego, com as mãos escondidas.
- Revisar de perto antes de usar: dedos, letreiros com texto inventado e fumaça.
- Exportar em JPG (qualidade 84, progressivo), com `width` e `height` no HTML. Ao trocar um arquivo, aumentar o `?v=` nas páginas.
- O texto alternativo descreve a cena. Não use legendas visíveis.
