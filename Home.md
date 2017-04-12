Bem vindo a wiki do Projeto CrowdAnalysis!

CrowdAnalysis é um software desenvolvido em Java 7 que busca atender as especificações do [Trabalho I de Computação Gráfica I @ PUCRS](http://www.inf.pucrs.br/~smusse/CG/Projs/T1-2017-1.htm).

No momento funcionalidades disponíveis são:

* Visualização do arquivo de entrada em OpenGL

Feito com a utilização da biblioteca [JOGL](https://jogamp.org/jogl/www/). Desenha os elementos da `matriz[pessoa][frame]` usando-se de `GL_POINTS`, que desenha um ponto a cada vértice.

* Detecção de grupos

Após feito o parsing dos dados, esses são organizados em uma matriz de distância com valores normalizados entre 0 e 1. O que é feito extraindo-se os valores de maior `x` e `y`, e menor `x` e `y`. Após teste em múltiplos vídeos, a constante `groupRange` foi estimada e tal valor é utilizado para o algoritmo de detecção de grupos.

* Detecção de parada

Compara-se a distância da pessoa `p1` na frame `f1` e pessoa `p1` na frame `f1+10`. Se não ocorre movimento é registrado uma parada.

***
O programa foi testado nos seguintes [datasets](https://drive.google.com/drive/folders/0BwtI7QtKyhnCNEtNZnN3TDdJWGc) com seus respectivos outputs disponíveis em `\examples`