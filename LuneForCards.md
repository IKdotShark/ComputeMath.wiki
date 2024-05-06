# Ru description
## Теоретическая справка
Алгоритм Луна, также известный как алгоритм Луна-Карда, используется для проверки правильности номеров кредитных, дебетовых карт. Этот алгоритм позволяет определить, является ли заданный номер карты допустимым перед его обработкой.

Вот как работает алгоритм Луна:
1. **Шаг 1: Удвоение четных цифр.**
    - Начиная с последней цифры номера карты и двигаясь к первой, удвойте значение каждой четной цифры. Если результат удвоения больше 9, вычтите из него 9.
2. **Шаг 2: Суммирование всех цифр.**
    - Сложите все цифры номера карты, включая удвоенные цифры из предыдущего шага.
3. **Шаг 3: Проверка на кратность 10.**
    - Если общая сумма цифр номера карты кратна 10 (то есть делится на 10 без остатка), то номер карты действителен с точки зрения алгоритма Луна. В противном случае номер карты считается недействительным.

Например, рассмотрим номер карты: 4242 4242 4242 4242.
1. Удвоение четных цифр (начиная справа):
    - 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4
    - Результат: 8, 4, 4, 8, 4, 4, 8, 4, 4, 8, 4, 4, 8, 4, 4, 8
2. Суммирование всех цифр:
    - 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 = 70
3. Проверка на кратность 10:
    - 70 делится на 10 без остатка, поэтому этот номер карты проходит проверку алгоритма Луна.

Этот алгоритм позволяет быстро определить ошибки в номере карты до его отправки на обработку, что уменьшает вероятность возникновения ошибок при транзакциях.

## Различия алгоритма Луна для карт и хеш-функций и схожих функций
Хотя алгоритм Луна используется для проверки правильности номеров кредитных карт, и хеш-функции также могут применяться в контексте обработки платежей и безопасности данных, это два разных вида методов, предназначенных для разных целей:
1. **Алгоритм Луна для карт:**
    - **Цель**: Проверка правильности номеров кредитных, дебетовых и других пластиковых карт перед их обработкой.
    - **Применение**: Алгоритм Луна применяется для определения, является ли заданный номер карты допустимым с точки зрения его структуры и контрольной суммы. Это позволяет исключить опечатки и другие ошибки при вводе номера карты.
    - **Процесс**: Удваиваются четные цифры номера карты, вычисляется сумма всех цифр и затем проверяется, делится ли эта сумма на 10 без остатка.
2. **Хеш-функции:**
    - **Цель**: Преобразование произвольных данных в уникальную строку фиксированной длины.
    - **Применение**: Хеш-функции используются в криптографии, базах данных, цифровой подписи, блокчейне и многих других областях. Они помогают обеспечить целостность данных, защиту от подделок и обеспечивают эффективный доступ к данным.
    - **Процесс**: Хеш-функция получает на вход данные произвольной длины и генерирует строку фиксированной длины (хеш-код). Хорошая хеш-функция обеспечивает уникальность хеш-кода для каждого набора входных данных и минимизирует вероятность коллизий (когда разным входным данным соответствует один и тот же хеш-код).
3. **Контрольные суммы:**
    - **Цель:** Проверка целостности данных и обнаружение ошибок передачи данных.
    - **Применение:** Контрольные суммы применяются не только в картах, но и в других контекстах, таких как сетевые протоколы (например, TCP/IP), шифрование данных и даже цифровые подписи.
    - **Процесс:** Контрольная сумма генерируется на основе данных (например, с использованием алгоритмов CRC или Adler-32), и эта сумма добавляется к данным. При приеме данных контрольная сумма рассчитывается снова, и результат сравнивается с пришедшей контрольной суммой.

Таким образом, основное различие между алгоритмом Луна для карт и хеш-функциями заключается в их целях и способе применения. Алгоритм Луна используется для проверки правильности номеров карт, тогда как хеш-функции обеспечивают уникальные хеш-коды для данных, не обязательно связанных с картами.

# Eng description
## Theoretical information
The Luna algorithm, also known as the Luna-Card algorithm, is used to verify the correctness of credit, debit card numbers. This algorithm allows you to determine whether a given card number is valid before processing it.

Here's how Luhn's algorithm works:
1. **Step 1: Doubling even digits.**
     - Starting with the last digit of the card number and moving towards the first, double the value of each even digit. If the result of doubling is greater than 9, subtract 9 from it.
2. **Step 2: Sum all the numbers.**
     - Add up all the digits of the card number, including the doubled digits from the previous step.
3. **Step 3: Check for multiple of 10.**
     - If the total sum of the digits of the card number is a multiple of 10 (that is, divisible by 10 without a remainder), then the card number is valid from the point of view of the Luhn algorithm. Otherwise, the card number is considered invalid.

For example, consider the card number: 4242 4242 4242 4242.
1. Doubling even digits (starting from the right):
     - 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4, 2, 4
     - Result: 8, 4, 4, 8, 4, 4, 8, 4, 4, 8, 4, 4, 8, 4, 4, 8
2. Summation of all numbers:
     - 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 + 4 + 4 + 8 = 70
3. Check for multiples of 10:
     - 70 is divisible by 10 without a remainder, so this card number passes the test of the Luhn algorithm.

This algorithm allows you to quickly identify errors in the card number before it is sent for processing, which reduces the likelihood of errors during transactions.

## Differences between the Luhn algorithm for maps and hash functions and similar functions
Although the Luhn algorithm is used to verify the validity of credit card numbers, and hash functions can also be used in the context of payment processing and data security, these are two different kinds of methods intended for different purposes:
1. **Luna algorithm for maps:**
     - **Purpose**: Checking the correctness of credit, debit and other plastic card numbers before processing them.
     - **Application**: The Luhn algorithm is used to determine whether a given card number is valid in terms of its structure and checksum. This allows you to eliminate typos and other errors when entering your card number.
     - **Process**: The even digits of the card number are doubled, the sum of all digits is calculated and then it is checked whether this sum is divisible by 10 without a remainder.
2. **Hash functions:**
     - **Purpose**: Convert arbitrary data into a unique fixed-length string.
     - **Application**: Hash functions are used in cryptography, databases, digital signatures, blockchain and many other areas. They help ensure data integrity, protect against tampering, and provide efficient access to data.
     - **Process**: The hash function takes data of arbitrary length as input and generates a fixed-length string (hash code). A good hash function ensures that the hash code is unique for each set of inputs and minimizes the chance of collisions (where different inputs have the same hash code).
3. **Checksums:**
     - **Purpose:** Checking data integrity and detecting data transmission errors.
     - **Application:** Checksums are used not only in cards, but also in other contexts such as network protocols (eg TCP/IP), data encryption and even digital signatures.
     - **Process:** A checksum is generated from the data (e.g. using CRC or Adler-32 algorithms) and this sum is added to the data. When data is received, the checksum is calculated again and the result is compared with the received checksum.

Thus, the main difference between the Luhn map algorithm and hash functions is their purpose and application. The Luhn algorithm is used to verify the correctness of card numbers, while hash functions provide unique hash codes for data not necessarily associated with cards.