# Модуль 5. Интеграционный зачётный разбор

**Время:** 37 минут. **Цель:** решить десять задач в формате экзамена, объединяя циклы, массивы, указатели, биты, структуры и файлы.

## Правила экзаменационного блока
- Сначала проверьте входные данные.
- Закройте открытые файлы при ошибке.
- Освободите выделенную память при всех ветвях возврата.
- Не выходите за границы массива.
- Не считайте, что форматированный ввод автоматически проверил данные.

## Задача 1. Минимум четных
Ввести массив. Вывести минимум среди четных элементов или `0`, если четных нет.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);
    int a[100], found = 0, mn = 0;
    for (int i = 0; i < n; i++) {
        scanf("%d", &a[i]);
        if (a[i] % 2 == 0 && (!found || a[i] < mn)) {
            mn = a[i];
            found = 1;
        }
    }
    printf("%d\n", found ? mn : 0);
    return 0;
}
```

## Задача 2. Копия положительных
Ввести массив. Сформировать новый массив только из положительных элементов.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    int n, a[100], b[100], k = 0;
    scanf("%d", &n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &a[i]);
        if (a[i] > 0) b[k++] = a[i];
    }
    printf("%d\n", k);
    for (int i = 0; i < k; i++) printf("%d ", b[i]);
    puts("");
    return 0;
}
```

## Задача 3. Подсчет единиц
Написать функцию подсчета единичных битов в `unsigned int`.

**Решение:**
```c
#include <stdio.h>

int bitCount(unsigned int x) {
    int count = 0;
    for (int i = 0; i < 32; i++)
        if ((x & (1u << i)) != 0) count++;
    return count;
}

int main(void) {
    unsigned int x;
    scanf("%u", &x);
    printf("%d\n", bitCount(x));
    return 0;
}
```

## Задача 4. Замена соседних битов
Ввести `x` и `m`, где `0 <= m <= 30`. Если биты `m` и `m + 1` совпадают, заменить `x` на число единиц.

**Решение:**
```c
#include <stdio.h>

int popcount(unsigned int x) {
    int r = 0;
    while (x != 0) {
        r += x & 1u;
        x >>= 1;
    }
    return r;
}

int main(void) {
    unsigned int x;
    int m;
    if (scanf("%u%d", &x, &m) != 2 || m < 0 || m > 30) return -1;
    unsigned int bm = (x >> m) & 1u;
    unsigned int bm1 = (x >> (m + 1)) & 1u;
    if (bm == bm1) x = (unsigned int)popcount(x);
    printf("%u\n", x);
    return 0;
}
```

## Задача 5. Числа Фибоначчи до N
Ввести `n` и вывести числа Фибоначчи до `n` включительно.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);
    int a = 0, b = 1;
    while (a <= n) {
        printf("%d ", a);
        int next = a + b;
        a = b;
        b = next;
    }
    puts("");
    return 0;
}
```
Пара смещается так: старое `b` становится новым `a`, сумма становится новым `b`.

## Задача 6. Вторая статистика
Найти наибольший и наименьший элементы массива по одному проходу.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);
    int a[100];
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    int mn = a[0], mx = a[0];
    for (int i = 1; i < n; i++) {
        if (a[i] < mn) mn = a[i];
        if (a[i] > mx) mx = a[i];
    }
    printf("%d %d\n", mn, mx);
    return 0;
}
```

## Задача 7. Структура и функция
Для структуры `Student` найти количество студентов с баллом не менее заданного `limit`.

**Решение:**
```c
#include <stdio.h>

typedef struct {
    char name[30];
    int score;
} Student;

int countPassed(const Student *a, int n, int limit) {
    int count = 0;
    for (int i = 0; i < n; i++)
        if (a[i].score >= limit) count++;
    return count;
}

int main(void) {
    Student a[100];
    int n, limit;
    scanf("%d%d", &n, &limit);
    for (int i = 0; i < n; i++)
        scanf("%29s%d", a[i].name, &a[i].score);
    printf("%d\n", countPassed(a, n, limit));
    return 0;
}
```

## Задача 8. Файл чисел с контролем ошибок
Прочитать `n` и массив из `input.txt`. Если чисел меньше `n`, вернуть `-1`.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fin = fopen("input.txt", "r");
    if (fin == NULL) return -1;
    int n;
    if (fscanf(fin, "%d", &n) != 1 || n < 0) {
        fclose(fin);
        return -1;
    }
    int *a = malloc((size_t)n * sizeof *a);
    if (a == NULL) {
        fclose(fin);
        return -1;
    }
    for (int i = 0; i < n; i++)
        if (fscanf(fin, "%d", &a[i]) != 1) {
            free(a);
            fclose(fin);
            return -1;
        }
    FILE *fout = fopen("output.txt", "w");
    if (fout == NULL) {
        free(a);
        fclose(fin);
        return -1;
    }
    for (int i = 0; i < n; i++) fprintf(fout, "%d ", a[i]);
    fclose(fin);
    fclose(fout);
    free(a);
    return 0;
}
```

## Задача 9. Сдвиг массива влево
Ввести массив и сдвинуть элементы на одну позицию влево, а первый перенести в конец.

**Решение:**
```c
#include <stdio.h>

int main(void) {
    int n, a[100];
    scanf("%d", &n);
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    if (n > 1) {
        int first = a[0];
        for (int i = 0; i < n - 1; i++) a[i] = a[i + 1];
        a[n - 1] = first;
    }
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    puts("");
    return 0;
}
```

## Задача 10. Итоговый вариант: обработка файла массива
Файл `input.txt` содержит `M`, `n` и `n` целых чисел. Если `M` вне `[0,30]`, массива меньше `n` или файл не открывается, вернуть `-1`. Иначе заменить элементы, у которых биты `M` и `M+1` совпадают, числом единиц и записать массив в `output.txt` без количества элементов.

**Решение:**
```c
#include <stdio.h>
#include <stdlib.h>

int popcount(unsigned int x) {
    int r = 0;
    while (x != 0) {
        r += x & 1u;
        x >>= 1;
    }
    return r;
}

int main(void) {
    FILE *fin = fopen("input.txt", "r");
    FILE *fout = fopen("output.txt", "w");
    if (fin == NULL || fout == NULL) {
        if (fin) fclose(fin);
        if (fout) fclose(fout);
        return -1;
    }

    int m, n;
    if (fscanf(fin, "%d%d", &m, &n) != 2 || m < 0 || m > 30 || n < 0) {
        fclose(fin);
        fclose(fout);
        return -1;
    }
    int *a = malloc((size_t)n * sizeof *a);
    if (a == NULL) {
        fclose(fin);
        fclose(fout);
        return -1;
    }

    for (int i = 0; i < n; i++)
        if (fscanf(fin, "%d", &a[i]) != 1) {
            free(a);
            fclose(fin);
            fclose(fout);
            return -1;
        }

    for (int i = 0; i < n; i++) {
        unsigned int x = (unsigned int)a[i];
        unsigned int b0 = (x >> m) & 1u;
        unsigned int b1 = (x >> (m + 1)) & 1u;
        if (b0 == b1) a[i] = popcount(x);
    }

    for (int i = 0; i < n; i++)
        fprintf(fout, "%d ", a[i]);
    fclose(fin);
    fclose(fout);
    free(a);
    return 0;
}
```
Это итоговый синтез: проверка входа, чтение массива, побитовая проверка, динамическая память и запись в файл.
