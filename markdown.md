#### 目录

* [Markdown 概述](#1) 

* [Markdown 用途](#2)  

* [Markdown 常用快捷键](#3) 

* [Markdown 编辑器](#4)

* [Markdown 资料](#5)

* [Markdown 示例](#6)


######-------------------------------华丽分割线-----------------------------

#### <span id="1">简述</span>
Markdown是一种可以使用普通文本编辑器编写的标记语言，通过简单的标记语法，它可以使普通文本内容具有一定的格式。
Markdown具有一系列衍生版本，用于扩展Markdown的功能（如表格、脚注、内嵌HTML等等），这些功能原初的Markdown尚不具备，它们能让Markdown转换成更多的格式，例如LaTeX，Docbook。Markdown增强版中比较有名的有Markdown Extra、MultiMarkdown、 Maruku等。这些衍生版本要么基于工具，如Pandoc；要么基于网站，如GitHub和Wikipedia，在语法上基本兼容，但在一些语法和渲染效果上有改动。
#### <span id="2">用途</span>
Markdown的语法简洁明了、学习容易，而且功能比纯文本更强，因此有很多人用它写博客。世界上最流行的博客平台WordPress和大型CMS如Joomla、Drupal都能很好的支持Markdown。完全采用Markdown编辑器的博客平台有Ghost和Typecho。
用于编写说明文档，并且以“README.MD”的文件名保存在软件的目录下面。除了README文件外，issues和wiki均支持markdown语法。 
#### <span id="3">常用快捷键</span> 
Markdown|快捷键|输出后的效果
---|---|---
**text**|Ctrl/⌘ + B|Bold
*text*|Ctrl/⌘ + I|Ctrl/⌘ + I
~~text~~|Ctrl + Alt + U|Strike-through
[title](http://)|Ctrl/⌘ + K|Link
`code`|Ctrl/⌘ + Shift + K|Inline Code
![alt](http://)|Ctrl/⌘ + Shift + I|Image
* item|Ctrl + L|List
> quote|Ctrl + Q|Blockquote

#### <span id=6>编辑器</span> 
* 常用的 mac Markdown 编辑器
  * Atom
  * Byword
  * [Mou 编辑器](http://25.io/mou/)
  * MacDown
  * [web 编辑器](http://marxi.co)

#### <span id=#6>资料</span> 

* [中文语法](http://wowubuntu.com/markdown/)
* [改变字体、颜色](http://blog.csdn.net/testcs_dn/article/details/45719357)
* [简书](http://www.jianshu.com/p/q81RER)
* [github](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Markdown 支持那些编程语言高亮显示](https://highlightjs.org/static/demo/)
* [Markdown 官方文档](http://daringfireball.net/projects/markdown/syntax)
* [Markdown 少数派](http://sspai.com/25137)

#### <span id="6">示例</span> 

* 高亮显示代码

```Objective-C

#import <UIKit/UIKit.h>
#import "Dependency.h"

@protocol WorldDataSource
@optional
- (NSString*)worldName;
@required
- (BOOL)allowsToLive;
@end

@property (nonatomic, readonly) NSString *title;
- (IBAction) show;
@end

```
<code>require 'redcarpet'
<code>代码</code>
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
</code>

	测试分割线 例起一行 按 tab 键
	
`//建立关联 ` 代码 `
    objc_setAssociatedObject(vctl, &viewControllerKey, self,OBJC_ASSOCIATION_ASSIGN);
    [vctl addChildViewController:self];
    [vctl.view addSubview:self.view];
`

* 显示图片
![图片](https://ss0.bdstatic.com/94oJfD_bAAcT8t7mm9GUKT-xh_/timg?image&quality=100&size=b4000_4000&sec=1463811940&di=055e9ddb13b2b59b56114aca91a0fd16&src=http://img.ugirls.com/uploads/cooperate/baidu/20160519maipingguo.jpg)
* 超链接
[链接百度](https://www.baidu.com)
* 字体颜色
<font face="黑体">我是黑体字</font>
<font face="微软雅黑">我是微软雅黑</font>
<font face="STCAIYUN">我是华文彩云</font>
<font color=#0099ff size=7 face="黑体">color=#0099ff size=72 face="黑体"</font>
<font color=#00ffff size=72>color=#00ffff</font>
<font color=gray size=72>color=gray</font>


初学还有很多不会，希望得到指出。




