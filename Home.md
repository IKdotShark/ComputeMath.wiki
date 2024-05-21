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

## [Лабораторная работа №4](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab4)
Численное интегрирование
Интегралов функции `f(x)=sin(x)` на заданном интервале `[a,b]`:
## **Метод прямоугольников**:
* Для вычисления площади под кривой используется прямоугольник, чья высота равна значению функции в левом конце каждого интервала.
*  Общая площадь вычисляется путем суммирования площадей прямоугольников на всех интервалах.
**Левые прямоугольники**
$$I \approx \sum_{i=1}^{n}h\cdot f(x_{i-1})$$
**Средние прямоугольники**
 $$I \approx \sum_{i=1}^{n}f(x_{i-0.5})\cdot h$$
**Правые прямоугольники**
$$I \approx \sum_{i=1}^{n}h\cdot f(x_{i})$$
**Длина каждой части**
$$h = \frac{b-a}{n}$$
## **Метод трапеций**:
* Для вычисления площади под кривой используется трапеция, ограниченная функцией и отрезком по оси x.
* Общая площадь вычисляется путем суммирования площадей трапеций на всех интервалах.
$$I \approx \sum_{i=1}^{n} \frac{f(x_{i})+f(x_{i-1})}{2} \cdot h  $$
## **Метод Симпсона**:
* Для вычисления площади под кривой используется криволинейная трапеция, которая аппроксимирует кривую кусочно-квадратичной функцией.
* Общая площадь вычисляется путем суммирования площадей криволинейных трапеций на всех интервалах.
$$I \approx \frac{h}{3}(f(a)-f(b)+4\sum_{i=1}^{n}f(x_{2i-1})+2\sum_{i=1}^{n}f(x_{2i}))$$
,где
$$h = \frac{b-a}{2n}, x_{0}=a,x=x_{i-1}+h, i=1,2,3,4,5\dots 2n $$

Затем программа находит значения площадей, вычисленных каждым из методов, и сравнивает их с аналитическим решением для данной функции `f(x)=sin(x)`. Разница между численными значениями и аналитическим решением отображается на графике.

На выходе программа демонстрирует, насколько каждый из численных методов приближается к аналитическому решению интеграла функции `f(x)` на заданном интервале.

## [Лабораторная работа 7](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab7)
**Сортировка** — это процесс упорядочивания элементов в списке или массиве по определенному критерию (например, по возрастанию или убыванию). Рассмотрим три популярных алгоритма сортировки: сортировка пузырьком, сортировка слиянием и сортировка подсчетом.

### Сортировка пузырьком (Bubble Sort)
Сортировка пузырьком — один из самых простых алгоритмов сортировки, но не самый эффективный. Этот алгоритм работает следующим образом:

1. Проходим по массиву, сравнивая соседние элементы.
2. Если текущий элемент больше следующего, меняем их местами.
3. Повторяем этот процесс до тех пор, пока массив не будет отсортирован.
Основная идея заключается в том, что на каждой итерации "всплывает" наибольший элемент к концу массива, как пузырек в воде.

### Сортировка слиянием (Merge Sort)
Сортировка слиянием — более сложный, но значительно более эффективный алгоритм. Он относится к алгоритмам "разделяй и властвуй":

1. Разделяем массив на две половины.
2. Рекурсивно сортируем каждую половину.
3. Сливаем две отсортированные половины в один отсортированный массив.

### Сортировка подсчетом (Counting Sort)
Сортировка подсчетом используется для сортировки массивов, где элементы ограничены известным диапазоном целых чисел. Принцип работы:

1. Определяем диапазон значений в массиве.
2. Создаем вспомогательный массив (count array) для подсчета количества каждого элемента.
3. Используем этот вспомогательный массив для формирования отсортированного массива.

## [Лабораторная работа 8](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab8)
Давайте разберем программу по частям, чтобы понять, что она делает, и обсудим ключевые концепции, такие как математическое ожидание, дисперсия и создание дискретной случайной величины.

Генерация большого массива псевдослучайных чисел
Программа использует функцию random.seed(42) для установки начального состояния генератора случайных чисел, что позволяет сделать результаты воспроизводимыми. Затем она генерирует массив из одного миллиона псевдослучайных чисел с использованием функции random.random().

Поиск повторяющихся последовательностей
Программа ищет, сколько раз первая последовательность из пяти чисел повторяется в массиве. Это исследование псевдопериода — времени, через которое генератор случайных чисел начинает повторять последовательности. Для этого она сравнивает каждый подмассив длиной пять с первой последовательностью из пяти чисел и увеличивает счетчик при каждом совпадении.

Вычисление математического ожидания и дисперсии
Математическое ожидание — это среднее значение случайной величины. Для массива random_numbers оно вычисляется как среднее арифметическое всех его элементов с использованием np.mean(random_numbers).

Дисперсия — это мера разброса значений случайной величины относительно её среднего. Она вычисляется как среднее квадрата отклонений каждого значения от математического ожидания, используя np.var(random_numbers).

Создание дискретной случайной величины
Для задания дискретной случайной величины используются два массива: values и probabilities, которые задают возможные значения и их вероятности. В данном случае, значения равновероятны (по 20% для каждого).

Случайная величина генерируется с использованием функции np.random.choice(values, p=probabilities), которая выбирает одно из значений values с вероятностями probabilities.

