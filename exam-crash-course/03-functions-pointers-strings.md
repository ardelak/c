# Модуль 3. Функции, указатели и строки

**Время:** 36 минут. **Цель:** передавать параметры по значению и по адресу, работать с массивами и строками библиотекой `<string.h>`.

## Разогрев за 8 минут
- Параметр-массив в функции преобразуется в указатель.
- Длина массива передается отдельным параметром.
- `&x` получает адрес, `*p` разыменовывает указатель.
- Строки оканчиваются символом `'\0'`.
- Строки сравниваются через `strcmp`, не через `==`.
- Для ввода строки с пробелами лучше использовать `fgets`.

## Задача 1. Прототип и сумма
Написать функцию `int sum2(int a, int b)` и вызвать ее из `main`.

**Решение:**
```c
#include <stdio.h>

int sum2(int a, int b);

int main(void) {
    int a, b;
    scanf("%d%d", &a, &b);
    printf("%d\n", sum2(a, b));
    return 0;
}

int sum2(int a, int b) {
    return a + b;
}
```
Прототип сообщает компилятору сигнатуру до определения функции.

## Задача 2. Четность через функцию
Написать `int isEven(int x)`.

**Решение:**
```c
#include <stdio.h>

int isEven(int x) {
    return x % 2 == 0;
}

int main(void) {
    int x;
    scanf("%d", &x);
    puts(isEven(x) ? "yes" : "no");
    return 0;
}
```

## Задача 3. Swap
Написать функцию, меняющую местами две переменные.

**Решение:**
```c
#include <stdio.h>

void swap(int *a, int *b) {
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void) {
    int a, b;
    scanf("%d%d", &a, &b);
    swap(&a, &b);
    printf("%d %d\n", a, b);
    return 0;
}
```
Передается адреса объектов, а не копии чисел.

## Задача 4. Результат через указатель
Написать функцию `void divmod(int a, int b, int *q, int *r)`. Обработать `b == 0`.

**Решение:**
```c
#include <stdio.h>

void divmod(int a, int b, int *q, int *r) {
    *q = a / b;
    *r = a % b;
}

int main(void) {
    int a, b, q, r;
    scanf("%d%d", &a, &b);
    if (b == 0) return -1;
    divmod(a, b, &q, &r);
    printf("%d %d\n", q, r);
    return 0;
}
```
Два результата возвращаются через два указателя.

## Задача 5. Сумма массива через функцию
Написать `int arraySum(const int *a, int n)`.

**Решение:**
```c
#include <stdio.h>

int arraySum(const int *a, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) sum += a[i];
    return sum;
}

int main(void) {
    int n, a[100];
    scanf("%d", &n);
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    printf("%d\n", arraySum(a, n));
    return 0;
}
```
`const` запрещает изменить элементы через этот указатель.

## Задача 6. Длина строки без strlen
Написать функцию `int myStrlen(const char *s)`.

**Решение:**
```c
#include <stdio.h>

int myStrlen(const char *s) {
    int n = 0;
    while (s[n] != '\0') n++;
    return n;
}

int main(void) {
    char s[200];
    fgets(s, sizeof s, stdin);
    printf("%d\n", myStrlen(s));
    return 0;
}
```
Ноль-терминатор не входит в длину.

## Задача 7. Сравнение строк
Ввести две строки с пробелами и вывести, какая строка больше по правилу `strcmp`.

**Решение:**
```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[200], b[200];
    fgets(a, sizeof a, stdin);
    fgets(b, sizeof b, stdin);
    int c = strcmp(a, b);
    if (c < 0) puts("a < b");
    else if (c > 0) puts("a > b");
    else puts("equal");
    return 0;
}
```
Сравнение включает `'\n'` при вводе через `fgets`; для чистого текста удалите символ перевода строки функцией без сложных функций.

## Задача 8. Поиск символа
Написать функцию `int charCount(const char *s, char c)`.

**Решение:**
```c
#include <stdio.h>

int charCount(const char *s, char c) {
    int count = 0;
    for (int i = 0; s[i] != '\0'; i++)
        if (s[i] == c) count++;
    return count;
}

int main(void) {
    char s[200], c;
    fgets(s, sizeof s, stdin);
    scanf(" %c", &c);
    printf("%d\n", charCount(s, c));
    return 0;
}
```

## Задача 9. Преобразовать в верхний регистр
Ввести строку латинских букв и заменить малые буквы на большие в массиве.

**Решение:**
```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[200];
    fgets(s, sizeof s, stdin);
    for (int i = 0; s[i] != '\0'; i++)
        s[i] = (char)toupper((unsigned char)s[i]);
    fputs(s, stdout);
    return 0;
}
```
Аргумент `toupper` приводится к `unsigned char`, как требуется библиотекой.

## Задача 10. Рекурсивная степень
Написать `long long power(int a, int n)` для `n >= 0`.

**Решение:**
```c
#include <stdio.h>

long long power(int a, int n) {
    if (n == 0) return 1;
    return power(a, n - 1) * a;
}

int main(void) {
    int a, n;
    scanf("%d%d", &a, &n);
    if (n < 0) return -1;
    printf("%lld\n", power(a, n));
    return 0;
}
```
Базовый случай `n == 0`, шаг уменьшает `n` до базового случая.

## Контрольный лист по модулю
- `char s[]` из области видимости нельзя измерить через `sizeof` в другой функции.
- Указатель не дает знать размер массива.
- Проверяйте `'\0'` в строковых циклах.
- Не сравнивайте строки через `==`.
- Перед рекурсией сформулируйте базовый случай.
