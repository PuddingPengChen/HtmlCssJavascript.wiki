---
title: HttpCssJS-wiki笔记
tags: Practices,Html
---
##Page 8 笔记
### CSS
1. #container 是html中的一个div模块，这里为他定义了一个属性 padding-bottom:50px,这就需要先理解css的内边距的概念。内边距，也就是内容和边框之间的距离。C padding属性定义元素边框与元素内容之间的空白区域.例如，如果希望所有h1元素各边都有10像素的内边距，只需：
h1{paddng:10px;},如果各个内边距不同，则可以:
h1{padding:10px,0.25em 2ex 20%}==>上，左，下，右
上述的表达等效于：
h1 {
      padding-top: 10px;
      padding-right: 0.25em;
      padding-bottom: 2ex;
      padding-left: 20%;
  }
另外，这里的百分树值是相对于父元素的width来计算的。

2. cursor:pointer
* coursor属性定义了不同的光标形状，可支持的有如下：
* auto: 正常鼠标
* crosshair: 十字鼠标
* default: 默认鼠标
* pointer: 点状鼠标
* move: 移动鼠标
* e-resize,ne-resize,nw-resize,n-resize,se-resize,sw-resize,s-resize,w-resize: 改变大小鼠标
* text: 文字鼠标
* wait: 等待鼠标
* help: 求助鼠标
* progress: 过程鼠标

3. margin属性
该属性定义外边距，什么事外边距？围绕在元素边框的空白区域就是外边距。设置外边距会在元素外创建额外的空白。

4. box-shadow属性
box-shadow 向框添加一个或多个阴影。该属性是由逗号分隔的阴影列表，每个阴影由 2-4 个长度值、可选的颜色值以及可选的inset关键词来规定。省略长度的值是 0box-shadow的JS语法如下：
object.style.boxShadow="10px 10px 5px #888888"
其中，第一个参数值是水平阴影的位置，第二个参数值是垂直阴影的位置(都允许为负)，这两个参数是必选的，第三个参数是模糊的距离，这个参数是可选参数。

由此，这里总结一下关于边框的操作有三个：
* border-radius
* box-shadow
* border-image
### JS
本着每一行JS代码都手敲，每一行css都读懂，每有何html文件都画框架图的原则。下面看看JS代码。首先：
1. 阻止某些文字被选中
---
(function($){
	$.fn.disableSelection = function(){
		return this
					.attr('unselectable','on')
					.css('user-select','none')
					.on('selectstart',false);
	}
})(jQuery);
---
这里使用了jQuery库来阻止html中的某些文字被选中，更加具体的内容，参照[这里](http://techlister.com/jquery/disable-and-enable-text-selection-using-jquery/854/)

2.split函数和paraseInt函数

$('.box_shadow').on('click', function () {
		var current = $(this).css('box-shadow');	//获取当前的box_shadow的值，由于在css中，box_shadow只设置了一个属性值
		console.log(current);						//输出为 rgb(0, 0, 0) 0px 0px 0px 0px 
		var a = current.split('px');	//通过px来分割字符串
		console.log(a);			//["rgb(0, 0, 0) 0", " 0", " 0", " 0", ""] 
		var blur = a[a.length-3];
		console.log("blur = " + blur);	
		var spread = a[a.length-2];
		console.log("spread="+ spread);
		var newBlur = parseInt(blur) + 1;	//将获取到的字符串转换成数字,并加上1
		var newSpread = parseInt(spread) + 3;
		$(this).css('box-shadow', 'rgba(-1, 1, 0, 0.35) 0px 0px ' + newBlur + 'px ' + newSpread + 'px');
	});

