## Text
### Python Built-ins and Modules
#### String - `str`
  > Can be represented using `'str'`, `"str"`, `"""multi line str"""`, 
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
    - String slice
      ```python
      smp_index = uname.index('SMP')                    # index location for SMP
      uname[smp_index:]
      uname[:smp_index]
      ```
    - `startswith()` and `endswith()`
      ```python
      some_string = "start something and end that thing"
      some_string.startswith("start")
      some_string.endswith("thing")
      some_string[:len("start")] == "start"       # starts with replacement hack
      some_string[-len("thing"):] == "thing"        # ends with replacement hack
      ```
    - `lstrip()`, `rstrip()`, and `strip()`
      ```python
      spacious_string = "\n\t Some Non-Spacious Text\n \t\r"
      spacious_string                # Out: '\n\t Some Non-Spacious Text\n \t\r'
      print spacious_string
      spacious_string.lstrip()       # Out: 'Some Non-Spacious Text\n \t\r'
      print spacious_string.lstrip()
      spacious_string.rstrip()       # Out: '\n\t Some Non-Spacious Text'
      print spacious_string.rstrip()
      spacious_string.strip()        # Out:  'Some Non-Spacious Text'
      print spacious_string.strip()
      xml_tag = "<some_tag>"           # Strip cat remove anything you tell them  
      xml_tag.lstrip("<")                                     # Out: 'some_tag>'
      xml_tag.rstrip(">")                                     # Out: '<some_tag'
      xml_tag.strip("<").strip(">")                           # Out: 'some_tag'
      xml_tag.strip("<>")                                     # Out: 'some_tag'

      gt_lt_str = "<><><>gt ls str<><><>"
      gt_lt_str.strip("<>")                                   # Out: 'gt ls str'
      gt_lt_str.strip("><")                                   # Out: 'gt ls str'
      foo_str = "<fooooooo>blah<foo>"
      foo_str.strip('<foo>')     # strips "<", "f", "o" in any order Out: 'blah'
      ```
    - `upper()` and `lower()`
      ```python
      mixed_case_string = "VOrpal BUnny"
      mixed_case_string.lower()
      mixed_case_string.upper()
      ```
    - `split()`
      ```python
      comma_delim_string = "pos1,pos2,pso3"
      pipe_delim_string = "pipepos1|pipepos2|pipepos3"
      comma_delim_string.split(',')
      pipe_delim_string.split('|')

      multi_delim_string = "pos1XXXpos2XXXpos3"
      multi_delim_string.split("XXX") # ['pos1', 'pos2', 'pos3']
      multi_delim_string.split("XX")  # ['pos1', 'Xpos2', 'Xpos3']
      multi_delim_string.split("X")   # ['pos1', '', '', 'pos2', '', '', 'pos3']

      two_filed_string = "1234, something, something"
      two_filed_string.split(",",1)   # ['1234', ' something, something']
      multiline_string = """This
      is
      a multiline
      piece of 
      text"""
      multiline_string.splitlines()   # splits line wise instead of space
      ```
    - `join()`
      ```python
      some_list = ['one', 'two', 'three', 'four']
      ','.join(some_list)            # Out: 'one,two,three,four'
      ```
    - `replace()`
      ```python
      replacable_string = "nation with national interest"
      replacable_string.replace('nation', 'nut')    # 'nut with nutal interest'
      ```
  - Unicode strings
    ```python
    unicode_string = u'abc_\u03a0\u03a3\u03a9_\u0414\u0424\u042F'
    print unicode_string.encode('utf-8')
    ```
#### Regular expression - `re`
  ```python
  import re
  re_string = "{{(.*?)}}"                      # Basic usage regular expression
  some_string = "this is a string with {{words}} embedded in\
    {{curly brackets}} to show an {{example}} of {{regular expression}}"
  for match in re.findall(re_string, some_string):              
    print "MATCH->", match
  re_obj = re.compile("{{(.*?)}}")                           # Compiled pattern 
  for match in re_obj.findall(some_string):
    print "MATCH->", match  
  ```
  - Compiled version performances better then basic usage
    ```python
    import re_loop_nocompile
    timeit -n 5 re_loop_nocompile.run_re()

    import re_loop_compile
    timeit -n 5 re_loop_compile.run_re()
    ```
    ```bash
    time python2 re_loop_nocompile.py
    time python2 re_loop_compile.py
    ```
  - [Raw strings and regular expressions](
    https://docs.python.org/2.7/library/re.html)
    > `\b` word boundaries, `\d` digits, and `\w` alpha numeric characters.
    ```python
    import re
    raw_pattern = r'\b[a-z]+\b'
    non_raw_pattern = '\b[a-z]+\b'
    some_string = 'a few little words'
    re.findall(raw_pattern, some_string)      # ['a', 'few', 'little', 'words']
    re.findall(non_raw_pattern, some_string)  # []

    some_other_string = 'a few \blittle\b words'
    re.findall(non_raw_pattern, some_other_string)         # ['\x08little\x08']
    ```
  - Regular expression functions used often `findall()`, `finditer()`, `match()`
    and `search()`. Also `split()` and `sub()` are used.
    - `findall()` without group in re, returns list of strings.
    ```python
    import re
    re_obj = re.compile(r'\bt.*?e\b') # .*? matched every thing including space  
    re_obj.findall("time tame tune tint tire") 
                                   # Out: ['time', 'tame', 'tune', 'tint tire'] 
    re_obj = re.compile(r'\bt\w*e\b')   # \w matched alpha numeric [a-zA-Z0-9_]
    re_obj.findall("time tame tune tint tire") 
                                        # Out: ['time', 'tame', 'tune', 'tire']
    ```  
    - `findall()` with grouped group.
    ```python
    import re
    re_obj = re.compile(r"""(A\W+\b(big|small)\b\W+\b
    (brown|purple)\b\W+\b(cow|dog)\b\W+\b(ran|jumped)\b\W+\b
    (to|down)\b\W+\b(the)\b\W+\b(street|moon).*?\.)""", re.VERBOSE)
    re_obj.findall('A big brown dog ran down the street. \
    A small purple cow jumped to the moon.') 
    ```
    - `finditer()`
    ```python
    re_iter = re_obj.finditer('A big brown dog ran down the street. \
    A small purple cow jumped to the moon.')
    re_iter
    for item in re_iter:
      print item
      print item.groups()
    ```
    - `match()` and `search()`
    ```python
    import re
    re_obj = re.compile('FOO')
    search_string = ' FOO'
    re_obj.search(search_string)                # <_sre.SRE_Match at 0x4df3c60>
    re_obj.match(search_string)                 # null
    re_obj.search(search_string, pos=1)         # <_sre.SRE_Match at 0x5180308> 
    re_obj.search(search_string, pos=1)         # <_sre.SRE_Match at 0x5180168>
    re_obj.search(search_string, pos=1, endpos=3)
    re_obj.match(search_string, pos=1, endpos=3)
    ```

### Log Parsing
### ElementTree
### Summary