---
title: "HTTP 缓存策略的演进与最佳实践"
author: "黄梓淳"
date: "Dec 07, 2026"
description: "HTTP 缓存策略演进：从 Expires 到边缘函数的精细化管控"
latex: true
pdf: true
---

## 为什么缓存仍然是 Web 性能的第一杠杆

缓存能够直接减少网络往返、降低源站负载，并让用户在视觉上感受到更快的首屏渲染。哪怕是毫秒级的延迟，也会通过更长的任务队列、更多的 TCP 连接、更多的 TLS 握手，放大成用户可感知的卡顿。现代 Web 应用动辄数兆字节的 JavaScript、CSS 与图片，缓存命中率每提升 1%，源站出流量就可能减少数千 GB；同时，CDN 边缘节点就地响应，也会显著降低跨洋延迟。因此，缓存策略的每一次迭代，都围绕着「命中率」「新鲜度」和「失效成本」这三个核心指标展开。

## 缓存策略的演进主线

HTTP 缓存的演进，可以概括为从「浏览器本地决定」到「端到端精细化管控」。1995 年，浏览器只依据 Expires 头做简单判断；2000 年前后，ETag 与 Last-Modified 引入再验证机制；2010 年后，Cache-Control 的精细指令配合 CDN，实现对公共资源与私有数据的分层治理；2018 年至今，边缘函数、103 Early Hints、Stale-While-Revalidate 等能力，让缓存策略可以在请求到达源站前就地决策。整个过程可以抽象为：从「一次性配置」转向「持续演进的工程实践」。

## HTTP 缓存的理论基石

HTTP 缓存的核心概念可以用「新鲜度」与「再验证」来概括。Freshness 指响应在「当前时间」是否仍在服务器预设的有效期内；若已过期，则需要进行再验证（Validation），即向服务器确认资源是否改变。Strong Validator（如带引号的 ETag）能唯一标识资源版本，而 Weak Validator（如 W/"v1"）则允许语义等效的不同字节流。响应头 Expires 给出绝对过期时间，Cache-Control 提供相对过期时间及多种行为指令，Age 记录响应在代理链中的存活时间，Vary 则声明哪些请求头会影响缓存键。

RFC 1945 首次定义了 Expires 与 Pragma，RFC 2616 把缓存语义并入 HTTP/1.1，RFC 7234 将缓存独立成篇并明确了「私有缓存」与「共享缓存」的界限，RFC 9111 则针对 HTTP/2、HTTP/3 及边缘计算场景做了少量勘误与扩展。

## 浏览器时代的缓存策略

早期浏览器通过 Expires 与 Pragma: no-cache 实现最基础的缓存。Expires 使用的是服务器时钟，极易因时钟偏差导致误判。ETag 与 Last-Modified 的出现，使得浏览器可以在资源未变化时仅获取一个 304 Not Modified，从而避免重复下载。Back/Forward Cache 则让用户在历史记录间切换时，页面可以直接从内存恢复，但也带来了「用户看到过期内容」的风险。Thundering Herd 问题在此时开始显现：当缓存同时过期，大量并发请求会同时击穿源站。

## Cache-Control 的精细指令

Cache-Control 取代 Expires 成为最核心的缓存头。max-age=86400 表示响应在 86400 秒内可被客户端或代理直接使用；s-maxage=3600 仅对共享缓存生效，允许源站对 CDN 设置更短的生存时间；no-cache 要求每次使用前必须再验证；no-store 禁止任何形式的存储；must-revalidate 则强制代理在过期后必须向源站确认；immutable 明确告知浏览器该资源永不修改，可跳过条件请求。指令之间以逗号分隔，且顺序不影响语义。

## 版本化 URL 与长期缓存

在构建阶段为文件名注入内容哈希，可实现「内容不变则 URL 不变」的长期缓存策略。以 Webpack 为例，chunkhash 会根据文件内容生成 8 位十六进制串，输出形如 app.3f8c2b1d.js 的文件。服务器可对其设置 Cache-Control: public, max-age=31536000, immutable，浏览器与 CDN 将在 1 年内不再发起条件请求。版本回滚时，只需修改 HTML 中引用的 URL 即可，旧文件自然保留在 CDN 上，实现了「软失效」。

## 边缘缓存与 Stale-While-Revalidate

CDN 节点在收到请求后，若发现资源已过期，可先返回旧版本，同时在后台发起异步再验证，这就是 Stale-While-Revalidate 的核心逻辑。指令 stale-while-revalidate=30 表示允许在过期后 30 秒内继续使用旧响应，同时触发后台更新；stale-if-error=600 则允许在源站故障时继续使用陈旧响应 10 分钟。这两个指令大幅降低了「缓存击穿」对用户体验的影响。

## Vary 头的陷阱

Vary: Accept-Encoding 可使 Gzip 与 Brotli 版本分别缓存，但若再加上 Vary: Accept、Vary: Cookie，组合后的缓存键数量会呈指数级增长，导致命中率骤降。最佳实践是把「内容协商」与「个性化」解耦：静态资源仅使用 Accept-Encoding，而把 Cookie 等个性化因素移至 URL 参数或请求头白名单，配合 Edge KV 做动态渲染。

