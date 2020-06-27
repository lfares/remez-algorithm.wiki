# Explicação da teoria por trás do Algoritmo de Remez
## Primeiro passo 
* **Definição da função, intervalo e polinômio de interpolação**

Para fins de teste, foi utilizada a função f(x) = cos(x) no intervalo de [0, 2pi]. Para o grau do polinômio de interpolação foram testados três valores: 3, 5 e 7, para avaliar os diferentes resultados. Pelo gráfico foi possível perceber que quanto maior o grau do polinômio, melhor é a aproximação.

Estas definições foram feitas manualmente no código run.py .

* **Cálculo dos nós de Chebyshev**

O cálculo dos nós foi feito utilizando a seguinte equação, onde n é o grau do polinômio de interpolação: 

![equation](http://www.sciweavers.org/tex2img.php?eq=%20x_{i}%20%3D%20%20\frac{1}{2}(a%2Bb)%20%2B%20\frac{1}{2}(b-a)cos(%20\frac{2i-1}{2n}%20%20\pi%20),%20%20%20i%20%3D%201,2,%20...,%20n%2B1&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

E ele pode ser encontrado no código Remez.ṕy na função "find_chebyshev_nodes(self)", onde é definido o intervalo para o loop de 0 a n+1 e para cada valor é calculado o respecito nó Chebyshev.

* **Encontrar os coeficientes do polinômio e o erro da função**

Tendo os nós Chebyshev, falta encontrar os coeficientes do polinômio e o valor do erro E. Para isso, utilizamos o seguinte sistema:

![equation](http://www.sciweavers.org/tex2img.php?eq=b_{0}%20%2B%20b_{1}%20x^{1}_{i}%20%2B%20...%20%2B%20b_{n}%20x^{n}_{i}%20%2B%20(-1)^{i}%20E%20%3D%20f(x_{i}),%20%20%20i%20%3D%200,%201,%20...%20,%20n%2B1&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

No código, isto é feito pela função "enforce_oscillation_criteria(self, chebyshev_nodes, E)" do arquivo Remez.py. A computação do resultado do sistema é feita através da conversão da equação para um sistema de matriz, onde "matrix_a" é formada pelo lado esquerdo da equação (sem os coeficientes b) e "matrix_b" é formada pelo cálculo de f(x) para cada um dos nós Chebyshev. Depois de montadas as duas matrizes, é encontrado a matriz resultado (coeficientes b + erro E) através da função "linalg.solve()".

* **Encontrar o polinômio resultante**

Com os coeficientes b, basta organizar o polinômio no código. Primeiro, é preciso inverter a ordem dos coeficientes encontrados na função anterior para que a função "numpy.poly1d()" ajuste o polinômio do grau maior para o menor.

* **Testar atravéś de um gráfico comparativo**

Encontrando o polinômio, falta testar se a aproximação está correta com a função f(x). Para isso, foi utilizado a biblioteca "matplotlib.pyplot" para plotar o gráfico das duas funções, checando assim a eficácia do algoritmo de Remez.

## Segundo Passo

O segundo passo, segundo este [site](https://valelab4.ucsf.edu/svn/3rdpartypublic/boost/libs/math/doc/sf_and_dist/html/math_toolkit/backgrounders/remez.html), seria encontrar novos pontos de controle (já que os encontrados no primeiro passo supostamente não estão localizados nos pontos extremos da função de erro). Em seguida, os passos 1 e 2 se repetem até que seja satisfita a condição para a aproximação.

Este segundo passo e o loop não estão implementados porque não conseguimos entender como é feito o cálculo destes novos pontos e qual é a condição de parada do loop entre os passos 1 e 2.
