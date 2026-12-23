# советы начинающим программистам | tips for beginner programmers

## ru - русская версия

### 01. изучайте фундаментальные основы

- не начинайте обучение с фреймворков и сложных библиотек. разберитесь в переменных, типах данных, условиях, циклах, функциях, алгоритмах и структурах данных. инструменты меняются, фундаментальные знания остаются.

### 02. не пытайтесь изучить все языки одновременно

- выберите один язык программирования и научитесь самостоятельно решать на нём задачи. переходите к другим языкам, когда понимаете основные принципы разработки.

### 03. пишите код каждый день

- регулярная практика эффективнее редких многочасовых занятий. даже 30 минут самостоятельного программирования ежедневно помогают развивать навыки.

### 04. не копируйте код без понимания

- каждая строка вашего проекта должна быть вам понятна. если вы используете чужой код или искусственный интеллект, изучите принцип работы полученного решения.

### 05. научитесь читать ошибки

- ошибка - это источник технической информации. изучайте сообщения компилятора, исключения, журналы выполнения и стек вызовов. не исправляйте код наугад.

### 06. используйте git с самого начала

- изучите коммиты, ветки, слияния, конфликты и историю изменений. система контроля версий является одним из фундаментальных инструментов современной разработки.

### 07. читайте официальную документацию

- не ограничивайтесь видеороликами и готовыми решениями. умение самостоятельно работать с документацией позволяет изучать практически любые технологии.

### 08. создавайте собственные проекты

- теоретические знания необходимо закреплять практикой. начинайте с небольших приложений и постепенно увеличивайте их архитектурную сложность.

### 09. не усложняйте простые решения

- хороший код не обязан выглядеть сложным. выбирайте наиболее понятное, надёжное и поддерживаемое решение, соответствующее требованиям проекта.

### 10. изучайте устройство компьютера

- понимание оперативной памяти, процессора, операционных систем, файловых систем и сетевых протоколов помогает писать более эффективное программное обеспечение.

### 11. тестируйте собственный код

- проверяйте не только успешные сценарии, но и некорректные входные данные, граничные значения и неожиданные состояния программы.

### 12. не становитесь зависимыми от искусственного интеллекта

- используйте искусственный интеллект как инструмент обучения, анализа и автоматизации, а не как полную замену собственного инженерного мышления.

### 13. развивайте технический английский

- большая часть технической документации, научных публикаций и обсуждений разработчиков доступна на английском языке.

### 14. завершайте начатые проекты

- один завершённый, протестированный и документированный проект зачастую полезнее десятков незаконченных репозиториев.

### 15. учитесь мыслить как инженер

- программирование - это не просто написание кода. это анализ требований, декомпозиция задач, оценка рисков, проектирование решений и ответственность за результат.

---

## en - english version

### 01. learn the fundamentals

- do not start with frameworks and complex libraries. understand variables, data types, conditions, loops, functions, algorithms, and data structures. tools change, but fundamental knowledge remains.

### 02. do not learn every language at once

- choose one programming language and learn to solve problems independently. move on to other languages once you understand the core principles of software development.

### 03. write code every day

- consistent practice is more effective than occasional long study sessions. even 30 minutes of independent programming every day can improve your skills.

### 04. never copy code without understanding it

- you should understand every line of your project. when using external code or artificial intelligence, study how the resulting solution works.

### 05. learn to read errors

- errors are a source of technical information. study compiler messages, exceptions, execution logs, and stack traces. avoid fixing code through guesswork.

### 06. use git from the beginning

- learn commits, branches, merges, conflicts, and version history. version control is one of the fundamental tools of modern software development.

### 07. read official documentation

- do not rely exclusively on video tutorials and ready-made solutions. the ability to read documentation independently allows you to learn almost any technology.

### 08. build your own projects

- theoretical knowledge must be reinforced through practice. start with small applications and gradually increase their architectural complexity.

### 09. avoid unnecessary complexity

- good code does not need to look complicated. choose the clearest, most reliable, and maintainable solution that satisfies the project requirements.

### 10. understand how computers work

- knowledge of memory, processors, operating systems, file systems, and network protocols helps you develop more efficient software.

### 11. test your own code

- test not only successful scenarios but also invalid inputs, boundary values, and unexpected application states.

### 12. do not become dependent on artificial intelligence

- use artificial intelligence as a tool for learning, analysis, and automation, rather than a complete replacement for your own engineering judgment.

### 13. improve your technical english

- a large portion of technical documentation, research publications, and developer discussions is available in english.

### 14. finish what you start

- one completed, tested, and documented project is often more valuable than dozens of unfinished repositories.

### 15. learn to think like an engineer

- programming is not merely writing code. it involves requirements analysis, problem decomposition, risk assessment, solution design, and responsibility for the outcome.



---

## practical examples - практические примеры

- ниже представлены два простых примера программ на python. каждая строка содержит объяснение своего назначения на русском и английском языках.

- below are two simple python programs. each line contains an explanation of its purpose in russian and english.

### 01. simple calculator - простой калькулятор

#### ru - описание программы

