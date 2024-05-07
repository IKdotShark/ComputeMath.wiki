# Ru description
## Описание переменных
1. Переменная `a`:
> Используется в методе дихотомии для определения начальной границы интервала, на котором будет производиться поиск корня.
2. Переменная `b`:
> Также используется в методе дихотомии для определения начальной границы интервала, на котором будет производиться поиск корня.
3. Переменная `tol`:
> Это предел точности или допустимая абсолютная ошибка. Используется в методах дихотомии, простых итераций и Ньютона для определения критерия остановки алгоритма, когда разница между двумя последовательными приближениями становится меньше этого значения.
4. Переменная `max_iter`:
> Это максимальное количество итераций, которое может выполнять каждый из методов. Если алгоритм не достигает заданной точности до выполнения максимального количества итераций, он завершается.
5. Переменная `c`:
> Используется в методе дихотомии для хранения середины текущего интервала. Это значение вычисляется как среднее арифметическое между границами текущего интервала.
6. Переменная `x`:
> В методе простых итераций и методе Ньютона она представляет собой текущее приближение корня. На каждой итерации значение x обновляется, пока не будет достигнута требуемая точность.
7. Переменная `x_new`:
> Используется для хранения нового приближенного значения корня в методах простых итераций и Ньютона. Она вычисляется на каждой итерации в соответствии с методом.

## Описание функций
1. `func(x)` - возвращает значение исходной функции
2. `g(x)` - возвращает значение функции `g` используется в методе простых итераций
3. `func_derivative(x)` - возвращает значение производной функции
4.  `dihotomic_method(a, b)` - метод дихотомии
5. `simple_iteration(x0)` - метод простых итераций
6. `newton_method(x0)` - метод Ньютона

# Eng description
## Description of variables
1. Variable `a`:
> Used in the dichotomy method to determine the initial boundary of the interval on which the root search will be performed.
2. Variable `b`:
> Also used in the dichotomy method to determine the initial boundary of the interval on which the root will be searched.
3. Variable `tol`:
> This is the limit of accuracy or acceptable absolute error. Used in the dichotomy, simple iteration and Newton methods to determine the criterion for stopping the algorithm when the difference between two successive approximations becomes less than this value.
4. Variable `max_iter`:
> This is the maximum number of iterations that each method can perform. If the algorithm does not reach the specified accuracy before completing the maximum number of iterations, it terminates.
5. Variable `c`:
> Used in the dichotomy method to store the midpoint of the current interval. This value is calculated as the arithmetic mean between the boundaries of the current interval.
6. Variable `x`:
> In the simple iteration method and Newton's method, it represents the current approximation of the root. At each iteration, the value of x is updated until the required accuracy is achieved.
7. Variable `x_new`:
> Used to store the new approximation of the root in the simple iteration and Newton methods. It is calculated at each iteration in accordance with the method.

## Description of functions
1. `func(x)` - returns the value of the original function
2. `g(x)` - returns the value of the function `g` used in the simple iteration method
3. `func_derivative(x)` - returns the value of the derivative function
4. `dihotomic_method(a, b)` - dichotomy method
5. `simple_iteration(x0)` - simple iteration method
6. `newton_method(x0)` - Newton's method
 