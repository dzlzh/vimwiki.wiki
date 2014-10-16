CSS3
=====

@import规则
-----------

###说明：

####指定导入的外部样式表及目标媒体。

该规则必须在样式表头部最先声明。并且其后的分号是必需的，如果省略了此分号，外部样式表将无法正确导入，并会生成错误信息。

> IE使用@import无法引入超过35条的样式表。

> @import规则必须被放置在一个样式表的顶部，在任何其他规则之前。

###语法:

```css
@import <url> <media_query_list>

<media_query_list>：[<media_query>[',' <media_query>]*]?

<media_query>：[only | not]? <media_type> [and <expression>]* | <expression> [and <expression>]*

<expression>：'('<media_feature>[:<value>]?')'
```

###取值：

`<url>：`使用绝对或相对地址指定导入的外部样式表文件。可以是url(url)或者直接是一个url

`<media_query_list>：`指定媒体类型和查询条件。

###示例代码：

####使用url(url)和直接使用url需要注意的地方：

```css
@import url("global.css");
@import url(global.css);
@import "global.css";
```

>以上3种方式都有效。当使用url(url)的方式时，包住路径的引号可有可无；当直接使用url时，包住路径的引号必须保留。

####指定媒体查询：

```css
@import url(example.css) screen and (min-width:800px);
@import url(example.css) screen and (width:800px),(color);
@import url(example.css) screen and (min-device-width:500px) and (max-device-width:1024px);

```

###示例：

```html
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<meta charset="utf-8" />
<title>@import_CSS参考手册_web前端开发参考手册系列</title>
<meta name="author" content="css3train" />
<meta name="copyright" content="www.css3train.com" />
<style>
@import url("../zhjComon.css") screen, print;
</style>
</head>
<body>
</body>
</html>
```

@media规则
-----------

###说明：

####指定样式表规则用于指定的媒体类型和查询条件。

包括屏幕(screen)，打印(print)，投影(projection)，手持式设备(handheld)，和所有的(all)，或以逗号分隔的多个列表

> IE8及以下只能实现CSS2中的部分，即只可以设置媒体类型。



###语法:

```css
@import <url> <media_query_list>

<media_query_list>：[<media_query>[',' <media_query>]*]?

<media_query>：[only | not]? <media_type> [and <expression>]* | <expression> [and <expression>]*

<expression>：'('<media_feature>[:<value>]?')'
```

###取值：

`<media_type>：`指定设备类型。媒体类型包括：参阅媒体类型。(CSS2)

`<expression>：`指定媒体查询使用的媒体特性。这类似于CSS属性，如：max-width:960px。(CSS3)

###示例代码：

```css
@media screen and (width:800px){ … }

@import url(example.css) screen and (width:800px);

<link media="screen and (width:800px)" rel="stylesheet" href="example.css" />

<?xml-stylesheet media="screen and (width:800px)" rel="stylesheet" href="example.css" ?>
```

####列举几种使用方式：

```css
@media all and (width:1024px){
  body{color:#f00;}
}
@media all and (device-height:800px){ … }
@media all and (orientation:landscape){ … }
@media all and (device-aspect-ratio:16/10){ … }
@media all and (min-color:1){ … }
@media all and (monochrome:0){ … }
@media all and (grid:0){ … }
```

###示例：

```html
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<meta charset="utf-8" />
<title>@media_CSS参考手册_web前端开发参考手册系列</title>
<meta name="author" content="css3train" />
<meta name="copyright" content="www.css3train.com" />
<style>
.test,.test2{display:none;}
/* 本条为CSS2部分，IE8及以下只支持本条 */
@media screen{
  body{color:#f00;}
}
/* 下列为CSS3部分 */
@media screen and (min-width:960px){
  body{background:#999;}
}
@media screen and (device-width:1024px){
  .test{display:block;}
}
@media screen and (width:1024px){
  .test2{display:block;}
}
</style>
</head>
<body>
<div>Media Queries媒体查询</div>
<div class="test">如果你的显示器水平分辨率为1024px的话将能看到本条规则的效果（取决于输出设备屏幕分辨率的大小，不随包括浏览器在内的窗体大小而改变）</div>
<div class="test2">如果视口宽度为1024px的话将能看到本条规则的效果（随包括浏览器在内的窗体大小而改变）</div>
</body>
</html>
```

