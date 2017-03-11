## 1、首先安装virtualenv，比如安装目录为
/Users/jack/Downloads/virtualenv-15.1.0/pythontest/bin
## 2、注意对virtualenv-15.1.0及其子目录要有777权限，需要用root用户赋权限
## 3、确认已经安装pip

```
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
```
## 4、利用pip安装scrapy
pip install Scrapy

然后出现：

    100% |████████████████████████████████| 3.0MB 69kB/s 

    100% |████████████████████████████████| 235kB 11kB/s 
。。。。。
。。。。。
## 5、确认是否安装成功
```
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
```