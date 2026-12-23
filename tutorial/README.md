# Scientific programming in Modula-9 — first steps

M9 is a Wirth-family language for scientific computing, designed so
the result can be **trusted and reproduced**: by your reviewer, by
your future self, by whoever inherits the code.  You get exactly
what is written.  When that is wrong, the compiler tells you and
refuses to run it, rather than letting the program go quietly on and
publish a number no one can reproduce.  The extra effort of stating
clearly what you want, in the code, pays off later where it matters
most: in the review, in the re-run, in the audit two years on.

Every feature in the language cites a real failure it makes
uncompilable; the failures live in the repository as programs that
must not compile.  This tutorial works the same way.  **Every example
is a complete program**, compiled and executed by the repository's
own gate (`runtime/test/tutdiff.sh`), and its output is compared
byte for byte with what these pages print.  The refusals are real
too: the examples named `X*` MUST fail to compile, with the
diagnostic the text quotes.  A tutorial that cannot disagree with
the compiler is the only kind worth reading.

These pages teach the language by using it. The language itself is
defined in one place: **[the M9 report](https://github.com/atverm/m9c/blob/main/docs/M9-report.md)**, the specification,
where every rule is stated with the failure that forced it. This
tutorial never contradicts it. When you want the rule rather than
the worked example, that is the document to open.

## Where it runs

**Linux x86-64** comes first: install packages for Ubuntu 24.04 and
26.04, Debian 13, Fedora 43, Rocky 9 (the RHEL 9 family) and Arch,
or a build from source on any Linux that has gcc.  Nothing else is
needed, and every gate the language is held to runs there.
**Windows 10 and 11 (x86-64)**, since 0.8.0, and **macOS on Apple
silicon**, since 0.12.0, are experimental: the same compiler,
runtime and library, with each platform's differences under one
`#ifdef`, verified on one machine of each kind rather than across a
range.  Chapter 0 has the four install routes and says which
chapter does not run on Windows.

## Chapters

0. [Installing and running the compiler](00-install.md)
1. [Hello, and why M9 exists](01-hello.md)
2. [Strong typing](02-strong-typing.md)
3. [Definition and implementation](03-definition-implementation.md)
4. [Memory: pools, slices and strings](04-memory.md)
5. [Reading and writing data](05-reading-data.md)
6. [Simple math and statistics](06-math-stats.md)
7. [Timeseries](07-timeseries.md)
8. [Data through zarr](08-zarr.md)
9. [Preparing data for plotting](09-plotting.md)
10. [A real dataset, end to end](10-real-data.md)
11. [Threads: waiting in parallel](11-threads.md)
12. [Building strings](12-building-strings.md)
13. [Procedures: calls, returns, and the parameter modes](13-procedures-modes.md)
14. [A big CSV file, and a CF NetCDF file from two of its columns](14-big-csv.md)
15. [Statistics: a regression, a test, and what a p-value means](15-statistics.md)
16. [Threads for computation, and what the cores actually give you](16-threads-compute.md)
17. [Living in the real world: parameters, external programs, and pipelines](17-real-world.md)
18. [Evaluating a model: a Taylor diagram, a regression as matrices, and its residuals](18-model-evaluation.md)

## Whole programs to read

The chapters' examples are small on purpose. Larger programs live in
the compiler's repository. Three of them are web pages served by M9:

- [flock](https://github.com/atverm/m9c/tree/main/examples/flock):
  a flock of three thousand sparrows, one `TASK` (a micro thread) a
  bird.
- [paddle](https://github.com/atverm/m9c/tree/main/examples/paddle):
  a bat-and-ball game against the computer.
- [snake](https://github.com/atverm/m9c/tree/main/examples/snake):
  the grid game.

No chapter covers tasks yet. The flock is one example of them, and
three more show what else they do:

- [traffic](https://github.com/atverm/m9c/tree/main/examples/traffic):
  a ring road with a task a car. A master task owns the clock, so a
  run is the same whatever order the scheduler picks. After each tick
  `Tsk.For` runs a parallel step on a crew of tasks, and the cars
  report their trips through a channel to a logger task.
- [supervision](https://github.com/atverm/m9c/tree/main/examples/supervision):
  three worker tasks under the library's supervisor `Sup`. A worker
  that fails is started again from scratch, and the supervisor gives
  up on an item that keeps failing.
- [bus](https://github.com/atverm/m9c/tree/main/examples/bus):
  a message bus for instruments, about 6,200 lines, with an HTTP API
  and an MQTT broker. Each connection is served by a task of its own.

## Running the examples yourself

Chapter 0 covers installation (a Debian package, or `./build.sh`
from source with nothing but gcc) and the VS Code extension.  The
examples and the package are also public at
[github.com/atverm/M9Tutorial](https://github.com/atverm/M9Tutorial).
With the compiler installed:

    cd docs/tutorial/examples
    m9c --make -o hello C1Hello.m9   # compile, resolving imports
    ./hello

Chapters 8 and 9 bind C libraries (blosc for zarr; the SVG formatter
shim), so their build lines name those.  Each chapter shows its own.
