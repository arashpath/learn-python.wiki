## 01 Introduction

### Why Python?
- Nested Loop for all combination of 1,2 and a,b
  - Bash
  ```bash
  #!/bin/bash
  for x in 1 2; do
    for y in a b; do 
      echo "$x $y"
    done
  done
  ```
  - Perl
  ```perl
  #!/usr/bin/perl
  foreach $x ('1', '2') {
    foreach $y ('a','b') {
      print "$a $b\n";
    }
  }
  ```
  - Python
  ```python
  #!/usr/bin/env python
  for x in [1, 2]:
    for y in ['a', 'b']:
      print a, b
  ```
- The Zen of Python by Tim
  `import this`  
### Motivation
### The Basics
- `print "I can program in Python"`
### Executing Statements in Python
  ```python
  import subprocess
  subprocess.call(["ls","-l","/tmp/"])
  ``` 
### Using Functions in Python
  ```python
  def pyfunc():
    print "Hello function"
  for i in range(5):
    pyfunc()
  ```
### Reusing Code with the Import Statement
  ```python
  import pysysinfo
  from pysysinfo_func import disk_func
  ```