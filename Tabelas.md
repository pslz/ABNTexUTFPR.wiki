## Tabela Curta

### Estrutura Básica de uma Tabela
```
\begin{table}[Características de Posicionamento da Tabela]
	\centering
	\caption{Título da Tabela}
	\label{Identificador para Referência Posterior}
	\begin{tabular}{Identificadores do Tipo de Coluna e a Quantidade de Colunas}
		% Daqui pra baixo, vem o conteúdo da coluna de acordo com a quantidade de colunas
		\hline     
		\textbf{Título Coluna 1}  & \textbf{Título Coluna 2}   & \textbf{Título Coluna 3} \\
		\hline
		Coluna 1 - Linha 2  & Coluna 2 - Linha 2   & Coluna 3 - Linha 2 \\
		Coluna 1 - Linha 3  & Coluna 2 - Linha 3   & Coluna 3 - Linha 3
	\end{tabular}
\end{table}
\fonte{Indicação da Fonte}
```

**Descrição Detalhada dos Comandos**

* `\begin{table}[H]` e `\end{table}` - Os comandos `begin{table}` e `\end{table}` indicam os limites do conteúdo da tabela. Já as Características de Posicionamento, referem-se ao tipo de posicionamento da tabela na página. 

* `\centering` - O comando `\centering` é responsável por centralizar a tabela na página.

* `\caption{Título da Tabela}` - O comando `\caption{ }` armazena o título da tabela, que no caso desse template, será exibido na parte superior da tabela.

* `\label{Identificador para Referência Posterior}` - O comando `\label{ }` é utilizado para criar um identificador de referência interna da tabela. Desse modo, é possível indicar a tabela no corpo do texto, por meio desse identificador.

* `\begin{tabular}{Identificadores do Tipo de Coluna e a Quantidade de Colunas}` - O comando `\begin{tabular}{ }` é utilizado para indicar a quantidade e as características de linhas e colunas da tabela. Por padrão o LaTeX determina a largura das colunas automaticamente. A especificação dessa propriedade se dá por marcadores

    * l 	      - Coluna Justificada à Esquerda
    * c 	      - Coluna Centralizada
    * r 	      - Coluna Justificada à Direita
    * | 	      - Inclusão de Linha Vertical
    * || 	      - Inclusão de Linha Vertical Dupla
    * p{'width'}      - Coluna de parágrafo com texto alinhado verticalmente no topo
    * m{'width'}      - Coluna de parágrafo com texto alinhado verticalmente no meio
    * b{'width'}      - Coluna de parágrafo com texto alinhado verticalmente na parte inferior

* `\hline` - A norma indica que o cabeçalho da tabela precisa ser separada por linhas horizontais. Desse modo, o comando `\hline` é utilizado antes e depois da linha que indica o cabeçalho.

* `\textbf{Título Coluna 1}` - Segundo a norma, o texto do cabeçalho precisa estar destacado em negrito. Desse modo, é utilizado o comando `\textbf{ }`. 

* `&` - O marcador `&` indica início de uma nova coluna na linha em que aparece.

* `\\` - O elemento `\\` indica o final da linha. Desse modo, o que se escreve após esse elemento, será exibido em uma nova linha da tabela. Observa-se que não é necessário indicar o fim ( `\\` ) da última linha da tabela.

* `\fonte{Indicação da Fonte}` - O comando `\fonte{ }` é utilizado para indicar a autoria da tabela.

### Exemplo - Tabela Simples

```
\begin{table}[H]
	\centering
	\caption{Tabelinha}
	\label{tabela:tabelinha}
	\begin{tabular}{lll}
		% Daqui pra baixo, vem o conteúdo da coluna de acordo com a quantidade de colunas
		\hline     
		\textbf{Título Coluna 1}  & \textbf{Título Coluna 2}   & \textbf{Título Coluna 3} \\
		\hline
		Coluna 1 - Linha 2  & Coluna 2 - Linha 2   & Coluna 3 - Linha 2 \\
		Coluna 1 - Linha 3  & Coluna 2 - Linha 3   & Coluna 3 - Linha 3
	\end{tabular}
\end{table}
\fonte{Autoria própria}
```

O código acima tem o seguinte resultado:

