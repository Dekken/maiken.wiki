Debian - gcc with ccache

```yaml
file:
  - type: c
    archiver: ar -cr
    compiler: ccache gcc
    linker: gcc
  - type: cpp:cxx:cc
    archiver: ar -cr
    compiler: ccache g++
    linker: g++

```

Debian - clang with ccache

```yaml
file:
  - type: c
    archiver: ar -cr
    compiler: ccache clang
    linker: clang
  - type: cpp:cxx:cc
    archiver: ar -cr
    compiler: ccache clang++
    linker: clang++
```