@font-face规则
-----------

###说明：

####设置嵌入HTML文档的字体。

通常使用.ttf(TrueType)和.otf(OpenType)两种字体格式。

嵌入HTML文档的字体是指将OpenType字体（压缩的TrueType字体）文件映射到客户端系统，用来提供HTML文档使用该字体，或取代客户端系统已有的同名字体。即让客户端显示客户端所没有安装的字体。

微软的IE5已经是开始支持这个属性，但是只支持微软自有的.eot(Embedded Open Type)格式，而其他浏览器直到现在都没有支持这一字体格式。Safari从3.1开始已经可以设置.ttf(TrueType)和.otf(OpenType)两种字体做为自定义字体了。

> Firefox、Chrome、Safari 以及 Opera 支持 .ttf (True Type Fonts) 和 .otf (OpenType Fonts) 类型的字体。

> Internet Explorer 9+ 支持新的 @font-face 规则，但是仅支持 .eot 类型的字体 (Embedded OpenType)。

###语法:

```css
@font-face{font-family:name;src:<url>;sRules;}
```

###取值：

`<name>：`字体名称

`<url>：`使用绝对或相对地址指定OpenType字体

`<sRules>：`样式表定义

###CSS3 字体描述符:

下面的表格列出了能够在 `@font-face` 规则中定义的所有字体描述符：

| 描述符 |   值   |  描述  |
| ------ | ------ | ------ |
| font-family |	name | 必需。规定字体的名称。 |
| src | URL | 必需。定义字体文件的 URL。 |
|  |  |  |
|  | normal  |  |
|  | condensed|  |
|  | ultra-condensed|  | 
|  | extra-condensed|  |
| font-stretch | semi-condensed | 可选。定义如何拉伸字体。默认是 "normal"。 |
|  |expanded|  |
|  |semi-expanded |  | 
|  |extra-expanded|  |
|  | ultra-expanded|  |
|  |  |  |
|  | ormal |  |
| font-style | italic | 可选。定义字体的样式。默认是 "normal"。 |
|  | oblique |  |
|  |  |  |
|  | normal |  |
| font-weight | 100~900 | 可选。定义字体的粗细。默认是 "normal"。 |
|  | bold |  |
|  |  |  |
| unicode-range | _unicode-range_ | 可选。定义字体支持的 UNICODE 字符范围。默认是 "U+0-10FFFF"。 |

###示例代码：

```html
<style> 
@font-face
{
font-family: myFirstFont;
src: url('Sansation_Light.ttf'),
     url('Sansation_Light.eot'); /* IE9+ */
}

div
{
font-family:myFirstFont;
}
</style>
```

```css
@font-face
{
font-family: myFirstFont;
src: url('Sansation_Bold.ttf'),
     url('Sansation_Bold.eot'); /* IE9+ */
font-weight:bold;
}
```

###示例：

```html
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<meta charset="utf-8" />
<title>font-face_CSS参考手册_web前端开发参考手册系列</title>
<meta name="author" content="css3train" />
<meta name="copyright" content="www.css3train.com" />
<style>
@font-face{
  font-family:ArialR;
  src:url(../../ArialR.ttf);
}
body{font-family:'ArialR';}
</style>
</head>
<body>
<div>可以显示自己定义的字体 css3train.com</div>
</body>
</html>
```

@keyframes 规则
-----------

###说明：

####指定动画名称和动画效果。

`@keyframes` 规则用于创建动画。在 `@keyframes` 中规定某项 CSS 样式，就能创建由当前样式逐渐改为新样式的动画效果。

Internet Explorer 10、Firefox 以及 Opera 支持 `@keyframes` 规则和 `animation` 属性。

Chrome 和 Safari 需要前缀 `-webkit-`。

Firefox 需要前缀 `-moz-`。

Opera 需要前缀 `-o-`。

> Internet Explorer 9，以及更早的版本，不支持 `@keyframe` 规则或 `animation` 属性。

###语法:

```css
@keyframes <identifier> '{' <keyframes-blocks> '}';

<keyframes-blocks>：[ [ from | to | <percentage> ]{ sRules } ] [ [ , from | to | <percentage> ]{ sRules } ]*
```

