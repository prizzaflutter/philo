<div align="center">
  <img src="assets/banner.png" alt="Philosophers — concurrency and resource synchronization" width="100%" />
</div>

*Academic project developed as part of the 42 curriculum at 1337 Coding School.*

## 01 // Project overview

Philosophers is a C implementation of the Dining Philosophers problem, exploring concurrent execution and coordination of shared resources with POSIX threads and mutexes. Each philosopher alternates between eating, sleeping and thinking while competing for forks shared with its neighbors.

![Conceptual concurrency architecture](assets/architecture.png)

## 02 // Engineering features

![Engineering features](assets/features.png)

- Individual philosopher routines running in threads.
- Mutex-protected fork acquisition and release.
- Shared meal timestamps and meal counters protected by a mutex.
- Dedicated monitoring thread checking starvation and optional meal targets.
- Synchronized event logging and timing utilities.
- Special handling for a single philosopher and staggered starts for even-numbered philosophers.
- Thread joining and resource cleanup.

## 03 // Technical stack

| Area | Technology |
| --- | --- |
| Language | C |
| Concurrency | POSIX threads and mutexes |
| Environment | Linux / UNIX |
| Build | GNU Make, cc, Wall / Wextra / Werror |

## 04 // Repository structure

```text
philo/
├── README.md
├── assets/
└── philo/
    ├── Makefile
    ├── philo.h
    ├── main.c
    ├── init.c
    ├── philo_routine.c
    ├── monitor.c
    ├── print_mutex.c
    ├── free_and_join.c
    ├── utils.c
    ├── ft_atoi.c
    └── ft_isdigit.c
```

## 05 // Getting started

Requirements: a UNIX-like environment, a C compiler, POSIX threads and GNU Make.

```bash
git clone https://github.com/prizzaflutter/philo.git
cd philo/philo
make
./philo 5 800 200 200 7
```

The Makefile is inside the `philo/` subdirectory, not the repository root.

### Arguments

```text
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_meals]
```

All durations are in milliseconds. The optional meal count sets a completion target for every philosopher. Arguments must be positive integers.

### Suggested manual tests

| Command | Scenario to investigate |
| --- | --- |
| `./philo 1 800 200 200` | Single philosopher and starvation |
| `./philo 5 800 200 200 7` | Optional meal-count termination |
| `./philo 4 410 200 200` | Tight timing and resource contention |
| `./philo 0 800 200 200` | Invalid argument handling |

These are suggested test cases, not verified execution results. Timing can vary by system. Stop indefinite simulations manually if needed.

## 06 // Build commands

| Command | Purpose |
| --- | --- |
| `make` | Compile the executable |
| `make clean` | Remove object files |
| `make fclean` | Remove objects and executable |
| `make re` | Rebuild from scratch |

## 07 // Engineering lessons

The project explores mutual exclusion, thread scheduling, shared-state synchronization, starvation detection, and resource ownership. Staggered starts are used to reduce contention; they do not by themselves prove deadlock freedom. Correctness under all schedules requires additional runtime testing and analysis.

## 08 // Author

**Idriss Askour** — 1337 Coding School / 42 Network (`iaskour`)

[GitHub](https://github.com/prizzaflutter) · [LinkedIn](https://www.linkedin.com/in/idriss-askour-6bb64726a/)

*Building systems behind the interface.*
