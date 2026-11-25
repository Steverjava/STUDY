# HTML5的基础知识
## HTML5的基本结构
- **`<!DOCTYPE>`** 文档类型声明，位于文档最前方
- **`<html>`** 根标签，标示网页文档的开始与结束
- **`<head>`** 头部标签，紧跟在`<html>`标签后，描述网页的标题、作者以及该网页文档和其他网页文档的关系
    - `<title>、<meta>、<link>、<style>……`
- **`<body>`** 主体标签，定义网页要显示的内容
## HTML5的语法格式
- 标签不区分大小写
- 允许属性值不使用引号
- 允许部分属性省略属性值
    |属性|描述|
    |---|---
    |checked|checked="checked"|
    |readonly|-
    |defer|-
    |ismap|-
    |nohref|-
    |noshade|-
    |nowrap|-
    |selected|-
    |disabled|-
    |multiple|-
    |noresize|-
## HTML5标签的类型
- 单标签
`<hr />、<hr>`……
- 双标签
`<h2> </h2>`……
- 注释标签
`<!-- 注释标签 -->` 不显示
## HTML5标签的属性
- `<title>`标签，用于定义网页的标题
- `<meta />`标签，用于定义网页的元信息，可重复出现在`<head>`标签中
    - `<meta name="名称"content="值"/>`name属性用于设置搜索信息的类型，content属性用于设置搜索的内容，都是为搜索引擎提供相关信息
        - *name*:keywords -> 网页关键字、description -> 网页描述 author -> 网页作者
        - *content*:伴随关键字时，其定义的为关键字的具体内容，伴随网页描述时，其定义的为网页描述的具体内容
    - `<meta http-equiv="名称"content="值" />`用于设置服务器发给浏览器的HTTP头部信息，为浏览器显示页面提供相关的参数标准
        - `<meta http-equiv="Content-Type" content="text/html; charset=GBK">` -> 说明当前文档类型为HTML，用于设置网站的字符集为GBK
        - `<meta charset="UTF-8">` -> 一种简化的字符集定义写法