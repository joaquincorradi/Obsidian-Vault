1. El límite de la suma $\sum_{i=1}^n f(x_{i}^\ast) \cdot \Delta x$ para $f$ definida en $[a,b]$ se llama una <u>integral definida</u> y se simboliza por medio de $\int_a^b f(x)\,dx$.
2. Si $f$ es continua y $f(x)\geqslant 0$ para toda $x\in [a,b]$, entonces $\int_{a}^b f(x)\,dx$ <u>representa el área comprendida entre la gráfica de</u> $f$, <u>el eje</u> $x$ <u>y las rectas</u> $x=a$, $x=b$.
3.  Una integral indefinida representa una <u>familia</u> de <u>primitivas</u> y su resultado incluye siempre una <u>constante</u> de integración.

---

1. $\int [f(x)\cdot g'(x)+g(x)\cdot f'(x)]\,dx=f(x)\cdot g(x)+C$: ==🟢VERDADERO==. Por la regla de derivación del producto:
	$$
(f(x)g(x))'=f'(x)g(x)+f(x)g'(x)
$$
	Por lo tanto, al integrar ambos miembros, obtenemos:
	$$
\boxed{\int [f(x)\cdot g'(x)+g(x)\cdot f'(x)]\,dx=f(x)\cdot g(x)+C}
$$
2. La integración de funciones racionales por el método de fracciones parciales (caso 1) requiere que el denominador se pueda descomponer en un producto de factores lineales y cuadráticos irreductibles: ==🔴FALSO==. En el caso 1, el denominador debe poder descomponerse en un producto de **factores lineales distintos**, es decir, factores de primer grado sin repetir.
3. La longitud de arco de una curva $y=f(x)$ con $f$ continua y derivable $[a,b]$, se puede calcular de la siguiente manera $S=\int_{a}^b \sqrt{ f'(x) }\,dx$: ==🔴FALSO==. La fórmula de longitud de arco es:
	$$
\boxed{S=\int_a^b\sqrt{1+[f'(x)]^2}\,dx}
$$