![Tabela Simples](https://i.imgur.com/NBlufLL.png)

### Exemplo - Tabela com Cabeçalho Mesclado

```
\begin{table}[H]
	\centering
	\caption{Tabela Com Cabeçalho Mesclado}
	\label{tabela:tabelinha2}
		\begin{tabular}{lllllll}
			& \multicolumn{3}{l}{\textbf{Situação}} \\
			\hline
			\textbf{Atividades}   & 1            & 2            & 3  \\
			\hline
			Ler                   & \checkmark   & \checkmark   & \checkmark  \\
			Revisar               &              & \checkmark   & \checkmark  \\
			Ajustar               & \checkmark   & \checkmark   & \checkmark  
	\end{tabular}
\end{table}
\fonte{Autoria própria}
```
O código acima tem o seguinte resultado:

![Tabela com Cabeçalho Mesclado](https://i.imgur.com/88HUAXd.png)


## Tabela Longa
```
\renewcommand*{\arraystretch}{1.5}
{\footnotesize
	\centering
	\begin{longtable}{ M{.10\textwidth}  M{.15\textwidth}  M{.16\textwidth}  M{.15\textwidth}  M{.16\textwidth}  M{.12\textwidth} }
		
		\caption{Título da Tabela Longa} 
		\label{tabela:longa}\\
		\toprule
		
		\textbf{Coluna 1} & \textbf{Coluna 2} & \textbf{Coluna 3} & \textbf{Coluna 4} & \textbf{Coluna 5} & \textbf{Coluna 6} \\ 
		
		\hline 
		
		\endfirsthead
		& 	&	&	& 	&	\null \hfill(continuação)\\ 
		
		\toprule
		
		\textbf{Coluna 1} & \textbf{Coluna 2} & \textbf{Coluna 3} & \textbf{Coluna 4} & \textbf{Coluna 5} & \textbf{Coluna 6} \\
		
		\hline
		
		\endhead
		
		Linha 01 & Lorem ipsum dolor sit amet, consectetur adipiscing elit. & Nulla neque enim, convallis et rutrum id, euismod at purus. &  Quisque finibus placerat sapien ut volutpat.  & Mauris vitae velit a lacus blandit suscipit in at magna. Nulla vel faucibus turpis. Donec in justo condimentum, viverra nibh sed, maximus quam. & Nulla facilisi. \\
		
		Linha 02 & Suspendisse massa nisi, sollicitudin eu bibendum at, ultrices ut ante. & Praesent lobortis dolor at ipsum ultrices porta &  Porchetta & Aenean nec congue metus & Vivamus vitae interdum arcu \\
		
		% Incluir quantas linhas forem necessárias

		Linha 10 & Interdum et malesuada fames ac ante ipsum primis in faucibus & Aliquam pharetra, tortor in semper porta &  Sed porttitor neque non lacus laoreet iaculis. & Pellentesque accumsan vulputate pharetra & Aliquam et velit dui \\ \toprule
		
		% não é preciso quebrar a última linha
	\end{longtable}
	\fonte{Autoria própria}
}
```

**Descrição Detalhada dos Comandos**

Diferentemente da tabela simples, a tabela longa não possui os comandos `\begin{tabular}` e `\end{tabular}`. Outra diferença, implementada para atender às normas, é o código do cabeçalho que deve ser repetido nas páginas em que o conteúdo da tabela for exibido.

* `\renewcommand*{\arraystretch}{1.5}` - Esse comando foi incluído para que existisse um espaço de 1.5 entre as linhas da tabela, propiciando melhor leitura do seu conteúdo.

* `{\footnotesize}` - Esse bloco foi utilizado para atender à norma de que o tamanho da fonte do texto da tabela deve ser menor do que o conteúdo do corpo do texto.

* `\begin{longtable}{ M{.10\textwidth}  M{.15\textwidth}  M{.16\textwidth}  M{.15\textwidth}  M{.16\textwidth}  M{.12\textwidth} }` - Outra diferença em relação à tabela simples, é que nesse exemplo foi utilizada uma marcação específica para a largura das colunas. Isso foi realizado pois nessa tabela em específico, o texto do conteúdo da tabela possui várias linhas, e caso fosse utilizado um marcador sem especificação de largura, o conteúdo da tabela extrapolaria a largura da página.

* `\endfirsthead` - O comando `\endfirsthead` indica o final do cabeçalho da tabela na primeira página em que ela é exibida.

* `\endhead` - Entre o comando `\endfirsthead` e `\endhead` foi contruido o cabeçalho que será exibido nas páginas seguintes à primeira, nas quais a tabela continua exibindo seu conteúdo. Esse código foi criado pois a norma diz que o cabeçalho da tabela deve ser exibido em todas as páginas em que seu conteúdo é exibido e a partir da segunda página é necessário indicar que aquela página é continuação da tabela. Essa observação da norma é atendida pelo código `& 	&	&	& 	&	\null \hfill(continuação)\\ `.


### Exemplo de resultado de tabela longa
![Exemplo de Tabela Longa](https://i.imgur.com/BKbXIYn.png)

## Gerador de Tabelas

O site Tables Generator pode ser utilizado para auxiliar a criação de tabelas, uma vez que possui um ambiente que demonstra a tabela em sua versão final, não somente o código do LaTeX. Entretanto, esse site não propicia algumas especificações exigidas pela norma, como as linhas no cabeçalho e não gera um código específico para tabelas longas. Mas pode ser utilizado para gerar o corpo da tabela.

[TablesGenerator](https://www.tablesgenerator.com/)

## Mais informações

Para mais exemplos e informações sobre tabelas, acesse os links a seguir:

[Sharelatex](https://pt.sharelatex.com/learn/Tables)

[Wikibooks](https://en.wikibooks.org/wiki/LaTeX/Tables)

[LaTeX-Tutorial](https://www.latex-tutorial.com/tutorials/tables/)

[Norma do IBGE](https://ww2.ibge.gov.br/confest_e_confege/normas.htm)