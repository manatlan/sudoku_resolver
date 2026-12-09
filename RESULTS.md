# Results from 'GITHUB' host

The goal is to compare runtime speed of a same algo (sudoku resolver), in differents implementations/languages, while injecting the 1956 grids of [grids.txt](grids.txt)

## Regular Results

All implementations use same bases types (string)

```

sudoku.c : algo with strings (made by gemini3 from py version)
  - c     : 1.605 seconds (25x, 1.045><2.045)

sudoku.go : algo with strings
  - go    : 10.601 seconds (25x, 8.290><15.669)

sudoku.java : algo with strings
  - java  : 24.918 seconds (11x, 14.131><28.524)

sudoku.js : algo with strings
  - node  : 27.008 seconds (18x, 14.703><28.930)

sudoku.mojo : algo with strings (use python to read stdin)
  - mojo  : 22.424 seconds (284x, 12.199><24.433)

sudoku.nim : algo with strings
  - nim   : 23.228 seconds (348x, 12.302><34.250)

sudoku.php : algo with strings
  - php   : 68.227 seconds (17x, 43.178><85.268)

sudoku.py : algo with strings
  - py3   : 62.793 seconds (25x, 43.665><88.211)
  - pypy  : 18.775 seconds (732x, 9.966><36.082)

sudoku.rs : algo with Strings (as byte[])
  - rust  : 4.505 seconds (6x, 3.359><4.808)

```

## Specialized Results

It's the same algorithm, but use specialized weapons (types/apis) from the languages, to be as faster as possible.

```

specialized/sudoku.c : algo OPTIMIZED (by copilot)
  - c     : 0.107 seconds (25x, 0.092><0.139)

specialized/sudoku.go : algo with arrays (optimized by copilot)
  - go    : 1.976 seconds (25x, 1.421><2.542)

specialized/sudoku.nim : algo with specialized types using bitsets (optimized by copilot)
  - nim   : 1.093 seconds (348x, 0.661><1.287)

specialized/sudoku.py : algo with specialized types/logics (optimized by copilot)
  - codon : 0.808 seconds (15x, 0.543><0.886)
  - py3   : 12.146 seconds (25x, 8.309><16.451)
  - pypy  : 1.111 seconds (348x, 0.572><1.393)

specialized/sudoku.rs : algo with specialized types
  - rust  : 0.745 seconds (6x, 0.515><0.808)

specialized/sudoku2.go : from c to go (by gemini3)
  - go    : 0.306 seconds (25x, 0.245><0.368)

specialized/sudoku2.nim : from c to nim (by gemini3)
  - nim   : 0.226 seconds (343x, 0.169><0.280)

specialized/sudoku2.py : conversion from C to py3 (by gemini3)
  - codon : 0.869 seconds (15x, 0.548><0.918)
  - py3   : 8.736 seconds (25x, 5.975><12.028)
  - pypy  : 2.806 seconds (344x, 1.596><3.582)

```
## Context

Here are informations about the host/computer, and languages/versions/cmdline used for tests:
```
PLATFORM : /Linux-7.0.0-1020-azure-x86_64-with-glibc2.43 with 4 cpus
CPUINFO  : AuthenticAMD "AMD EPYC 7763 64-Core Processor" (4890.86 bogomips)
MEMINFO  : 16366632 kB

c     : gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0
        /usr/bin/gcc -O3 <file> -o ./sudoku && ./sudoku < grids.txt
codon : 0.20.8
        /home/runner/.codon/bin/codon build -release <file> -o ./sudoku && ./sudoku < grids.txt
go    : go version go1.26.8 linux/amd64
        /usr/bin/go build -o ./sudoku <file>  && ./sudoku < grids.txt
java  : openjdk 25.0.5.1 2026-11-17 LTS
        /usr/bin/javac -d . <file> && /usr/bin/java Sudoku < grids.txt
mojo  : Mojo 0.25.7.0 (e5af2b2f)
        /home/runner/work/sudoku_resolver/sudoku_resolver/.venv/bin/mojo build <file> -o ./sudoku && ./sudoku < grids.txt
nim   : Nim Compiler Version 2.0.16 [Linux: amd64]
        /home/runner/.nimble/bin/nim compile -d:danger -o:sudoku <file> && ./sudoku < grids.txt
node  : v24.22.3
        /usr/local/bin/node <file> < grids.txt
php   : PHP 8.3.37 (cli) (built: Nov 21 2026 08:36:53) (NTS)
        /usr/bin/php <file> < grids.txt
py3   : Python 3.12.16
        /home/runner/work/sudoku_resolver/sudoku_resolver/.venv/bin/python3 -uOO <file> < grids.txt
pypy  : Python 3.9.19 (a2113ea87262, Apr 21 2024, 05:40:24)
        /opt/hostedtoolcache/PyPy/3.9.19/x64/bin/pypy3 -uOO <file> < grids.txt
rust  : rustc 1.100.1 (20ddd0171 2026-11-25)
        /home/runner/.cargo/bin/rustc -C opt-level=3 -C target-cpu=native <file> -o ./sudoku && ./sudoku < grids.txt

```


