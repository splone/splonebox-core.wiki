## At A Glance
We're trying to be compliant to the [FreeBSD coding style](https://www.freebsd.org/cgi/man.cgi?query=style&sektion=9). However, we have some rules that differ. In addition to that, we use the [CERT Secure Coding Standard](https://www.securecoding.cert.org/confluence/display/c/SEI+CERT+C+Coding+Standard).

* [CERT Secure Coding Style](https://www.securecoding.cert.org/confluence/display/c/SEI+CERT+C+Coding+Standard)
* [FreeBSD Coding Style](https://www.freebsd.org/cgi/man.cgi?query=style&sektion=9)

## Details

* two spaces indentation
* 80 Characters per line.
* Only use multi line comments like `/* foo */`. Please do not use `//`.
* use `char *foo` instead of `char * foo` or `char* foo`
* Use the `string` typedef in `sb-common.h` instead of `char *`.
  To convert a `char *` into a string, use can the helper functions
  `cstring_to_string` or `cstring_copy_string`.
* We use the following style for function definitions (differs from the
  FreeBSD style). Here, the return value is on the same line like the
  rest. This makes the code better grep-able.

having the return value in the same line makes it grep-able:
```C
int foo (int x)
{
  /* Some code */
}
```
* Do not log from "helper"-code. Only log from main code.
* Use "goto" for cleaning up, and only use it for that. i.e. you may
  only jump to the end of a function, and little else. Never jump
  backwards!"
* Refrain from large if-then-else-blocks:

Where possible replace

```C
if (cond) {
  /* large
   * code
   * block
   */
} else {
  return;
}
```
with

```C
if (!cond)
  return

/* large
 * code
 * block
 */
```

* Do not nest your code. Usually more than two levels of indentation are
  not needed. Consider rewriting your code.

Bad:

```C
int i=0;
if (cond) {
  if (cond2)
    i=2;
  else
    i=1
} else {
  i=3;
}
```

Better

```C
if (!cond)
  i=3;
else if (cond2)
  i=2;
else
  i=1
}
```

* Use the MALLOC macros and friends. They provide proper mem allocation
  and casting. One sentence concerning casting. Casting the return value
  of malloc prevents implicit conversion errors.

```C
struct foo {
  int i;
  double d;
}

struct bar {
  int i;
  double d;
  char c[5];
}

bar *bptr;

bptr = malloc(sizeof(struct foo)); /* problem */

```

An explicit cast now provides an improvement, since the following
assignment is invalid to the compiler.

```C
bptr = (struct foo *)malloc(sizeof(struct foo)); /* compiler detects error */
```

* Errors should be indicated (e.g. via return value) by using the error.h
  error numbers.
* In public API calls all input must be checked. There is no excuse. In
  non-public calls, it makes sense to check for coding errors by using assert().
  However, do not use assert() for checks of runtime errors.


