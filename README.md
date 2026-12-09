# Grade de Pintura

Aplicativo web simples para pintar uma grade quadriculada e salvar o resultado em PDF.

## Funcionalidades

- Cinco tamanhos de grade: 33×33, 41×41, 42×42, 45×45 e 41×80 (41 colunas × 80 linhas); cada tamanho guarda seu próprio desenho
- Linhas de destaque apenas no centro vertical e horizontal de cada grade
- Réguas numeradas acima e à esquerda, com destaque da linha e coluna sob o mouse
- Paleta com as 36 cores do Fio Náutico da Círculo (tons aproximados, com nome e código de cada cor) e seletor de cor personalizada
- Clique em um quadrado vazio para pintá-lo; clique em um quadrado preenchido para apagá-lo
- Botão "Limpar tudo"
- Botão "Salvar PDF…", que pede um nome para o arquivo antes de gerar o PDF (A4)
- Opções para mostrar ou ocultar as linhas da grade e as réguas (valem para a tela e para o PDF)
- O desenho fica salvo no navegador (localStorage) entre uma visita e outra

## Como usar

Abra o arquivo `index.html` em qualquer navegador, ou acesse a versão publicada pelo GitHub Pages.

Não precisa instalar nada: tudo roda no navegador. A geração do PDF usa a biblioteca
[jsPDF](https://github.com/parallax/jsPDF), carregada via CDN (é preciso estar conectado à internet).

## Tecnologias

- HTML, CSS e JavaScript puro
- jsPDF 2.5.1
