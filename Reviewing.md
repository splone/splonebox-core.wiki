What to know for using git
---------------------------

* We use feature branches named `YYYY-MM-<dev>-<feature>` where <dev> is the developer and <feature> a string describing the feature implemented.
* Keep branches clean and short. They should only cover ONE semantic aspect.
* Keep commits clean and short. Like branches, each commit should cover ONE semantic aspect.
* If a commit has to be reverted, do not recommit the old changes. Instead use `git revert`.
* There are slides that give an introduction to our git policy. Just ask.

---

What to know for merging
------------------------

* In order to get something merged into `master`, you must ask a developer to review your code. After reviewing and discussing your code, it can be merged. There should be no I-need-this-to-be-done-fast-so-I-review-myself-and-merge-it-quickly-shit. It is totally ok, if reviewing takes some time. Keep in mind, that the reviewer needs to understand your code.
* see [[Coding Conventions]].

---

Typical reviewing process
---------------------------

### workflow

0. `git pull` and checkout the branch to review.
1. Check for typical issues, discussed in the [CERT Secure Coding Style](https://www.securecoding.cert.org/confluence/display/c/SEI+CERT+C+Coding+Standard) (mem handling, if conditions). Maybe we should list some more examples. This step is important, so be pedantic!
2. build with `make EXTRA_FLAGS="-DCLANG_ADDRESS_SANITIZER=ON -DCLANG_ANALYZER=ON"` (and [other sanatizer](https://gitlab.splone.com/splonebox/core/wikis/buildingsplonebox#build-with-clang-address-sanitizermemory-sanitizerthread-sanitizer))
4. read output and check for warnings and errors. In the best case, there are no warnings and errors. 
5. Every test must succeed before merging into `master`.

### tools

* valgrind
* flawfinder