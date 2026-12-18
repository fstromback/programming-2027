Storm: A Live Environment for Interacting and Extensible Languages
==================================================================

Getting started
---------------

The artifact is hosted at
<https://gitlab.liu.se/storm-lang/artifacts/programming-2027>. The GitLab
instance is hosted at my institution. However, it is maintained by the IT
department and I thereby do not have access to any logs. I initially attempted
to upload it to GitHub, but this failed as they have a file limit of 100 MB (the
OCI image is 250 MB). Git LFS could be used, but we wanted to keep to standard
tools in case reviewers wish to clone the entire repository.

At the time of submission, the artifact files in the repository have the following
SHA-256 hashes:

7b232e7b1df46fc732b811d69956c08a411046c63f899781b03ed891fd3828eb  storm-artifact.oci
24bb23892e53df436a838393df42b608389815af0c7633eeb3ff1d88c16125ee  storm_mps_amd64.tar.gz
000a34d9b2bc6ddffe33a8c7e9a2065a27a16696e8d272089757492a6bbc7575  storm_mps_arm64.tar.gz
883a1104263c36432a4722781b3f1c5a64a37ef4ecf254a452a07a31e1c52ed4  storm_mps_win32.zip
3af7b84889e81a8a9039417f889bbd65d125eb94cc906387cfe9510c3b2becf8  storm_mps_win64.zip


Two versions of the artifact are available. (1) a container for x86_64/amd64
usable with e.g. Podman, and (2) stand-alone binaries for Linux (x86_64, arm64)
and Windows (x86, x86_64).

1. A container for 64-bit Linux, x86_64/amd64 CPU (using Podman):

   The text below uses Podman as an example. The oci image should work in other
   container applications as well (e.g. Docker), but importing and launching the
   artifact will of course differ in that case.

   First, install Podman (`sudo apt install podman` on Debian-based systems).
   You might need to run `podman system migrate` after installing Podman.

   Download the file `storm-artifact.oci` from the link above, import it using:

   `podman load -i storm-artifact.oci`

   This creates the image 'storm-artifact'. It can then be launched using:

   `podman run -ti --rm storm-artifact`

   This starts a shell in a directory that contains the `storm` binary, the
   `root` directory that will be loaded as the root of the name tree, and the
   `examples` directory that contain the examples specific to the paper. The
   directory `source` contains the full source code for the curious reader. In
   particular, the documentation from the webside is available as `doc/` (in
   Markdown format).

   Note: if you wish to run examples that involve graphical sessions (i.e. the
   Progvis example), additional flags are needed for Storm to be able to access
   the graphical session.

   On Wayland, use: `podman run -ti --rm -e WAYLAND_DISPLAY -e XDG_RUNTIME_DIR=/tmp/runtimedir -v $XDG_RUNTIME_DIR/$WAYLAND_DISPLAY:/tmp/runtimedir/$WAYLAND_DISPLAY storm-artifact`

   On X11, use: `podman run -ti --rm -e DISPLAY -v ~/.Xauthority:/root/.Xauthority:Z --net=host storm-artifact`

   The image is based on Debian, so you can use `apt` to install additional
   software. As far as editors go, only `nano` is installed by default. The end
   of this readme contains the Dockerfile used to build the container.

2. Binary releases for Debian-based Linux and Windows. These are derived from
   the releases at the official website, but with the examples directory added.

   There are four different files, select the one for your platform:

   - Windows (32-bit, x86): `storm_mps_win32.zip`
   - Windows (64-bit, x86_64): `storm_mps_win64.zip`
   - Linux (64-bit, x86_64, Debian-based): `storm_mps_amd64.tar.gz`
   - Linux (64-bit, arm64, Debian-based): `storm_mps_arm64.tar.gz`

   Download the archive and extract it to some location on your machine. No
   installation is needed (on Linux you may need to install GTK 3, but
   you most likely already have it installed for some other application).


Regardless of the method above, you should have a directory with the `storm`
binary, a few directories and a few scripts. The relevant ones are:

- `storm` (`storm.exe`) the main Storm binary.
- `root` the directory that is loaded as the root of the name tree.
- `examples` examples relevant to this paper. Note that the directory
  `examples/expr-lang` is symlinked (Linux) or copied (Windows) to
  `root/lang/expr` to make the expression language example work.
- `doc` the source code of the documentation available on the Storm
  webpage. You can run `generate_html_doc.{sh,bat}` to generate the
  HTML version.

  If you are using Podman, you might want to share a directory where the
  generated HTML can be placed. This can be done as follows:

  `mkdir -p html && podman run --rm -v ./html:/artifact/html storm-artifact /artifact/generate_html_doc.sh`

  This produces the documentation in the `html` directory in the host system.
  Then open `index.html` to access the root of the documentation.


