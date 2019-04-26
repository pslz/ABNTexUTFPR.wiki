## Estrutura básica de uma figura

```
\begin{figure}[Características, normalmente de Posicionamento]
	\centering
	\caption{Texto de Título ou Legenda}
	\centering
	\includegraphics[Características, normalmente de Tamanho]{Nome do arquivo da imagem}
	\fonte{Referência da Fonte ou Autoria da Imagem}
	\label{Texto para Referenciar a Imagem no Corpo do Texto}
\end{figure}
```

**Descrição detalhada dos comandos:**

*  `\begin{figure}[Características, normalmente de Posicionamento]` - As características de posicionamento , estão relacionadas à posição da imagem em relação ao texto ou da página. No exemplo a seguir é utilizado o marcador `H`, que indica que a imagem será posicionada exatamente naquele lugar do texto, independente se há posição melhor. Há ainda propriedades que posicionam a imagem o mais próximo possível do texto, na borda inferior, no topo, entre outras. 

*  `\caption{Texto de Título ou Legenda}` - O Texto de Título, no template ABNTexUTFPR, é localizado na parte superior da imagem, precedido do termo **Figura** mais o número da ordem sequencial de imagens presentes no texto, por exemplo, **Figura 1 - Sorvete**.

* `\includegraphics[Características, normalmente de Tamanho]{Nome do arquivo da imagem}` - As características do comando `\includegraphics` normalmente são utilizadas para indicar o tamanho da imagem no texto. No exemplo a seguir, a imagem ocupa 70% da largura da página, por meio do comando `[width=0.7\textwidth]`. 
O nome do arquivo da imagem indica o nome do arquivo na pasta original. No exemplo a seguir, esse nome é `sorvete.jpg`.

* `\fonte{Referência da Fonte ou Autoria da Imagem}` - O comando `\fonte{ }` é utilizado nesse template para indicar a origem da imagem. O resultado é o texto **Fonte - Referência indicada**. Este comando aceita indicações de referências com os comandos de citação, como por exemplo, `\citeonline{Referencia}` (utilizado no exemplo a seguir) ou pode ser indicado "Autoria Própria".

* `\label{Texto para Referenciar a Imagem no Corpo do Texto}` - O comando `label{ }` é utilizado para que a figura possa ser referenciada em outras partes do texto, como por exemplo na frase `De acordo com a figura \ref{texto do label}...`, que resulta em "De acordo com a figura 1" (sendo 1 o número sequencial da figura referenciada).

* `\centering` - O comando `\centering` é utilizado para manter texto e imagens centralizados na página.

## Exemplo - Figura Única
```
\begin{figure}[H]
	\centering
	\caption{Sorvete}
	\centering
	\includegraphics[width=0.7\textwidth]{sorvete.jpg}
	\fonte{\citeonline{Sorvete2017}}
	\label{fig:sorvete}
\end{figure}
```

O código acima resulta na seguinte representação no PDF:

![Utilização do comando Figure do LaTeX, com uma única imagem](https://i.imgur.com/rIuLf1j.png)


## Exemplo - Figuras Lado a Lado
```
\begin{figure}[H]
	\centering
	\begin{minipage}[t]{0.45\linewidth}
		\centering
		\caption{Video Game}
		\includegraphics[width=\linewidth]{videoGame.jpg}
		\label{fig:videogame}
		\fonte{\citeonline{VideoGame2017}}
	\end{minipage}
	\hspace{0.2cm}
	\begin{minipage}[t]{0.45\linewidth}
		\centering
		\caption{Coxinha}
		\includegraphics[width=0.8\linewidth]{coxinha.jpg}
		\label{fig:coxinha}
		\fonte{\citeonline{Coxinha2017}}
	\end{minipage}
\end{figure}
```

Dois novos elementos aparecem nesse exemplo, `minipage` e `hspace`.

* `\begin{minipage}[t]{0.45\linewidth}` e `\end{minipage}` - O comando `minipage` é utilizado para indicar um bloco que pode conter diversos elementos e ser posicionado livremente no documento. 

* `\hspace{0.2cm}` - O comando `hspace{ }` é utilizado para criar um espaçamento horizontal entre elementos. No código acima, é criado um espaço de 0.2cm entre as duas imagens.

O código acima resulta na seguinte representação no PDF:

![Utilização do comando Figure do LaTeX, com imagens lado a lado](https://i.imgur.com/9kekkjD.png)

## Mais exemplos e informações

* [LatexBr](http://latexbr.blogspot.com.br/2011/07/inserindo-figuras-no-latex.html)

* [Wikibooks](https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions)

* [Sharelatex](https://pt.sharelatex.com/learn/Inserting_Images)

* [Sobre Minipage 1](http://www.alessandroduarte.com.br/?page_id=602)

* [Sobre Minipage 2](https://aprendolatex.wordpress.com/category/minipage/)

* [Sobre margens](https://en.wikibooks.org/wiki/LaTeX/Page_Layout)

* [Sobre tamanhos](https://en.wikibooks.org/wiki/LaTeX/Lengths)

