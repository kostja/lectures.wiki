### Homework 2
Нужно реализовать cache-oblivious сортировку FunnelSort.

### Whitepapers
* [Frigo et. al.](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=066B12471E8B586D240A8977ADD85E88?doi=10.1.1.34.7911&rep=rep1&type=pdf) - 1999 - Original whitepaper
* [Brodal and Fagerberg](http://www.mpi-inf.mpg.de/departments/d1/teaching/ws10/models_of_computation/Brodal-Fagerberg-DistributionSweeping.pdf) - 2002 - Funnel Heaps/Lazy FunnelSort
* [Brodal and Fagerberg](http://www.cs.amherst.edu/~ccm/cs34/papers/a2_2-brodal.pdf) - 2008 - Engineering a Cache-Oblivious Sorting Algorithm

### Дополнительные ссылки
* [Xiao, Zhang, and Kubricht](http://www.cse.ohio-state.edu/hpcs/WWW/HTML/publications/papers/TR-00-6.pdf) - 2000 - Improving Memory Performance of Sorting Algorithms
* [Frederik Rønn](http://www.diku.dk/forskning/performance-engineering/frederik/thesis.pdf) - 2003 - Cache-Oblivious Searching and Sorting, M.Sc. Thesis
* [Brodal and Fagerberg](http://www.siam.org/meetings/alenex04/abstacts/alenex04.pdf) - 2003 - Engineering a Cache-Oblivious Sorting Algorithm


### Repositories with Results

[Максим Филипенко](https://github.com/prokaktus/funnelsort)  
[Евгений Николаев](https://github.com/eanikolaev/funnelsort)  
[Кондратьев Михаил](https://github.com/archelan/Funnel)(ninjakote@gmail.com)  
[Андрей Мельников](https://github.com/Shmelnick/Funnelsort)

### Примечание 0

1) Функция должна работать с данными неизвестного размера и неизвестным типом, так что оформить создание стоит так:  
`struct Funnel *funnel_create(void *out, size_t nmemb, size_t size, cmp_t cmp);`,  
 где `cmp_t` это `typedef int (*cmp_t)(const void *, const void *);` Внутренняя структура `struct Funnel` остаётся на ваше усмотрение.

2) Передавать кол-во данных и их размер во внутрь нужно с помощью первых двух аргументов командной строки (`argc` and `argv`).  

3) Генерация данных допускается:
   * В начале старта программы из функции `rand()`.
   * До запуска программы генерируется файл, название которого передаётся третьим аргументом командной строки.

4) Создать Makefile с, как минимум, двумя таргетами:
   * `all:` - компиляция исходных кодов программы.
   * `test:` - тестирование на предзаданных файле/размере данных/кол-ва данных (Пример использования)

5) (желательно) Комментарии по вашей реализации.

### Примечание 1
* Желательно реализовывать на платформе Linux.  
* Вы можете сравнить производительность по памяти с эталонной реализацией [`qsort`](http://www.cplusplus.com/reference/cstdlib/qsort/) в glibc.  
* Замер времени можно производить с помощью утилиты `time`.  
* По памяти - с помощью [`valgrind --util=cachegrind`](http://valgrind.org/docs/manual/cg-manual.html).  