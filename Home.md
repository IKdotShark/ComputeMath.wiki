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

## [Лабораторная работа №2](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab2)

### **Метод дихотомии** (бисекции):
- Это метод поиска корня, основанный на принципе деления отрезка пополам.
- Начальный отрезок должен быть выбран так, чтобы функция f(x) имела значения с разными знаками на его концах.
- Затем отрезок разделяется пополам, и выбирается половина сменой границ в зависимости от знаков функции.
- Процесс продолжается до тех пор, пока разница между границами отрезка не станет достаточно малой или функция не достигнет нуля.

### **Метод простых итераций**:

- Этот метод основан на поиске неподвижной точки функции g(x), выведенной из исходного уравнения f(x)=0.
- Выбирается начальное приближение x0​, и затем строится последовательность $$x_{n+1}=g(x_{n}) $$
- Процесс повторяется до тех пор, пока разница между последовательными приближениями не станет достаточно малой.

### **Метод Ньютона**:

- Этот метод использует локальное приближение функции к касательной в точке, близкой к корню.
- Начальное приближение x0​ выбирается произвольно.
- На каждой итерации вычисляется новое приближение по формуле $$x_{n+1}=x_{n}-\frac{f(x_{n})}{f'(x_{n})}$$
- Процесс повторяется до тех пор, пока разница между последовательными приближениями не станет достаточно малой.

Программа приводит примеры использования каждого метода для нахождения корня функции $$f(x) = x^2-2$$ заданной в функции `func(x)`. Каждый метод применяется к данной функции с начальным приближением 1.
 

## [Лабораторная работа №3](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab3)
Численное дифференцирование
Используются понятия правая и левая разностные производные, центральная разностная производная и вторая разностная производная.

>  **Правая разностная производная**: Приближенное значение производной функции в точке, основанное на разнице значений функции между этой точкой и соседней справа, деленной на шаг. 

$$ f'(x) \approx \frac{f(t+h)-f(t)}{h} $$

> **Левая разностная производная**: Приближенное значение производной функции в точке, основанное на разнице значений функции между этой точкой и соседней слева, деленной на шаг. 

$$f'(x) \approx \frac{f(t)-f(t-h)}{h}$$

> **Центральная разностная производная**: Приближенное значение производной функции в точке, основанное на разнице значений функции между соседними точками справа и слева от данной, деленной на двойной шаг.  

$$f'(x) \approx \frac{f(t+h)-f(t-h)}{2h}$$

> **Вторая разностная производная**: Приближенное значение второй производной функции в точке, основанное на разнице значений функции между соседними точками, деленной на квадрат шага.

$$ f''(x) \approx \frac{f(t+h)-2f(t)+f(t+h)}{h^2} $$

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

## [Lab 3](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab3)
Numerical differentiation
The concepts of right and left difference derivatives, central difference derivative and second difference derivative are used.

> **Right Difference Derivative**: An approximation of the derivative of a function at a point, based on the difference in the value of the function between that point and the one to the right, divided by the step.

$$ f'(x) \approx \frac{f(t+h)-f(t)}{h} $$

> **Left Difference Derivative**: An approximation of the derivative of a function at a point, based on the difference in the function values between that point and its left neighbor, divided by the step.

$$f'(x) \approx \frac{f(t)-f(t-h)}{h}$$

> **Central Difference Derivative**: An approximation of the derivative of a function at a point, based on the difference in function values between adjacent points to the right and left of the given point, divided by double the step.

$$f'(x) \approx \frac{f(t+h)-f(t-h)}{2h}$$

> **Second Difference Derivative**: An approximation of the second derivative of a function at a point, based on the difference in function values between adjacent points divided by the square of the step.

$$ f''(x) \approx \frac{f(t+h)-2f(t)+f(t+h)}{h^2} $$