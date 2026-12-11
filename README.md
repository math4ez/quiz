# Quiz Cerebral — Imersão Dev 2025

Jogo de perguntas e respostas no navegador, feito com HTML, CSS e JavaScript puros. Projeto da **Imersão Dev Alura 2025**.

**[▶️ Jogar agora](https://math4ez.github.io/quiz/)**

![Tela inicial do Quiz Cerebral](docs/screenshots/01-tela-inicial.png)

![Tela de pergunta com timer e pontuação](docs/screenshots/02-pergunta.png)

## O que o jogo faz

- **330 perguntas** em **11 categorias**: Conhecimento Geral, Jornada Histórica, Universo Tecnológico, Arena dos Esportes, Exploração Geográfica, Mundo do Entretenimento, Laboratório Científico, Celular, Computador, Internet e Programação.
- **3 níveis de dificuldade**: fácil, médio e difícil.
- **Partida com 10 perguntas**, sorteadas da categoria escolhida.
- **Timer de 30 segundos por pergunta** — sem resposta a tempo, a pergunta conta como errada.
- **Pontuação** exibida durante a partida e **recorde salvo no navegador** (`localStorage`).
- **Tela de resultados** ao final, com o desempenho da partida.
- **Tema claro/escuro** e fundo animado com partículas.

## Tecnologias

- HTML5, CSS3 e JavaScript (sem frameworks e sem build)
- Font Awesome (ícones), Animate.css (animações) e Google Fonts (Poppins) via CDN
- GitHub Pages para a demo

## Como rodar localmente

Não precisa instalar nada. Basta abrir o arquivo no navegador:

```bash
git clone https://github.com/math4ez/quiz.git
cd quiz
```

Depois abra `index.html` no navegador — ou, se preferir, suba um servidor local:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

> Para jogar é preciso ter internet, porque as fontes e os ícones vêm de CDNs.

## Estrutura de arquivos

```text
quiz/
├── index.html   # Estrutura da tela inicial, do jogo e dos resultados
├── style.css    # Estilos, temas claro/escuro e responsividade
├── script.js    # Lógica do jogo e as 330 perguntas com respostas
├── LICENSE
└── README.md
```

## Limitações e observações

- As perguntas ficam fixas dentro de `script.js` — não há banco de dados nem painel para cadastrar novas.
- O recorde é salvo só no navegador de quem joga (`localStorage`); não há ranking online nem login.
- O `index.html` carrega um `<head>` duplicado, resto de um rascunho do CodePen (o título que aparece na aba é "Quiz - aula 05"). Não afeta o jogo, mas vale limpar numa revisão futura.
- As categorias Celular, Computador, Internet e Programação reaproveitam o tema de tecnologia para a terceira idade e ficam abaixo da dobra na tela inicial.

## Autor

[Matheus Brasil](https://github.com/math4ez) — projeto da Imersão Dev Alura 2025.

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
