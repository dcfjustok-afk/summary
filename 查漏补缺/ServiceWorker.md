Sercvice Worker

1) 概览 ✅
    一种运行在浏览器后台的worker脚本（独立线程）。拦截网络请求、控制缓存、支持离线、推送通知等。
    他不是页面里运行的JS， 不可以直接访问DOM，只能通过PostMessage 与 client 通信。

    使用它可以实现
        离线体验
        资源缓存加速
        精细化网格控制
        背景同步
        渐进式应用

2) 核心概念与职责 🧠
    
    Worker Thread 独立线程 ： 不会堵塞主线程，生命周期由浏览器管理
    事件驱动 ： install 、 acativate 、 fetch 、 message 等事件
    缓存API （Cache Storage）： 用于存储和检索请求的响应， 实现离线缓存
    Fetch interception：用 event.respondWith() 拦截导航与资源请求并返回自定义响应（缓存/网络）。🔀
    Clients API：clients.matchAll()、clients.openWindow() 等，用于与受控页面交互。🔗

3) 注册与作用域 📌
// main.js（页面端）
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/' })
    .then(reg => console.log('SW registered:', reg))
    .catch(err => console.error('SW register failed:', err));
}

scope 决定 SW 控制的目录范围（/ 则控制整个站点）。⚓
SW 必须通过 HTTPS 提供（localhost 除外）。🔐

4) 生命周期（关键事件）⏳
install
    用于预缓存 静态资源 。 通常 结合 event.waitUntil() 确保缓存完成后再激活 SW。

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open('app-v1').then(cache => cache.addAll(['/','/index.html','/app.css','/app.js']))
  );
  // 可选择跳过等待（谨慎）
  // self.skipWaiting();
});
注意：安装成功并不意味着立刻控制页面（可能需要 activate）。

Activate（激活） 🔧

清理旧缓存、接管客户端（clients.claim()）。

self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys().then(keys => Promise.all(
      keys.filter(k => k !== 'app-v2').map(k => caches.delete(k))
    ))
  );
  self.clients.claim();
});

5) 缓存策略（核心）🗂️

1. cache-first 策略     离线优先
    先从缓存中查找请求资源，如果存在则返回，否则从网络获取。
    适用于静态资源（如图片、字体），可以快速响应并减少网络请求。

2. network-first 策略     在线优先  
    先从网络获取资源，如果成功则缓存并返回，否则从缓存中返回。
    适用于动态内容（如 API 数据），可以确保数据实时性。

3. Stale-While-Revalidate（旧的先返回，异步更新） ⏱️

场景：既要快速响应，又要后台更新缓存。

event.respondWith(
  caches.match(event.request).then(cached => {
    const networkFetch = fetch(event.request).then(resp => {
      caches.open('runtime').then(cache => cache.put(event.request, resp.clone()));
      return resp;
    });
    return cached || networkFetch;
  })
);

4. Cache Only / Network Only（极端策略） 🧯

Cache Only：只用缓存（适合已打包静态资源）

Network Only：只走网络（适合敏感请求或实时数据）



6) 离线与资源更新（缓存版本化）🔁

    使用 缓存名带版本号（app-v1 -> app-v2），在 activate 中删除旧版缓存。🧹

    更新流程常见问题：

    浏览器会下载新 SW，但默认不会立即激活，直到所有受控页面关闭或 SW 调用 skipWaiting()。

    推荐做法：在页面检测到新 SW 安装完成后，提示用户“有新版本，点击刷新”并在用户确认后发送消息让 SW skipWaiting() 并 clients.claim() 接管，然后 location.reload()。🔔

7) 安全与同源 / HTTPS 要点 🔐

必须通过 HTTPS（localhost 特例）。

同源策略：SW 受同源限制；只能控制同源范围内的页面，scope 也会限制路径访问。

凭证（cookies/authorization）：默认 fetch 会发送凭证需明确 credentials，缓存响应时注意敏感数据不应被公开缓存。🔒

避免被滥用：谨慎缓存带身份认证的响应，使用 Cache-Control: private/no-store 或网络优先策略。🚫



结语 ✨

Service Worker 是一把强大的工具：正确使用可以极大提升用户体验（首屏速度、离线可用性、消息到达能力）；错误使用则可能带来缓存混乱、隐私泄漏与更新困扰。最佳实践是：分层缓存策略 + 语义化版本管理 + 清晰的更新提示。如果你要上线生产环境，推荐使用 Workbox 或成熟的构建流程来生成 precache 列表，并在发布流程中处理缓存版本与用户通知。🔧🧪