浏览器拿到 HTML 响应后渲染页面的过程

标准答案：

    解析 HTML → 构建 DOM 树；

    解析 CSS → 构建 CSSOM；

    合并 DOM + CSSOM → Render Tree；

    Layout（计算位置与大小）；

    Paint（绘制像素）；

    Composite（图层合成）。


💡CSS是什么时候加载的 ？
标准答案：
    ✅ CSS 文件不会等 DOM 树构建完才加载，它是并行加载的。
    但 ❗️CSS 解析（生成 CSSOM）会影响渲染树的构建，从而影响首屏渲染。

换句话说：

    CSS 是 异步加载 的；

    但 渲染（Render Tree 构建）必须等 CSSOM 完成；

    JS 执行也会被 CSS 加载阻塞（因为 JS 可能依赖样式计算）。

JS在浏览器渲染中的作用：
🧭 一、JS 在渲染流程中的位置概览
浏览器渲染的核心步骤是：
    HTML 解析 → 构建 DOM
    CSS 解析 → 构建 CSSOM
    DOM + CSSOM → Render Tree
    Layout → Paint → Composite

而JS在这里扮演着 【控制与打断者】的角色：
    1. JS 可以 修改 DOM、修改样式（CSSOM），因此浏览器必须在执行 JS 前确保 DOM / CSS 状态正确。
    2. 这就导致 JS 执行会影响整个渲染管线。

🧩 二、JS 的三个关键阶段
JS 资源（<script> 标签）在渲染过程中主要经历三个阶段：

    1️⃣ 加载（Loading）
    2️⃣ 解析（Parsing）
    3️⃣ 执行（Execution）

（1） 加载（Loading）
    浏览器在解析 HTML 时遇到 <script> 标签：
    <script src="main.js"></script>
    会立即发起请求下载 JS 文件；

        并且在默认情况下：
        暂停 HTML 解析
        等待 JS 加载完；
        然后执行；
        执行完再继续解析 HTML。
    
（2） 解析（Parsing）
    浏览器加载 JS 文件后，交给 JS 引擎（V8、SpiderMonkey 等）解析；
    JS 引擎会将 JS 代码转换为 可执行的 字节码； 解析成 AST 抽象语法树。
    这是 词法分析 和 语法分析 的过程。

（3）执行阶段（Execution）
JS运行在浏览器的主线程
这个线程同时负责
    HTML 解析
    CSS 解析
    JS 执行
    Layout / Paint

因此 JS 执行时会独占主线程，导致：
    DOM 构建暂停；
    页面渲染暂停；
    用户交互可能卡顿。
💡 浏览器为了流畅性，会在 JS 执行时间太长时显示 “页面无响应”。

⚙️ 三、JS 与 HTML 的相互影响
情况	是否阻塞 DOM 解析	原因
    <script> 普通脚本	✅ 会阻塞	浏览器必须暂停解析等待执行完
    <script defer>	❌ 不阻塞 DOM 解析	延迟到 DOM 完成后执行
    <script async>	❌ 不阻塞 DOM 解析	异步下载，下载完立刻执行，可能打断 DOM
    <script type="module">	❌ 不阻塞 DOM 解析	等同 defer，异步执行并支持 import/export 


🎨 四、JS 与 CSS 的相互影响

这是很多人混淆的重点：
📌 规则 1：JS 执行依赖最新的 CSSOM
当 JS 中可能访问样式信息时（例如）：

getComputedStyle(element)

浏览器必须确保当前 CSSOM 是最新的。
    因此，如果 CSS 还没加载完：
    浏览器会等待 CSSOM 构建完成；
    再执行该段 JS。

📎 结论：
CSS 不会阻塞 DOM 解析，但会阻塞 JS 执行。
📌 规则 2：JS 执行会阻塞后续渲染
因为 JS 可能修改 DOM / 样式（影响 Render Tree），
所以浏览器必须在 JS 执行完之后再进行布局和绘制。

📎 举例：
<script>
  document.body.style.background = 'red';
</script>

→ 执行后才会触发布局与绘制。


🧠 五、从线程视角看（浏览器架构）

在浏览器的 渲染进程（Renderer Process） 中：

线程	主要职责
主线程（Main Thread）	解析 HTML / CSS / 执行 JS / 构建 Render Tree
合成线程（Compositor Thread）	图层合成、滚动、动画
光栅线程（Raster Thread）	像素绘制
GPU 进程	最终渲染到屏幕

JS 在主线程中运行，而渲染、解析也在主线程上，
这就是为什么 JS 执行时间过长会造成 页面卡顿 / 阻塞渲染。

⚡️ 六、JS 对渲染性能的影响（核心优化点）
问题	原因	解决办法
首屏白屏时间长	JS 阻塞 DOM 构建	使用 defer / async
页面卡顿、掉帧	JS 占用主线程过久	拆分任务（requestIdleCallback）
样式闪烁	CSSOM 未完成 JS 就修改样式	将 JS 放在底部或等待 DOMContentLoaded
频繁回流	JS 多次修改样式或 DOM	合并操作、使用虚拟 DOM 或 DocumentFragment


****重要****
当 JS 修改 DOM 与修改 样式 时，机制不完全相同：

修改 DOM：通常不会暂停 JS，除非依赖未构建的节点。
修改样式：不会暂停 JS，但读取样式或布局信息时会触发强制刷新（导致暂停）。