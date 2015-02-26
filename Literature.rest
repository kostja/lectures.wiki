-------------------------------------------------------------------------------
 Методы использования СУБД в интернет-приложениях, Техносфера Mail.Ru, 2014 г.
-------------------------------------------------------------------------------

Курс лекций разделен на 4 части. В конце каждой части проводится коллоквиум.

===============================================================================
           Структуры данных и алгоритмов для двухуровневой памяти 
===============================================================================

1. Классические алгоритмы организации даных для двухуровневой памяти (1)
   
   * B-деревья
   * Инвертированные списки
   * Многопроходная сортировка слиянием
   * Стоимостная модель DAM

   Литература:

   * `The input/output complexity of sorting and related problems <http://bigbe.su/lectures/2014/01.1.pdf>`_ by *Aggarwal, Vitter*
   * `The Ubiquitous B-tree <http://bigbe.su/lectures/2014/01.2.pdf>`_ by *Douglas Comer*
   * `Data Structures and Algorithms for Big Databases <http://bigbe.su/lectures/2014/01.3.pdf>`_ by *Bender, Kuszmaul*

2. Современные специализированные алгоритмы хранения данных в двухуровневой памяти (2)

   * Понятие cache-oblivious алгоритма
   * Базовые cache-oblivious алгоритмы
   * Понятие write amplification
   * Фрактальные деревья
   * LSM деревья
   * Bloom фильтры

   Домашнее задание: Реализовать библиотеку для хранения данных на диске.

   Литература:

   * `Bitcask: A Log-Structured Hash Table for Fast Key/Value Data <http://bigbe.su/lectures/2014/02.1.pdf>`_ by *Sheeshy, Smith*
   * `The Log-Structured Merge-Tree (LSM-Tree) <http://bigbe.su/lectures/2014/02.2.pdf>`_ by *O'Neil, Cheng ..*
   * `Cache-Oblivious Algorithms <http://bigbe.su/lectures/2014/02.3.pdf>`_ by *Harald Prokop*
   * `Cache-Oblivious Streaming B-trees <http://bigbe.su/lectures/2014/02.4.pdf>`_ by *Bender, Farach-Colton, Fineman*
   * `Space/time trade-offs in hash coding with allowable errors <http://bigbe.su/lectures/2014/02.5.pdf>`_ by *Burton H. Bloom*

3. Кэширование как механизм повышения эффективности системы (3)
   
   * Понятие online алгоритмов
   * Кэширование
   * Алгоритм FIFO
   * Алгоритм LRU
   * Алгоритм LFD
   * Проблема конистентности кэша
   * Алгоритм RCU
   * Протокол MESI
   * Проблема холодного старта

   Домашнее задание: Реализовать LRU/midpoint insertion cache для библиотеки хранения данных на диске.

   Литература:

   * `Competitive Paging Algorithms <http://bigbe.su/lectures/2014/03.1.pdf>`_ by *Fiat, Karp, Luby ..*
   * `Online algorithms for paging (MIT OCW Lectures on CS) <http://www.youtube.com/watch?v=IyWOjd-oZ4o>`_ by *Erik Demaine*

===============================================================================
                          Основы устройства СУБД
===============================================================================

1. Принципиальная схема СУБД (4)
      
   * Сетевая подсистема
   * Разбор и оптимизация запросов
   * План выполнения запроса
   * Управление страницами
   * Управление блокировками
   * Журналирование

   Домашнее задание: Реализация конкурентного доступа к данным с использованием библиотеки хранения данных на диске.

   Литература: 

   * `InnoDB Internals <http://bigbe.su/lectures/2014/04.1.pdf>`_ by *Heikki Tuuri*
   * `Principles of Transaction Processing <http://bigbe.su/lectures/2014/04.2.pdf>`_ by *Bernstein, Newcomer*

2. Свойства транзакции, консистентность данных и модели консистентности данных (5)

   * Принцип двойной записи
   * Запрет на исправления
   * Семантика и допустимость овердрафта в интернет-приложениях
   * Понятие истории изменений
   * Транзакции в распределённых системах
   * Виды аномалий при конкурентном доступе к данным
   * Пессимистичные блокировки
   * 2PL теорема

   Литература: 

   * `Database Systems. The Complete Book <http://bigbe.su/lectures/2014/05.1.pdf>`_ by *Ullman, Widom ..*
   * **Transactional Information Systems: Theory, Algorithms, and the Practice of Concurrency Control and Recovery** by *Weikum, Vossen*

