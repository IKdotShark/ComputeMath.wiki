# ComputeMath
Labs for Computational Mathematics
# Ru description
## [Лабораторная работа №1](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab1)
Решение систем алгебраических уравнений (СЛАУ). Реализовать решение матрицы методом Гаусса.
### СЛАУ
$$
\begin{cases}
x + y + z = 6\\
x - y + 2z = 5\\
2x - y - z = -3
\end{cases}
$$
### Расширенная матрица
$$
\left(
\begin{matrix}
1 & 1  & 1\\
1 & -1 & 2\\
2 & -1 & -1
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
5 \\
-3
\end{matrix}
\right )
$$
### Приведение к треугольному виду
Треугольный вид матрицы - это форма, в которой все элементы под или над главной диагональю равны нулю. В верхнем треугольнике все элементы ниже главной диагонали равны нулю, а в нижнем - все элементы выше главной диагонали равны нулю. В контексте метода Гаусса, приведение матрицы к верхнему треугольному виду упрощает решение системы линейных уравнений.

$$
\begin{matrix}
-1 * ( 1 & 1 & 1 )
\end{matrix}
+
\begin{matrix}
(1 & -1 & 2)
\end{matrix} 
$$
$$
\left(
\begin{matrix}
1 & 1  & 1\\
0 & -2 & 1\\
2 & -1 & -1
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
-1 \\
-3
\end{matrix}
\right )
$$
$$
\begin{matrix}
-2 * (1 & 1 & 1) + (2 & -1 & -1)
\end{matrix}
$$
$$
\left(
\begin{matrix}
1 & 1  & 1\\
0 & -2 & 1\\
0 & -3 & -3
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
-1 \\
-15
\end{matrix}
\right )
$$

Сокращаем 3 строку, одинаковые коэф.

$$
\left(
\begin{matrix}
1 & 1  & 1\\
0 & -2 & 1\\
0 & 1 & 1
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
-1 \\
5
\end{matrix}
\right )
$$
Меняем 2 и 3 строку
$$
\left(
\begin{matrix}
1 & 1  & 1\\
0 & 1 & 1\\
0 & -2 & 1
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
5 \\
-1
\end{matrix}
\right )
$$
2 -ую строку домножаем на 2 и прибавляем к 3-ей
$$
\left(
\begin{matrix}
1 & 1  & 1\\
0 & 1 & 1\\
0 & 0 & 3
\end{matrix}
\right|
\left .
\begin{matrix}
6 \\
5 \\
9
\end{matrix}
\right )
$$

### Нахождение неизвестных
$$
\begin{cases}
x + y + z = 6\\
y + z = 5\\
3z = 9
\end{cases}
$$
$$
z = 3
$$
$$
y + z = 5 \implies y + 3 = 5 \implies y = 2
$$
$$
x + y + z = 6 \implies x + 2 + 3 = 6 \implies x = 1
$$

### Итог
$$x = 1, y = 2, z =3$$

---

# Eng description
## [Lab #1](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab1)
Solving systems of algebraic equations (SLAEs). Implement the matrix solution using the Gaussian method.
Solving systems of algebraic equations (SLAEs). Implement the matrix solution using the Gaussian method.
### SLAU
$$
\begin{cases}
x + y + z = 6\\
x - y + 2z = 5\\
2x - y - z = -3
\end{cases}
$$
### Extended matrix
$$
\left(
\begin{matrix}
1 & 1 & 1\\
1 & -1 & 2\\
2 & -1 & -1
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
5 \\
-3
\end{matrix}
\right )
$$
### Reducing to triangular form
A triangular form of a matrix is a form in which all elements below or above the main diagonal are zero. In the upper triangle, all elements below the main diagonal are zero, and in the lower triangle, all elements above the main diagonal are zero. In the context of the Gaussian method, reducing a matrix to upper triangular form simplifies the solution of a system of linear equations.

$$
\begin{matrix}
-1 * ( 1 & 1 & 1 )
\end{matrix}
+
\begin{matrix}
(1 & -1 & 2)
\end{matrix}
$$
$$
\left(
\begin{matrix}
1 & 1 & 1\\
0 & -2 & 1\\
2&-1&-1
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
-1 \\
-3
\end{matrix}
\right )
$$
$$
\begin{matrix}
-2 * (1 & 1 & 1) + (2 & -1 & -1)
\end{matrix}
$$
$$
\left(
\begin{matrix}
1 & 1 & 1\\
0 & -2 & 1\\
0 & -3 & -3
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
-1 \\
-15
\end{matrix}
\right )
$$

We shorten the 3rd line, the same coefficients.

$$
\left(
\begin{matrix}
1 & 1 & 1\\
0 & -2 & 1\\
0&1&1
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
-1 \\
5
\end{matrix}
\right )
$$
Change lines 2 and 3
$$
\left(
\begin{matrix}
1 & 1 & 1\\
0 & 1 & 1\\
0&-2&1
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
5 \\
-1
\end{matrix}
\right )
$$
We multiply the 2nd line by 2 and add it to the 3rd
$$
\left(
\begin{matrix}
1 & 1 & 1\\
0 & 1 & 1\\
0&0&3
\end{matrix}
\right|
\left .
\begin{matrix}
6\\
5 \\
9
\end{matrix}
\right )
$$

### Finding unknowns
$$
\begin{cases}
x + y + z = 6\\
y + z = 5\\
3z = 9
\end{cases}
$$
$$
z = 3
$$
$$
y + z = 5 \implies y + 3 = 5 \implies y = 2
$$
$$
$$
z = 3
$$
$$
y + z = 5 \implies y + 3 = 5 \implies y = 2
$$
$$
x + y + z = 6 \implies x + 2 + 3 = 6 \implies x = 1
$$

### Result
$$x = 1, y = 2, z =3$$