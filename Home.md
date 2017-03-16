windows安装

下载win_ssbc

解压到D盘根目录改名为ssbc

安装python

https://www.python.org/downloads/windows/

安装pip

下载pip的安装包[get-pip.py](https://bootstrap.pypa.io/get-pip.py)

在get-pip.py所在的目录下运行

`python get-pip.py `

安装ssbc所需模块

`pip install pygeoip`

`pip install -r requirements.txt`

下载安装MySQL-python 1.2.5和oursql 0.9.3.1

下载地址http://www.lfd.uci.edu/~gohlke/pythonlibs/

然后执行命令

`pip install MySQL_python-1.2.5-cp27-none-win32.whl`

`pip install oursql-0.9.3.1-cp27-none-win32.whl`

添加环境变量C:\Python27\Lib\site-packages\django

安装数据

我测试的是mysql根据个人需求，应该mariadb也行我未做测试
创建数据库`ssbc`

web设置

`python manage.py makemigrations`

`python manage.py migrate`

`python manage.py createsuperuser`//输入用户名邮箱密码确认密码（创建管理账号）

配置Sphinx

下载地址http://sphinxsearch.com/downloads/release/
解压到C:\sphinx复制sphinx.conf到此目录记得修改密码

创建目录D:\ssbc\data\bt\index\db和D:\ssbc\data\bt\index\binlog

打开命令行跳转到C:\sphinx\bin目录执行

`indexer -c c:\sphinx\sphinx.conf --all`

`searchd --config  c:\sphinx\sphinx.conf `

再打开一个cmd窗口跳转到d:\ssbc目录执行

`python manage.py runserver 0.0.0.0:80`//启动web

打开IE输入http://127.0.0.1看网站是否能正常访问，正常则CTRL+C停止

开启爬虫

打开一个cmd窗口跳转到d:\ssbc\workers

执行

`python simdht_worker.py`

执行

`python index_worker.py`//sphinx索引

爬一段时间就停止的问题修改mysql数据库配置文件添加经测试运行十多天未停止

`wait_timeout=2880000
 interactive_timeout = 2880000
 max_allowed_packet = 512M`

参考了大侠的文章https://www.ccer.me/2017/01/02/596