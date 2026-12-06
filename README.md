# CPP Modules — 42

The C++ part of the 42 common core: ten short modules (00 to 09), each introducing one concept of object-oriented programming in C++98.

## Rules

Every exercise follows the same constraints:

- C++98 only, compiled with `c++ -Wall -Wextra -Werror -std=c++98`
- No `using namespace` and no `friend` keyword
- STL containers and algorithms are forbidden until modules 08 and 09
- Classes follow the Orthodox Canonical Form from module 02 onward

## Modules

| Module | Topic |
|--------|-------|
| [CPP00](CPP00/) | Namespaces, classes, member functions, streams, initialization lists, `static`, `const` |
| [CPP01](CPP01/) | Memory allocation, references, pointers to members, `switch` |
| [CPP02](CPP02/) | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form |
| [CPP03](CPP03/) | Inheritance |
| [CPP04](CPP04/) | Subtype polymorphism, abstract classes, interfaces |
| [CPP05](CPP05/) | Exceptions |
| [CPP06](CPP06/) | C++ casts (`static_cast`, `reinterpret_cast`, `dynamic_cast`) |
| [CPP07](CPP07/) | Templates |
| [CPP08](CPP08/) | Templated containers, iterators, algorithms |
| [CPP09](CPP09/) | STL |

## Build

Each exercise is a standalone program with its own Makefile:

```bash
cd CPP02/ex00
make
```

## History

This repository merges the ten original module repositories into one. Their full commit history is preserved, with each module rewritten into its own folder using `git filter-repo`.
