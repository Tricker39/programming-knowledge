# 第1章 什么是JavaScript

> [JavaScript高级程序设计 (第4版)](https://tricker-nas.cn88.ug.link/filemgr/share-download/?id=06d86e78b6e2404cb4f1e2db99639190)

## 1.1 历史回顾


::: timeline 1995年

- 网景公司开发一个叫`Mocha`（后来改名为`LiveScript`）的脚本语言
- 网景与 Sun 公司结为开发联盟，把`LiveScript`改名为`JavaScript`

:::

::: timeline 1997年

- JavaScript 1.1作为提案被提交给欧洲计算机制造商协会（`Ecma`）
- 他们花了数月时间打造出ECMA-262，也就是`ECMAScript`（发音为“ek-ma-script”）这个新的脚
  本语言标准

:::

::: timeline 1998年

- 各家浏览器均以ECMAScript作为自己JavaScript实现的依据

:::

## 1.2 JavaScript实现 

完整的`JavaScript`实现包含以下几个部分

- 核心（ECMAScript）
- 文档对象模型（DOM） 
- 浏览器对象模型（BOM） 

### 1.2.1 ECMAScript

ECMAScript定义什么？（不涉及浏览器）

- 语法
- 类型
- 语句
- 关键字
- 保留字
- 操作符
- 全局对象 

### 1.2.2 DOM 

`DOM`将整个`HTML`(`XML`)抽象为一组分层节点，`DOM`通过创建表示文档的树，让开发者可以随心所欲地控制网页的内容和结构。

### 1.2.3 BOM

BOM主要针对浏览器窗口和子窗口（frame），也通常把任何特定于浏览器的
扩展都归在BOM的范畴内：

- 弹出新浏览器窗口的能力
- 移动、缩放和关闭浏览器窗口的能力
- navigator对象，提供关于浏览器的详尽信息
- location对象，提供浏览器加载页面的详尽信息
- screen对象，提供关于用户屏幕分辨率的详尽信息
- performance对象，提供浏览器内存占用、导航行为和时间统计的详尽信息
- 对cookie的支持
- 其他自定义对象，如XMLHttpRequest和IE的ActiveXObject

## 1.3 JavaScript版本

做个基础了解就好

## 1.4 小结

JavaScript是一门用来与网页交互的脚本语言，包含以下三个组成部分：

- ECMAScript：由ECMA-262定义并提供核心功能
- 文档对象模型（DOM）：提供与网页内容交互的方法和接口
- 浏览器对象模型（BOM）：提供与浏览器交互的方法和接口。

