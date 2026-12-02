# Raio-X do Contracheque

Quiz do Coronel Mário Condes para servidores públicos endividados: 13 perguntas, resultado na hora e o primeiro passo para o salário voltar a ser seu.

Link: https://guleite.github.io/quiz-raio-x-mario-condes/

- `index.html`: página única, com fotos e logos embutidas. Cada etapa ocupa a tela inteira, sem rolagem, do celular ao computador.
- `videos/`: os três reels (história, renegociação, mentorado) que tocam sem som nas telas de argumento, e as capas deles.
- `og.jpg`: imagem da prévia do link no WhatsApp e nas redes.

Este repositório recebe só o resultado do build. A fonte editável fica fora dele, em `landing-page/_editavel-quiz/`. Para atualizar, rode `build.ps1`, copie o conteúdo de `landing-page/quiz-raio-x-site/` para cá e faça o commit.

Pendente: os leads só vão para a planilha depois que o Apps Script for implantado e a URL `/exec` for colada em `PLANILHA_URL`, no topo do script do `index.html`.
