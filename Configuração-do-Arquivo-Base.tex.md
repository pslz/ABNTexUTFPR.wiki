Nessa página serão descritas as principais características ou propriedades do documento `base.tex` que as pessoas precisam alterar. Configurações e utilidade, por exemplo, de bibliotecas não serão abordadas nesse repositório. 

## Especificações do Documento 

A seguir, serão apresentadas as principais opções do bloco de configuração do documento.

```
\documentclass[
	% -- opções da classe memoir --
	12pt,				% tamanho da fonte
	openright,			% capítulos começam em pág ímpar (insere página vazia caso preciso)
	twoside,			% para impressão em recto e verso. Oposto a oneside
	a4paper,			% tamanho do papel. 
	
	% -- opções da classe abntex2 --
	%chapter=TITLE,		% títulos de capítulos convertidos em letras maiúsculas
	%section=TITLE,		% títulos de seções convertidos em letras maiúsculas
	%subsection=TITLE,	% títulos de subseções convertidos em letras maiúsculas
	%subsubsection=TITLE,   % títulos de subsubseções convertidos em letras maiúsculas
	
	% -- opções do pacote babel --
	english,			% idioma adicional para hifenização
	french,				% idioma adicional para hifenização
	spanish,			% idioma adicional para hifenização
	brazil,				% o último idioma é o principal do documento
	hyphens
	]{abntex2}
```

* `twoside` - A propriedade `twoside` indica que o documento gerado será para impressão frente e verso. Caso queira gerar um documento para impressão de apenas um lado, troque esse valor por `oneside`

* `chapter=TITLE`, `section=TITLE`, `subsection=TITLE` e `subsubsection=TITLE` - Essas propriedades quando não comentadas (sem o sinal de `%` no início), transformam os títulos de capítulos ou seções (dependendo do que você descomentar) em texto de caixa alta.

