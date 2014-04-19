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

### Примечание
* Желательно реализовывать на платформе Linux.  
* Вы можете сравнить производительность по памяти с эталонной реализацией [`qsort`](http://www.cplusplus.com/reference/cstdlib/qsort/) в glibc.  
* Замер времени можно производить с помощью утилиты `time`.  
* По памяти - с помощью [`valgrind --util=cachegrind`](http://valgrind.org/docs/manual/cg-manual.html).  
* Желательно создать программу, которой можно будет изменять размер массива, который он сортирует с помощью переменной окружения `SORT_SIZE` и размером буфферов(если, вдруг и внезапно, они константные) `BUF_SIZE`.  