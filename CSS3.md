# CSS3
## CSS基础
### CSS样式规则
**选择器{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}**
: *选择器：用于指定需要改变样式的HTML标签*  
*声明：属性+属性值的组合*  
### 引入CSS样式表
1. 行内式 -> *<标签名 style="属性1:属性值1; 属性2:属性值2; 属性3:属性值3">内容</标签名>*
2. 内嵌式 -> 在head标签中，使用style标签定义
    ```html
    <style type="text/css">
        选择器{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}
    </style>
    ```
3. 链入式 -> 将样式代码放在一个或多个`.css`外部样式表文件中，通过`<link />`标签链接到HTML文件
    ```html
    <head>
        <link href ="css URL" type="text/css" rel="stylesheet" />
    </head>
    ```
    - rel用于定义当前文件与被链接文件之间的关系，“stylesheet”表示被链接是一个样式表文件
4. 导入式 -> 使用@import语句导入外部样式表文件
    ```html
    <style type="text/css">
        @import url(CSS文件路径);/@import "CSS文件路径";
        存放其他的内联式CSS样式
    </style>
    ```
### CSS基础选择器
- 标签选择器 `标签名{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}`
为某一类标签指定统一的CSS样式
- 类选择器 `.类名{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}`
类名为标签**class**属性值
- id选择器 `#id{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}`
id为标签的**id**属性值
- 通配符选择器 `*{属性1:属性值1; 属性2:属性值2; 属性3:属性值3}`
可以匹配页面所有的标签
- 交集选择器 -> 标签选择器+类选择器/id选择器 `h1.class`
- 并集选择器 -> 使用“,”连接，任何选择器都可以 `h1,p`
- 后代选择器 -> 外层标签 内层标签 `p strong`
### 字体样式属性
|属性|属性值|说明/描述|备注|
|---|---|---|---|
|**字号**`font-size`|em|倍率单位||
||px|像素单位||
||%|百分比单位||
|**字体**`font-family`||可以使用多种字体|字体间用‘,’分隔|
|**文字粗细**`font-weight`|normal|默认|标准样式|
||bold|粗体||
||bolder|粗体+||
||lighter|粗体-||
||100~900||100的整数倍、400->normal、700->bold|
|**变体**`font-variant`|normal|默认|标准|
||small-caps|小型大写字母|是小写字母转为大写|
|**字体风格**`font-style`|normal|默认|标准|
||italic|斜体||
||oblique|倾斜|适用范围大于italic|
|**综合设置**`font`||`font:font-style font-weight font-size/line-height font-family`|必须保留字号与字体属性|
|**`@font-face`规则**|font-family|字体名称|定义服务器字体|
||src|字体路径|指定名称要与调用名称相同|
### 字体外观属性
|属性|属性值|说明/描述|备注|
|---|---|---|---|
|文本颜色`color`|颜色英文、十六进制色值、RGB色值||RGB不能省略%、十六进制三个分量的两位数值相同时可缩写|
|**字间距**`letter-spacing`|px、em|可为负|normal默认|
|**单词间距**`word-spacing`|px、em|可为负、只对英文单词有效|letter对字母|
|**行间距**`line-height`|px、em、%|||
|**文本转换**`text-transform`|none|默认||
||capotalize|首字母大写||
||uppercase|全字母大写||
||lowercase|全字母小写||
|**文本装饰**`text-decoration`|none|默认||
||underline|下划线||
||overline|上划线||
||line-through|删除线||
|**文本对齐方式**`text-align`|left|左对齐||
||right|右对齐||
||center|居中对齐||
|**首行缩进**`text-indent`|px、em、%||推荐使用em、其属于块元素|
|**空格处理**`white-space`|normal|默认|空格、换行无效，只显示一个空格，自动换行|
||pre|保留空格、换行||
||nowrap|空格、换行无效，除`<br />`|出现滚动条|
|**阴影效果**`text-shadow`||`text-shadow:h-shadow v-shadow blur color`|距离为负值可以改变阴影方向|
||h-shadow|水平阴影的距离||
||v-shadow|处置阴影的距离||
||blur|模糊半径||
||color|颜色||
|**处理溢出的文本**`text-overflow`|clip|修剪移除的文本||
||ellipsis|使用…代替溢出文本||
|**`word-wrap`属性**|normal|默认|只允许在断字点换行|
||break-word|在长单词或URL内部换行||
### 列表样式属性
- **list-style-type 属性**
控制列表项目符号的类型

    |属性值|描述|实例|范围|
    |---|---|---|---|
    |none|不使用列表项目符号||通用|
    |disc|实心圆形|●|无序列表|
    |circle|空心圆形|○|无序列表|
    |square|实心方块|■|无序列表|
    |decimal|标准十进制数字|1,2,3,…|有序列表|
    |decimal-leading-zero|带前导零的十进制数字|01,02,03,…|有序列表|
    |lower-roman|小写罗马数字|i,ii,iii,…|有序列表|
    |upper-roman|大写罗马数字|I,II,III,…|有序列表|
    |lower-alpha|小写英文字母|a,b,c,…|有序列表|
    |upper-alpha|大写英文字母|A,B,C,…|有序列表|
    |lower-latin|小写拉丁字母|a,b,c,…|有序列表|
    |upper-latin|大写拉丁字母|A,B,C,…|有序列表|
    |cjk-ideographic|中文表意数字|一,二,三,…|有序列表|
    |georgian|传统乔治亚语编号|an,ban,gan,…|有序列表|
    |hebrew|传统希伯来语编号|א,ב,ג,…|有序列表|
    |armenian|传统亚美尼亚语编号|մեկ,երկու,երեք,…|有序列表|

- **list-style-image 属性**
设置列表项目符号为图像,但是图像与文字不能对齐
`list-style-image:url()`
常通过为`<li>`标签设置背景图像的方式添加列表项目图像
- **list-style-position 属性**
设置项目符号在列表内还是列表外
    - inside 列表内
    - outside 列表外
- **list-style 属性**
综合设置列表
`list-style:列表项目符号 列表项目符号的位置 列表项目图像`
为了更高效的控制项目列表符号，通常将该属性定义为none，然后为`<dd>`标签设置背景图像的方式做项目图像
`background:url() no-repeat left center`
### CSS的层叠性和继承性
- 层叠性
是指CSS样式具有相互叠加的特性，是一个标签在不同位置、方式定义的样式叠加，即共同作用在该标签中
- 继承性
    是指子标签会继承父标签的某些样式，但例如标题标签自带默认字号样式，所以有时不采用继承的字号设置
    而例如：
    - 边框属性
    - 内外边距属性
    - 背景属性
    - 定位浮动属性
    - 高度宽度属性

这些CSS样式属性不具有继承性
### CSS优先级
CSS存在优先级，并为每一种基础选择器都分配了一个权重
可以假设标签选择器的权重为1、类选择器的权重为10、id选择器的权重为100
权重存在以下特殊情况：
1. 同时继承样式的权重为0
2. 行内样式优先
3. 当权重相同时，就近原则，即离该标签最近的样式具有最高优先级
4. 使用`!important`命令的标签会被赋予最高的优先级，此命令须在属性值与英文分号之间，否则无效