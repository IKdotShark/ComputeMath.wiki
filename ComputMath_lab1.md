# Ru description
## Описание переменных
* `A` - Матрица коэффициентов СЛАУ
* `B `- Свободные элементы СЛАУ
* `solution` - список неизвестных
* `i`,` j` - счетчики перемещений по спискам и массивам
* `X` - список искомых неизвестных
* `factor` -коэффициент, который используется для приведения матрицы к треугольному виду путем вычитания соответствующей доли главной строки из других строк.
* `n` -размерность системы (кол-во уравнений)
## Разбор функции `gause_method`
Цикл прямой ход метода Гаусса, итерация по строкам матрицы коэффициентов. Создание верхне-треугольной матрицы (выбор главного элемента и приведение матрицы к треугольному виду путем вычитания главной строки из других строк):
```
for i in range(n):  
    # Поиск максимального элемента в столбце для выбора главного элемента  
    max_index = i  
    for j in range(i+1, n):  
        if abs(A[j][i]) > abs(A[max_index][i]):  
            max_index = j  
    # Перестановка строк для выбора главного элемента  
    A[i], A[max_index] = A[max_index], A[i]  
    B[i], B[max_index] = B[max_index], B[i]  
    # Приведение матрицы к треугольному виду  
    for j in range(i+1, n):  
        factor = A[j][i] / A[i][i]  
        for k in range(i, n):  
            A[j][k] -= factor * A[i][k]  
        B[j] -= factor * B[i]
```
Выбор главного элемента путем поиска строки с наибольшим по модулю элементом в текущем столбце:
```
max_index = i for j in range(i+1, n): 
	if abs(A[j][i]) > abs(A[max_index][i]): 
		max_index = j
```
Если главный элемент находится не в `i`-ой строке, то строки матрицы `A` и элементы вектора `B` переставляются, чтобы главный элемент оказался на диагонали.
```
A[i], A[max_index] = A[max_index], A[i] 
B[i], B[max_index] = B[max_index], B[i]
```
В этом блоке кода выполняется приведение матрицы к треугольному виду. Вычитается `i`-ая строка, умноженная на коэффициент, из всех строк ниже `i`-ой.
```
for j in range(i+1, n): 
	factor = A[j][i] / A[i][i] 
	for k in range(i, n): 
		A[j][k] -= factor * A[i][k] 
	B[j] -= factor * B[i]
```
Обратный ход (итерация по строкам в обратном порядке, начиная с последней строки). Решается система уравнений методом обратного хода. Переменная `X[i]` вычисляется как результат деления свободного члена на соответствующий элемент на диагонали. Затем этот результат вычитается из оставшихся уравнений для нахождения остальных переменных.
```
X = [0] * n  
for i in range(n - 1, -1, -1):  
    X[i] = B[i] / A[i][i]  
    for j in range(i - 1, -1, -1):  
        B[j] -= A[j][i] * X[i]
```
После функция возвращает список `X` - значений переменных СЛАУ

## Тело программы
Объявление СЛАУ
```
A = [[1, 1, 1],  
     [1, -1, 2],  
     [2, -1, -1]]  
B = [6, 5, -3]
```
Решение СЛАУ методом Гаусса и вывод полученных значений
```
solution = gause_method(A, B)  
print("Решение системы уравнений:")  
for i in range(len(solution)):  
    print(f"X{i+1} = {round(solution[i])}")
```
---
# Eng description
## Description of variables
* `A` - SLAE coefficient matrix
* `B ` - Free elements of SLAE
* `solution` - list of unknowns
* `i`, `j` - counters for moving through lists and arrays
* `X` - list of unknown unknowns
* `factor` - coefficient that is used to reduce the matrix to triangular form by subtracting the corresponding proportion of the main row from other rows.
* `n` - dimension of the system (number of equations)
## Parsing the `gause_method` function
Direct cycle of the Gaussian method, iteration along the rows of the coefficient matrix. Creating an upper triangular matrix (selecting the main element and reducing the matrix to triangular form by subtracting the main row from the other rows):
```
for i in range(n):
     # Find the maximum element in a column to select the main element
     max_index = i
     for j in range(i+1, n):
         if abs(A[j][i]) > abs(A[max_index][i]):
             max_index = j
     # Rearrange lines to select the main element
     A[i], A[max_index] = A[max_index], A[i]
     B[i], B[max_index] = B[max_index], B[i]
     # Reducing the matrix to triangular form
     for j in range(i+1, n):
         factor = A[j][i] / A[i][i]
         for k in range(i, n):
             A[j][k] -= factor * A[i][k]
         B[j] -= factor * B[i]
```
Selecting the main element by searching for the row with the largest modulo element in the current column:
```
max_index = i for j in range(i+1, n):
if abs(A[j][i]) > abs(A[max_index][i]):
max_index = j
```
If the main element is not in the `i`-th row, then the rows of the matrix `A` and the elements of the vector `B` are rearranged so that the main element is on the diagonal.
```
A[i], A[max_index] = A[max_index], A[i]
B[i], B[max_index] = B[max_index], B[i]
```
This block of code converts the matrix to triangular form. The `i`-th line, multiplied by the coefficient, is subtracted from all lines below the `i`-th.
```
for j in range(i+1, n):
factor = A[j][i] / A[i][i]
for k in range(i, n):
A[j][k] -= factor * A[i][k]
B[j] -= factor * B[i]
```
Reverse (iterate through rows in reverse order, starting from the last row). The system of equations is solved using the inverse method. The variable `X[i]` is calculated as the result of dividing the intercept by the corresponding element on the diagonal. This result is then subtracted from the remaining equations to find the remaining variables.
```
X = [0] * n
for i in range(n - 1, -1, -1):
     X[i] = B[i] / A[i][i]
     for j in range(i - 1, -1, -1):
         B[j] -= A[j][i] * X[i]
```
Afterwards the function returns a list of `X` - values of the SLAE variables

## Program body
SLAU announcement
```
A = [[1, 1, 1],
      [1, -1, 2],
      [2, -1, -1]]
B = [6, 5, -3]
```
Solving SLAEs using the Gaussian method and outputting the obtained values
```
solution = gause_method(A, B)
print("Solving a system of equations:")
for i in range(len(solution)):
     print(f"X{i+1} = {round(solution[i])}")
```