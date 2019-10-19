Welcome to the house-data wiki!

注意：这个工程 90% 的代码来自于 [https://github.com/AnyMarvel/LianjiaSpider](https://github.com/AnyMarvel/LianjiaSpider)

因为原工程是 python2 项目，而且 clone 下来不能直接使用，所以我在对方代码上，做了如下更新：

1. 适配成 python3 环境可以运行的项目
2. 不在手工输入需要查询多少页数据，改为根据 url 配置文件，批量，多进程地查询写入 Excel 文件
3. 调整少量无伤大雅的拼写错误（Excle -> Excel）
4. 因为拆分成多进程并发模式，新增了 worker.py 作为工人对象，原有 sailInfoSpider 现在仅作为调度器

最后的效果就是，把一个城市中，所有你想查询的筛选 url，存入一个文件夹下的 url.txt，例如：

在 ./beijing/url.txt 下，写入：

https://bj.lianjia.com/ershoufang/pinggu/pg/
https://bj.lianjia.com/ershoufang/huairou/pg/
https://bj.lianjia.com/ershoufang/miyun/pg/
https://bj.lianjia.com/ershoufang/yanqing/pg/

在 ./beijing/filepath.txt 下，写入：

pinggu
huairou
miyun
yanqing

运行 python newSailingInfoSpider.py beijing

就会把 url.txt 下对应的每一个列表页面的数据全部拿到，并分别写入到 LianJiaSpider_pinggu.xls，LianJiaSpider_huairou.xls 这样的文件当中。

这仅仅是个初版，后面还会调整更新。