You can launch an interactive REPL by launching storm without parameters (i.e.
`./storm`). It can be used to evaluate expressions and explore the system. For
example, type `help core:Str` to see the members of the string class in the
standard library. Type `exit` to quit. Note that line-editing is not implemented
yet (I often run it from within Emacs, which has its own line editing).

Note: Storm has a slightly unusual way of reporting the location of syntax
errors. Rather than reporting line + column it reports two zero-based character
offsets that mark a contiguous range of characters that pinpoint the location.
In Emacs, one can use `M-x goto-char` to jump to the correct location (note that
Emacs uses 1-based indices, while Storm uses 0-based indices). I believe VS Code
has the same functionality as a plugin as well.


Claims
------

### Section 5.1: The Syntax Language

Section 5.1 shows an example of Storm's extensibility. In particular,
communication between the Syntax language and Basic Storm. This example is
available in `examples/syntax` and consists of two files: `syntax.bnf` and
`syntax.bs`. The former contains the syntax, and the latter is the Basic Storm
code.

Run the example by typing: `./storm examples/syntax`

This imports the directory as the package `syntax`. In particular, the function
`eval` can be called interactively from the top loop as:

`syntax:eval("1+2-4")`

Note that spaces are not supported by the grammar. The example code contains an
extra if-statement that reports errors to avoid confusion.

The evaluation above prints the result (-1). The example also shows that Basic
Storm can inspect the matched parse tree. If the expression is simply a number
(e.g. `syntax:eval("5")`) it also prints the node of the syntax tree that
contains the number.

The curious reader may want to extend the grammar to support more complex
expressions and/or constructs. For example, adding a `print(x)` expression that
calls a custom `printNumber` function in Basic Storm is fairly straight-forward,
and can be done by adding the following rule to the grammar (`syntax.bnf`):

```
Number => printNumber(x) : "print" - "(" - Expr x - ")";
```

And the following implementation to Basic Storm (`syntax.bs`):

```
Int printNumber(Int x) {
    print("print called: ${x}");
    return x;
}
```

Then one can use the print statement by typing the following into the REPL:

`syntax:eval("1+print(2+3)+4")`


### Section 5.2: Type-checked SQL queries

Section 5.2 shows Storm's ability to embed and type-check SQL queries. This is
available in `examples/sqldb` in the file `sqldb.bs`. It contains the example
from the paper, and a `main` function that creates an in-memory SQLite database
and populates it with some dummy data using the same language extension. Run it
using:

`./storm examples/sqldb`

This prints: `Titles by Strömbäck: [Storm Demo, Progvis]`, which are the two
books added to the database.

To see the type-checking, one can for example change the `Str` parameter to an
`Int` for the `titles` function. This should produce a suitable type error.
Similarly, one can alter the `row.books.title` to see that the output contains
the appropriate fields with the types from the database definition. For example,
one can print the entire `row.books` by adding `print(row.books.toS)` (or even
`print(row.toS)`). One can also change `row.books.title` to a non-existing column
(like `row.books.nonexisting`) to verify that the system emits a compilation error.


### Section 7.1: the expression language

This example illustrates that it is possible to use language extensions to
simplify the development of new languages. The example implements the same
language as in one of the tutorials on the Storm website (the implementation
is available in `root/tutorials/language/`, the tutorial itself is in
`doc/01-Getting_Started/04-Tutorials/12-New_Languages.md`), but uses language
extensions to both the Syntax Language and to Basic Storm to greatly simplify
the implementation.

The implementation of the language is available in `root/lang/expr/` as
`main.bs` and `syntax.bnf`. The former is the entry-point in Basic Storm, and
the latter is the grammar and parts of the semantics in the Syntax Language. It
is worth noting that `syntax.bnf` makes heavy use of other language extensions
(available in `root/lang/bnf/bs/*` and `root/lang/bs/macro/{syntax.bnf,pattern.bs}`)

One can test the language extension by running the program in
`examples/expr-main`. It consists of `program.expr`, which is written in the
expression language, and `program.bs` which contains a `main` function in Basic
Storm that calls the expression language. Run the program using:

`./storm examples/expr-main`

It first prints `21`, which originates from the `print` statement in the
expression language. Afterwards it prints `f(10, 20) = 212`, which is from the
Basic Storm program that outputs the result of calling `f` (from th expression
langiage).

