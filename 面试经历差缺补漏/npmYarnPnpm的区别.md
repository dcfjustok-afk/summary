1
    Npm、Yarn、Pnpm 的区别

工具	特点	问题
npm	Node 官方包管理器	node_modules 体积大、重复安装
yarn	更快、并行安装	依然存在重复依赖
pnpm	采用符号链接共享依赖	节省磁盘、安装极快


2
    为什么有了 Npm 和 Yarn 还需要 Pnpm
因为 npm 和 yarn 都会在每个项目中复制完整依赖树，浪费空间。
pnpm 采用 硬链接 + 软链接机制，共享依赖版本，只安装一次，大幅减少磁盘占用。
此外，pnpm 默认严格模式，能防止“幽灵依赖”问题，更符合 Node 模块规范。



1、什么是npm
npm（Node Package Manager） 是 Node.js 官方的包管理工具。
    它是目前全球最大的 JavaScript 包管理生态，用于：
        安装开源依赖包；
        管理项目依赖版本；
        发布自己的 npm 包；
        跨项目共享模块。

📦 当你执行：
npm install axios

npm 会：
    从 npm registry（npm 官方仓库）下载 axios；
    解析依赖树；
    将包安装到 node_modules/；
    写入或更新 package-lock.json。


2、npm工作原理
    安装依赖时，npm 会：
        解析 package.json 中的依赖；
        递归下载依赖的依赖；
        将下载的包安装到 node_modules/ 中；
        写入或更新 package-lock.json。

3、npm的痛点
    3.1❌ 重复依赖浪费磁盘
        每个项目都有自己的 node_modules；
        相同版本的包会被重复下载与存储。
    3.2⚡ 安装速度慢
        网络请求多；
        解压 + 构建过程耗时；
        特别是在中国区下载时经常超时。
    3.3⚠️ “幽灵依赖”问题
        某个包隐式依赖另一个包，即使主项目未声明；
        导致不同机器安装结果不一致。


4、yarn的出现

⚙️ 特点
并行下载：并行解析依赖，比 npm 更快；
本地缓存：同一个包只下载一次；
锁文件（yarn.lock）：精确锁定依赖版本；
命令一致性：yarn install、yarn add、yarn remove 等。

5、pnpm的诞生
    节省磁盘空间，加快安装速度。
⚙️ pnpm 的核心原理

传统 npm/yarn 安装方式：

    node_modules/
    ├─ react/
    ├─ react-dom/
    └─ axios/

每个项目会复制完整依赖，浪费大量空间。
pnpm 的方式：

node_modules/
 ├─ .pnpm/          ← 实际依赖存放在这里
 │   ├─ react@18.2.0/
 │   ├─ axios@1.6.0/
 └─ react → 软链接到 .pnpm/react@18.2.0/node_modules/react
 
📌 即：pnpm 使用了“符号链接 + 全局缓存”机制。

同一版本包只安装一次；

不同项目共享缓存；

node_modules 实际是一个“虚拟链接树”。
