Para adicionar um post no site, basta criar um arquivo e aplicar suas categorias.

**Nota:** é recomendado que se trabalhe em uma branch separada e depois aplique as alterações na `main`.

### Adicionando o arquivo
Crie um arquivo com a extensão `.markdown` ou `.html` dentro da pasta `_posts` do projeto. O arquivo markdown é mais recomendado a não ser que alguma característica do HTML seja realmente necessária.

O arquivo deve conter a data em seu nome para funcionar corretamente. Por exemplo, se estiver criando um post de 17/06/2021, crie o arquivo com o seguinte nome:
`2021-06-17-nome-do-novo-post.markdown`

A subpasta onde se encontra o arquivo não importa, contanto que ele esteja dentro de `_posts`. Para organização, colocamos cada categoria em sua subpasta. Por exemplo, para adicionar uma notícia, o arquivo deve estar em:
`_posts/noticias/2021-06-17-nome-do-novo-post.markdown`

**Importante:** Nunca modifique a pasta `_site`! Esta é a pasta que o jekyll usará para gerar o site, e será constantemente modificada.

## Editando o novo arquivo
Todo arquivo, HTML ou Markdown, deve conter [front matter](https://jekyllrb.com/docs/front-matter/), que são dados relevantes aos posts e que serão utilizados para colocá-lo na URL correta, e mostrar o título e a data corretamente.

Exemplo de front matter utilizada para um post:
```yml
---
layout:     post                      # Define o layout que a página utilizará, `post` é o layout escolhido
title:      Novo Post!                # Título da página que será mostrado na aba do navegador e no início da página
date:       2021-05-13 21:08:04 -0300 # Data apresentada no início do post
categories: atividades braille        # Categorias utilizadas.
---
```

**Importante:** Sempre coloque as categorias na ordem correta, elas serão utilizadas para definir a URL do post. Por exemplo, este post ficará em `https://aadv-puc.github.io/atividades/braille/nome-do-novo-post/`. Se for adicionar uma atividade, sempre coloque a categoria "atividades" *antes* da subcategoria de atividade.

### Markdown
Esta formatação utiliza a sintaxe padrão de markdown, similar à utilizada no GitHub.

Exemplo de post utilizando markdown:

```
---
layout: post
title:  Braille
date:   2021-05-27 10:09:01 -0300
categories: atividades braille
---

## Breve resumo
O Braille é um sistema para possibilitar que pessoas com deficiência visual, parcial ou total, tenham acesso à leitura.

Todo o sistema é formado por caracteres em relevo que permitem o entendimento por meio do tato.
```

### HTML
A formatação HTML permite o uso de novos recursos, mas pode gerar um arquivo maior e um pouco mais complexo.

Exemplo de post utilizando HTML:

```html
---
layout: post
title:  Braille
date:   2021-05-27 10:09:01 -0300
categories: atividades braille
---

<h2>Breve resumo</h2>
<p>
  O Braille é um sistema para possibilitar que pessoas com deficiência visual,
  parcial ou total, tenham acesso à leitura.
</p>
<p>
  Todo o sistema é formado por caracteres em relevo que
  permitem o entendimento por meio do tato.
</p>
```
