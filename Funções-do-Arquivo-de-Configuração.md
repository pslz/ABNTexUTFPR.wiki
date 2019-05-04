A seguir serão apresentados os elementos e variáveis que precisam ser alterados pelas pessoas que utilizarem esse template.

Essas alterações são todas realizadas no arquivo `dados_trabalho.sty`.

### Título

* `\def\TituloCorpo{Titulo do Trabalho}` - Essa variável armazena o título do projeto em português. Esse título é aquele que aparece na página de resumo.

* `\def\TituloCapa{Titulo da Capa}` - Essa variável armazena o título das capas. É necessário preenchê-la apenas se esse título precisar de alguma formatação ou indentação específica. Caso contrário, basta preencher a variável `\def\TituloCorpo{Titulo do Trabalho}`.

### Universidade, Programa, Autoria, Local, Orientação, Co-orientação e Tipo de Trabalho

* `\def\Universidade{Universidade Tecnol\'ogica Federal do Paran\'a}` - Aqui é armazenado o nome da universidade da pessoa que escreve o projeto. Nesse exemplo está sendo utilizado o nome da Universidade Tecnológica Federal do Paraná com as devidas marcações de caracteres especiais do LaTeX.

* `\def\Programa{Programa de P\'os-Graduação em Tecnologia e Sociedade}` - Informação do programa, dentro da universidade, ao qual a pessoa está associada. No exemplo é utilizado o Programa de Pós-Graduação em Tecnologia e Sociedade, também com as marcações de caracteres especiais do LaTeX.
	
* `\autor{Maria Jos\'e da Silva}` - Nome por extenso da pessoa autora do projeto. Nesse exemplo é utilizado o nome fictício "Maria José da Silva".

* `\def\NomeCitacao{SILVA, Maria J.}` - Nome em formato para citação da pessoa autora do projeto. Essa informação será utilizada nas páginas de resumo.

* `\def\Local{Curitiba}` - Nome da cidade em que está a universidade que receberá o projeto.

* `\def\RotuloOrientacao{Orientador:}` - Rótulo da pessoa que orienta o projeto. No exemplo é utilizado o termo "Orientador:", mas também pode receber valores como "Orientadora:".

* `\def\Orientacao{Prof. Jos\'e}` - Nome completo da pessoa que orienta. A inclusão de títulos como "Prof. Dr." ou "Profa. Dra." deve ser verificada com a pessoa que orienta.

* `\temCoorientacao{N}` - Indicação se seu trabalho possui co-orientação. 'S' para sim e 'N' para não.

* `\def\RotuloCoorientacao{Co-orientadora:}` - Rótulo da pessoa que co-orienta o projeto, caso você tenha. No exemplo é utilizado o termo "Co-orientadora:", mas também pode receber valores como "Co-orientador:".

* `\def\Coorientacao{Profa. Maria}` - Nome completo da pessoa que co-orienta o trabalho. A inclusão de títulos como "Prof. Dr." ou "Profa. Dra." deve ser verificada com a pessoa que co-orienta.

* `\def\TipoTrabalho{Dissertação}` - Tipo de trabalho gerado. TCC, Dissertação, Tese ou outro especificado.


### Preâmbulo

```
\preambulo{
Dissertação apresentada ao Programa de Pós-Graduação em Tecnologia e Sociedade da Universidade Tecnológica Federal do Paraná como requisito parcial para obtenção do grau de Mestre em Tecnologia e Sociedade.
\newline
Área de concentração: Mediações e Cultura.
}
```

No preâmbulo deve ser informado o texto do tipo de trabalho apresentado; para qual programa; de qual universidade; e como requisito de quê.

Após o comando `\newline` deve ser informada a área de concentração do projeto, caso exista.


### Palavras-chave
	
* `\def\PalavrasChave{Palavras. Separadas. Por. Ponto.}` - Inclusão das palavras-chave do projeto, separadas por ponto ( . ). Essa informação será utilizada na página de resumo em português e nas propriedades do documento.


### Dados do Projeto em Inglês

Conforme no exemplo, esse template foi criado para ter como resumo de língua estrangeira, o resumo e demais dados na língua inglesa. Mas a pessoa que utilizar o template, pode utilizar outro idioma no resumo e fazer as devidas correções no projeto.

* `\def\TituloEN{My dissertation title}` - Título na língua inglesa.

* `\def\TipoTrabalhoEN{Dissertation (Master's Degree in Technology and Society)}` - Informações sobre o tipo de trabalho

* `\def\UniversidadeEN{Federal University of Technology - Paraná}` - Nome da universidade

* `\def\ProgramaEN{Graduate Program in Technology and Society}` - Nome do programa

* `\def\PalavrasChaveEN{Keywords.Separated.With.Dot}` - Palavras-chave em inglês


### Cor dos links do PDF

* `\def\LinkAzul{S}` - Essa variável requer valores `S` para SIM ou `N` para NÃO. Ela especifica se a cor dos links será azul ou não.

### Presença de seções ou partes no projeto

As variáveis a seguir requerem valores `S` para SIM ou `N` para NÃO. 

* `\def\ExisteFichaCatalografica{N}` - Indica se existe o arquivo `ficha_catalografica.pdf` na pasta `imagens`

* `\def\ExisteFolhaAprovacao{N}` - Indica se existe o arquivo `folha_aprovacao.pdf` na pasta `imagens`

* `\def\ExisteFigura{S}` - Indica se existem figuras no projeto. Essa variável precisa do valor `S` para que a lista de figuras seja gerada

* `\def\ExisteTabela{S}` - Indica se existem tabelas no projeto. Essa variável precisa do valor `S` para que a lista de tabelas seja gerada

* `\def\ExisteSigla{S}` - Indica se existem siglas no projeto. Ao utilizar o valor `S` nessa variável, serão utilizadas as siglas cadastradas no arquivo `siglas.tex`

* `\def\ExisteEpigrafe{S}` - Indica se existe epígrafe no projeto. Ao utilizar o valor `S` nessa variável, será exibida o texto inserido no arquivo `epigrafe.tex`

* `\def\ExisteAgradecimentos{S}` - Indica se existe agradecimentos no projeto. Ao utilizar o valor `S` nessa variável, será exibida o texto inserido no arquivo `agradecimentos.tex`

\def\ExisteApendice{S} - Indica se existe apêndices no projeto. Ao utilizar o valor `S` nessa variável, será exibida o texto inserido no arquivo `apendice.tex`

\def\ExisteAnexo{S} - Indica se existe anexos no projeto. Ao utilizar o valor `S` nessa variável, será exibida o texto inserido no arquivo `anexo.tex`

