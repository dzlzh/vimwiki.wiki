###视频[Video](http://www.w3school.com.cn/tags/tag_video.asp)

```html
<video src="" controls="controls" width="" height="">
    <source src="movie.ogg" type="video/ogg">
    <source src="movie.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>
```

| 属性 	     | 值 	     | 描述                                                                                        |
| :-----     | :-------: | :------------------------------------------------------------------------------------------ |
| autoplay   |	autoplay |	如果出现该属性，则视频在就绪后马上播放。                                                   |
| controls   |	controls |	如果出现该属性，则向用户显示控件，比如播放按钮。                                           |
| height     |	_pixels_ |	设置视频播放器的高度。                                                                     |
| loop       |	loop     |	如果出现该属性，则当媒介文件完成播放后再次开始播放。                                       |
| preload    |	preload  |	如果出现该属性，则视频在页面加载时进行加载，并预备播放。如果使用 "autoplay"，则忽略该属性。|
| src        |	_url_    |	要播放的视频的 URL。                                                                       |
| width      |	_pixels_ |	设置视频播放器的宽度。                                                                     |

>video元素之间插入的内容是供不支持 video 元素的浏览器显示的

>video 元素允许多个 source 元素。source 元素可以链接不同的视频文件。浏览器将使用第一个可识别的格式

>|格式       |IE        |Firefox   |Opera     |Chrome    |Safari    |
>| :-------- | :------: | :------: | :------: | :------: | :------: |
>|Ogg        |No        |3.5+ 	   |10.5+     |5.0+      |No        |
>|MPEG 4     |9.0+      |No  	   |No        |5.0+      |3.0+      |
>|WebM       |No        |3.5+ 	   |10.5+     |5.0+      |No        |

###[Video + DOM](http://www.w3school.com.cn/jsref/dom_obj_video.asp)

下面列出了大多数浏览器支持的视频方法、属性和事件：

| 方法        | 属性        | 事件           |
| :---------: | :---------: | :------------: |
| play()      | currentSrc  | play           |
| pause()     | currentTime | pause          |
| load()      | videoWidth  | progress       |
| canPlayType |	videoHeight | error          |
|             | duration    | timeupdate     |
|             | ended       | ended          |
|             |	error       | abort          |
|             | paused      | empty          |
|             |	muted       | emptied        |
|             |	seeking     | waiting        |
|             |	volume      | loadedmetadata |
|             |	height 	    |                |
|             |	width       |                |

>注释：在所有属性中，只有 videoWidth 和 videoHeight 属性是立即可用的。在视频的元数据已加载后，其他属性才可用。

###音频[Audio](http://www.w3school.com.cn/tags/tag_audio.asp)

```html
<audio controls="controls">
  <source src="song.ogg" type="audio/ogg">
  <source src="song.mp3" type="audio/mpeg">
Your browser does not support the audio tag.
</audio>
```

| 属性 	     | 值 	     | 描述                                                                                        |
| :-----     | :-------: | :------------------------------------------------------------------------------------------ |
| autoplay   |	autoplay |	如果出现该属性，则音频在就绪后马上播放。                                                   |
| controls   |	controls |	如果出现该属性，则向用户显示控件，比如播放按钮。                                           |
| loop       |	loop     |	如果出现该属性，则每当音频结束时重新开始播放。                                             |
| preload    |	preload  |	如果出现该属性，则音频在页面加载时进行加载，并预备播放。如果使用 "autoplay"，则忽略该属性。|
| src        |	_url_    |	要播放的音频的 URL。                                                                       |

>audio元素之间插入的内容是供不支持 audio 元素的浏览器显示的

>audio 元素允许多个 source 元素。source 元素可以链接不同的音频文件。浏览器将使用第一个可识别的格式

>|格式       | IE 9        | Firefox 3.5 | Opera 10.5  | Chrome 3.0  | Safari 3.0  |
>| :-------- | :---------: | :---------: | :---------: | :---------: | :---------: |
>|Ogg Vorbis |             | √	        | √          | √          |             |
>|MP3        | √          |       	    |             | √          | √          |    
>|Wav        |             | √    	    | √          |             | √          |

###拖放

#### 1. 设置元素为可拖放

首先，为了使元素可拖动，把 draggable 属性设置为 true ：

```html
<img draggable="true" />
```

