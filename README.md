# Raio-X do Contracheque

Quiz do Coronel Mário Condes para servidores públicos endividados: 13 perguntas, resultado na hora e o primeiro passo para o salário voltar a ser seu.

Link: https://guleite.github.io/quiz-raio-x-mario-condes/

- `index.html`: página única, com fotos, logos e capa do livro embutidas.
  - Em qualquer aparelho, o quiz é uma coluna estreita e centralizada, como no celular.
  - Cada etapa ocupa a tela inteira, sem rolagem.
- O funil termina em resultado → plano → compra do e-book.
  - A última tela leva ao checkout da Hotmart com as UTMs do anúncio e `sck=quiz_raio_x`.
- `videos/`: os três reels (história, renegociação, mentorado), que tocam sem som nas telas de argumento, e as capas deles.
- `og.jpg`: imagem da prévia do link no WhatsApp e nas redes.

Este repositório recebe só o resultado do build. A fonte editável fica fora dele, em `landing-page/_editavel-quiz/`.

Para atualizar:
1. Rode `build.ps1`.
2. Copie o conteúdo de `landing-page/quiz-raio-x-site/` para cá.
3. Faça o commit.
