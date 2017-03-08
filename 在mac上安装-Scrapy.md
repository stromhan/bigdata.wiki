1、首先安装virtualenv，比如安装目录为
/Users/jack/Downloads/virtualenv-15.1.0/pythontest/bin
2、注意对virtualenv-15.1.0及其子目录要有777权限，需要用root用户赋权限
3、确认已经安装pip

(pythontest) jack:bin jack$ ls -l /Users/jack/Downloads/virtualenv-15.1.0/pythontest/bin
total 200
-rw-r--r--  1 root  staff   2109  2  5 22:35 activate
-rw-r--r--  1 root  staff   1051  2  5 22:35 activate.csh
-rw-r--r--  1 root  staff   2205  2  5 22:35 activate.fish
-rw-r--r--  1 root  staff   1137  2  5 22:35 activate_this.py
-rwxr-xr-x  1 root  staff    279  2  5 22:35 easy_install
-rwxr-xr-x  1 root  staff    279  2  5 22:35 easy_install-2.7
-rwxr-xr-x  1 root  staff    251  2  5 22:35 pip
-rwxr-xr-x  1 root  staff    251  2  5 22:35 pip2
-rwxr-xr-x  1 root  staff    251  2  5 22:35 pip2.7
-rwxr-xr-x  1 root  staff  42704  2  5 22:35 python
-rwxr-xr-x  1 root  staff   2368  2  5 22:35 python-config
lrwxr-xr-x  1 root  staff      6  2  5 22:35 python2 -> python
lrwxr-xr-x  1 root  staff      6  2  5 22:35 python2.7 -> python
-rwxr-xr-x  1 root  staff    422  2 19 18:16 scrapy
-rwxr-xr-x  1 root  staff    258  2  5 22:35 wheel
4、利用pip安装scrapy
pip install Scrapy

然后出现：
(pythontest) jack:bin jack$ pip install Scrapy
Requirement already satisfied: Scrapy in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/Scrapy-1.3.2-py2.7.egg
Collecting Twisted>=13.1.0 (from Scrapy)
  Downloading Twisted-17.1.0.tar.bz2 (3.0MB)
    100% |████████████████████████████████| 3.0MB 69kB/s 
Collecting w3lib>=1.15.0 (from Scrapy)
  Downloading w3lib-1.17.0-py2.py3-none-any.whl
Collecting queuelib (from Scrapy)
  Downloading queuelib-1.4.2-py2.py3-none-any.whl
Collecting lxml (from Scrapy)
  Downloading lxml-3.7.3.tar.gz (3.8MB)
    100% |████████████████████████████████| 3.8MB 4.2kB/s 
Requirement already satisfied: pyOpenSSL in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/pyOpenSSL-16.2.0-py2.7.egg (from Scrapy)
Requirement already satisfied: cssselect>=0.9 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/cssselect-1.0.1-py2.7.egg (from Scrapy)
Requirement already satisfied: six>=1.5.2 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages (from Scrapy)
Requirement already satisfied: parsel>=1.1 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/parsel-1.1.0-py2.7.egg (from Scrapy)
Requirement already satisfied: PyDispatcher>=2.0.5 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/PyDispatcher-2.0.5-py2.7.egg (from Scrapy)
Requirement already satisfied: service_identity in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages/service_identity-16.0.0-py2.7.egg (from Scrapy)
Collecting zope.interface>=3.6.0 (from Twisted>=13.1.0->Scrapy)
  Downloading zope.interface-4.3.3-cp27-cp27m-macosx_10_11_x86_64.whl (135kB)
    100% |████████████████████████████████| 143kB 20kB/s 
Collecting constantly>=15.1 (from Twisted>=13.1.0->Scrapy)
  Downloading constantly-15.1.0-py2.py3-none-any.whl
Collecting incremental>=16.10.1 (from Twisted>=13.1.0->Scrapy)
  Downloading incremental-16.10.1-py2.py3-none-any.whl
Collecting Automat>=0.3.0 (from Twisted>=13.1.0->Scrapy)
  Downloading Automat-0.5.0-py2.py3-none-any.whl
Collecting cryptography>=1.3.4 (from pyOpenSSL->Scrapy)
  Downloading cryptography-1.7.2-cp27-cp27m-macosx_10_6_intel.whl (1.4MB)
    100% |████████████████████████████████| 1.4MB 8.7kB/s 
Collecting attrs (from service_identity->Scrapy)
  Downloading attrs-16.3.0-py2.py3-none-any.whl
Collecting pyasn1 (from service_identity->Scrapy)
  Downloading pyasn1-0.2.3-py2.py3-none-any.whl (53kB)
    100% |████████████████████████████████| 61kB 11kB/s 
Collecting pyasn1-modules (from service_identity->Scrapy)
  Downloading pyasn1_modules-0.0.8-py2.py3-none-any.whl
Requirement already satisfied: setuptools in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages (from zope.interface>=3.6.0->Twisted>=13.1.0->Scrapy)
Collecting idna>=2.0 (from cryptography>=1.3.4->pyOpenSSL->Scrapy)
  Downloading idna-2.4-py2.py3-none-any.whl (55kB)
    100% |████████████████████████████████| 61kB 15kB/s 
Collecting ipaddress (from cryptography>=1.3.4->pyOpenSSL->Scrapy)
  Downloading ipaddress-1.0.18-py2-none-any.whl
Collecting enum34 (from cryptography>=1.3.4->pyOpenSSL->Scrapy)
  Downloading enum34-1.1.6-py2-none-any.whl
Collecting cffi>=1.4.1 (from cryptography>=1.3.4->pyOpenSSL->Scrapy)
  Downloading cffi-1.9.1-cp27-cp27m-macosx_10_10_intel.whl (214kB)
    100% |████████████████████████████████| 215kB 15kB/s 
Requirement already satisfied: packaging>=16.8 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages (from setuptools->zope.interface>=3.6.0->Twisted>=13.1.0->Scrapy)
Requirement already satisfied: appdirs>=1.4.0 in /Users/jack/Downloads/virtualenv-15.1.0/pythontest/lib/python2.7/site-packages (from setuptools->zope.interface>=3.6.0->Twisted>=13.1.0->Scrapy)
Collecting pycparser (from cffi>=1.4.1->cryptography>=1.3.4->pyOpenSSL->Scrapy)
  Downloading pycparser-2.17.tar.gz (231kB)
    100% |████████████████████████████████| 235kB 11kB/s 
。。。。。
。。。。。
5、确认是否安装成功
(pythontest) jack:bin jack$ scrapy
Scrapy 1.3.2 - no active project

Usage:
  scrapy <command> [options] [args]

Available commands:
  bench         Run quick benchmark test
  commands      
  fetch         Fetch a URL using the Scrapy downloader
  genspider     Generate new spider using pre-defined templates
  runspider     Run a self-contained spider (without creating a project)
  settings      Get settings values
  shell         Interactive scraping console
  startproject  Create new project
  version       Print Scrapy version
  view          Open URL in browser, as seen by Scrapy

  [ more ]      More commands available when run from project directory

Use "scrapy <command> -h" to see more info about a command