## Text
### Python Built-ins and Modules
  - **str**: Can be represented using `'str'`, `"str"`, `"""multi line str"""`, 
  `'''multi line str'''`

    | Sequence | Interpreted as |
    |----------|----------------|
    |\newline | Ignored |
    |\\ | Backslash |
    |\' | Single quote |
    |\” | Double quote |
    |\a | ASCII Bell |
    |\b | ASCII backspace |
    |\f | ASCII form feed |
    |\n | ASCII line feed |
    |\N{name} | Named character in Unicode database (Unicode strings only) |
    |\r | ASCII carriage return |
    |\t | ASCII horizontal tab |
    |\uxxxx | Character with 16-bit hex value xxxx (Unicode only) |
    |\Uxxxxxxxx  | Character with 32-bit hex value xxxx (Unicode only) |
    |\v | ASCII vertical tab |
    |\ooo | Character with octal value oo |
    |\xhh | Character with hex value hh |
  - Built-in methods for str data extraction
    - Get `uname` Output
      ```python
      import subprocess
      res = subprocess.Popen(['uname', '-sv'], stdout=subprocess.PIPE)
      uname = res.stdout.read().strip()
      ```
    - `in` and `not in`
      ```python
      'Linux' in uname                        # returns True is Linux is present
      'MSYS_NT' not in uname            # returns True if MSYS_NT is not present
      ```
    - `find()` and `index()`
      ```python
      uname.index('Linux')      # returns 0 on Linux, else exceptions.ValueError
      uname.find('MSYS_NT')                       # returns 0 if present else -1
      ```
### Log Parsing
### ElementTree
### Summary