盒模型
    盒模型是指在网页布局中，每个元素都被看作是一个矩形的盒子，这个盒子包含了元素的内容、内边距、边框和外边距。
        Content + Padding + Border + Margin

由四个部分组成，如下：    
+-------------------------+
|       margin（外边距）   |
| +---------------------+ |
| |   border（边框）     | |
| | +-----------------+ | |
| | | padding（内边距） | | |
| | | +-------------+ | | |
| | | | content内容 | | | |
| | | +-------------+ | | |
| | +-----------------+ | |
| +---------------------+ |
+-------------------------+

🧩 二、盒模型的四个组成部分

区域	含义	作用
content	内容区	元素真正显示内容的区域，如文字、图片
padding	内边距	内容与边框之间的空白，用于“撑开”内容
border	边框	包裹内容与内边距，可设置样式、颜色、宽度
margin	外边距	元素与外部其他元素之间的距离，用于定位与间距

⚙️ 三、两种盒模型类型

CSS 提供了两种盒模型计算方式，由 box-sizing 控制：

模型类型	box-sizing 值	width/height 含义
标准盒模型（content-box）	content-box（默认）	只包括 content 部分，不包含 padding 和 border
IE盒模型（border-box）	border-box	包含 content + padding + border


⚖️ 四、***盒模型***与***文档流***的关系

    盒模型决定了元素的空间占用，而“文档流”决定了它在页面中的排布方式。
        ***重要***
        块级元素（如 div）默认独占一行，占据父容器的整行宽  度；

        行内元素（如 span）不会独占一行，只占内容本身大小；

        行内块元素（如 img, input）既可以设置宽高，也不会独占一行。

🚧 五、常见问题与面试点
🧠 1. 如何解释标准盒模型与 IE 盒模型的区别？

区别在于 width/height 的计算范围。

标准盒模型：width = content

IE盒模型：width = content + padding + border

🧠 2. 如何让所有元素都使用 IE 盒模型？
*,
*::before,
*::after {
  box-sizing: border-box;
}

🧠 3. 为什么会出现 “margin塌陷”？

垂直方向上，父子元素或相邻块级元素之间的 margin 会“合并”。

可通过设置 overflow: hidden; 或 padding 来避免。

🧠 4. 如何让一个盒子居中？

水平居中：

margin: 0 auto; /* 对块级元素有效 */


垂直居中（多种方式）：

display: flex;
align-items: center;
justify-content: center;