###取值：

`<name>：`字体名称

`<url>：`使用绝对或相对地址指定OpenType字体

`<sRules>：`样式表定义

###CCSS3 动画属性：

下面的表格列出了 `@keyframes` 规则和所有动画属性：

| 属性 |   描述   |  CSS  |
| ------ | ------ | ------ |
| @keyframes |	规定动画。 | 3 |
| animation | 所有动画属性的简写属性，除了 animation-play-state 属性。 | 3 |
| animation-name | 规定 @keyframes 动画的名称。 | 3 |
| animation-duration | 规定动画完成一个周期所花费的秒或毫秒。默认是 0。  | 3 |
| animation-timing-function | 规定动画的速度曲线。默认是 "ease"。 | 3 |
| animation-delay | 规定动画何时开始。默认是 0。 | 3 | 
| animation-iteration-count | 规定动画被播放的次数。默认是 1。 | 3 |
| animation-direction | 规定动画是否在下一周期逆向地播放。默认是 "normal"。 | 3 |
| animation-play-state | 规定动画是否正在运行或暂停。默认是 "running"。 | 3 |
| animation-fill-mode | 规定对象动画时间之外的状态。 | 3 | 

###示例代码：

####定义动画时，简单的动画可以直接使用关键字from和to，即从一种状态过渡到另一种状态：

```css
@keyframes testanimations
{
from {background: red;}
to {background: yellow;}
}

@-moz-keyframes myfirst /* Firefox */
{
from {background: red;}
to {background: yellow;}
}

@-webkit-keyframes myfirst /* Safari 和 Chrome */
{
from {background: red;}
to {background: yellow;}
}

@-o-keyframes myfirst /* Opera */
{
from {background: red;}
to {background: yellow;}
}
```

```css
@keyframes testanimations
{
0%   {background: red; left:0px; top:0px;}
25%  {background: yellow; left:200px; top:0px;}
50%  {background: blue; left:200px; top:200px;}
75%  {background: green; left:0px; top:200px;}
100% {background: red; left:0px; top:0px;}
}

@-moz-keyframes myfirst /* Firefox */
{
0%   {background: red; left:0px; top:0px;}
25%  {background: yellow; left:200px; top:0px;}
50%  {background: blue; left:200px; top:200px;}
75%  {background: green; left:0px; top:200px;}
100% {background: red; left:0px; top:0px;}
}

@-webkit-keyframes myfirst /* Safari 和 Chrome */
{
0%   {background: red; left:0px; top:0px;}
25%  {background: yellow; left:200px; top:0px;}
50%  {background: blue; left:200px; top:200px;}
75%  {background: green; left:0px; top:200px;}
100% {background: red; left:0px; top:0px;}
}

@-o-keyframes myfirst /* Opera */
{
0%   {background: red; left:0px; top:0px;}
25%  {background: yellow; left:200px; top:0px;}
50%  {background: blue; left:200px; top:200px;}
75%  {background: green; left:0px; top:200px;}
100% {background: red; left:0px; top:0px;}
}
```

> 其中testanimations是该动画的名字，该动画表示某个东西将逐渐消失。

####如果复杂的动画，可以混合`<percentage>`去设置某个时间段内的任意时间点的样式：

```css
@keyframes testanimations{
  from{transform:translate(0,0);}
  20%{transform:translate(20,20);}
  40%{transform:translate(40,0);}
  60%{transform:translate(60,20);}
  80%{transform:translate(80,0);}
  to{transform:translate(100,20);}
}
```

####当然，也可以不适用关键字`from`和`to`，而都使用`<percentage>`：

```css
@keyframes testanimations{
  0%{transform:translate(0,0);}
  20%{transform:translate(20,20);}
  40%{transform:translate(40,0);}
  60%{transform:translate(60,20);}
  80%{transform:translate(80,0);}
  100%{transform:translate(100,20);}
}
```

> 注意，这里的0%不能简写成0。

###示例：