3. Управление конкурентным доступом к данным на основе иерархии блокировок (6)

   * Иерархические блокировки
   * Специальные блокировки
   * Дедлоки
   * Приоритеты локов
   * Понятие hot spot
   * Алгоритмы поиска дедлоков
   * Понятие насыщения системы массового обслуживания в применении к транзакционной системе

   Литература:

   * `Database Performance Tuning: Principles, Experiments and Troubleshooting Techniques <http://bigbe.su/lectures/2014/06.1.pdf>`_ by *Shasha, Bonnet*

4. Управление конкурентным доступом к данным на основе временных меток (7)

   * Понятие оптимистичного управления транзакциями
   * Временные метки
   * Правила установки меток
   * Протокол многоверсионного управления транзакциями

   Литература:

   * `ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging <http://bigbe.su/lectures/2014/07.1.pdf>`_ by *C. Mohan*

5. Проблемы физического размещения данных при двухуровневом хранении (8)

   * Фрагментация
   * Управление разделами
   * Назначение сегментов и экстентов
   * UNDO/REDO логирование
   * Восстановление после сбоя
   * Управление кэшем страниц
   * Стратегии Steal/No Steal

===============================================================================
                   Масштабирование и высокая доступность
===============================================================================

1. Автоматизация роста распределённой системы (9)

   * Принцип эластичности
   * Шардинг
   * Консистентное хэширование
   * Алгоритм SUMBUR

   Литература:

   * `Megastore: Providing Scalable, Highly Available Storage for Interactive Services <http://bigbe.su/lectures/2014/09.1.pdf>`_ by *Baker, Bond ..*
   * `Consistent Hashing and Random Trees: Distributed Caching Protocols for Relieving Hot Spots on the World Wide Web <http://bigbe.su/lectures/2014/09.2.pdf>`_ by *Karget, Lehman ..*

2. Модели слабой консистентности в специализированных приложениях, CAP теорема и протокол 2PC (10)

   * Резервирование отелей и авиалиний
   * Корзина покупок пользователя
   * Последовательные коммуницирующие процессы и состояние распределённой системы
   * Виртуальная синхрония

   Литература:

   * `A History of the Virtual Synchrony Replication Model <http://bigbe.su/lectures/2014/10.1.pdf>`_ by *Ken Birman*
   * `Towards Robust Distributed Systems <http://bigbe.su/lectures/2014/10.2.pdf>`_ by *Eric Brewer*
   * `Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services <http://bigbe.su/lectures/2014/10.3.pdf>`_ by *Lynch, Gilbert*

3. Очереди, принципы и приёмы обработки очередей (11)

   * Задача банковского перевода
   * Очереди как средство обеспечения высокой доступности системы и балансировки нагрузки

   Литература:

   * `Principles of Transaction Processing <http://bigbe.su/lectures/2014/04.2.pdf>`_ by *Bernstein, Newcomer*

4. Репликация, разрешение конфликтов и векторное время. (12)

   * Принципы работы асинхронной репликации
   * Задачи решаемые семи-синхронной и синхронной репликациейэ
   * Включение и исключение узлов из распределённой реплицированной системы без введения единой точки отказа
   * Мульти-мастер репликация и понятие репликационного конфликта

   Литература:

   * `Dynamo: Amazon’s Highly Available Key-value Store <http://bigbe.su/lectures/2014/12.1.pdf>`_ by *DeCandia, Hastorun ..*
   * `Spanner: Google’s Globally-Distributed Database <http://bigbe.su/lectures/2014/12.2.pdf>`_ by *Corbett, Dean ..*
   * `Timestamps in Message-Passing Systems That Preserve the Partial Ordering <http://bigbe.su/lectures/2014/12.3.pdf>`_ by *Colin Fidge*
   * `The Dangers of Replication and a Solution <http://bigbe.su/lectures/2014/12.1.pdf>`_ by *Gray, Helland* 