- программа запрашивает два числа, выполняет сложение и выводит полученный результат. данный пример демонстрирует работу с переменными, вводом данных, арифметическими операциями и выводом информации.

#### en - program description

- the program requests two numbers, performs addition, and displays the result. this example demonstrates variables, user input, arithmetic operations, and output.

```python
# ru: input() запрашивает данные у пользователя.
# en: input() requests data from the user.

# ru: float() преобразует введённый текст в вещественное число.
# en: float() converts the entered text into a floating-point number.

# ru: переменная a хранит первое число.
# en: variable a stores the first number.
a = float(input("enter the first number: "))

# ru: переменная b хранит второе число.
# en: variable b stores the second number.
b = float(input("enter the second number: "))

# ru: оператор + складывает значения переменных a и b.
# en: the + operator adds the values of variables a and b.

# ru: оператор = сохраняет результат в переменную result.
# en: the = operator assigns the result to the result variable.
result = a + b

# ru: print() выводит текст и значение переменной в терминал.
# en: print() displays text and the variable value in the terminal.
print("result:", result)
```

#### execution result - результат выполнения

```text
enter the first number: 15
enter the second number: 25
result: 40.0
```

#### syntax explanation - объяснение синтаксиса

| syntax | ru | en |
| --- | --- | --- |
| `#` | комментарий | comment |
| `input()` | получение данных | user input |
| `float()` | преобразование в вещественное число | floating-point conversion |
| `a`, `b` | переменные | variables |
| `=` | оператор присваивания | assignment operator |
| `+` | оператор сложения | addition operator |
| `print()` | вывод информации | output function |

#### limitations - ограничения

- программа ожидает корректный числовой ввод. при вводе обычного текста возникнет исключение `ValueError`.

- the program expects valid numeric input. entering non-numeric text will raise a `ValueError` exception.

---

### 02. even or odd - проверка чётности числа

#### ru - описание программы

- программа запрашивает целое число и определяет, является ли оно чётным или нечётным. данный пример демонстрирует условные конструкции, операторы сравнения и остаток от деления.

#### en - program description

- the program requests an integer and determines whether it is even or odd. this example demonstrates conditional statements, comparison operators, and the modulo operation.

```python
# ru: input() получает данные от пользователя.
# en: input() receives data from the user.

# ru: int() преобразует введённый текст в целое число.
# en: int() converts the entered text into an integer.

# ru: переменная number хранит введённое число.
# en: variable number stores the entered number.
number = int(input("enter an integer: "))

# ru: if проверяет истинность указанного условия.
# en: if checks whether the specified condition is true.

# ru: оператор % вычисляет остаток от деления на 2.
# en: the % operator calculates the remainder after division by 2.

# ru: оператор == сравнивает остаток с нулём.
# en: the == operator compares the remainder with zero.
if number % 2 == 0:

    # ru: выполняется, если остаток от деления равен нулю.
    # en: executes if the remainder is equal to zero.

    # ru: выводим сообщение о том, что число чётное.
    # en: display a message indicating that the number is even.
    print("the number is even")

# ru: else выполняется, если условие if является ложным.
# en: else executes if the if condition is false.
else:

    # ru: выводим сообщение о том, что число нечётное.
    # en: display a message indicating that the number is odd.
    print("the number is odd")
```

#### execution result - результат выполнения

```text
enter an integer: 8
the number is even
```

```text
enter an integer: 7
the number is odd
```

#### syntax explanation - объяснение синтаксиса

| syntax | ru | en |
| --- | --- | --- |
| `int()` | преобразование в целое число | integer conversion |
| `number` | переменная | variable |
| `if` | проверка условия | conditional statement |
| `%` | остаток от деления | modulo operator |
| `==` | сравнение значений | equality operator |
| `else` | альтернативная ветвь | alternative branch |
| `:` | начало блока кода | start of a code block |
| `print()` | вывод информации | output function |
| indentation | отступы внутри блока | code block indentation |

#### limitations - ограничения

- программа принимает только целые числа. ввод дробного числа или обычного текста приведёт к исключению `ValueError`.

- the program accepts integers only. entering a decimal number or non-numeric text will raise a `ValueError` exception.

---

## independent practice - самостоятельная практика

### ru - задания

- добавьте в калькулятор вычитание, умножение и деление.
- реализуйте проверку деления на ноль.
- измените вторую программу так, чтобы она определяла положительные, отрицательные и нулевые значения.
- изучите конструкцию `try/except` и реализуйте обработку ошибок ввода.
- попробуйте переписать обе программы самостоятельно, не копируя исходный код.

### en - exercises

- add subtraction, multiplication, and division to the calculator.
- implement division-by-zero validation.
- modify the second program to identify positive, negative, and zero values.
- study the `try/except` statement and implement input error handling.
- try rewriting both programs independently without copying the original source code.

---

## conclusion - заключение

- ru: главная цель этих примеров заключается не в количестве написанных строк, а в понимании каждой операции, структуры программы и последовательности выполнения инструкций.

- en: the primary purpose of these examples is not the number of lines written, but understanding each operation, program structure, and instruction execution order.

---


