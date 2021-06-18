## Adicionando o arquivo
Adicione um arquivo, preferencialmente `.mp3`, `.wav` ou `.ogg` em algum lugar dentro da pasta `assets` do projeto.

Por exemplo, para adicionar o arquivo `2021-06-17-aula.mp3`, pode-se colocar ele no seguinte diretório:
`assets/audio/atividades/braille/2021-06-17-aula.mp3`

A estrutura desta pasta é livre, mas para organização sugerimos colocar o áudio dentro da pasta `audio` e dentro de alguma subpasta, separando-os por categoria. Para formatar o nome do arquivo, recomendamos que seja mesmo nome do arquivo do post, mas com a extensão de áudio.

## Adicionando o player de áudio ao post
Para adicionar um player de áudio em um post, basta chamar o `include` do player `embed-audio.html`, na seguinte formatação:

`{% include embed-audio.html src="/caminho/do/audio.mp3" %}`

### Exemplo utilizando um post Markdown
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

## Player de mídia
{% include embed-audio.html src="/assets/audio/atividades/braille/2021-05-27-nome-do-post.mp3" %}

```

### Exemplo utilizando um post HTML
```html
---
layout: post
title:  Braille
date:   2021-05-27 10:09:01 -0300
categories: atividades braille
---

<h2>Breve resumo</h2>
<p>O Braille é um sistema para possibilitar que pessoas com deficiência visual, parcial ou total, tenham acesso à leitura.</p>
<p>Todo o sistema é formado por caracteres em relevo que permitem o entendimento por meio do tato.</p>

<h2>Player de mídia</h2>
{% include embed-audio.html src="/assets/audio/atividades/braille/2021-05-27-nome-do-post.mp3" %}
```