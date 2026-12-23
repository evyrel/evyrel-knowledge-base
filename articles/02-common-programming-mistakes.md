
# распространённые ошибки программистов | common programming mistakes

## ru - русская версия

### 01. отсутствие планирования

- не начинайте писать код без понимания задачи. определите требования, ожидаемый результат и последовательность реализации.

### 02. непонятные названия переменных

- используйте названия, отражающие назначение данных. переменная должна быть понятна без дополнительных объяснений, когда это возможно.

### 03. игнорирование ошибок

- не скрывайте ошибки и предупреждения без понимания их причины. анализируйте источник проблемы, а не только её последствия.

### 04. дублирование кода

- повторяющиеся участки кода усложняют сопровождение проекта. выделяйте повторяющуюся логику в функции, когда это действительно оправдано.

### 05. преждевременная оптимизация

- не оптимизируйте программу до появления измеримой проблемы с производительностью. сначала обеспечьте корректность работы.

### 06. отсутствие обработки исключений

- учитывайте ситуации, в которых пользователь вводит некорректные данные, файл отсутствует или внешняя система недоступна.

### 07. чрезмерная сложность

- не используйте сложные архитектурные решения там, где достаточно простой функции или небольшой структуры данных.

### 08. отсутствие тестирования

- успешный запуск программы не гарантирует отсутствие ошибок. проверяйте различные сценарии и граничные значения.

### 09. хранение секретных данных в коде

- не публикуйте пароли, токены, приватные ключи и другие конфиденциальные данные в репозиториях. используйте переменные окружения или специальные хранилища секретов.

### 10. игнорирование документации

- документируйте назначение проекта, требования, инструкции запуска и важные архитектурные решения.

### 11. чрезмерное использование зависимостей

- не подключайте сторонние библиотеки без необходимости. каждая зависимость увеличивает сложность сопровождения и потенциальную поверхность атаки.

### 12. отсутствие контроля версий

- используйте git для отслеживания изменений. создавайте небольшие логически завершённые коммиты с понятными описаниями.

### 13. слепое доверие искусственному интеллекту

- проверяйте сгенерированный код на корректность, безопасность и соответствие требованиям. не используйте решения, принцип работы которых вам неизвестен.

### 14. смешивание ответственности

- не объединяйте ввод данных, бизнес-логику, хранение информации и отображение результатов в одном сложном компоненте без необходимости.

### 15. отсутствие анализа собственных ошибок

- после исправления проблемы определите её первопричину и подумайте, как предотвратить повторное возникновение.

---

## en - english version

### 01. lack of planning

- do not start writing code without understanding the task. define the requirements, expected results, and implementation sequence.

### 02. unclear variable names

- use names that reflect the purpose of the stored data. a variable should be understandable without additional explanations whenever possible.

### 03. ignoring errors

- do not suppress errors and warnings without understanding their causes. investigate the source of the problem rather than only its consequences.

### 04. code duplication

- duplicated code makes projects harder to maintain. extract repeated logic into functions when appropriate.

### 05. premature optimization

- do not optimize a program before identifying a measurable performance problem. ensure correctness first.

### 06. missing exception handling

- consider situations where users provide invalid input, files are missing, or external systems are unavailable.

### 07. excessive complexity

- avoid complex architectural solutions when a simple function or a small data structure is sufficient.

### 08. lack of testing

- successful execution does not guarantee the absence of bugs. test different scenarios and boundary values.

### 09. storing secrets in source code

- never publish passwords, tokens, private keys, or other confidential information in repositories. use environment variables or dedicated secret management systems.

### 10. ignoring documentation

- document the project purpose, requirements, execution instructions, and important architectural decisions.

### 11. excessive dependencies

- avoid unnecessary third-party libraries. every dependency increases maintenance complexity and the potential attack surface.

### 12. lack of version control

- use git to track changes. create small, logically complete commits with meaningful descriptions.

### 13. blindly trusting artificial intelligence

- verify generated code for correctness, security, and compliance with requirements. do not use solutions you do not understand.

### 14. mixing responsibilities

- avoid unnecessarily combining user input, business logic, data storage, and output presentation into one complex component.

### 15. failing to analyze mistakes

- after fixing a problem, identify its root cause and determine how to prevent it from happening again.

---

## practical examples - практические примеры

### 01. division by zero - деление на ноль

#### incorrect implementation - неправильная реализация

