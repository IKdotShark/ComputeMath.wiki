# Ru description
## Используемые библиотеки
* `sympy` - для символьных вычислений
* `numpy` - для работы с массивами и математическими функциями
* `math` - для математических операций
* `matplotlib.pyplot` - для построения графиков.

## Переменные
* `t` - массив 100 точек, равномерно распределенными от 0 до 2π
* `x` - символьная переменная 'x'
* `h_val`, `h1_val`, `h2_val` - Для каждой точки val из массива t вычисляются значения погрешностей интегрирования для каждого метода.

## Функции
* `f(x)` - возвращает значение функции.
* `rectangle_method(left,right,n,func)` - метод прямоугольников.
* `trapezoid_method(left,right,n,func)` - метод трапеций.
* `simpson_method(left, right, n, func)` - метод Симпсона.
* `h(y)` - использует метод Симпсона для вычисления интеграла от 0 до y с 100 интервалами разбиения.
* `h1(y)` - использует метод прямоугольников для вычисления интеграла от 0 до y с 100 интервалами разбиения.
* `h2(y)` - использует метод трапеций для вычисления интеграла от 0 до y с 100 интервалами разбиения.
* `graph()` - строит график


# Eng description
## Libraries used
* `sympy` - for symbolic calculations
* `numpy` - for working with arrays and mathematical functions
* `math` - for mathematical operations
* `matplotlib.pyplot` - for plotting graphs.

## Variables
* `t` - an array of 100 points, uniformly distributed from 0 to 2π
* `x` - character variable 'x'
* `h_val`, `h1_val`, `h2_val` - For each point val from the array t, the values of integration errors are calculated for each method.

## Functions
* `f(x)` - returns the value of the function.
* `rectangle_method(left,right,n,func)` - rectangle method.
* `trapezoid_method(left,right,n,func)` - trapezoid method.
* `simpson_method(left, right, n, func)` - Simpson method.
* `h(y)` - uses Simpson's method to calculate the integral from 0 to y with 100 partition intervals.
* `h1(y)` - uses the rectangle method to calculate the integral from 0 to y with 100 partition intervals.
* `h2(y)` - uses the trapezoidal method to calculate the integral from 0 to y with 100 partition intervals.
* `graph()` - builds a graph