Оценка вероятностей для каждого значения дискретной случайной величины
Программа генерирует выборку из 10,000 значений для оценки эмпирических вероятностей. Затем она считает, сколько раз каждое значение встречается, и делит это количество на общее число значений, чтобы получить вероятности.

1. **Математическое ожидание (среднее значение)**
    
    Математическое ожидание случайной величины X, обозначаемое как E[X] , является средним значением, которое принимает случайная величина при большом количестве испытаний. Для набора данных 1,2,…,x1​,x2​,…,xn​, математическое ожидание вычисляется как:
    $$
    E[X] = \frac{1}{n} \sum_{i}^{n}x_{i}
	$$
    
    В программе это реализовано с использованием функции `numpy.mean()`.
2. **Дисперсия**
    Дисперсия σ^2 измеряет разброс значений случайной величины относительно её математического ожидания. Для набора данных 1,2,…,x1​,x2​,…,xn​, дисперсия вычисляется как:
$$
\sigma^2 = \frac{1}{n} \sum_{i}^{n}(x_{i}-E[X])^2
$$
    В программе это реализовано с использованием функции `numpy.var()`.
3. **Создание дискретной случайной величины**
    Для создания дискретной случайной величины с заданными значениями и их вероятностями используется функция `numpy.random.choice()`. Если X принимает значения 1,2,…,x1​,x2​,…,xk​ с вероятностями 1,2,…,p1​,p2​,…,pk​, то:
$$
P(X = x_{i}) = p_{i}
$$
    для всех i=1,2,…,k.
4. **Эмпирическая оценка вероятностей**
    
    Эмпирическая вероятность для значения xi​ в выборке объема n вычисляется как отношение числа наблюдений значения xi​ к общему числу наблюдений:
    $$
    \tilde{p_i} = \frac{число наблюдений x_i}{n}
    $$    В программе это делается с помощью функций `numpy.unique()` и `numpy.bincount()`.

## [Лабораторная работа 9](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab9)
Будет полезно  [статья](https://habr.com/ru/articles/330644/) 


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

## [Lab #2](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab2)

### **Dichotomy method** (bisection):
- This is a root search method based on the principle of dividing a segment in half.
- The initial segment must be chosen so that the function f(x) has values with different signs at its ends.
- Then the segment is divided in half, and half is selected by changing the boundaries depending on the signs of the function.
- The process continues until the difference between the boundaries of the segment becomes sufficiently small or the function reaches zero.

### **Simple iteration method**:

- This method is based on finding a fixed point of the function g(x), derived from the original equation f(x)=0.
- The initial approximation x0​ is selected, and then the sequence $$x_{n+1}=g(x_{n}) $$ is constructed
- The process is repeated until the difference between successive approximations becomes sufficiently small.

### **Newton's method**:

- This method uses a local approximation of the function to the tangent at a point close to the root.
- The initial approximation x0​ is chosen arbitrarily.
- At each iteration, a new approximation is calculated using the formula $$x_{n+1}=x_{n}-\frac{f(x_{n})}{f'(x_{n})}$$
- The process is repeated until the difference between successive approximations becomes sufficiently small.

The program provides examples of using each method to find the root of the function $$f(x) = x^2-2$$ specified in the function `func(x)`. Each method is applied to a given function with an initial guess of 1.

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

## [Lab #4](https://github.com/IKdotShark/ComputeMath/wiki/ComputMath_lab4)
Numerical integration
Integrals of the function `f(x)=sin(x)` on a given interval `[a,b]`:
## **Rectangle method**:
* To calculate the area under a curve, use a rectangle whose height is equal to the value of the function at the left end of each interval.
* The total area is calculated by summing the areas of the rectangles at all intervals.
**Left rectangles**
$$I \approx \sum_{i=1}^{n}h\cdot f(x_{i-1})$$
**Medium rectangles**
  $$I \approx \sum_{i=1}^{n}f(x_{i-0.5})\cdot h$$
**Right rectangles**
$$I \approx \sum_{i=1}^{n}h\cdot f(x_{i})$$
**Length of each part**
$$h = \frac{b-a}{n}$$
## **Trapezoid method**:
* To calculate the area under a curve, a trapezoid bounded by a function and a segment along the x-axis is used.
* The total area is calculated by summing the areas of the trapezoids at all intervals.
$$I \approx \sum_{i=1}^{n} \frac{f(x_{i})+f(x_{i-1})}{2} \cdot h $$
## **Simpson method**:
* To calculate the area under a curve, a curved trapezoid is used, which approximates the curve with a piecewise quadratic function.
* The total area is calculated by summing the areas of curved trapezoids at all intervals.
$$I \approx \frac{h}{3}(f(a)-f(b)+4\sum_{i=1}^{n}f(x_{2i-1})+2\sum_{ i=1}^{n}f(x_{2i}))$$
,where 
$$h = \frac{b-a}{2n}, x_{0}=a,x=x_{i-1}+h, i=1,2,3,4,5\dots 2n$$

The program then finds the area values calculated by each method and compares them with the analytical solution for the given function `f(x)=sin(x)`. The difference between the numerical values and the analytical solution is displayed on the graph.

At the output, the program demonstrates how each of the numerical methods approaches the analytical solution of the integral of the function `f(x)` on a given interval.