# 🌟NOUI的安装方法🌟
> [!NOTE]
> 创建人：@nosoftcn|版本:v1.1|时间：2025/1/14
## 安装方法
### 方法1：使用CDN
> [!TIP]
> 此种方法不建议在项目环境中使用


> [!WARNING]
> 不建议引用`.min.xxx`文件版本，可能因为缩进出现未知错误

在需要引用的HTML和PHP文件`HTML`部分的`<head>`中添加下列引用CDN代码：
```html
<!--CDN1-->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/gh/nosoftcn/noui/css/noui.css">
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/nosoftcn/noui/js/noui.js"></script>

<!--CDN2-->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdmirror.com/gh/nosoftcn/noui/css/noui.css">
<script type="text/javascript" src="https://cdn.jsdmirror.com/gh/nosoftcn/noui/js/noui.js"></script>
```