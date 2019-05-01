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
### Motivation
### The Basics
### Executing Statements in Python
### Using Functions in Python
### Reusing Code with the Import Statement