# Ru description
Эта программа выполняет интерполяцию Лагранжа для функции ∣x∣ на заданном промежутке [−2,2] с использованием двух типов узлов интерполяции: равномерной сетки и сетки Чебышева. Далее она строит графики исходной функции и интерполянтов. Давайте разберем код подробнее.

## Импортируемые библиотеки
* `import numpy as np`
* `import matplotlib.pyplot as plt`

`numpy` (сокращенно np) - библиотека для работы с массивами и выполнения численных операций.
`matplotlib.pyplot` (сокращенно plt) - библиотека для построения графиков.

## Функция `lagrange_interpolation`
```py
def lagrange_interpolation(x, y, x_eval):
    n = len(x)
    m = len(x_eval)
    interpolated_values = np.zeros(m)

    for i in range(m):
        sum = 0
        for j in range(n):
            term = y[j]
            for k in range(n):
                if k != j:
                    term *= (x_eval[i] - x[k]) / (x[j] - x[k])
            sum += term
        interpolated_values[i] = sum
    return interpolated_values
```
Эта функция выполняет интерполяцию Лагранжа для заданных узлов интерполяции x и значений функции y. На вход она принимает: x - массив значений x, в которых известны значения функции (узлы интерполяции). y - массив значений функции y в узлах интерполяции. `x_eval` - массив значений x, в которых нужно вычислить интерполяцию.

## Функция для построения графика
```py
def graph():
    plt.figure(figsize=(10, 5))
    plt.plot(x_eval, np.abs(x_eval), label='Исходная функция $|x|$')
    plt.plot(x_eval, y_interp_uniform, label='Интерполяция Лагранжа (равномерная сетка)')
    plt.plot(x_eval, y_interp_chebyshev, label='Интерполяция Лагранжа (Чебышевская сетка)')
    plt.xlabel('x')
    plt.ylabel('y')
    plt.title('Интерполяция Лагранжа функции $|x|$ на промежутке [-2, 2]')
    plt.legend()
    plt.grid(True)
    plt.show()
```
Эта функция строит график исходной функции ∣x∣ и интерполяционных полиномов Лагранжа, полученных с использованием равномерной и Чебышевской сеток.

## Основная часть кода
```py
a, b = -2, 2
n = 10  # Узлов интерполяции
x_uniform = np.linspace(a, b, n)
y_uniform = np.abs(x_uniform)
x_chebyshev = (a + b) / 2 + (b - a) / 2 * np.cos((2 * np.arange(1, n + 1) - 1) / (2 * n) * np.pi)
y_chebyshev = np.abs(x_chebyshev)
x_eval = np.linspace(a, b, 1000)
y_interp_uniform = lagrange_interpolation(x_uniform, y_uniform, x_eval)
y_interp_chebyshev = lagrange_interpolation(x_chebyshev, y_chebyshev, x_eval)
graph()
```

## Задается промежуток 
* [−2,2] и количество узлов интерполяции n = 10.
* Создаются узлы интерполяции и вычисляются значения функции ∣x∣ в этих узлах для равномерной сетки (x_uniform, y_uniform).
* Создаются узлы интерполяции и вычисляются значения функции ∣x∣ в этих узлах для Чебышевской сетки (x_chebyshev, y_chebyshev).
* Определяются точки, в которых нужно вычислить интерполяционные полиномы (x_eval).
* Выполняется интерполяция Лагранжа для равномерной сетки (y_interp_uniform).
* Выполняется интерполяция Лагранжа для Чебышевской сетки (y_interp_chebyshev).
* Строится график исходной функции и интерполяционных полиномов.