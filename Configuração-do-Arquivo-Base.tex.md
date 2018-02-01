Nessa página serão descritas as principais características ou propriedades do documento `base.tex` que as pessoas precisam alterar. Configurações e utilidade, por exemplo, de bibliotecas não serão abordadas nesse repositório. 

## Especificações do Documento 

A seguir, serão apresentadas as principais opções do bloco de configuração do documento. Essas configurações são opcionais e caso não sejam alteradas, o documento ainda será gerado corretamente.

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

## Arquivos dos capítulos ou conteúdo do texto

```
% ----------------------------------------------------------
% ELEMENTOS TEXTUAIS
% ----------------------------------------------------------
\textual

\include{capitulos/capitulo01}
\include{capitulos/capitulo02}
\include{capitulos/capitulo03}

```
Nesse bloco foram informados os arquivos que contêm o corpo do texto, na ordem em que eles precisam ser exibidos. Nesse exemplo, os capítulos foram separados em arquivos separados, mas isso não é obrigatório.

Para esse template, foi criada uma pasta `capitulos` na qual esses arquivos podem ser armazenados, mas essa estrutura também não é rígida e pode ser alterada de acordo com a preferência da pessoa que utilizar o template.

Neste bloco, as únicas informações que necessitam alteração são os arquivos do conteúdo do texto, o marcador `\textual` não deve ser modificado.

Os outros arquivos externos, como de **Ficha Catalográfica**, **Folha de Aprovação**, **Agradecimentos**, **Epígrafe**, **Resumos**, **Lista de Figuras**, **Lista de Tabelas**, **Lista de Siglas**, **Apêndices** e **Anexos** são configurados pelo arquivo `dados_trabalho.sty`, que é tratado com detalhes na página [Funções do Arquivo de Configuração](https://github.com/pslz/ABNTexUTFPR/wiki/Fun%C3%A7%C3%B5es-do-Arquivo-de-Configura%C3%A7%C3%A3o).

