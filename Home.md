网络爬虫是一种**按照一定的规则**，自动地**抓取万维网信息**的程序或者脚本。

## 6 行代码爬虫
```
import requests
from lxml import html
url='https://movie.douban.com/' #需要爬数据的网址
page=requests.Session().get(url) 
tree=html.fromstring(page.text) 
result=tree.xpath('//td[@class="title"]//a/text()') #获取需要的数据
```