5. Консистентность распределённого ДКА, Paxos и Raft (13)

   * Paxos: разбор алгоритма
   * Multi-Paxos
   * Raft

   Литература:

   * `The Byzantine Generals Problem <http://bigbe.su/lectures/2014/13.1.pdf>`_ by *Lamport, Shostak, Pease*
   * `In Search of an Understandable Consensus Algorithm <http://bigbe.su/lectures/2014/13.2.pdf>`_ by *Ongaro, Ousterhost*
   * `Using Paxos to Build a Scalable, Consistent, and Highly Available Datastore <http://bigbe.su/lectures/2014/13.3.pdf>`_ by *Rao, Shekita, Tata*
   * `Time, clock and ordering of events in distributed systems <http://bigbe.su/lectures/2014/13.4.pdf>`_ by *Leslie Lamport*
   * `Paxos Made Simple <http://bigbe.su/lectures/2014/13.5.pdf>`_ by *Leslie Lamport*
   * `Communicating Sequential Processes <http://bigbe.su/lectures/2014/13.6.pdf>`_ by *C.A.R. Hoare*
   * `Multi-ring paxos <http://bigbe.su/lectures/2014/13.7.pdf>`_ by *Parisa Jalili Marandi*

6. Понятие сбоя и принципы восстановления после сбоя (14)

   * Оценка надёжности системы: MTTR и MTBF
   * Причины и частота сбоя
   * Оценка экономической целесообразности программных и аппаратных решений в контексте вероятности сбоя
   * Протокол Gossip

   Литература:

   * `Chord: A Scalable Peer-to-peer Lookup Service for Internet Applications <http://bigbe.su/lectures/2014/14.1.pdf>`_  by *Stoica, Morris ..*
   * `On Scalable and Efficient Distributed Failure Detectors <http://bigbe.su/lectures/2014/14.2.pdf>`_ by *Gupta, Goldszmidt ..*
   * `Correctness of a Gossip Based Membership Protocol <http://bigbe.su/lectures/2014/14.3.pdf>`_

===============================================================================
            Современные тенденции развития СУБД: NoSQL и NewSQL
===============================================================================

1. Обзор различных моделей данных СУБД. (15)

   * Модель сущность-связь
   * Иерархическая модель
   * Реляционная модель
   * Сетевая модель
   * Проблемы разнообразия, скорости изменения и общего объёма данных

   Литература:

   * `A Relational Model of Data for Large Shared Data Banks <http://bigbe.su/lectures/2014/15.1.pdf>`_ by *Edgar F. Codd*
   * `Foundation for future database systems: the third manifesto: a detailed study of the impact of type theory on the relational model of data, including a comprehensive model of type inheritance <http://bigbe.su/lectures/2014/15.2.pdf>`_ by *Date, Hugh*.
   * `NoSQL distilled <http://bigbe.su/lectures/2014/15.3.pdf>`_ by *Martin Fowler*
   * `The End of an Architectural Era (It’s Time for a Complete Rewrite) <http://bigbe.su/lectures/2014/15.4.pdf>`_ by *Stonebraker, Madden ..*
   * `NoSQL Databases <http://bigbe.su/lectures/2014/15.5.pdf>`_ by *Christof Strauch*
   * `Design and Modelling of a Parallel Data Server for Telecom Applications <http://bigbe.su/lectures/2014/15.6.pdf>`_ by *Mikael Ronström*

2. Модели данных в NoSQL. (16)

   * Достоинства и недостатки реляционной модели для работы с данными в Интернет
   * Модель данных ключ-значение
   * Модель BigTable
   * Различия между документом и объектом
   * Понятие агрегата хранения
   * Управление схемой данных
   * Компромисс между консистентностью и производительностью
   * Конкурентный доступ к данным в клиент-серверной и полностью распределённой архитектуре
   * Пример графовых задач в РСУБД

   Домашнее задание: Реализация библиотеки типовых операций с графом на основе реляционной СУБД (MySQL/PostgreSQL/etc).

   Литература

   * `Bigtable: A Distributed Storage System for Structured Data <http://bigbe.su/lectures/2014/16.1.pdf>`_ by *Chand, Dean ..*
   * **Trees and hierarchies in SQL** by *Joe Celko*
   * `The Current State of Graph Databases <http://bigbe.su/lectures/2014/16.3.pdf>`_ by *Mike Buerli*