A good avenue for further expansion is adding additional functionality to the
expression language. For example, adding a conditional (that checks for
zero/nonzero or positive/negative) can be implemented similarly to `print` as
below (the syntax is simplu `pick(<cond>, <nonzero>, <zero>)`. The code should
be added to `root/lang/expr/syntax.bnf`.

```
SAtom : "pick", "(", SExpr cond, ",", SExpr t, ",", SExpr f, ")" {
    return pattern(b) {
        if (${cond.transform(b)} != 0) {
	    ${t.transform(b)};
	} else {
	    ${f.transform(b)};
	}
    };
};
```

Then, one can change the program in `examples/expr-main/program.expr` to something like:

```
f(x, y) = pick(x, 5, 8)
```

As mentioned above, `pick` first evaluates its first parameter. If it is
nonzero, it evaluates to the second parameter. Otherwise it evaluates to the
third parameter.


To further illustrate using the name tree, it is also possible to implement the
ability to call functions in the name tree as follows. As before, add the code
to `root/lang/expr/syntax.bnf`.

```
SAtom[-10] : SName name, "(", SActuals actuals, ")" {
    return namedExpr(b, name.transform(), actuals.transform(b));
};
Actuals SActuals(Block b);
SActuals => Actuals() : ;
SActuals => Actuals() : SExpr(b) -> add - (, ",", SExpr(b) -> add)*;
```

The number in square brackets (i.e. `[-10]`) is a priority to disambiguate the
grammar. In this case, the text `print(10)` could either parse as the
built-in `print` or a generic call to some other function in Storm. The negative
priority ensures that the new rule has a lower priority than existing rules,
thereby ensuring that the built-in `print` is preferred.

We can then add a function to `examples/program.bs` like below:

```
Int call(Int x) {
    print("Called with x=${x}");
    return 10;
}
```

And use it from the expression language as follows:

```
f(x, y) = call(x)
```


### Section 7.2: Progvis

Note: If you are running in Podman, you need additional flags to allow Storm to
use the graphical session of the host system. If you do this, you will also see
some warnings from the UI framework (Gtk), either during startup or when using
the "open" dialog. This is because the proposed command blocks integration with
the desktop environment (e.g. blocking access to D-Bus disallows Gtk from
accessing the session bus for e.g. accessibility). Similarly, hardware
accelerated 2D rendering is blocked. The warnings do not affect the
functionality of Progvis.


This example illustrates the language-agnostic nature of the visualization tool
Progvis. The directory `examples/progvis` contains a program written in C and
Basic Storm (the C program calls Basic Storm). It can be launched as follows:

`./storm -f progvis.main -- examples/progvis/*`

(On Windows you may need to expand the `*` manually as the Windows shell does
not expand glob patterns:
`./storm -f progvis.main -- examples/progvis/progvis.bs examples/progvis/progvis.c`)

This launches Progvis and asks Progvis to load the program. Click the leftmost
button in the Thread 1 square a couple of times until Thread 2 is launched. Then
click the leftmost button in Thread 2 a couple of time until you reach the call
to `fill`. At this point the program executes code in both C and Basic Storm,
and the programs share data with each other.


### Live abilities of Storm (mentioned e.g. in Section 4.4 and Appendix C)

The paper mentions the live abilities of Storm. This example illustrates Storm's
abilities to update code while preserving program state. A part of this is what
the cited Active DSU paper describes.

The directory `examples/reload` contains `reload.bs`. It contains two strings,
`original` and `updated`. These strings contain the program text of two versions
of a program. The program itself is not very interesting, but it is worth noting
that the `updated` version of the program adds new variables to the class `Obj`,
new stack-allocated variables are added in `main`, and that more code is added
after the loop in `main`.


The driver program (i.e. outside the strings), has its own `main`. This function
creates a "virtual" filesystem that contains the text as a file `program.bs`. It
then creates a package that loads code from the virtual file system, and uses
the name tree to find the `main` function of the loaded code (implemented in
`start`).

After it calls the `main` function of the loaded program, it waits for 2
seconds, updates the source code and finally asks the system to reload the
program. At this point the program we are updating is likely sleeping inside
`printStatus`, which means that the update process needs to update both the heap
(to add members to `Obj`) and the stack frame for `main`.

After the update finished, we wait for the updated program to finish and then
terminate.

This can be executed as: `./storm examples/reload`

This typically produces the following output:

```
Status: 1, 0, 10
Status: 2, 0, 20
Status: 3, 0, 30
Status: 4, 0, 40
-- Reloading --
Status: 6, 4, 60 110
Status: 7, 6, 70 115
Status: 8, 8, 80 120
Status: 9, 10, 90 125
Done, state of the object is: { a: 90, b: 125 }, z is 5
```

In particular, note that the state is preserved across the reload.

It is worth noting that there are limitations in the reload process, and that
the experience is not entirely polished. See more details in Section 4.4 in the
paper.


Dockerfile
----------

Below is the Dockerfile used to build the container. It is provided both to give
more details about the environment, but also to allow building a container for
arm64 if desired (in that case, replace `storm_mps_amd64.tar.gz` with
`storm_mps_arm64.tar.gz`. Note that we are unable to test such a container, so
even though such a container should work, unforeseen issues may occur.

```
FROM docker.io/debian:forky-slim

RUN apt-get update && apt-get -y install libgtk-3-0t64 libgl1 libegl1 libopenal1 nano
RUN mkdir /artifact
ADD storm_mps_amd64.tar.gz /artifact
WORKDIR /artifact
```
