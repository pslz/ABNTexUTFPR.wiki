A seguir serão apresentados os elementos e variáveis que precisam ser alterados pelas pessoas que utilizarem esse template.

Essas alterações são todas realizadas no arquivo `dados_trabalho.sty`.

### Título

* `\def\TituloCorpo{Titulo do Trabalho}` - Essa variável armazena o título do projeto em português. Esse título é aquele que aparece na página de resumo.

* `\def\TituloCapa{Titulo da Capa}` - Essa variável armazena o título das capas. É necessário preenchê-la apenas se esse título precisar de alguma formatação ou indentação específica. Caso contrário, basta preencher a variável `\def\TituloCorpo{Titulo do Trabalho}`.

### Universidade, Programa, Autoria, Local, Orientação e Tipo de Trabalho

* `\def\Universidade{Universidade Tecnol\'ogica Federal do Paran\'a}` - Aqui é armazenado o nome da universidade da pessoa que escreve o projeto. Nesse exemplo está sendo utilizado o nome da Universidade Tecnológica Federal do Paraná com as devidas marcações de caracteres especiais do LaTeX.

* `\def\Programa{Programa de P\'os-Graduação em Tecnologia e Sociedade}` - Informação do programa, dentro da universidade, ao qual a pessoa está associada. No exemplo é utilizado o Programa de Pós-Graduação em Tecnologia e Sociedade, também com as marcações de caracteres especiais do LaTeX.
	
* `\autor{Maria Jos\'e da Silva}` - Nome por extenso da pessoa autora do projeto. Nesse exemplo é utilizado o nome fictício "Maria José da Silva".

* `\def\NomeCitacao{SILVA, Maria J.}` - Nome em formato para citação da pessoa autora do projeto. Essa informação será utilizada nas páginas de resumo.

* `\def\Local{Curitiba}` - Nome da cidade em que está a universidade que receberá o projeto.

* `\def\RotuloOrientacao{Orientador:}` - Rótulo da pessoa que orienta o projeto. No exemplo é utilizado o termo "Orientador:", mas também pode receber valores como "Orientadora:".

* `\def\Orientacao{Prof. Jos\'e}` - Nome completo da pessoa que orienta. A inclusão de títulos como "Prof Dr." ou "Profa Dra." deve ser verificada com a pessoa que orienta.

* `\def\TipoTrabalho{Dissertação}` - Tipo de trabalho gerado. TCC, Dissertação, Tese ou outro especificado.