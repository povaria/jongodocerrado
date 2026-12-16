# Jongo do Cerrado — site

Site-portfólio do **Jongo do Cerrado**, grupo de estudos e prática do jongo criado em Brasília (DF) em 2014 por Apoena Machado.

Publicado com GitHub Pages a partir deste repositório, sem servidor nem etapa de construção: basta abrir o `index.html` no navegador.

## Estrutura

Site normal, em arquivos separados:

- `index.html` — a página completa (texto, estilo e comportamento), leve, referenciando cada imagem por caminho relativo.
- `imagens/` — as 221 imagens do site, uma por arquivo, otimizadas para web:
  - `cabecalho-tambores-roda.jpg` e `logo-jongo-do-cerrado.png` — cabeçalho;
  - `secao-*.jpg` — fotos das seções (sobre, mestres, integrantes, Apoena Machado);
  - `flyer-AAAA-MM-*.jpg` — cartazes dos eventos, por ano e mês;
  - `galeria-AAAA-MM-<evento>-NN.jpg` — fotos das galerias, por evento, ano e mês;
  - `contato-tambores-parede-pintada.jpg` — fundo da seção de contato.
- `.nojekyll` — faz o GitHub Pages servir os arquivos como estão.

## Conteúdo

- Apresentação do grupo — “Do Sudeste para o Cerrado”
- Mestres e grupos que visitaram o Cerrado, com minibio
- Flyers dos eventos, organizados por ano e mês
- Galerias de fotos por evento, ano e mês
- Quem faz a roda girar: integrantes e Apoena Machado
- Contatos no final da página

## Como atualizar

O site é gerado a partir do espaço **Jongo do Cerrado** no Muse. Para atualizar: edite o espaço, exporte a nova versão, otimize as imagens e salve cada uma como arquivo próprio em `imagens/`, com nome claro e estável no padrão acima, referenciando no `index.html` por `imagens/<nome>`. Fotos novas devem entrar com legenda de evento, mês/ano e crédito do fotógrafo quando houver.

## Créditos

Fotos e cartazes do acervo do Jongo do Cerrado e de fotógrafos parceiros, creditados nas legendas do site. Instagram: [@jongodocerrado](https://www.instagram.com/jongodocerrado).