```html
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<meta charset="utf-8" />
<title>@keyframes_CSS参考手册_web前端开发参考手册系列</title>
<meta name="author" content="css3train" />
<meta name="copyright" content="www.css3train.com" />
<style>
div{opacity:0;position:absolute;top:50%;left:50%;width:300px;height:150px;margin:-75px 0 0 -150px;}
.over{border:3px solid #eee;background:#e0e0e0;}
.text{font:bold 14px/150px Georgia;text-align:center;}
.over{
  -webkit-animation:animations 2.5s ease-out,animations3 1s ease-out 2.5s;
  -moz-animation:animations 2.5s ease-out,animations3 1s ease-out 2.5s;
  -o-animation:animations 2.5s ease-out,animations3 1s ease-out 2.5s;
  -ms-animation:animations 2.5s ease-out,animations3 1s ease-out 2.5s;
  animation:animations 2.5s ease-out,animations3 1s ease-out 2.5s;
}
@-webkit-keyframes animations{
  0%{-webkit-transform:scale(0);opacity:0;}
  40%{-webkit-transform:scale(1);opacity:1;}
  100%{opacity:1;}
}
@-moz-keyframes animations{
  0%{-moz-transform:scale(0);opacity:0;}
  40%{-moz-transform:scale(1);opacity:1;}
  100%{opacity:1;}
}
@-o-keyframes animations{
  0%{-o-transform:scale(0);opacity:0;}
  40%{-o-transform:scale(1);opacity:1;}
  100%{opacity:1;}
}
@-ms-keyframes animations{
  0%{-ms-transform:scale(0);opacity:0;}
  40%{-ms-transform:scale(1);opacity:1;}
  100%{opacity:1;}
}
@keyframes animations{
  0%{transform:scale(0);opacity:0;}
  40%{transform:scale(1);opacity:1;}
  100%{opacity:1;}
}
.text{
  -webkit-animation:animations2 1.5s ease-out 1s;
  -moz-animation:animations2 1.5s ease-out 1s;
  -o-animation:animations2 1.5s ease-out 1s;
  -ms-animation:animations2 1.5s ease-out 1s;
  animation:animations2 1.5s ease-out 1s;
}
@-webkit-keyframes animations2{
  0%{-webkit-transform:scale(4);opacity:0;}
  40%{-webkit-transform:scale(2);opacity:1;}
  70%{-webkit-transform:scale(2);opacity:1;}
  100%{-webkit-transform:scale(5);opacity:0;}
}
@-moz-keyframes animations2{
  0%{-moz-transform:scale(4);opacity:0;}
  40%{-moz-transform:scale(2);opacity:1;}
  70%{-moz-transform:scale(2);opacity:1;}
  100%{-moz-transform:scale(5);opacity:0;}
}
@-o-keyframes animations2{
  0%{-o-transform:scale(4);opacity:0;}
  40%{-o-transform:scale(2);opacity:1;}
  70%{-o-transform:scale(2);opacity:1;}
  100%{-o-transform:scale(5);opacity:0;}
}
@-ms-keyframes animations2{
  0%{-ms-transform:scale(4);opacity:0;}
  40%{-ms-transform:scale(2);opacity:1;}
  70%{-ms-transform:scale(2);opacity:1;}
  100%{-ms-transform:scale(5);opacity:0;}
}
@keyframes animations2{
  0%{transform:scale(4);opacity:0;}
  40%{transform:scale(2);opacity:1;}
  70%{transform:scale(2);opacity:1;}
  100%{transform:scale(5);opacity:1;}
}
@-webkit-keyframes animations3{
  0%{-webkit-transform:scale(1);opacity:1;}
  100%{-webkit-transform:scale(0);opacity:0;}
}
@-moz-keyframes animations3{
  0%{-moz-transform:scale(1);opacity:1;}
  100%{-moz-transform:scale(0);opacity:0;}
}
@-o-keyframes animations3{
  0%{-o-transform:scale(1);opacity:1;}
  100%{-o-transform:scale(0);opacity:0;}
}
@-ms-keyframes animations3{
  0%{-ms-transform:scale(1);opacity:1;}
  100%{-ms-transform:scale(0);opacity:0;}
}
@keyframes animations3{
  0%{transform:scale(1);opacity:1;}
  100%{transform:scale(0);opacity:0;}
}
</style>
</head>
<body>
<div class="over"></div>
<div class="text">CSS3 Animations</div>
</body>
</html>
```