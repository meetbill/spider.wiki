网络爬虫是一种**按照一定的规则**，自动地**抓取万维网信息**的程序或者脚本。

## 一 6 行代码爬虫
```
import requests
from lxml import html
url='https://movie.douban.com/' #需要爬数据的网址
page=requests.Session().get(url) 
tree=html.fromstring(page.text) 
result=tree.xpath('//td[@class="title"]//a/text()') #获取需要的数据
```
## 二 基础爬虫架构五大模块
> * 爬虫调度器：负责统筹其他四个模块的协调工作
> * URL管理器：管理URL链接，维持已经爬取的URL集合和未爬取的URL集合，提供新的URL链接接口
> * HTML下载器： 用于从URL管理器中获取未爬虫的URL链接并下载HTML网页
> * HTML解析器：从HTML下载器中获取已经下载的HTML网页，并从中解析出新的URL链接交给URL管理器
> * 数据存储器：用于将HTML解析器解析出来的数据通过文件或者数据库形式储存起来
### URL管理器
主要包括两个变量，一个是已经爬取的集合，一个是未爬取。python中的set类型用于去重复功能，防止链接重复，出现死循环。是开发必备的功能。set其实是一个集合的。除了两个集合外，还需提供其他接口：
> * 有待取的URL，has_new_url()。
> * 添加新的URL到未爬取集合中，add_new_url(url),add_new_urls(urls)
> * 获取一个未爬取的URL，get_new_url()
> * 获取未爬取和已爬取的集合大小，new_url_size()、old_url_size()