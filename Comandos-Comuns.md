A seguir alguns exemplos de comandos recorrentes em projetos LaTeX.

_Os comandos apresentados nessa página também estão presentes no template como exemplo de sua utilização em um projeto LaTeX._

## Marcadores de Capítulo e Seções

### Capítulo
`\chapter{Título do Capítulo}` - Para indicar um capítulo.

Com este marcador, é gerado um texto com a seguinte estrutura: **1 Título do Capítulo**, **2 Desenvolvimento** ou **4 Resultados**.

### Seções
Considerando que o marcador de capítulo é sempre o primeiro indicador (Seção Primária), as seções indicam separadores dentro de um capítulo, que podem então ter diversos níveis.

* `\section{Título da Seção Secundária}` - Para indicar uma seção secundária ou de segundo nível.

Esse marcador gera, por exemplo, seções com a seguinte estrutura: **1.1 Título da Seção**, **1.3 Objetivos** e **2.1 Características da Pesquisa**.

* `\subsection{Título da Seção Terciária}` - Para seções terciárias ou de terceiro nível.

Que gera, por exemplo, seções: **1.3.1 Objetivo Geral**, **2.2.1 O que é tecnologia** e **4.3.1 Características dos Entrevistados**.

* `\subsubsection{Título da Seção Quaternária}` - Para seções quaternárias ou de quarto nível.

Este marcador gera, por exemplo, seções: **1.3.2.1 Objetivo para a Comunidade** e **2.2.1.2 Como a tecnologia é percebida**.

***

## Listas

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

### Lista Numerada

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

### Lista de Tópicos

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

### Lista em ordem alfabética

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

### Mais exemplos
Mais exemplos de listas podem ser encontradas nas páginas a seguir:

* [Listas - Sharelatex](https://pt.sharelatex.com/learn/Lists)

* [Itens - Wikiboooks](https://pt.wikibooks.org/wiki/Latex/Itens)

