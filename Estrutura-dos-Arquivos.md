## Arquivos Gerais

A raiz, ou pasta principal, do template possui os seguintes arquivos `.tex`:

* abstract.tex
* agradecimentos.tex
* anexo.tex
* apendice.tex
* base.tex
* epigrafe.tex
* resumo.tex
* siglas.tex

A pasta `capitulos` possui os seguintes arquivos `.tex`: 
* capitulo01.tex
* capitulo02.tex
* capitulo03.tex

A raiz do template possui ainda os seguintes arquivos `.sty`: 

* dados_trabalho.sty
* info_code.sty
* utf_macros.sty
* variaveis.sty

E o arquivo `referencias.bib`

### Descrição Geral dos Arquivos

**Arquivos .tex**

Com exceção do arquivo `base.tex`, todos os outros aquivos `.tex` incluem informações específicas da pesquisa e do trabalho de cada pessoa. Os arquivos `.tex` são aqueles que armazenam o texto ou o conteúdo da pesquisa. Desse modo, o arquivo `resumo.tex` contém o conteúdo do resumo da pesquisa da pessoa, o arquivo `capitulo01.tex` o conteúdo do Capítulo 1, e assim por diante.

O arquivo `base.tex` é aquele que centraliza todas as informações sobre a pesquisa e realiza a chamada dos outros arquivos do projeto. Devido a sua importância, suas particularidades serão descritas em detalhes. Ver [Configuração do Arquivo base.tex](https://github.com/pslz/ABNTexUTFPR/wiki/Configura%C3%A7%C3%A3o-do-Arquivo-Base.tex)

**Arquivos .sty**

Arquivos `.sty` geralmente são arquivos de estilo, como é o caso do arquivo `utf_macros.sty` que indica as alterações no estilo do template original, para atender requisitos da UTFPR.

Os arquivos `info_code.sty` e `variaveis.sty`, são utilizados nesse template para auxiliar a manipulação de variáveis com dados sobre o projeto.

O arquivo `dados_trabalho.sty` foi criado, especificamente para esse template, para auxiliar a pessoa que utilizar esses arquivos, a informar dados básicos sobre o projeto, como autoria, título, universidade, entre outros. Dos arquivos `.sty`, esse é o único que precisa ser alterado pela pessoa que utilizar o template. Os demais são utilizados para funcionamento interno do template. Ver [Funções do Arquivo de Configuração](https://github.com/pslz/ABNTexUTFPR/wiki/Fun%C3%A7%C3%B5es-do-Arquivo-de-Configura%C3%A7%C3%A3o)

**Arquivo referencias.bib**

Esse é o arquivo que armazena todas as referências que podem ser utilizadas pela pesquisa. Suas informações são preenchidas de acordo com o que foi descrito na página [Referências](https://github.com/pslz/ABNTexUTFPR/wiki/Refer%C3%AAncias).

**É importante ressaltar que essa estrutura não é rigorosa nem definitiva, mas sim uma sugestão de estrutura de arquivos e pastas para um projeto de TCC, Dissertação ou Tese. A pessoa que for utilizar o template, pode realizar alterações da maneira que desejar.**


## Partes do Projeto Geradas Automaticamente

É possível perceber que na lista de arquivos do template não existem arquivos para **Lista de Figuras** e **Lista de Tabelas**. Isso ocorre pois essas listas são geradas automaticamente pelo template original. De modo que apenas a existência desses elementos e a indicação disso no **arquivo de configuração (`dados_trabalho.sty`)**, já possibilita que tais listas sejam geradas.
