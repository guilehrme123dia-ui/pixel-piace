# PIXELZONE — Documentação do Projeto

**Disciplina:** Introdução à Programação Web — UEG  
**Professor:** Ricardo Bruno Osés de Oliveira  
**Tema:** Site de Jogos  
**Integrantes:** preencher nomes do grupo  
**Entrega:** 03/12/2026

## Objetivo
Construir um portal fictício de jogos, com informações, recomendações e matérias, demonstrando uso de HTML5 semântico, CSS responsivo e JavaScript.

## Páginas
1. **index.html — Início:** apresentação do portal, três jogos em destaque, benefícios e links para outras páginas.
2. **jogos.html — Jogos:** catálogo de seis jogos fictícios com nota, gênero, descrição, campo de pesquisa, filtro por gênero e botão de favoritar.
3. **noticias.html — Notícias:** quatro artigos demonstrativos com botões para revelar mais informações.
4. **contato.html — Contato:** formulário de nome, e-mail, assunto e mensagem com validação no navegador; não existe envio real para servidor.

## Organização
- `index.html`, `jogos.html`, `noticias.html`, `contato.html`: estrutura e navegação.
- `css/estilos.css`: paleta escura/clara, layouts responsivos, cards e elementos visuais.
- `js/script.js`: funcionalidades dinâmicas comentadas.
- `imagens/`: pasta reservada para novas ilustrações locais.

## Recursos JavaScript
1. Alternar modo claro/escuro; opção persistida em `localStorage`.
2. Buscar jogos pelo nome, filtrando os cards dinamicamente (DOM).
3. Filtrar jogos pelo gênero, combinando com a pesquisa (DOM).
4. Favoritar jogos e persistir favoritos em `localStorage`.
5. Abrir/fechar detalhes de artigos (DOM).
6. Validar formulário de contato e mostrar mensagens de sucesso/erro, sem enviar dados.
7. Menu móvel expansível.

## Atendimento aos requisitos
| Requisito do enunciado | Onde está atendido |
| --- | --- |
| HTML5 semântico | Todas as páginas: `header`, `nav`, `main`, `section`, `article`, `footer` |
| CSS visual | `css/estilos.css` |
| Página principal + 3 páginas | `index.html`, `jogos.html`, `noticias.html`, `contato.html` |
| Navegação entre páginas | Cabeçalho e links |
| Responsividade | Media queries em `css/estilos.css` |
| Três ou mais funções JS | Pesquisa, filtros, favoritos, tema, notícias, formulário |
| Manipulação dinâmica obrigatória | Filtro de cards, expansão de artigos, alteração de classes e textos |
| JavaScript separado e comentado | `js/script.js` |
| Capturas de tela por página | **Pendentes:** inserir capturas do navegador para cada página antes de enviar ao professor |

## Como executar
1. Extraia o ZIP.
2. Abra `index.html` em um navegador moderno ou use a extensão Live Server do VS Code.
3. Navegue pelos menus e experimente busca, favoritos, tema e formulário.
4. Antes de entregar, tire uma captura de tela de cada uma das quatro páginas, insira no documento final de documentação e preencha os integrantes.

**Observação:** jogos, notas e notícias são fictícios e usados somente como conteúdo demonstrativo do projeto.


## Atualização: jogos reais
O catálogo agora contém 12 jogos reais. Cada card tem título, gênero, descrição, capa carregada da CDN da Steam e link para a página do jogo na Steam. As imagens precisam de internet; há um emoji de reserva caso uma imagem não carregue. Favoritos, pesquisa e filtros continuam funcionando em JavaScript. As descrições são textos autorais resumidos e não há pontuações fictícias.


## Catálogo ampliado
O catálogo tem 114 jogos reais organizados por gênero, com capas carregadas da CDN pública da Steam, links externos, pesquisa instantânea e favoritos salvos no navegador. As capas dependem de conexão à internet; alguns jogos podem não estar disponíveis na loja conforme a região. Os textos são descrições autorais simplificadas, não notícias em tempo real.


## Ampliação do portal (15/10/2026)
- `noticias.html`: 10 notícias resumidas, datadas e acompanhadas por links para notícias ou listagens oficiais da PlayStation e Xbox. Não há atualização automática.
- `artigo.html`: modelo de leitura de matéria. O JavaScript preenche dinamicamente título, data, corpo e fonte, a partir de `js/artigos.js`.
- `guias.html`: 8 guias e especiais editoriais com explicações próprias, sem alegação de cobertura jornalística.
- `rankings.html`: top 10 de recomendações editoriais, sem notas numéricas ou dados de votação inventados.
- `sobre.html`: explica claramente que é um projeto acadêmico e indica origem do conteúdo.
- `index.html`: bloco de notícias e atalhos para seções novas.
- Filtro de notícias por categoria, busca por título e leitura dinâmica ampliam as funcionalidades JavaScript.
- Capturas de tela: gerar abrindo cada página em um navegador e salvar na pasta `documentacao/capturas`; devem ser inseridas antes de entregar.
- Notícias verificadas e compiladas em 15/10/2026. Para mudanças posteriores, seguir os links oficiais.
