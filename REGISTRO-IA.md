# Registro de Uso de IA: Entrega 1 (Esqueleto Semântico)

**Ferramenta:** Claude Code (Anthropic), modelo Claude Opus 5.5
**Data:** 03/12/2026

---

## 1. Mapeamento de uso

| Parte do projeto | Uso de IA |
|---|---|
| `index.html`, `cardapio.html`, `sobre.html`, `localizacao.html`, `contato.html` | Gerados pela IA a partir do enunciado do projeto |
| Textos fictícios (cardápio, história, equipe) | Gerados pela IA |
| `img/logo.svg`, `img/cafe.svg`, `img/fachada.svg` | Gerados pela IA |
| `README.md` (decisões e checklist) | Gerado pela IA |
| Revisão e alterações da seção 3 | **Feitas por mim (estudante)** |

> ✏️ Se você mudar o conteúdo à mão depois, atualize esta tabela.

---

## 2. Prompts utilizados (na íntegra)

Na primeira mensagem, o PDF "Projeto Integrador.pdf" e um print da página da Entrega 1 foram anexados.

**Prompt 1:**
```
leia e entenda
```

**Prompt 2:**
```
faça, e dps leia dnv revisando o projeto para ver se ta de acordo.
```

**Prompt 3:**
```
coloca tudo em uma pasta na mesa com o nome de trabalho-html
```

**Prompt 4:** (interrompido antes de qualquer alteração; nenhum CSS foi aplicado)
```
da uma estilizada ai ta feio dms
```

**Prompt 5:** (resultado: ilustrações SVG redesenhadas e `alt` atualizado)
```
tenta deixar essas fotos mais bonitas
```

**Prompt 6:** (resultado: novo `img/logo.svg`)
```
melhora a logo, faz ser um grao de cafe marrom com verde escuro no fundo e borda dourada
```

> ✏️ Inclua aqui qualquer outro prompt que você enviar daqui em diante (pedidos de ajuste, dúvidas etc.).

---

## 3. Revisão técnica (mínimo de 3 alterações)

> ✏️ **Esta seção precisa ser escrita por você.** O professor avalia a *sua* capacidade de auditar o código. Faça as alterações de verdade no código e registre cada uma abaixo.

### Alteração 1
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

### Alteração 2
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

### Alteração 3
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

---

### Pontos que valem uma revisão sua (apague esta lista ao entregar)

São decisões discutíveis no código gerado. Avalie cada uma e, se concordar que dá para melhorar, mude e registre acima:

- **Formulário com `method="get"`:** os dados pessoais (nome, e-mail, telefone) aparecem na URL ao enviar. Seria melhor `post`? Que impacto isso tem sem back-end?
- **Horário da reserva (`min="07:00" max="18:00"`):** no domingo a casa fecha às 13h, então o campo aceita horários em que a padaria está fechada. Dá para resolver só com HTML? Como deixar a regra clara para o usuário?
- **`pattern` do telefone:** teste formatos reais. Ele aceita "11912345678"? E "(11)91234-5678"? E rejeita o que deveria rejeitar? Existe um `title` explicando o formato esperado?
- **Página de Localização sem mapa:** um link para um mapa ajudaria? Se colocar, como avisar que ele abre um site externo?
- **Logo com `alt=""`:** a justificativa está no README. Você concorda? Que outra opção existe?
- **Links repetidos no rodapé e no menu:** "Ver todos os horários" aparece em todas as páginas, inclusive na própria página de horários. Faz sentido?
- **`<br>` dentro dos campos do formulário:** é estrutura ou apresentação? Vai continuar necessário quando houver CSS na Entrega 2?

---

# Registro de Uso de IA: Entrega 2 (Estilo e responsividade)

**Ferramenta:** Claude Code (Anthropic), modelo Claude Opus 5.5
**Data:** 03/12/2026

## 1. Mapeamento de uso

| Parte do projeto | Uso de IA |
|---|---|
| `css/style.css` | Gerado pela IA |
| Classes e `div` de layout nos HTML (`.hero`, `.lado-a-lado`, `.grade` etc.) e `<link>` do CSS | Feitos pela IA |
| Remoção dos `<br>` do formulário em `contato.html` | Feita pela IA |
| Seção de CSS no `README.md` | Gerada pela IA |
| Revisão e alterações da seção 3 | **Feitas por mim (estudante)** |

## 2. Prompts utilizados (na íntegra)

**Prompt 1:** (com o texto da página da Entrega 2 colado junto)
```
faz a entrega 2
```

Texto colado:
```
O que deve ter nesta entrega:
Aplicar os estilos utilizando CSS:
Aplicar estilos utilizando CSS, aplicar responsividade (flexbox, grid, media queries)

Formato de Entrega
Enviar o link do repositório GitHub, a entrega deve corresponder a uma branch ou tag específica no repositório, para esta entrega use o nome da branch como entrega-2
```

## 3. Revisão técnica (mínimo de 3 alterações)

### Alteração 1
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

### Alteração 2
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

### Alteração 3
- **O que a IA gerou:**
- **O que foi alterado:**
- **Por que foi alterado:**

---

# Registro de Uso de IA: Entrega 3 (Publicação)

**Ferramenta:** Claude Code (Anthropic), modelo Claude Opus 5.5
**Data:** 03/12/2026

## 1. Mapeamento de uso

| Parte do projeto | Uso de IA |
|---|---|
| Ativação do GitHub Pages (branch `main`, pasta raiz) | Feita pela IA via GitHub CLI |
| Link do site e tabela de entregas no `README.md` | Atualizados pela IA |

## 2. Prompts utilizados (na íntegra)

**Prompt 1:** (só o texto da página da Entrega 3, colado)
```
O que deve ter nesta entrega:
Trabalho completo publicado via github pages.

Formato de Entrega
Enviar o link do trabalho publicado.
```
