# Jongo do Cerrado — site

Site-portfólio do **Jongo do Cerrado**, grupo de estudos e prática do jongo criado em Brasília (DF) em 2014 por Apoena Machado. Apresenta o grupo, os mestres e grupos que visitaram o Cerrado, os cartazes dos eventos, as galerias de fotos por ano e mês, quem faz a roda girar e os contatos.

É um site estático, sem servidor, sem banco de dados e sem etapa de construção. A estrutura é fixa e **todo o conteúdo é dinâmico**: o `index.html` (React, sem build) lê o arquivo **`conteudo.json`** e monta a página a partir dele. Para alterar textos ou incluir registros novos — flyer, evento, foto, matéria, link — basta editar o `conteudo.json`, sem tocar no código.

Para ver localmente, sirva a pasta com um servidor simples (por exemplo, `python3 -m http.server` dentro dela e abra `http://localhost:8000`): abrindo o `index.html` direto do disco, o navegador bloqueia a leitura do `conteudo.json`.

## O que é cada arquivo

| Arquivo | O que é |
| --- | --- |
| `index.html` | A estrutura estática do site: estilo visual e o código React que monta a página (menu, galerias, ampliação de fotos e cartazes, botões de copiar). Não guarda textos nem imagens; lê tudo do `conteudo.json`. |
| `conteudo.json` | **Todo o conteúdo do site**: capa, navegação e a lista de seções, cada uma com seus textos e listas de registros (itens, fatos, flyers, anos/eventos/fotos das galerias, matérias, textos para imprensa, links de contato). É o arquivo para editar no dia a dia; ele começa com um campo `_como_editar` explicando o formato. |
| `imagens/` | As 241 imagens do site, uma por arquivo, otimizadas para web (cerca de 6,4 MB no total). É a parte pesada do site, separada de propósito para a página abrir rápido e cada foto poder ser trocada sem mexer no resto. |
| `.nojekyll` | Arquivo vazio que avisa ao GitHub Pages para servir os arquivos exatamente como estão, sem processar nada. Não apague. |
| `README.md` | Este arquivo: a explicação do repositório para quem chega nele. |

## As imagens, pelo nome

O nome de cada imagem diz onde ela entra no site:

- `cabecalho-tambores-roda.jpg` — foto de abertura da página, com a logo sobreposta.
- `logo-jongo-do-cerrado.png` — logo do grupo, com fundo transparente.
- `secao-*.jpg` (13) — fotos das seções da página: sobre o grupo, mestres e grupos visitantes, integrantes e Apoena Machado.
- `flyer-AAAA-MM-*.jpg` (26) — cartazes dos eventos, nomeados por ano e mês do evento, na seção de flyers.
- `galeria-AAAA-MM-<evento>-NN.jpg` (179) — fotos das galerias, agrupadas por evento, ano e mês; o `NN` é a ordem da foto dentro do evento. Só entram eventos com 6 ou mais fotos.
- `midia-*.jpg` (19) — capas dos cartões da seção Mídia (músicas, vídeos e podcasts).
- `compartilhamento.jpg` — cartão 1200×630 da prévia do link, quando o site é compartilhado no WhatsApp e nas redes.
- `contato-tambores-parede-pintada.jpg` — foto de fundo da seção de contatos, no final da página.

## Conteúdo da página

- Abertura com foto da roda e logo — “Do Sudeste para o Cerrado”
- Sobre o grupo e sua trajetória desde 2014
- Mestres e grupos que visitaram o Cerrado, com foto e minibio
- Flyers dos eventos, por ano e mês, ampliáveis ao toque
- Galerias de fotos por evento, ano e mês, ampliáveis com legenda e crédito
- Quem faz a roda girar: integrantes ao longo da caminhada e Apoena Machado
- Contatos no final: Instagram [@jongodocerrado](https://www.instagram.com/jongodocerrado), e-mail e WhatsApp

## Publicação

O site está publicado no **GitHub Pages**, a partir da branch `main`, pasta raiz, no endereço definitivo: **https://povaria.github.io/jongodocerrado/**. Cada atualização enviada para a `main` aparece nele em seguida.

## Como atualizar

1. **Texto ou registro novo**: edite o `conteudo.json`. Listas são os trechos entre `[ ]`; cada registro é um trecho entre `{ }`. Para incluir, copie um item da lista (um flyer, um evento, uma foto, uma matéria), cole no fim dela e troque os valores, mantendo as vírgulas entre os itens. Campos terminados em `_html` aceitam `<strong>` e `<em>`.
2. **Foto ou cartaz novo**: otimize para web, salve como arquivo próprio em `imagens/` seguindo o padrão de nome acima e aponte o campo `src` do registro para `imagens/<nome>`, com `alt`, legenda de evento, mês/ano e crédito do fotógrafo quando houver.
3. Envie as alterações para a branch `main`; o Pages republica o mesmo endereço em seguida. Mudança de estrutura ou visual é no `index.html`; mudança de conteúdo é sempre no `conteudo.json`.

## Créditos

Fotos e cartazes do acervo do Jongo do Cerrado e de fotógrafos parceiros, creditados nas legendas do site. Instagram do grupo: [@jongodocerrado](https://www.instagram.com/jongodocerrado). Instagram de Apoena Machado: [@apoenamachado](https://www.instagram.com/apoenamachado).
