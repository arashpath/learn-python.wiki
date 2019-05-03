## IPython
### Installing IPython
- For Python3
  `pip3 install --upgrade pip`
  `pip3 install jupyter`
- For Python2
  `pip install --upgrade pip`
  `pip install jupyter`
### Basic Concepts
  - Interacting with IPython
    > Print statement use the "unofficial" string representation, while
      the bare variable names use the "official" string representation.
      This distinction is important when dealing with custom classes.
    1. ```python
       class DoubleRep(object):
         def __str__(self):
             return "Hi, I'm a __str__"
         def __repr__(self):
             return "Hi, I'm a __repr__"
       ```
    2. `dr = DoubleRep()`
    3. `print dr`
    4. `dr`
    5. `print In`
    6. `type(In)`  #list
    7. `type(Out)` #dict
  - Tab Completion
    ```python
    import rlcompleter, readline
    readline.parse_and_bind('tab: complete')
    ```
  - MagicEdit
  - Configuring IPython `ipy_user_conf.py`
    ```bash 
    jupyter notebook --generate-config
    vim ~/.jupyter/jupyter_notebook_config.py
    ```
### Help with Magic Functions
  - `lsmagic`, `%<TAB>`, `%page`, `%quickref`
### Unix Shell
  - alias:
    > `%l` to represent rest of the line 
    `alias achoo echo "|%l|"` ; `achoo some args`
    > `%s` substitution string, to insert different parameters through command
    `alias achoo echo first: "|%s|", second: "|%s|"` ; `achoo foo bar`
  - Shell Execute
    > use `!` in front to execute shell command, pass variable using `$`
    `user = 'pr'` ; `process = 'bash'` ; `!ps aux | grep $user | grep $process`
  - rehash
  - cd
    - `cd -b t` # bookmark
    - `cd -0` #cd history 
  - bookmark
    - `bookmark -l` #list bookmarks
    - `cd /tmp` ; `bookmark t`
    - `bookmark ulb /usr/local/bin`
    - `bookmark -r`
    - `bookmark -l`
  - `dhist` # directory history
  - `pwd`   # print working directory 
  - String Processing
    - `ps = !ps aux` ; `ps.fields(0,1,10).grep('root', prune=True)`
### Information Gathering
  - `page` : Similar to less cmd, use `-r` avoid pretty print
  - `pdef` : prints the definition headers of the function
  - `pdoc` : print docstring of the function
  - `pfile` : will run the file that contains an object through pager
  - `pinfo` : provides info such as type, base class, namespace, and docstring.
  - `psource` : shows source code of the element you define
  - `psearch` : look for python object by name. ( `psearch os.l*` ~ `os.l*?` )
  - `who` : list all interactive object (e.g. `who_ls`, `who_ls int`, `whos`)
  - `hist` : History ( <CTRL-r>, `hist`, `hist -n`, `hist -g`, `hist -no` )
### Automation and Shortcuts
  - **alias**: can also be used to automate tasks.
  - **macro**: define a block of code for inline execution with code later.
    1. `dirlist = []`
    2. ```python
       # Defining a block of code
       for f in dirlist:
           print "working on", f
           print "done with", f
           print "moving %s to %s.done" %(f,f)
           print "*" * 40
       ```
    3. `macro procdir 2` # assigning a macro to the block of code.
    4. `dirlist = ['a.txt', 'b.txt', 'c.txt']`
    5. `procdir`
  - **store**: macros and variables can be made persistance.
  - **reset**: deletes all variables from the interactive namespace.
  - **run**: execute a specific file in IPython
    - `-n` behaves as imported i.e. module's `__name__` variable is set to it's 
    own name instead of main `__main__`.
    - `-i` run module in current namespace with access to all defined variables.
    - `-e` ignore sys.exit() and SystemExit exceptions
    - `-t` print information about time taken
    - `-d` run in Python debugger (pdb)
    - `-p` runs under in Python profiler
  - **save**: save specified input line to a file.
  - **rep**: use last result on input line
### Summary