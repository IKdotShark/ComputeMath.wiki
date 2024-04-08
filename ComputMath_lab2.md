# RU description
## Используемые библиотеки
* numpy - для создания массива значений параметра t с помощью функции `np.linspace`, а также для вычисления значений x и y для данного параметра t в функции `parametric_function`.
* matplotlib.pyplot - для построения графика, используя функцию `plt.plot(x, y)` в функции `graph`, а также для добавления заголовка, меток осей и сетки на графике.
## Описание переменных
* `x` - значения x в промежутке t 
* `y` - значения y в промежутке t
* `t` - промежуток (параметр)
## Разбор функции `paramtric_function`
Функция используется для нахождения параметрических значений `x` и `y`.  На вход подается `t` значений которые меняются в нашем случае

$$0 \leq t \leq 2 \pi$$

и возвращает значения (точки) для x и y для постройки графика.
## Разбор функции `graph`
Функция используется для построения графика.
* `plt.plot(x, y)`: Эта строка используется для построения графика параметрической функции. Она принимает два аргумента: `x` и `y`, которые представляют собой массивы значений координат x и y. Функция `plot()` строит линию, соединяющую точки с координатами (`x[i]`, `y[i]`) для каждого значения i в массивах `x` и `y`.
* `plt.title('Параметрический график функции')`: Заголовок графика.
* `plt.xlabel()`: Подписи осей y на графике.
* `plt.grid(True)`: Эта строка используется для включения сетки на графике. 
* `plt.show()`: Эта строка используется для отображения построенного графика. 
## Тело программы
Значения диапазона параметра t.
`t = np.linspace(0, 2 * np.pi, 100)`
Присваивание параметрических значений функций x и y с помощью ранее описанной функции `parametric_function`.
`x, y = parametric_function(t)`
Построение графика.
`graph(x,y)`

### Используемые функции
1. func(t):
> Описание: Это основная функция, для которой требуется вычислить производные.

> Вход: t - параметр функции.

> Выход: Значение функции в заданной точке t.

2. Right_derivative(t, h):
> Описание: Функция для вычисления правой производной.

> Вход: t - точка, в которой требуется вычислить производную, h - шаг для приближенного вычисления производной.

> Выход: Приближенное значение правой производной в точке t.

3. Left_derivative(t, h):
> Описание: Функция для вычисления левой производной.

> Вход: t - точка, в которой требуется вычислить производную, h - шаг для приближенного вычисления производной.

> Выход: Приближенное значение левой производной в точке t.

4. Total_derivative(t, h):
> Описание: Функция для вычисления средней (центральной) производной.

> Вход: t - точка, в которой требуется вычислить производную, h - шаг для приближенного вычисления производной.

> Выход: Приближенное значение средней производной в точке t.

5. Sec_Order_derivative(t, h):
> Описание: Функция для вычисления второй производной (численно).

> Вход: t - точка, в которой требуется вычислить производную, h - шаг для приближенного вычисления производной.

> Выход: Приближенное значение второй производной в точке t.

6. Accurate_Total_derivative(t) и Accurate_Sec_Order_derivative(t):
> Описание: Функции для вычисления точных значений средней и второй производной соответственно.

> Вход: t - точка, в которой требуется вычислить производную.

> Выход: Точное значение средней или второй производной в точке t.

7. graph(x, y):
> Описание: Функция для построения графика функции.

> Вход: x - массив значений по оси X, y - массив значений по оси Y.

> Действие: Строит график функции в заданных точках.

> Вывод: Отображает график функции с заданными названием, подписями осей и сеткой.

# Eng description
## Libraries used
* numpy - to create an array of t parameter values using the `np.linspace` function, and to calculate the x and y values for a given t parameter in the `parametric_function` function.
* matplotlib.pyplot - for plotting a graph using the `plt.plot(x, y)` function in the `graph` function, and for adding a title, axis labels and grid to the graph.
## Description of variables
* `x` - values of x in the interval t
* `y` - y values in the interval t
* `t` - span (parameter)
## Parsing the `paramtric_function` function
The function is used to find the parametric values `x` and `y`. The input is `t` values that change in our case

$$ 0 \leq t \leq 2 \pi$$

and returns the values (points) for x and y to plot.
## Parsing the `graph` function
The function is used to plot a graph.
* `plt.plot(x, y)`: This line is used to plot a parametric function. It takes two arguments: `x` and `y`, which are arrays of x and y coordinate values. The `plot()` function plots a line connecting the points with coordinates (`x[i]`, `y[i]`) for each i value in the `x` and `y` arrays.
* `plt.title('Parametric plot of a function')`: Title of the plot.
* `plt.xlabel()`: Labels for the y axes on the plot.
* `plt.grid(True)`: This line is used to enable the grid in the graph.
* `plt.show()`: This line is used to display the plotted plot.
## Program body
t parameter range values.
`t = np.linspace(0, 2 * np.pi, 100)`
Assigning parametric values to functions x and y using the previously described `parametric_function` function.
`x, y = parametric_function(t)`
Building a graph.
`graph(x,y)`

### Using functions
1.func(t):
> Description: This is a basic function that requires derivatives to be calculated.

> Input: t - function parameter.

> Output: Value of the function at a given point t.

2. Right_derivative(t, h):
> Description: Function for calculating the right derivative.

> Input: t - the point at which the derivative needs to be calculated, h - the step for approximate calculation of the derivative.

> Output: Approximate value of the right derivative at point t.

3. Left_derivative(t, h):
> Description: Function for calculating the left derivative.

> Input: t - the point at which the derivative needs to be calculated, h - the step for approximate calculation of the derivative.

> Output: Approximate value of the left derivative at point t.

4. Total_derivative(t, h):
> Description: Function for calculating the average (central) derivative.

> Input: t - the point at which the derivative needs to be calculated, h - the step for approximate calculation of the derivative.

> Output: Approximate value of the average derivative at point t.

5. Sec_Order_derivative(t, h):
> Description: Function for calculating the second derivative (numerically).

> Input: t - the point at which the derivative needs to be calculated, h - the step for approximate calculation of the derivative.

> Output: Approximate value of the second derivative at point t.

6. Accurate_Total_derivative(t) and Accurate_Sec_Order_derivative(t):
> Description: Functions for calculating the exact values of the average and second derivative, respectively.

> Input: t - the point at which the derivative needs to be calculated.

> Output: The exact value of the average or second derivative at point t.

7. graph(x, y):
> Description: Function for plotting a function graph.

> Input: x - array of values along the X axis, y - array of values along the Y axis.

> Action: Builds a graph of the function at given points.

> Output: Displays a graph of a function with the specified title, axis labels, and grid.
