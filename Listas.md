Os comandos de lista têm a seguinte estrutura:

```
\begin{Tipo da Lista}[características da lista]
	
        \item Texto do primeiro item;
	
	\item Texto do segundo item;
	
	\item Texto do terceiro item;
	
	\item E assim por diante.

\end{Tipo da Lista}
```
Percebe-se, pelo exemplo anterior, que os elementos `\begin` e `\end` são essenciais para indicar o início e o fim de uma lista. Portanto é importante observar esses dois comandos no texto.

Os colchetes `[ ]`, indicam características específicas daquela lista. Nos exemplos a seguir será utilizada apenas as característica de margem e identificador, mas outras propriedades podem ser encontradas nesse link: <http://www.texnia.com/archive/enumitem.pdf>.

## Lista Numerada

Seguindo a estrutura geral, o tipo de listas numerada é `enumerate`, que deve ser indicado nas chaves dos comandos `begin` e `end`.

```
\begin{enumerate}[leftmargin=1.7cm]
	\item Sorvete;
	
	\item Coxinha;
	
	\item Pizza;
	
	\item Chocolate.
\end{enumerate}
```

O código acima gera a seguinte lista, com margem esquerda de 1.7 cm:

1. Sorvete;
2. Coxinha;
3. Pizza;
4. Chocolate.

## Lista de Tópicos

Diferente das listas numeradas, o tipo de listas de tópicos (ou bullets) é `itemize`, que deve ser indicado nas chaves dos comandos `\begin{ }` e `\end{ }`.

```
\begin{itemize}[leftmargin=1.7cm]
	\item Sorvete;
	
	\item Coxinha;
	
	\item Pizza;
	
	\item Chocolate.
\end{itemize}
```
O código acima gera a seguinte lista, também com margem esquerda de 1.7 cm:

* Sorvete;

* Coxinha;

* Pizza;

* Chocolate.

## Lista em ordem alfabética

Assim como a lista enumerada, a lista em ordem alfabética é uma lista do tipo `enumerate`. A diferença é que essa lista tem entre suas características a indicação do tipo de identificador, que neste caso é `label=\alph*`.

```
\begin{enumerate}[label=\alph*), leftmargin=1.7cm]
	
	\item Sorvete;
	
	\item Coxinha;
	
	\item Pizza;
	
	\item Chocolate.
	
\end{enumerate}
```

O código acima gera a lista:

a) Sorvete;

b) Coxinha;

c) Pizza;

d) Chocolate.

## Mais exemplos
Mais exemplos de listas podem ser encontradas nas páginas a seguir:

* [Listas - Sharelatex](https://pt.sharelatex.com/learn/Lists)

* [Itens - Wikiboooks](https://pt.wikibooks.org/wiki/Latex/Itens)

* [Tipos de Listas - Wikibooks](https://en.wikibooks.org/wiki/LaTeX/List_Structures)