# Модуль 4. Структуры, память и файлы

**Время:** 36 минут. **Цель:** применить `struct`, указатели, динамический массив, текстовые и бинарные файлы.

## Разогрев за 8 минут
- `Student s; s.age = 18;`.
- Для указателя `Student *p`: `p->age`.
- `malloc(n * sizeof *p)` выделяет непрерывный блок.
- После выделения проверьте результат на `NULL`.
- При работе с файлом проверьте `fopen` и вызовите `fclose`.
- В бинарном массивном чтении используйте `fread` и `fwrite`.

## Задача 1. Структура точки
Определить `typedef struct { int x; int y; } Point;` и прочитать две точки.

**Решение:**
```c
#include <stdio.h>

typedef struct {
    int x;
    int y;
} Point;

int main(void) {
    Point a, b;
    scanf("%d%d%d%d", &a.x, &a.y, &b.x, &b.y);
    printf("%d %d\n", a.x + b.x, a.y + b.y);
    return 0;
}
```

## Задача 2. Расстояние с целочисленной формулой
Для двух точек вывести сумму модулей координатных разностей.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct { int x, y; } Point;

int main(void) {
    Point a, b;
    scanf("%d%d%d%d", &a.x, &a.y, &b.x, &b.y);
    int d = abs(a.x - b.x) + abs(a.y - b.y);
    printf("%d\n", d);
    return 0;
}
```

## Задача 3. Передача структуры по указателю
Написать функцию `void move(Point *p, int dx, int dy)`.

**Решение:**
```c
#include <stdio.h>

typedef struct { int x, y; } Point;

void move(Point *p, int dx, int dy) {
    p->x += dx;
    p->y += dy;
}

int main(void) {
    Point p;
    int dx, dy;
    scanf("%d%d%d%d", &p.x, &p.y, &dx, &dy);
    move(&p, dx, dy);
    printf("%d %d\n", p.x, p.y);
    return 0;
}
```
Стрелка эквивалентна разыменованию: `p->x` означает `(*p).x`.

## Задача 4. Массив структур
Структура содержит `char name[30]` и `int score`. Ввести `n` студентов и вывести имя лучшего.

**Решение:**
```c
#include <stdio.h>

typedef struct {
    char name[30];
    int score;
} Student;

int main(void) {
    int n;
    scanf("%d", &n);
    Student a[100];
    for (int i = 0; i < n; i++)
        scanf("%29s%d", a[i].name, &a[i].score);
    int best = 0;
    for (int i = 1; i < n; i++)
        if (a[i].score > a[best].score) best = i;
    printf("%s\n", a[best].name);
    return 0;
}
```

## Задача 5. Динамический массив
Ввести `n`, выделить массив целых чисел, заполнить и вывести сумму.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n;
    scanf("%d", &n);
    int *a = malloc((size_t)n * sizeof *a);
    if (a == NULL) return -1;
    int sum = 0;
    for (int i = 0; i < n; i++) {
        scanf("%d", &a[i]);
        sum += a[i];
    }
    printf("%d\n", sum);
    free(a);
    return 0;
}
```
Освобождать память нужно один раз после прекращения работы с массивом.

## Задача 6. realloc с безопасной временной переменной
Пользователь вводит сначала `n`, затем столько чисел. Увеличить массив до `n + 1` и записать в конец `0`.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n;
    scanf("%d", &n);
    int *a = malloc((size_t)n * sizeof *a);
    if (a == NULL) return -1;
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    int *tmp = realloc(a, (size_t)(n + 1) * sizeof *a);
    if (tmp == NULL) {
        free(a);
        return -1;
    }
    a = tmp;
    a[n] = 0;
    for (int i = 0; i <= n; i++) printf("%d ", a[i]);
    free(a);
    return 0;
}
```
Прямое `a = realloc(a, ...)` теряет старый указатель при сбое выделения.

## Задача 7. Запись строк в текстовый файл
Записать строки `Moscow` и `Kazan` в файл `cities.txt`, по одной строке.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("cities.txt", "w");
    if (f == NULL) return -1;
    fprintf(f, "Moscow\n");
    fprintf(f, "Kazan\n");
    fclose(f);
    return 0;
}
```
Режим `"w"` создает файл или очищает существующий.

## Задача 8. Чтение чисел из файла
Файл содержит целые числа через пробел. Посчитать их сумму.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("numbers.txt", "r");
    if (f == NULL) return -1;
    int x, sum = 0;
    while (fscanf(f, "%d", &x) == 1)
        sum += x;
    fclose(f);
    printf("%d\n", sum);
    return 0;
}
```
Цикл заканчивается по коду возврата `fscanf`, а не по предположенному количеству чисел.

## Задача 9. Копирование файла посимвольно
Скопировать содержимое `input.txt` в `output.txt`.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    FILE *in = fopen("input.txt", "r");
    FILE *out = fopen("output.txt", "w");
    if (in == NULL || out == NULL) return -1;
    int c;
    while ((c = fgetc(in)) != EOF)
        fputc(c, out);
    fclose(in);
    fclose(out);
    return 0;
}
```

## Задача 10. Бинарная запись массива структур
Записать массив из `n` структур `Point` в `points.bin` и прочитать обратно.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct { int x, y; } Point;

int main(void) {
    Point a[] = {{1, 2}, {3, 4}, {-1, 5}};
    int n = 3;
    FILE *f = fopen("points.bin", "wb");
    if (f == NULL) return -1;
    if (fwrite(a, sizeof *a, n, f) != (size_t)n) {
        fclose(f);
        return -1;
    }
    fclose(f);

    Point b[3];
    f = fopen("points.bin", "rb");
    if (f == NULL) return -1;
    if (fread(b, sizeof *b, 3, f) != 3) {
        fclose(f);
        return -1;
    }
    fclose(f);
    printf("%d %d\n", b[2].x, b[2].y);
    return 0;
}
```
В бинарном режиме не используйте форматированные записи чисел в виде текста.
