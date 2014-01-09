### Happycasts 上的内容如何选择？
A: happycasts 是 web developer 的技巧库。如果同一个技巧有好几个解决方案，就取最好的一个讲，不用面面俱到。只要给大家讲清楚解决步骤就可以了，不要试图去讲理论知识，给大家参考文档。老视频中的很多内容想给大家打打基础的，发现都是越讲越糊涂。

### happycasts 为谁而生？
A: happycasts 或者任何一个站点，如果在生产内容的时候头脑中没有定位好具体的观众，那么很可能就会把内容做乱，做杂。具体到 happycasts，我想落脚到下面的关键点：

- 在校大学生
- web 技术的初学者
- People building the thing.不讲太理论化的东西，关注动手。

不是以上几点的集合，而是他们的交集。并不是‘好的内容’就可以，而是‘适合的好内容’，直接把 37signals 的内容搬过来肯定不是国内在校大学生能够发生兴趣的。

### 一个视频中的内容大致如何安排？

首先用1分钟介绍一下本集视频将要讲什么，然后聊一下为什么这种方案比别的方案好，最后主体部分开始演示如何做出这个东西来。

### 快点讲，有什么好处？
想好了再讲，别一边讲一边想。在发音清晰，语气有适当抑扬顿挫的前期下，越快越能吸引人。

### 一般的录制流程是怎样的？

- 选定主题
- 开始上网读所有的相关资料，然后把可以讲出彩的点记下来
- 调整这些出彩的点，安排成一个起承转合的合理文章结构
- 真正录的时候，一小段一小段的录最后拼到一起。
- 内容不必先写文字稿，因为有文字稿会使叙述更为僵硬。但是在具体录每一个小段的时候，要反复多练习几遍已达到流畅。这个就是 railscasts.com 作者的方法。

### 录视频用的是什么软件工具？

我是用的 Mac 系统，显示键盘字符的工具叫 keycastr，视频中显示的 ubuntu 其实是跑在 virtualbox 虚拟机里的。 录制工具是跑在 Mac 下的 screenflow.


### 从 Khanacademy 学到了什么?

http://www.youtube.com/watch?v=zxJgPHM5NYI

Q: the format is so simple, why it appeals so many people?
A: It's like I am sitting next to the person, and we are watching the paper together.
I 90% of the time walk through the problem real time, this is kind of humanity there.

### 视频尺寸是多少?
所以现在就是直接 1280x720 来录制，导出就按100%。
注：早期的视频用的是 1024x768

### ubuntu 终端采用什么样式？

    gnome-terminal --full-screen --hide-menubar

termial -> edit profile -> disable scrollbar

注意保持 terminal 的字体大小和网页上的字体比较接近。"DejaVu Sans Mono 12" 这个正好。这个 font 也比默认那个简洁，默认那个字体太钩钩，命令行满屏都是信息时很乱。

### keycastr 的颜色设置？

这是用来显示按键的小应用，跑在 mac 上的， background color to "Teal"

### 为何时间都是 10 分钟？

make it 10 mins, try to show people as much as I can, lead them step by step towards getting the job done.
10 mins means the audience's time is cherished, and 10mins means not too much works for myself, so limit does bring advantages.


### 为什么要在鼠标不动的时候隐藏鼠标箭头？
因为视频是很多小片拼起来的，两个相邻小片段的鼠标位置如果不同，拼到一起就会很不好看。
目前采用 http://manpages.ubuntu.com/manpages/hardy/man1/unclutter.1.html
这样当鼠标不动的时候鼠标箭头就自动被隐藏了。
