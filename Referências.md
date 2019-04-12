As referências de um projeto são armazenadas no arquivo `.bib`. 

Os elementos desse arquivo possuem diversas propriedades e auxiliam a indicar o tipo de obra, autoria, editora, ano de publicação, entre outras informações. A seguir são apresentados alguns exemplos de tipos de obras em um documento `.bib` e como é possível preencher os dados dessas obras.

## Estrutura básica
```
@TIPO{IDENTIFICADOR_ÚNICO,
    author =       {Nome do Autor},
    title =        {Título da Obra},
    year =         {ANO}
}
```
* `@TIPO` - Esse comando indica o tipo de obra que será inserida no arquivo `.bib`. As principais categorias são:
    * article 	- Artigo
    * book 	- Livro
    * booklet 	- Livreto
    * inbook 	- Capítulo de Livro
    * incollection 	- Obra de Coleção
    * inproceedings  	- Artigo de Conferência/Anais
    * manual 	- Manual
    * mastersthesis  	- Dissertação 
    * phdthesis 	- Tese
    * misc 	- Diverso ou não identificado. Pode ser usado para site e/ou imagens
    * proceedings 	- Anais como um todo
    * tech report 	- Relatório Técnico
    * unpublished  	- Obra não publicada

* `IDENTIFICADOR_ÚNICO` - Esse identificador não pode ser repetido ao longo do arquivo `.bib` e ele é utilizado no arquivo `.tex` para referenciar a obra por meio de comandos como o `\cite{IDENTIFICADOR_ÚNICO}`. 

Dica: para facilitar o uso e identificação das obras, você pode montar um identificador com as seguintes informações Nomes das pessoas que escreveram e Ano da obra. Desse modo, seriam exemplos de identificadores `Cupani2016`, `LakatosMarconi2003` e `Gil2010`. Mas monte esses identificadores de modo que fique mais confortável pra você! ;-) 

* `author` - O marcador de autoria recebe os valores dentro das chaves `{ }`. Para atender as normas da ABNT o cadastro de autoria é realizado informando o sobrenome, vírgula, e o nome. 

    * Exemplo de código de obra de autoria única: `author = {Cupani, Alberto}`. 
 
    * Para obras escritas por diversas pessoas usa-se o termo `AND` para cada pessoa extra. Um exemplo seria: `author= {Lakatos, Eva Maria AND Marconi, Marina de Andrade}`. 

    * Para obras cuja autoria é uma entidade, empresa ou organização, usa-se o comando `organization` no lugar de `author`. Assim temos como exemplo: `organization = {Universidade Tecnol\'ogica Federal do Paran\'a}`.

* `title` - O comando `title` armazena o título da obra.

* `year` - O comando `year` armazena o ano da obra em valores arábicos.

Outras propriedades de cada tipo de obra podem ser identificadas nos exemplos abaixo ou nos links no final dessa página.

Outro ponto que pode ser destacado é que não é obrigatório preencher todas as informações dos possíveis marcadores, como os exemplos abaixo mostram. O importante é preencher o máximo de informações para que as pessoas possam encontrar essas referências.

## Importante

É importante destacar que a acentuação de termos no documento `.bib` deve ser feita utilizando códigos específicos para cada tipo de acento. Isso é necessário para que as referências sejam exibidas com a capitalização correta ao longo do texto.

Exemplos de acentuação estão presentes a seguir, mas abaixo segue o código básico de cada tipo de acento

```
\'a - á
\`a - à
{\~a} - ã
\^a - â
\'e - é
\^e - ê
\'i - í
\'o - ó
{\~o} - õ
\^o - ô
\'u - ú
\"u - ü
{\c c} - ç
```

***O acento agudo é feito com aspas simples.**

## Exemplos

### Livro
```
@Book{Livro1990,
	title={Título do Livro},
	author={Jorge, Maria Jos\'e},
	year={1990},
	edition = 2,
	publisher={Nome da Editora}
}
```

