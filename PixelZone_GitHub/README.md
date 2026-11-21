# PixelZone

Site estático em HTML, CSS e JavaScript.

## Enviar ao GitHub
1. Extraia este ZIP no computador.
2. Abra a pasta PixelZone_GitHub.
3. No repositório, escolha Add file > Upload files.
4. Arraste todos os arquivos e pastas de DENTRO de PixelZone_GitHub, incluindo index.html, css e js.
5. Clique em Commit changes.

Não envie o ZIP ou RAR como substituto dos arquivos do site.
O index.html deve ficar na raiz do repositório.

## Publicar no GitHub Pages
Em Settings > Pages, selecione Deploy from a branch, a branch usada (geralmente main) e /(root). Salve.

## Uso local
Abra index.html no navegador. As imagens externas precisam de internet.


## Preços Steam Brasil

A página Jogos consulta os preços em BRL da Steam Store API (`cc=br`) para todos os jogos que possuem App ID no catálogo. Os preços promocionais mostram valor anterior, valor atual e percentual de desconto. O navegador mantém cache por 6 horas para reduzir consultas. A consulta usa um proxy CORS público para permitir a leitura da API em hospedagem estática; disponibilidade do proxy e da própria Steam pode variar. Se a consulta falhar, o cartão informa que não conseguiu carregar e mantém o link para a loja oficial.

Os preços são dinâmicos e não ficam gravados como valores fixos no projeto. Para visualizar, publique a pasta no GitHub Pages e abra `jogos.html` com conexão à internet.
