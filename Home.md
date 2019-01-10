网络爬虫是一种**按照一定的规则**，自动地**抓取万维网信息**的程序或者脚本。


<!-- vim-markdown-toc GFM -->

* [1 6 行代码爬虫](#1-6-行代码爬虫)
* [2 基础爬虫架构五大模块](#2-基础爬虫架构五大模块)
    * [2.1 URL 管理器](#21-url-管理器)
        * [2.1.1 单进程单线程实现](#211-单进程单线程实现)
        * [2.1.2 多线程实现](#212-多线程实现)
* [3 相关实现](#3-相关实现)
    * [3.1 通过配置文件共享全局变量](#31-通过配置文件共享全局变量)
    * [3.2 python 中全局变量、局部变量、类变量、实例变量简析](#32-python-中全局变量局部变量类变量实例变量简析)
    * [3.3 尽量不要用 Magic Number](#33-尽量不要用-magic-number)

<!-- vim-markdown-toc -->

## 1 6 行代码爬虫
```
import requests
from lxml import html
url='https://movie.douban.com/' #需要爬数据的网址
page=requests.Session().get(url)
tree=html.fromstring(page.text)
result=tree.xpath('//td[@class="title"]//a/text()') #获取需要的数据
```
## 2 基础爬虫架构五大模块
> * 爬虫调度器：负责统筹其他四个模块的协调工作
> * URL 管理器：管理 URL 链接，维持已经爬取的 URL 集合和未爬取的 URL 集合，提供新的 URL 链接接口
> * HTML 下载器： 用于从 URL 管理器中获取未爬虫的 URL 链接并下载 HTML 网页
> * HTML 解析器：从 HTML 下载器中获取已经下载的 HTML 网页，并从中解析出新的 URL 链接交给 URL 管理器
> * 数据存储器：用于将 HTML 解析器解析出来的数据通过文件或者数据库形式储存起来
### 2.1 URL 管理器
#### 2.1.1 单进程单线程实现

单进程单线程实现时可以设置两个变量，主要包括两个变量，一个是已经爬取的集合，一个是未爬取。python 中的 set 类型用于去重复功能，防止链接重复，出现死循环。是开发必备的功能。set 其实是一个集合的。除了两个集合外，还需提供其他接口：
> * 有待取的 URL，has_new_url()。
> * 添加新的 URL 到未爬取集合中，add_new_url(url),add_new_urls(urls)
> * 获取一个未爬取的 URL，get_new_url()
> * 获取未爬取和已爬取的集合大小，new_url_size()、old_url_size()

#### 2.1.2 多线程实现

> * 未爬取集合使用队列 queue.Queue
> * 已派去集合使用 set

注意点：

判断网页是否已爬取和添加到未爬取队列的两个操作应该是原子操作

## 3 相关实现

### 3.1 通过配置文件共享全局变量

在使用 Python 编写的应用的过程中，有时会遇到多个文件之间传递同一个全局变量的情况，此时通过配置文件定义全局变量是一个比较好的选择。

首先配置 config.py 模块，config 需要设置 get_xxx 和 set_xxx 的方法提供对外的接口。
```
config.py

class global_var:
    '''需要定义全局变量的放在这里，最好定义一个初始值'''
    name = 'my_name'
# 对于每个全局变量，都需要定义 get_value 和 set_value 接口
def set_name(name):
    global_var.name = name
def get_name():
    return global_var.name

```
```
test.py

import config
# 引用全局变量
name = config.get_name()
# 修改全局变量
config.set_name('new_name')
# 查看修改后的全局变量
print(config.get_name())
```
注意：
> * 1. import 配置文件时，不要 `from xxx import *`, 而要 import config.py
> * 2. 在 config.py 文件中，用 set_xxxValue() 和 get_xxxValue 来提供外部访问接口，这个好处是，可以让全局变量在每次调用的时候都能得到刷新
> * 3. 其他文件使用 get_xxxValue() 获取到全局变量的最新值

另外，对于 global 这个声明，他只是在同一个文件中有效，并不能跨文件，就是跨 module. 所以不要妄想通过 global 来控制不同文件间的共享变量。

### 3.2 python 中全局变量、局部变量、类变量、实例变量简析
> * python 中全局变量与 C 语言中类似，也就是在的那个单页面所有函数外头定义的变量
> * 局部变量为函数内定义的变量，函数执行完后会被回收
> * 实例变量是类中前面有 self 的变量，每个实例变量都不同
> * 类变量是所有实例共享的一个变量，所有实例占同一个内存

来看个程序就懂了！

```
>>> big_temp = '123456788'  # 全局变量
>>> class Test:
    global_temp = '123'     # 类变量
    def __init__(self):
        self.temp = '321'   # 实例变量
        mytemp = '345'      # 局部变量
    def print_something(self,a):
        print(self.temp)
        print(a)

>>> test = Test()
>>> test.__dict__
>>> Out[10]: {'temp': '321'}
此处修改了实例的 global_temp 变量，则从 test 实例中直接获取此变量
>>> test.global_temp = '123456'
>>> test.__dict__
Out[12]: {'global_temp': '123456', 'temp': '321'}
>>> test.global_temp
Out[13]: '123456'
>>> Test.global_temp
Out[13]: '123'
>>> test.print_something(big_temp)
321
123456788
```
通过一个对象 a 访问一个变量 x，变量的查找过程是这样的：
```
先在对象自身的__dict__中查找是否有 x，如果有则返回，否则进入对象 a 所属的类 A 的 __dict__中进行查找
```
### 3.3 尽量不要用 Magic Number
在源代码编写中，用这么一种情况：编码者在写源代码的时候，使用了一个数字，比如 0x2123,0.021f 等，他当时是明白这个数字的意思的，但是别的程序员看他的代码，可能很难理解，甚至，过了一段时间，代码的作者自己再看代码的时候也忘记了这个数字代表的含义。于是感叹，
```
- 虽然不知道这个数字是干什么用的，究竟代表什么，但是编译后的程序可以正常运行，真是"魔术般的数字"啊
```
magic number 即源于此。

有时自己写代码，特别是底层驱动，经常直接用数字，比如要传给上层的消息用的枚举或宏定义，因为头文件路径没有在项目头文件路径里，无法包含，懒得做修改，就直接返回对应的数字。最近就遇到个奇怪问题，从硬件到软件一通查，最后发现最下面返上来的数字有问题，由于不知道数字意义，进行修改时处理错了，花了好多时间查找问题。给用到的数字起个名字，用枚举或宏定义代替数字，有以下好处：

> * 1. 代码里可以顾名思义，不用猜数字代表的意义，修改代码也可以更准确快速。
> * 2. 多处使用的情况，需要修时，只需要修改枚举和宏定义，既容易修改，又不会漏改。
