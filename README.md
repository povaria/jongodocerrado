# Jongo do Cerrado — site

Site-portfólio do **Jongo do Cerrado**, grupo de estudos e prática do jongo criado em Brasília (DF) em 2014 por Apoena Machado. Apresenta o grupo, os mestres e grupos que visitaram o Cerrado, os cartazes dos eventos, as galerias de fotos por ano e mês, quem faz a roda girar e os contatos.

É um site estático, sem servidor, sem banco de dados e sem etapa de construção: são arquivos comuns, que qualquer navegador abre. Para ver localmente, baixe o repositório e abra o `index.html` no navegador — as imagens carregam da pasta `imagens/`, ao lado dele.

## O que é cada arquivo

| Arquivo | O que é |
| --- | --- |
| `index.html` | A página inteira do site: textos, estilo visual e comportamento (menu, galerias, ampliação de fotos e cartazes) num arquivo só, leve (cerca de 123 KB). Ele não guarda as imagens dentro dele; aponta para cada uma pelo caminho relativo `imagens/<nome-do-arquivo>`. |
| `imagens/` | As 221 imagens do site, uma por arquivo, otimizadas para web (cerca de 5,7 MB no total). É a parte pesada do site, separada de propósito para a página abrir rápido e cada foto poder ser trocada sem mexer no resto. |
| `.nojekyll` | Arquivo vazio que avisa ao GitHub Pages para servir os arquivos exatamente como estão, sem processar nada. Não apague. |
| `README.md` | Este arquivo: a explicação do repositório para quem chega nele. |

## As imagens, pelo nome

O nome de cada imagem diz onde ela entra no site:

- `cabecalho-tambores-roda.jpg` — foto de abertura da página, com a logo sobreposta.
- `logo-jongo-do-cerrado.png` — logo do grupo, com fundo transparente.
- `secao-*.jpg` (13) — fotos das seções da página: sobre o grupo, mestres e grupos visitantes, integrantes e Apoena Machado.
- `flyer-AAAA-MM-*.jpg` (26) — cartazes dos eventos, nomeados por ano e mês do evento, na seção de flyers.
- `galeria-AAAA-MM-<evento>-NN.jpg` (179) — fotos das galerias, agrupadas por evento, ano e mês; o `NN` é a ordem da foto dentro do evento. Só entram eventos com 6 ou mais fotos.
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

O site foi feito para o **GitHub Pages**, a partir da branch `main`, pasta raiz. No plano gratuito, o Pages só publica repositório público; com o repositório privado, o endereço `povaria.github.io/jongodocerrado` ainda não existe. Ao tornar o repositório público e ativar o Pages (Settings → Pages → branch `main`, pasta `/`), esse passa a ser o endereço definitivo do site, e cada atualização enviada para a `main` aparece nele em seguida.

## Como atualizar

1. Edite o site na origem (espaço **Jongo do Cerrado** no Muse) ou direto no `index.html`.
2. Foto ou cartaz novo: otimize para web, salve como arquivo próprio em `imagens/` seguindo o padrão de nome acima e referencie no `index.html` como `imagens/<nome>`, com legenda de evento, mês/ano e crédito do fotógrafo quando houver.
3. Envie as alterações para a branch `main`. Não coloque imagem embutida em base64 dentro do `index.html`: é o que mantém a página leve e o repositório organizado.

## Créditos

Fotos e cartazes do acervo do Jongo do Cerrado e de fotógrafos parceiros, creditados nas legendas do site. Instagram do grupo: [@jongodocerrado](https://www.instagram.com/jongodocerrado). Instagram de Apoena Machado: [@apoenamachado](https://www.instagram.com/apoenamachado).