```python
# ru: сохраняем число 10 в переменную numerator.
# en: store the number 10 in the numerator variable.
numerator = 10

# ru: сохраняем ноль в переменную denominator.
# en: store zero in the denominator variable.
denominator = 0

# ru: попытка деления на ноль вызывает исключение ZeroDivisionError.
# en: attempting to divide by zero raises ZeroDivisionError.
result = numerator / denominator

# ru: эта строка не выполнится из-за предыдущей ошибки.
# en: this line will not execute because of the previous error.
print(result)
```

#### correct implementation - правильная реализация

```python
# ru: сохраняем делимое.
# en: store the numerator.
numerator = 10

# ru: сохраняем делитель.
# en: store the denominator.
denominator = 0

# ru: оператор != проверяет, что делитель не равен нулю.
# en: the != operator checks that the denominator is not zero.
if denominator != 0:

    # ru: выполняем деление только при допустимом значении.
    # en: perform division only when the value is valid.
    result = numerator / denominator

    # ru: выводим результат вычисления.
    # en: display the calculation result.
    print(result)

# ru: альтернативная ветвь выполняется при нулевом делителе.
# en: the alternative branch executes when the denominator is zero.
else:

    # ru: сообщаем пользователю о недопустимой операции.
    # en: inform the user about the invalid operation.
    print("error: division by zero")
```

#### execution result - результат выполнения

```text
error: division by zero
```

#### explanation - объяснение

- ru: проверка входных данных предотвращает аварийное завершение программы при делении на ноль.

- en: input validation prevents the program from crashing when attempting division by zero.

---

### 02. invalid user input - некорректный ввод данных

#### incorrect implementation - неправильная реализация

```python
# ru: запрашиваем возраст и преобразуем текст в целое число.
# en: request the age and convert the text into an integer.
age = int(input("enter your age: "))

# ru: выводим возраст, если преобразование прошло успешно.
# en: display the age if the conversion succeeds.
print("your age:", age)
```

- ru: при вводе текста вместо числа программа завершится с исключением ValueError.

- en: entering text instead of a number will cause the program to terminate with a ValueError exception.

#### correct implementation - правильная реализация

```python
# ru: try обозначает блок, в котором может возникнуть исключение.
# en: try defines a block where an exception may occur.
try:

    # ru: получаем данные и преобразуем их в целое число.
    # en: receive input and convert it into an integer.
    age = int(input("enter your age: "))

    # ru: проверяем, что возраст не является отрицательным.
    # en: check that the age is not negative.
    if age < 0:

        # ru: сообщаем о недопустимом значении.
        # en: report an invalid value.
        print("error: age cannot be negative")

    # ru: выполняем альтернативную ветвь при допустимом значении.
    # en: execute the alternative branch when the value is valid.
    else:

        # ru: выводим полученный возраст.
        # en: display the entered age.
        print("your age:", age)

# ru: перехватываем ошибку преобразования данных в целое число.
# en: catch an error caused by invalid integer conversion.
except ValueError:

    # ru: выводим понятное сообщение вместо аварийного завершения.
    # en: display a readable message instead of crashing.
    print("error: enter a valid integer")
```

#### execution result - результат выполнения

```text
enter your age: hello
error: enter a valid integer
```

#### syntax explanation - объяснение синтаксиса

| syntax | ru | en |
| --- | --- | --- |
| `try` | блок потенциально опасных операций | block of potentially failing operations |
| `except` | обработка исключения | exception handling |
| `ValueError` | исключение недопустимого значения | invalid value exception |
| `!=` | проверка неравенства | inequality comparison |
| `<` | оператор меньше | less-than operator |
| `/` | оператор деления | division operator |
| `if` | проверка условия | conditional statement |
| `else` | альтернативная ветвь | alternative branch |

---

## independent practice - самостоятельная практика

### ru - задания

- измените первую программу так, чтобы пользователь самостоятельно вводил делимое и делитель.
- добавьте обработку некорректного числового ввода.
- добавьте проверку максимального допустимого возраста.
- изучите различия между ValueError, TypeError и ZeroDivisionError.
- создайте программу, обрабатывающую несколько типов исключений.

### en - exercises

- modify the first program to allow users to enter the numerator and denominator.
- add invalid numeric input handling.
- implement maximum age validation.
- study the differences between ValueError, TypeError, and ZeroDivisionError.
- create a program that handles multiple exception types.

---

## conclusion - заключение

- ru: профессионализм разработчика определяется не отсутствием ошибок, а способностью находить, анализировать, исправлять и предотвращать их.

- en: developer professionalism is defined not by the absence of mistakes, but by the ability to identify, analyze, fix, and prevent them.

---

