# notebooks

Notebooks avulsos, fora do escopo do plugin ponytail. Nada aqui é publicado no
npm nem carregado por nenhum agente.

## `particionar_pdf_por_tamanho.ipynb`

Quebra um PDF grande em vários PDFs menores, cada um dentro de um limite de
tamanho (padrão 200 MB), sem perder nem reordenar páginas. Abra no Google Colab
e rode as células na ordem.

Em vez de chutar um número fixo de páginas por parte — que erra quando uma
página tem uma imagem de 40 MB e a seguinte só texto — ele grava a parte e mede
o arquivo real, ajustando a quantidade de páginas até encaixar no limite.

Usa [`pikepdf`](https://pikepdf.readthedocs.io/) (binding do qpdf).

Medido num PDF sintético de 1,2 GB / 240 páginas, limite de 200 MB:

| | |
|---|---|
| partes geradas | 7 (1 gravação por parte) |
| tempo | 62 s |
| pico de memória | ~1,3 GB (≈ o tamanho do PDF) |
| páginas e ordem | preservadas |