## 构建工具自动注入

Vite 在打包时会自动为入口文件添加版本参数，并把静态资源上传至对象存储，同时写入 Cache-Control 头。开发者只需在 vite.config.ts 中声明：

```ts
import { defineConfig } from 'vite';
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        entryFileNames: 'assets/[name].[hash].js',
        chunkFileNames: 'assets/[name].[hash].js',
        assetFileNames: 'assets/[name].[hash][extname]'
      }
    }
  }
});
```

上述配置会让所有资源文件名包含内容哈希，服务器可据此设置长期缓存。

## Next.js ISR 的工作原理

Next.js 的增量静态再生成（ISR）允许页面在边缘节点上「按需」重新生成。开发者在 getStaticProps 中设置 revalidate: 60，意味着该页面在 CDN 上的副本最多存活 60 秒，之后下一次请求会触发后台重新生成。代码如下：

```ts
export async function getStaticProps() {
  const data = await fetchData();
  return {
    props: { data },
    revalidate: 60
  };
}
```

该机制既保留了静态站点的性能优势，又允许内容在分钟级内更新。

## Cloudflare Workers 动态缓存规则

边缘函数可在请求到达源站前改写响应头，实现细粒度缓存策略。例如：

```js
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  if (url.pathname.startsWith('/api/private')) {
    return fetch(request, { cf: { cacheEverything: false } });
  }
  const response = await fetch(request);
  response.headers.set('Cache-Control', 'public, max-age=3600, stale-while-revalidate=30');
  return response;
}
```

上述代码对私有接口禁用缓存，对公共接口设置 1 小时生存期并允许 30 秒的陈旧响应。

## 电商首页的 ESI 聚合

某电商首页由「公共导航」「个性化推荐」「实时库存」三部分组成。公共导航可被 CDN 缓存 5 分钟；个性化推荐通过 Edge KV 读取用户画像后实时渲染；实时库存则使用 ESI 标签从源站拉取并合并。响应头示例：

```http
Cache-Control: public, max-age=300, stale-while-revalidate=60
Surrogate-Control: content="ESI/1.0"
```

CDN 在收到请求后解析 ESI 标签，分别拉取各片段，再拼接成最终 HTML，实现了「公共内容边缘缓存，个性化内容动态生成」的混合策略。

## SaaS Dashboard 的 ETag 细粒度控制

SaaS 仪表盘需要既保证数据新鲜，又避免频繁传输。服务端为每份报表生成带资源版本号的 ETag，例如 "report-42-v3"，并设置 Cache-Control: private, max-age=0, must-revalidate。浏览器每次打开页面都发起条件请求：

```http
If-None-Match: "report-42-v3"
```

若版本未变，服务器返回 304，客户端直接使用本地缓存；若版本更新，则返回 200 并附带新 ETag，实现了「按需更新」。

## 多层代理导致的 Age 累加

当请求经过公司代理、公司出口 NAT、CDN 节点等多层时，每一层都可能给 Age 头累加秒数。若源站设置 max-age=60，而用户实际看到 Age=120，则浏览器会误判为已过期。解决方案是在最外层代理统一重置 Age，或使用 CDN-Cache-Control 覆盖内部 Age。

## Vary 头爆炸式组合

若把 Vary: Accept-Encoding, Accept, Cookie, User-Agent 同时写入响应，CDN 需要为每种组合单独缓存。某站点实测发现，4 个 Vary 头导致缓存键数量增长至 2000 倍，命中率从 92% 跌至 31%。修复方式是将 Accept 与 User-Agent 剥离，仅保留 Accept-Encoding，并把 Cookie 信息写入自定义请求头 X-User-Segment，由 Worker 根据该头做动态渲染。

## 调试利器

Chrome 开发者工具的 Network 面板可查看「Size」列中的「(from disk cache)」或「(from memory cache)」；Timing 标签能看到「Blocking」「DNS」「SSL」各阶段耗时。HTTPie 的 --stream 参数可在命令行实时查看响应头：

```bash
http --stream GET https://example.com/api/data
```

若需快速验证缓存规则，可访问「Cache-Control Playground」在线服务，输入不同指令组合，观察浏览器与代理的行为差异。

## 未来展望

Private Access Tokens 允许浏览器向边缘节点证明自己是真实用户，而不暴露 Cookie，从而在保护隐私的同时维持较高的缓存命中率。Signed Exchanges（SXG）则把签名后的页面分发给搜索引擎或社交平台，AMP 缓存策略也随之演进。QUIC 与 WebTransport 引入的 0-RTT 与多路复用，可能会让「连接级缓存」成为新的研究方向。


缓存策略不是一次性配置，而是需要持续观测、持续调优的工程实践。把「可观测 + 可回滚 + 可度量」作为团队的缓存文化，立即为关键资源打上明确的 Cache-Control 标签，是迈向高性能 Web 的第一步。
