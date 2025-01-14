# 🌟NOUI的安装方法🌟
> [!NOTE]
> 创建人：@nosoftcn|版本:v1.1|时间：2025/1/14
## 安装方法
### 方法1：使用CDN
> [!NOTE]
> 此种方法不建议在项目环境中使用，可能出现稳定性问题

> [!TIP]
> 可使用`.min.xxx`文件版本减少体积，`noui.js`因文件体积本身就小，不存在`noui.min.js`文件版本

> [!WARNING]
> 不建议引用`.min.xxx`文件版本，可能因为缩进出现未知错误

1. 在需要引用的HTML和PHP文件`HTML`部分的`<head>`中添加下列引用CDN代码：
```html
<!--CDN1-->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/gh/nosoftcn/noui/css/noui.css">
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/nosoftcn/noui/js/noui.js"></script>

<!--CDN2-->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdmirror.com/gh/nosoftcn/noui/css/noui.css">
<script type="text/javascript" src="https://cdn.jsdmirror.com/gh/nosoftcn/noui/js/noui.js"></script>
```
### 方法2：下载并引用
> [!NOTE]
> 建议在项目环境中使用这种方法，有助于提供稳定性

1. 在项目主页`Code`按钮`Download ZIP`选项下载项目压缩文件【或在`Releases`界面最新版本的`Assets`中下载`NOUI.[vx.x].zip`压缩文件】
2. 解压`js`和`css`文件夹到服务器的文件夹中【如：`[服务器]/[你的NOUI位置]/[NOUI文件]`】
3. 在需要引用的HTML和PHP文件`HTML`部分的`<head>`中添加下列引用服务器中的NOUI代码：
```html
<link rel="stylesheet" type="text/css" href="[服务器]/[你的NOUI位置]/css/noui.css">
<script type="text/javascript" src="[服务器]/[你的NOUI位置]/js/noui.js"></script>
```