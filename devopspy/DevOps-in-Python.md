# DevOps in Python 
  Infrastructure as Python - _Moshe Zadka_

## Chapter 1: Installing Python 
- 1.1 OS Packages
  ```bash
  sudo add-apt-repository ppa:deadsnakes/ppa
  sudo apt update
  ``` 
- 1.2 Using Pyenv
  ```
  curl https://pyenv.run | bash
  ```
- 1.3 Building Python from Source 
- 1.4 PyPy 
- 1.5 Anaconda 
- 1.6 Summary

## Chapter 2: Packaging 
- 2.1 Pip
  ```sh
  pip install --upgrade pip  # Upgrade pip
  sudo pip install   # global install
  pip install --user # install to our user ares
  pip install package-name==<version> # install explicit versions 
  # Requirements file
  pip install --requirements
  pip install -r
  pip install -e .
  pip freeze > requirements.txt
  ``` 
- 2.2 Virtual Environments 
  ```
  python3 -m venv <dest>
  ```
- 2.3 Setup and Wheels 
  ```
  setup.py
  my_special_package/
    __init__.py
    another_module.py
    tests/
        test_another_module.py
  ```
  ```py
  # setup.py
  import setuptools
  setuptools.setup(
      name='my_special_package',
      packages=setuptools.find_packages(),
  )
  ```
- 2.4 Tox 
- 2.5 Pipenv and Poetry 
- 2.5.1 Poetry 
  ```sh
  # Install poetry
  python3 -m venv ~/.venvs/poetry
  ~/.venvs/poetry/bin/pip install poetry
  alias poetry=~/.venvs/poetry/bin/poetry
  ```
  ```sh
  mkdir useful
  cd useful
  python3 -m venv build/useful
  source build/useful/bin/activate
  # in useful env
  poerty init
  poetry add termcolor
  mkdir useful
  touch useful/__init__.py
  cat > useful/__main__.py
  import termcolor
  print(termcolor.colored("Hello","red"))

  python -m useful
  poetry build
  ls dist/
  ```
- 2.5.2 Pipenv 
- 2.6 DevPI 
  ```sh
  # install & start devpi
  python3 -m venv ~/.venvs/devpi
  source ~/.venvs/devpi/bin/activate
  pip install devpi-server
  devpi-init
  devpi-start
  ```
  ```sh
  # using devpi server
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -i http://localhost:3141 httpie glom
  pip install -i http://localhost:3141/root/pypi/+simple/ httpie glom
  http --body https://httpbin.org/get | glom '{"url":"url"}'
  ```
- 2.7 Pex and Shiv 
- 2.7.1 Pex 
- 2.7.2 Shiv 
- 2.8 XAR 
- 2.9 Summary

## Chapter 3: Interactive Usage 
- 3.1 Native Console 
  ```py
  import os
  os.path.isfile(os.path.expanduser("~/.bashrc"))

  import requests
  requests.get("http://en.wikipedia.org")
  # in console the _ variable will have the value of the last expression statement evaluated
  a=_
  a.text[:50]
  ```
- 3.2 The Code Module
  ```py
  import code
  code.interact(banner="Welcome to the special interpreter", local=dict(special=[1,2,3]))
  ```
- 3.3 ptpython 
- 3.4 IPython 
- 3.5 Jupyter Lab 
- 3.6 Summary

## Chapter 4: OS Automation 
4.1 Files 
4.2 Processes 
4.3 Networking 
4.4 Summary

Chapter 5: Testing 
5.1 Unit Testing 
5.2 Mocks, Stubs, and Fakes 
5.3 Testing Files 
5.4 Testing Processes 
5.5 Testing Networking 

Chapter 6: Text Manipulation 
6.1 Bytes, Strings, and Unicode 
6.2 Strings 
6.3 Regular Expressions 
6.4 JSON 
6.5 CSV 
6.6 Summary 

Chapter 7: Requests 
7.1 Sessions 
7.2 REST 
7.3 Security 
7.4 Authentication 
7.5 Summary 

Chapter 8: Cryptography 
8.1 Fernet 
8.2 PyNaCl 
8.3 Passlib 
8.4 TLS Certificates 
8.5 Summary 

Chapter 9: Paramiko 
9.1 SSH Security 
9.2 Client Keys 
9.3 Host Identity 
9.4 Connecting 
9.5 Running Commands 
9.6 Emulating Shells 
9.7 Remote Files 
9.7.1 Metadata Management 
9.7.2 Upload 
9.7.3 Download 
9.8 Summary 

Chapter 10: Salt Stack 
10.1 Salt Basics 
10.2 Salt Concepts 
10.3 Salt Formats 
10.4 Salt Extensions 
10.4.1 States 
10.4.2 Execution 
10.4.3 Utility 
10.4.4 Extra Third-Party Dependencies 
10.5 Summary 

Chapter 11: Ansible 
11.1 Ansible Basics 
11.2 Ansible Concepts 
11.3 Ansible Extensions 
11.4 Summary 

Chapter 12: Docker 
12.1 Image Building 
12.2 Running 
12.3 Image Management 
12.4 Summary 

Chapter 13: Amazon Web Services 
13.1 Security 
13.1.1 Configuring Access Keys 
13.1.2 Creating Short-Term Tokens 
13.2 Elastic Computing Cloud (EC2) 
13.2.1 Regions 
13.2.2 Amazon Machine Images 
13.2.3 SSH Keys 
13.2.4 Bringing Up Machines 
13.2.5 Securely Logging In 
13.2.6 Building Images 
13.3 Simple Storage Service (S3) 
13.3.1 Managing Buckets 
13.4 Summary