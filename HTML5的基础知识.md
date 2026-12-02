# HTML5 的基础知识

## 一、HTML5 的基本结构

- **`<!DOCTYPE>`**：文档类型声明，位于文档最前方。
- **`<html>`**：根标签，标示网页文档的开始与结束。
- **`<head>`**：头部标签，紧跟在 `<html>` 标签后，描述网页的标题、作者以及该网页文档和其他网页文档的关系。
  - 其中可包含 `<title>`、`<meta>`、`<link>`、`<style>` 等标签。
- **`<body>`**：主体标签，定义网页要显示的内容。

## 二、HTML5 的语法格式

- 标签不区分大小写。
- 允许属性值不使用引号。
- 允许部分属性省略属性值。

| 属性 | 描述 |
|---|---|
| `checked` | `checked="checked"` |
| `readonly` | - |
| `defer` | - |
| `ismap` | - |
| `nohref` | - |
| `noshade` | - |
| `nowrap` | - |
| `selected` | - |
| `disabled` | - |
| `multiple` | - |
| `noresize` | - |

## 三、HTML5 标签的类型

### 1. 单标签

```html
<hr />
<hr>
```

### 2. 双标签

```html
<h2> </h2>
```

### 3. 注释标签

```html
<!-- 注释标签 -->
```

注释内容不显示。

## 四、HTML5 标签的属性

### 1. `<title>` 标签

用于定义网页的标题。

### 2. `<meta />` 标签

用于定义网页的元信息，可重复出现在 `<head>` 标签中。

#### 2.1 `name` 与 `content` 属性

```html
<meta name="名称" content="值" />
```

- `name` 属性：用于设置搜索信息的类型。
- `content` 属性：用于设置搜索的内容。

二者都是为搜索引擎提供相关信息。

`name` 的常见取值：

- `keywords`：网页关键字。
- `description`：网页描述。
- `author`：网页作者。

`content` 的说明：

- 伴随关键字时，定义的是关键字的具体内容。
- 伴随网页描述时，定义的是网页描述的具体内容。

#### 2.2 `http-equiv` 与 `content` 属性

```html
<meta http-equiv="名称" content="值" />
```

用于设置服务器发给浏览器的 HTTP 头部信息，为浏览器显示页面提供相关的参数标准。

示例：

```html
<meta http-equiv="Content-Type" content="text/html; charset=GBK">
```

说明当前文档类型为 HTML，用于设置网站的字符集为 GBK。

```html
<meta charset="UTF-8">
```

一种简化的字符集定义写法。