### Artigo
```
@Article{Artigo2008,
	title={Título do Artigo},
	author={Godin, Lucas},
	journal={Título do Periódico},
	volume={19},
	number={2},
	pages={17--23},
	year={2008},
	publisher={SciELO Brasil}
}
```

### Tese
```
@PhdThesis{Tese2010,
	title={Titulo da Tese de Teste},
	author={TeseSobrenome, Maria José},
	year={2010},
	school={Universidade Tecnol\'ogica Federal do Paran\'a}
}
```

### Dissertação
```
@MasterThesis{Dissertacao2012,
	title={Título da Dissertação},
	author={Disserta{\c{c}}{\~a}oSobrenome, José Maria},
	year={2012},
	school={Pontifícia Universidade Católica do Paraná},
	pages = {149},
	address = {Curitiba, PR},
	url = {http://pucpr.br/},
	urlaccessdate = {25 set. 2016}
}
```

### Capítulo de Livro
```
@Inbook{Capitulo2008,
	author= {Sobrenome1, Maria and Sobrenome2, Lucia and Sobrenome3, Jorge Luiz},
	editor= {SobrenomeEditos, Nome},
	title={Titulo do Cap{\'{i}tulo},
	bookTitle={Título do Livro},
	year={2008},
	publisher={Nome da Editora},
	address={Berlin, Heidelberg},
	pages={518--527}
}
```

### Artigo de Anais
```
@InProceedings{ArtigoDeCongresso2017,
	title={Título do Artigo},
	author={Silva, Jose and Souza, Maria},
	year={2016},
	pages={531--538},
	booktitle = {Anais do Evento X},
	location = {São Paulo, SP},
	url = {http://portal.utfpr.edu.br/},
	publisher = {UTFPR}
} 
```

### Livro de Coleção
```
@InCollection{LivroDeColecao2003,
	title={Titulo Da Colecao},
	organization={Governo Federal},
	booktitle={Titulo do Livro},
	volume={2},
	year={2003},
	publisher={Editora}
}
```

### Página Web
```
@Misc{Higa2017,
	author = {Higa, Paulo},
	year = {2017},
	title = {Kindle Oasis (2017): o melhor e-reader cobra seu preço},
	url = {https://tecnoblog.net/228854/amazon-kindle-oasis-2017-review/},
	urlaccessdate = {04 dez. 2017}
}
```

### Página Web que tem com autoria uma organização
```
@Misc{UTFPR2017,
	organization = {Universidade Tecnol\'ogica Federal do Paran\'a},
	year = {2017},
	url = {http://portal.utfpr.edu.br/noticias/reitoria/utfpr-e-usc-discutem-dupla-diplomacao-para-cursos-de-graduacao},
	urlaccessdate = {04 dez. 2017}
}
```

### Imagens Online
```
@Misc{Coxinha2017,
	author = {Google, Pai},
	year = {2017},
	url = {https://i.ytimg.com/vi/87G8VyQwwwE/hqdefault.jpg},
	urlaccessdate = {04 dez. 2017}
}
```

## Mais exemplos e Informações

[Exemplos de Cada tipo de Obra](https://verbosus.com/bibtex-style-examples.html)

[Explicação Geral - Wikibooks](https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management)

[Explicação Geral - Sharelatex](https://pt.sharelatex.com/learn/Bibliography_management_with_bibtex)

[Informações Gerais - Universidae de Melbourne](http://unimelb.libguides.com/referencemanaginginlatex/introduction)

## Ferramentas para gerenciar referências

[Bibfilex](https://sites.google.com/site/bibfilex/)

[Zotero](https://www.zotero.org/)

[Mendeley](https://www.mendeley.com/)

[JabRef](http://www.jabref.org/)

[Informações sobre uso dessas ferramentas](https://libguides.mit.edu/c.php?g=695148&p=4928673)