#### 2. 拖动什么 - ondragstart 和 setData()

然后，规定当元素被拖动时，会发生什么。

在上面的例子中，ondragstart 属性调用了一个函数，drag(event)，它规定了被拖动的数据。

dataTransfer.setData() 方法设置被拖数据的数据类型和值：

```javascript
function drag(ev)
{
ev.dataTransfer.setData("Text",ev.target.id);
}
```

在这个例子中，数据类型是 "Text"，值是可拖动元素的 id ("drag1")。

#### 3. 放到何处 - ondragover

ondragover 事件规定在何处放置被拖动的数据。

默认地，无法将数据/元素放置到其他元素中。如果需要设置允许放置，我们必须阻止对元素的默认处理方式。

这要通过调用 ondragover 事件的 event.preventDefault() 方法：

```javascript
event.preventDefault()
```

#### 4. 进行放置 - ondrop

当放置被拖数据时，会发生 drop 事件。

在上面的例子中，ondrop 属性调用了一个函数，drop(event)：

```javascript
function drop(ev)
{
ev.preventDefault();
var data=ev.dataTransfer.getData("Text");
ev.target.appendChild(document.getElementById(data));
}
```

>代码解释：
 - 调用 preventDefault() 来避免浏览器对数据的默认处理（drop 事件的默认行为是以链接形式打开）
 - 通过 dataTransfer.getData("Text") 方法获得被拖的数据。该方法将返回在 setData() 方法中设置为相同类型的任何数据。
 - 被拖数据是被拖元素的 id ("drag1")
 - 把被拖元素追加到放置元素（目标元素）中

###画布[Canvas](http://www.w3school.com.cn/tags/tag_canvas.asp)

#### 1. 创建 Canvas 元素

向 HTML5 页面添加 canvas 元素。

规定元素的 id、宽度和高度：

```html
<canvas id="myCanvas" width="200" height="100"></canvas>
```

#### 2. 通过 JavaScript 来绘制

canvas 元素本身是没有绘图能力的。所有的绘制工作必须在 JavaScript 内部完成：

```javascript
<script type="text/javascript">
var c=document.getElementById("myCanvas");
var cxt=c.getContext("2d");
cxt.fillStyle="#FF0000";
cxt.fillRect(0,0,150,75);
</script>
```
JavaScript 使用 id 来寻找 canvas 元素：

```javascript
var c=document.getElementById("myCanvas");
```

然后，创建 context 对象：

```javascript
var cxt=c.getContext("2d");
```

getContext("2d") 对象是内建的 HTML5 对象，拥有多种绘制路径、矩形、圆形、字符以及添加图像的方法。

下面的两行代码绘制一个红色的矩形：

```javascript
cxt.fillStyle="#FF0000";
cxt.fillRect(0,0,150,75); 
```

fillStyle 方法将其染成红色，fillRect 方法规定了形状、位置和尺寸。

###[内联 SVG](http://www.w3school.com.cn/svg/index.asp)

####什么是SVG？
 - SVG 指可伸缩矢量图形 (Scalable Vector Graphics)
 - SVG 用于定义用于网络的基于矢量的图形
 - SVG 使用 XML 格式定义图形
 - SVG 图像在放大或改变尺寸的情况下其图形质量不会有损失
 - SVG 是万维网联盟的标准

####SVG 的优势

与其他图像格式相比（比如 JPEG 和 GIF），使用 SVG 的优势在于：
 - SVG 图像可通过文本编辑器来创建和修改
 - SVG 图像可被搜索、索引、脚本化或压缩
 - SVG 是可伸缩的
 - SVG 图像可在任何的分辨率下被高质量地打印
 - SVG 可在图像质量不下降的情况下被放大

浏览器支持

Internet Explorer 9、Firefox、Opera、Chrome 以及 Safari 支持内联 SVG。

####把 SVG 直接嵌入 HTML 页面

在 HTML5 中，您能够将 SVG 元素直接嵌入 HTML 页面中：
实例
```html
<!DOCTYPE html>
<html>
<body>

<svg xmlns="http://www.w3.org/2000/svg" version="1.1" height="190">
  <polygon points="100,10 40,180 190,60 10,60 160,180"
  style="fill:lime;stroke:purple;stroke-width:5;fill-rule:evenodd;" />
</svg>

</body>
</html>
```