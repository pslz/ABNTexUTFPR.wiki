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

    * l 	- Coluna Justificada à Esquerda
    * c 	- Coluna Centralizada
    * r 	- Coluna Justificada à Direita
    * | 	- Inclusão de Linha Vertical
    * || 	- Inclusão de Linha Vertical Dupla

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