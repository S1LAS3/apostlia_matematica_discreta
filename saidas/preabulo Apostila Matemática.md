% preambulo:
% ============================================================
% Apostila: Matemática Discreta — Capítulo 1: Noções de Lógica
% Gerado a partir dos slides Beamer da aula (skill: criador-apostila-matematica-discreta)
% Compilação: pdflatex arquivo.tex (rodar duas vezes por causa de sumário/rodapé)
% Requer: texlive-lang-portuguese (para \usepackage[brazil]{babel})
%         tcolorbox com opção [most] (para as caixas pedagógicas)
% ATUALIZAÇÃO: todo código Python e toda saída de terminal agora vão
%              sempre dentro de \begin{lstlisting}[language=Python] ou
%              \begin{lstlisting}[style=terminaloutput], nunca como texto corrido.
% ============================================================
\documentclass[a4paper, 11pt]{book}

% --- Codificação e Língua -----------------------------------
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[brazil]{babel}

% --- Margens ---------------------------------------------
\usepackage[a4paper, margin=2.5cm]{geometry}

% --- Matemática ---------------------------------------------
\usepackage{amsmath, amssymb, amsthm, mathtools}

% --- Gráficos e Diagramas -----------------------------------
\usepackage{tikz}
\usetikzlibrary{calc, positioning, arrows.meta, shapes.geometric, backgrounds}

% --- Tabelas ------------------------------------------------
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{array}

% --- Código-fonte ---------------------------------------------
\usepackage{listings}
\usepackage{xcolor}

\definecolor{codegreen}{RGB}{40,160,40}
\definecolor{codegray}{RGB}{128,128,128}
\definecolor{codepurple}{RGB}{140,0,210}
\definecolor{codeblue}{RGB}{0,80,200}
\definecolor{codeorange}{RGB}{200,100,0}
\definecolor{backcolour}{RGB}{248,248,250}

\lstdefinestyle{mystyle}{
  language=Python,
  backgroundcolor=\color{backcolour},
  commentstyle=\color{codegreen}\itshape,
  keywordstyle=\color{codeblue}\bfseries,
  stringstyle=\color{codepurple},
  numberstyle=\tiny\color{codegray},
  basicstyle=\ttfamily\footnotesize,
  breakatwhitespace=false,
  breaklines=true,
  captionpos=b,
  keepspaces=true,
  numbers=left,
  numbersep=5pt,
  showspaces=false,
  showstringspaces=false,
  showtabs=false,
  tabsize=4,
  frame=single,
  framerule=0.4pt,
  rulecolor=\color{codegray!50},
  xleftmargin=12pt,
  framexleftmargin=12pt,
}
\lstset{style=mystyle}

% Estilo específico para saída de terminal (sem syntax highlighting)
\lstdefinestyle{terminaloutput}{
  backgroundcolor=\color{black!5},
  basicstyle=\ttfamily\footnotesize,
  breaklines=true,
  breakatwhitespace=false,
  frame=single,
  framerule=0.4pt,
  rulecolor=\color{codegray!50},
  numbers=none,
  xleftmargin=12pt,
  framexleftmargin=12pt,
}

% --- Caixas Pedagógicas (identidade visual da apostila) -------
\usepackage[most]{tcolorbox}

\newtcolorbox{objectivesbox}[1][Objetivos de Aprendizagem]{
  colback=blue!5!white, colframe=blue!55!black,
  fonttitle=\bfseries, title=#1, breakable
}
\newtcolorbox{definitionbox}[1][Definição]{
  colback=blue!8!white, colframe=blue!35!black,
  fonttitle=\bfseries, title=#1, breakable
}
\newtcolorbox{examplebox}[1][Exemplo]{
  colback=cyan!5!white, colframe=cyan!60!black,
  fonttitle=\bfseries, title=#1, breakable
}
\newtcolorbox{computationalbox}[1][Experimento Computacional]{
  colback=violet!5!white, colframe=violet!55!black,
  fonttitle=\bfseries, title=#1, breakable
}
\newtcolorbox{warningbox}[1][Atenção]{
  colback=red!4!white, colframe=red!45!black,
  fonttitle=\bfseries, title=#1, breakable
}
\newtcolorbox{challengebox}[1][Desafio]{
  colback=orange!5!white, colframe=orange!65!black,
  fonttitle=\bfseries, title=#1, breakable
}

% --- Utilidades -------------------------------------------
\usepackage{hyperref}

\title{Matemática Discreta para Ciência da Computação}
\author{Efraim Matos}
\date{}

\begin{document}
% documento vai aqui
\end{document}
