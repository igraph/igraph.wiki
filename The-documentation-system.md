The documentation uses a Doxygen-like syntax but is extracted with a custom processor. This is implemented in `doc/doxrox.py` and `doc/c-docbook.re`, with the latter containing regexes and replacement rules. Most changes can be made by editing the regex file.

 - **Warnings:** The regexes can be fragile, edit with great care!
 - Regexes use [Python's verbose mode](https://docs.python.org/3/library/re.html#re.VERBOSE), which means that spaces in patterns are ignores, except in special cases such as character classes. Use `\s` instead of spaces!

