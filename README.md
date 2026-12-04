# Café Ladrilho: Projeto Integrador

Site multipágina de um pequeno negócio local (tema 2 das sugestões): uma padaria e cafeteria **fictícia**.

Entrega atual: **Entrega 3 (Publicação)**, o trabalho completo publicado no GitHub Pages.

**Site publicado:** <https://wiltonreis.github.io/trabalho-html/>

## Páginas

| Arquivo | Página | Conteúdo principal |
|---|---|---|
| `index.html` | Início | Apresentação, destaques da casa, resumo da história, chamada para visita |
| `cardapio.html` | Cardápio | Categorias (cafés, pães, doces, salgados), preços e alergênicos |
| `sobre.html` | Sobre | História, valores e equipe |
| `localizacao.html` | Localização e horários | Endereço, como chegar e tabela de horários |
| `contato.html` | Contato e reservas | Contato por e-mail e formulário de reserva |

São 5 páginas HTML independentes (o mínimo exigido é 4), ligadas pelo mesmo menu de navegação.

## Estrutura de pastas

```
.
├── index.html
├── cardapio.html
├── sobre.html
├── localizacao.html
├── contato.html
├── css/
│   └── style.css
├── img/
│   ├── logo.svg
│   ├── cafe.svg
│   └── fachada.svg
├── README.md
└── REGISTRO-IA.md
```

## Decisões de estrutura e semântica

- **Mesmo esqueleto em todas as páginas:** skip link → `header` (marca + `nav`) → `main` → `footer`.
- **`section` × `article`:** `section` agrupa um tema da página (ex.: "Doces"). `article` é um item que faz sentido sozinho (um produto do cardápio, um membro da equipe).
- **Onde não há `article`:** em Localização e Contato não existe conteúdo independente e reutilizável fora da página (endereço, horários e formulário dependem do contexto). Por isso essas páginas usam só `section`, já que pôr um `article` ali seria uso incorreto da tag.
- **`aside`:** conteúdo complementar ao principal (novidade da semana, legenda de alergênicos, feriados, regras da reserva).
- **Sections com `aria-labelledby`:** cada `section` aponta para o próprio `h2`, assim os leitores de tela a anunciam como região com nome.
- **Nome do site fora do `h1`:** a marca no cabeçalho é um link, não um título. O `h1` de cada página descreve o conteúdo daquela página, então existe um único `h1` por página.
- **Preços com `<data value>`** e **horários com `<time datetime>`:** valores legíveis por máquina.
- **Horários em `<table>`** com `caption` e `th scope`: é um dado tabular de verdade, e não uma tabela usada para layout.
- **Endereço em `<address>`:** informação de contato do negócio.

## Entrega 2: CSS e responsividade

Todo o estilo fica em um único arquivo, `css/style.css`, ligado em todas as páginas com `<link rel="stylesheet">`.

- **Mobile-first:** o CSS base é para celular e duas media queries acrescentam o layout maior: `min-width: 700px` (tablet) e `min-width: 1000px` (desktop).
- **Variáveis CSS (`:root`):** as cores saíram do logo (verde-escuro, dourado e marrom de café) e ficam num lugar só.
- **Flexbox:** menu principal, atalhos de categoria do cardápio, "em números" da página Sobre, checkbox do formulário e rodapé.
- **Grid:** grade de cartões com `repeat(auto-fill, minmax(240px, 1fr))` (destaques, cardápio e equipe), seções lado a lado, foto e texto na página Sobre, os dois grupos do formulário e o cabeçalho no desktop (com `grid-template-areas`).
- **Sem div só por estilo onde dava pra evitar:** o conteúdo é centralizado com `max-width` no `main` e com um `padding` calculado no `header` e no `footer`. Só entraram dois wrappers (`.hero` e `.lado-a-lado`), que são `div` sem significado semântico.
- **`<br>` removidos do formulário:** rótulo, campo e dica agora ficam um embaixo do outro via `display: block` no CSS, porque quebra de linha ali era apresentação e não conteúdo. Os `<br>` do `address` ficaram, porque as linhas do endereço fazem parte do conteúdo.
- **Acessibilidade mantida:** foco visível com `:focus-visible`, skip link que aparece ao receber foco, página atual destacada usando o `aria-current` que já existia, contraste do texto acima de 4,5:1 e `prefers-reduced-motion` para desligar a rolagem suave.
- **Tamanhos fluidos:** títulos com `clamp()` e imagens com `max-width: 100%`, então nada estoura a largura da tela no celular.

## Hierarquia de headings

| Página | Estrutura |
|---|---|
| Início | h1 → h2 Destaques (h3 × 3) → h2 História → h2 Visite → h2 Novidade (aside) |
| Cardápio | h1 → h2 por categoria (h3 por item) → h2 Legenda (aside) |
| Sobre | h1 → h2 História → h2 Valores → h2 Equipe (h3 × 3) → h2 Em números (aside) |
| Localização | h1 → h2 Endereço → h2 Como chegar (h3 × 3) → h2 Horários → h2 Feriados (aside) |
| Contato | h1 → h2 Fale conosco → h2 Reserve uma mesa → h2 Como funciona (aside) |

Nenhuma página pula níveis (não existe h1 → h3).

## Checklist de acessibilidade aplicado

| Item | Como foi aplicado | Páginas |
|---|---|---|
| `lang` | `<html lang="pt-BR">` | todas |
| Skip link | Primeiro elemento do `body`: "Pular para o conteúdo principal" → `#conteudo` (no `main`, com `tabindex="-1"` para o foco realmente ir para lá) | todas |
| Landmarks | `header`, `nav` (com `aria-label`), `main`, `section`, `article`, `aside`, `footer` | todas |
| Headings | Um único `h1` e nenhum nível pulado | todas |
| `alt` correto | Imagens informativas têm descrição (`cafe.svg`, `fachada.svg`). O logo é decorativo, porque o link já tem o texto "Café Ladrilho", então usa `alt=""` | todas |
| Página atual no menu | `aria-current="page"` no link da página aberta | todas |
| Título da aba | `<title>` único por página ("Página \| Café Ladrilho") | todas |
| Formulário | Todo campo tem `<label for>`, grupos em `fieldset` + `legend`, dicas ligadas por `aria-describedby`, obrigatoriedade escrita no rótulo e não só indicada por símbolo | contato |
| Teclado | Só elementos nativos focáveis (`a`, `input`, `select`, `textarea`, `button`), sem `tabindex` positivo. A ordem do Tab segue a ordem do código | todas |

## Como testar

1. Acesse o site publicado (https://wiltonreis.github.io/trabalho-html/) ou abra `index.html` no navegador (não precisa de servidor).
2. Aperte **Tab** uma vez: o primeiro foco é o link "Pular para o conteúdo principal".
3. Navegue entre as 5 páginas pelo menu.
4. Valide cada página em <https://validator.w3.org/#validate_by_upload>.
5. Diminua a largura da janela (ou use o modo responsivo do DevTools, F12): o layout muda em 700px e em 1000px, sem rolagem horizontal.
6. Valide o CSS em <https://jigsaw.w3.org/css-validator/#validate_by_upload>.

## Entregas

| Branch | Entrega |
|---|---|
| `entrega-1` | Esqueleto semântico (HTML puro) |
| `entrega-2` | Estilo e responsividade (CSS) |
| `entrega-3` | Trabalho completo publicado no GitHub Pages |

O registro de uso de IA das entregas está em [`REGISTRO-IA.md`](REGISTRO-IA.md).
