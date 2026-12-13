---
title: "LOVE NEST · 运行在 Cloudflare Workers 上的个人站点全栈方案"
slug: love-nest
published: 2026-12-04
draft: false
order: 40
description: "把 PHP 站点模板在构建期拍平为纯静态产物，交给 622 行 Worker 负责路由、接口应答、D1 内容层、两个 Durable Object 与自写后台：91 次提交、909 个构建文件、13 张内容板块，一份完整的架构与实现留档。"
image: "https://img.lonelybing.top/file/post/1797177617017_%E5%B0%81%E9%9D%A2.webp"
status: "published"
tags:
  - Cloudflare Workers
  - D1
  - Durable Objects
  - PHP
  - 自托管
  - 架构留档
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Bingak/LikeGirl-CE-Workers"
lang: "zh_CN"
---

## 项目概述

LOVE NEST 是一套用于记录两人日常的个人站点：首页、相册、点滴、清单、留言墙、时间轴、关于，共 18 个页面，配一套不依赖任何框架的自研后台。

它并非某个现成 CMS 的主题，而是一套**纯静态 PHP 模板 + 构建期预处理 + Cloudflare Worker 运行时**的三段式方案：

```
site/public/*.php          →  构建脚本拍平  →  deploy/worker/assets/  →  Worker 分发
（23 个 PHP，38690 行）    （Python，535 行）   （909 文件，41.5 MB）   （622 行路由）
```

站点本体已于 2026-12-10 下线，全站统一响应同一页「后会有期」：**没有删掉任何业务代码**，下线只是在 Worker 中增加一个分支。仓库保留完整实现，本文即为其 README 级留档。

::github{repo="Bingak/LikeGirl-CE-Workers"}

~~需要说明的是，这站已经关闭。~~ 下文全部以代码为准。`docs/` 中那份旧文档所写的「单一大快照 `site/data/site-content.json`」「KV 缓存 token」「wrangler ^3」三条均已失效，<span style="color:#c9828a">不应作为参考</span>。

## 技术选型

| 层 | 选型 | 规模 |
| --- | --- | --- |
| 页面 | 手写 PHP 模板（实际输出纯 HTML） | 23 个文件 / 38690 行 |
| 前端 | 原生 JS 模块 + PJAX，无框架、无打包 | 23 个入库模块 / 21802 行（部署后 26 个） |
| 构建 | Python 标准库，零第三方依赖 | 5 个脚本 1072 行 + 365 行重写器 |
| 运行时 | Cloudflare Workers（ESM） | 14 个模块 / 3245 行 |
| 数据 | D1（内容）+ 2 个 SQLite-backed Durable Object（活数据） | 13 张板块行 |
| 后台 | 手写 SPA，无框架 | 13 个模块 / 6070 行 |
| 托管 | Workers Static Assets，`run_worker_first` 21 条 | 909 文件 / 41.5 MB |
| 测试 | `node --test` + `unittest`，全离线 | 25 份 / 185 用例 |

==核心取舍：不做 SSR，也不做纯 SPA。== 页面 HTML 在仓库中即为成品，浏览器拿到即渲染；数据由前端在运行时向 `/api/site-content` 请求一次，再把 DOM 中的占位节点水合成真实内容。**首屏不依赖 JS，内容更新不依赖重新部署。**

文中出现的 `==` 高亮、`~~删除线~~`、`:spoiler[隐写]`、`<span style="color:#c9828a">换色</span>`、`<span style="font-size:28px">字号</span>` 均为博客渲染器的既有语法，用于本文排版，不属于项目功能。

## 架构总览

```mermaid
graph LR
    A["浏览器"] -->|"HTML / 接口"| B["Worker index.js（622 行）"]
    A -->|"静态资源"| S["Static Assets（909 文件）"]
    B --> C["D1: likegirl-content（13 张板块行）"]
    B --> D["DO: Messages（留言）"]
    B --> E["DO: Engagement（计数/评论）"]
    B --> F["GitHub Git Data API（后台写入）"]
    F --> G["Workers Builds（自动重新部署）"]
    B --> H["Open-Meteo / Resend / 高德"]
```

三个决定整体形状的判断：

1. **`run_worker_first` 只放行页面与接口**。21 条规则中 20 条为否定式，且否定优先于 `"/*"`，于是 `/*.css`、`/*.js`、`/*.png` 等全部由边缘直接返回，**不消耗 Worker 请求配额**；只有 HTML、接口与后台进入 Worker。
2. **响应头带固定标记** `X-Offline-Site: loveylove.cn`，可据此判断某次请求是否经过 Worker，排查缓存问题时尤其省事。
3. **数据按变化频率分家**：更新较慢的站务内容进 D1（按板块分 13 行），频繁变化的留言、点赞、评论进 Durable Object（自带 SQLite 与事务）。

## 构建流水线

`npm run build` 即 `python3 scripts/build_site.py`，输出 `deploy/worker/assets/`（909 文件）与 `deploy/worker/src/*.generated.js`（`api-data.generated.js` 105 KB + `album-ids.generated.js` 73 B）。

当前实际输出：

```bash
$ python3 scripts/build_site.py
1/4 Preparing build workspace ...
2/4 Loading site/serve.py URL rewriter ...
      719 captured resources, 725 URL aliases
      staged 647 checked-in emoji images
      injected map credentials from the environment
3/4 Emitting API data module ...
      cache-busted 12 html pages (cb=56a0077d133f)
      28 API responses, 909 assets indexed
4/4 Copying rewritten workspace to deploy/worker/assets ...
      stamped 31 html pages
      staged 909 files (909 present)
Done.
```

### 阶段 1：拷贝工作区

`site/public` 整棵 `copytree` 到 `.build/`，清掉旧的 query 后缀快照，再用 `index.php` 重新生成一份 `index.html` 别名——因为访问 `/` 时 Static Assets 优先返回 `index.html`。

### 阶段 2：把本地预览服务器当库 import

`scripts/build_site.py` 直接 `import serve`，将 `site/serve.py` 用作**构建期 URL 重写器**。这是整套构建中最关键的一步：

```python
SORTED_URLS = sorted(URLMAP, key=len, reverse=True)

def rewrite(text):
    for url in SORTED_URLS:
        if url in text:
            text = text.replace(url, URLMAP[url])
    return text
```

`URLMAP` 来自 `site/manifest.json` 的 **719 条**「原始 URL → 本地文件」映射，按长度倒序排列，因此再长的 Google Fonts `css2?family=...` 或被截断的 weavatar 哈希也不会被短前缀错误截断。**同一份代码既是本地 dev server，又是构建期重写器**，不会出现「本地正常、线上 404」这类漂移。

同一阶段还注入三项内容：

- **高德凭据**：`MAP_FIELDS = {"amapKey": "AMAP_WEB_KEY", "securityJsCode": "AMAP_SECURITY_CODE"}`。环境变量缺失时写入脱敏空值并打印 `map credentials not set; shipping with the map disabled`，地图整体关闭——**缺 key 不会崩溃，只会少一块功能**。
- **表情资源**：648 个表情文件、**647 个条目**分 6 包，构建时复制为 `OwO/emoji.json` 与 `OwO/images/`。
- **相册 ID 模块**：`album-ids.generated.js`，73 字节，供前端做相册引用。

### 阶段 3：产出 API 数据模块

遍历 `site/data/*.json`，逐个执行 `serve.rewrite()`，把 13 个板块投影为公开快照，汇编成两个导出：

- `API_DATA` —— **28 个键**（`chat-data`、`site-content`、`timeline`、`weather`、`random_quote`、`map_*` 系列、`photos_*` 四组相册分页等）
- `ASSET_INDEX` —— **909 条**资产路径，Worker 的 `resolveFile` 依赖它做前缀匹配

这两个模块是运行时全部离线数据的来源，**Worker 内没有任何手写数据副本**。

### 阶段 4：缓存戳

```python
pattern = re.compile(r"\?wm=dd89348a(?!&cb=)")
# ⇒ ?wm=dd89348a&v=1.0.21  →  ?wm=dd89348a&cb=<sha256 前 8 位>
```

`(?!&cb=)` 这个负向前瞻保证重复构建**不会让戳层层叠加**：已带 `&cb=` 的 URL 不会被二次改写。该细节是在一次重复构建事故之后补上的。

## Worker 请求生命周期

`deploy/worker/index.js` 是唯一入口，判定顺序本身即一份架构说明：

| # | 分支 | 行为 |
| --- | --- | --- |
| 1 | `http:` 且非 localhost | **301 到 https**（Cookie 带 `Secure`，http 打开会登录失效、访客数虚高） |
| 2 | `isPageRequest(path)` | 返回**告别页**，`no-store` |
| 3 | `/services/message.php` | 留言提交（限流 + 审核） |
| 4 | `/services/message-list.php` | 留言列表（快照 + DO 合并） |
| 5 | `/panel`、`/panel/`、`/panel.html`、`/admin-console` 等 | **302 到 `/admin/`** |
| 6 | 任意 GET/HEAD/POST | 读 `liveData(env)`，缺 `chat-data` / `random_quote` 时回落 `API_DATA` |
| 7 | `/api/site-content`、`/assets/map-api.php` | 经 `MESSAGES` DO 拉实时留言并 `mergeLiveMessages` |
| 8 | `/api/admin/*` | 交给 `handleGitAdmin` |
| 9 | `/api/engagement` | 点赞 / 浏览计数 |
| 10 | `/services/interaction.php` | 快照留言 + DO 留言**去重合并** |
| 11 | 图片上传 | `handleMediaUpload` |
| 12 | `/page.php?id=N` | 服务端渲染文章页，找不到回落 `page.php__id=N.html` 快照 |
| 13 | `/OwO/emoji.json` | 表情清单 |
| 14 | `/services/random_quote.php` | 随机一言（真随机，非固定回退句） |
| 15 | `/api/site-content` | 内容 + `stats.messages.total` |
| 16 | `/admin/` 与 `/admin/*.js\|css` | 加 CSP + `nosniff` |
| 17 | `/services/weather.php` | Open-Meteo，带 `caches.default` |
| 18 | `/vercount/api/v2/log` | **反代**到 `events.vercount.one` |
| 19 | POST 到 `/services/*`、`/assets/*`、`/panel/*`、含 `login` | 本地桩，前端 JS 不报错 |
| 20 | 其它 GET/HEAD | `apiGet` → `resolveFile` → `fetchAsset` |

第 6 步的回填注释值得保留：

> *一言不回填的话，随机一言接口会永远落到兜底那一句，看起来像「只有一条」。*

==这类缺陷不会抛出异常，只会让人误判数据源本身有问题。==

### resolveFile：把 query 也当作路径

`/album-detail.php?code=X` 这类请求，纯静态托管本无解。解法是**把 query 编码进文件名**，再按三级顺序查找：

1. `<base>__<safe(query)>.html`
2. `<base>__q_<sha256 前 12 位>.html`
3. 先试 base 本身，再用 `base.slice(0, 36) + "__"` 前缀在 `ASSET_INDEX` 中检索

最后兜底 `index.html` / `index.php` / `admin_login.php`，仍不命中则 `<trimmed>.html`。

存在性探测使用对 `ASSETS` 绑定的**条件 HEAD**：

```js
const res = await env.ASSETS.fetch(new Request(url, {
  method: "HEAD", headers: { "If-Match": "*" },
}));
return res.status < 400 || res.status === 412;
```

选择 `If-Match` 而非 `GET`，是因为只需要知道「有没有」，不希望把 4 MB 的中文字体拉进 Worker 内存。`fetchAsset` 中还有 `redirect: "follow"`，用于消化 ASSETS 绑定的 307——否则浏览器会拿到一个指向内部路径的跳转头。

### 缓存策略：三档，各有依据

```js
if (suffix === ".html" || ".htm" || ".php") return "no-store";
if (resolved.startsWith("admin/"))          return "no-cache";
if (url.searchParams.has("wm") || "v")      return "public, max-age=31536000, immutable";
return "public, max-age=3600";
```

- **HTML → no-store**：内容随时被后台修改，缓存住即事故。
- **后台 → no-cache + ETag**：代码注释写明「长缓存会让改版后的 app.js 停留在旧文件上」——<span style="color:#c9828a">后台改版时确实被长缓存拦下过一次</span>。
- **带构建戳的资源 → 一年 immutable**：几 MB 中文字体重新下载的代价太高。
- **其它 → 1 小时**：头像与用户上传图需要较快刷新。

## 内容层：13 张板块，一行一块

早期所有内容塞在一个 `site-content` 大 JSON 中，后拆成 KV 的 `content:<section>` 多键，最终统一收进 D1。`deploy/worker/content-store.js` 开头记录了这段演进：

> 13 个顶层板块各占一行，读写都按板块进行，不再有聚合键，也不再回落 KV。
> 这样后台改一条小数据只更新对应行，排查时也能直接看到某一块到底存在哪。

```sql
content(section TEXT PRIMARY KEY, value TEXT, updated_at TEXT)
content_meta(key TEXT PRIMARY KEY, value TEXT)
settings(key TEXT PRIMARY KEY, value TEXT)   -- GitHub token、通知设置
```

13 个板块：`site`、`location`、`status`、`moments`、`albums`、`photos`、`messages`、`events`、`milestones`、`commentSettings`、`timeline`、`articles`、`loveDays`。

### 读取时的三层归一化

内容从 D1 取出后并不直接交给前端，中间有三道处理：

1. **`content-schema.js`（59 行）** 负责结构兼容：`copyright` ↔ `Copyright`、`eventname` ↔ `name`、`album_id` ↔ `album_code`、`coords` ↔ `photo_lng/lat`、`timestamp` → `timeStr`。老数据不做迁移，读取时转换。
2. **`live-content.js`（210 行）** 负责业务合并。最典型的是 `mergeLoveDays()`：把 `milestones` 合并进 `loveDays`，判重使用一条**中文月份正则**：

   ```js
   new RegExp(`${day.date.slice(5,7).replace(/^0/,'')}(月|/|-)`).test(
     `${existing.title} ${existing.note} ${existing.desc}`)
   ```

   同一件事在两个板块各写一次（「10 月 1 日」与「10月」），也能识别为同一条。
3. **`canonicalAlbumCode()`** 把相册引用归一为真实 `code`：先按 code 找，再按标题找，再按 1 基序号找，仅存在一个相册时无条件归位。`repairAlbums()` 同时删除 `album_id`，只保留 `album_code`。

==之所以做到这个程度：后台由人工填写，而人工填写必然出现偏差。==

## 互动层：两个 Durable Object

站点的活数据全部落在两个 SQLite-backed DO 中，不写入 D1。

### Messages

```sql
messages(id, parent_id, name, qq, text, city, weather, weather_icon,
         latitude, longitude, user_agent, created_at, pending)
hidden_messages(id)
rate_limits(visitor, created_at)
settings(key, value)
```

限流与长度上限均为硬编码常量，运行尺度可从数值直接读出：

```js
MAX_BODY = 12 * 1024;   MAX_ROWS = 500;
RATE_WINDOW_MS = 60_000; RATE_LIMIT = 4;   // 一分钟四条
TEXT_LIMIT = 1000;  NAME_LIMIT = 40;
CITY_LIMIT = 80;    WEATHER_LIMIT = 80;
```

### Engagement

```sql
counters(key, value)                 -- 浏览量
seen(scope, visitor)                 -- 去重
likes(target_type, target_id, visitor)
message_likes(...)
comments(id, target_type, target_id, visitor, name, text, created_at, status)
```

评论 500 字上限、30 秒冷却；点赞以 `lg_message_likes` Cookie 保证幂等；访客标识为 `lg_visit` Cookie（`HttpOnly; Secure; SameSite=Lax`，有效期一年）。

### 一处容易遗漏的合并逻辑

`/services/interaction.php` 的留言列表来自**两个来源**：构建期快照与 DO 实时数据。简单拼接会让同一条留言出现两次：

```js
const liveIds = new Set(storedMessages.map(item => String(item.id)));
const publicMessages = [
  ...snapshotMessages.filter(item => !liveIds.has(String(item.id))),
  ...storedMessages,
];
```

先用 DO 的 id 集合取**差集**，再拼接。DO 侧同时已过滤 `pending`（待审核）、`hidden`（隐藏）以及管理员维护的 `hiddenIds`。

## 后台：13 个模块，6070 行，零框架

| 模块 | 行数 | 职责 |
| --- | --- | --- |
| `app.js` | 2186 | 路由、状态、板块表单、保存批处理 |
| `album-manager.js` | 785 | 相册与照片归属 |
| `media-upload.js` | 551 | 单图上传 + 质量滑杆 |
| `batch-upload.js` | 501 | 批量上传与进度 |
| `manage-list.js` | 394 | 通用列表编辑 |
| `rich-editor.js` | 388 | 富文本编辑器 |
| `dropdown.js` / `date-picker.js` / `lg-modal.js` | 336 / 281 / 248 | 交互基础件 |
| `amap-place.js` | 205 | 高德选点 |
| `emoji.js` / `momentum-scroll.js` / `admin-search-date.js` | 78 / 72 / 45 | 细节模块 |

### 鉴权：四位数字验证码 + HMAC 令牌，全链路自实现

```
captcha token:  <13 位过期秒>.<16 字节 nonce>.<43 字符签名>
captchaMac   =  HMAC(secret, "admin-captcha:v1:" + origin + ":" + challenge + ":" + answer)
```

答案**从不下发**，服务端只发 SVG 与签名；校验使用常量时间比较（`diff |= a.charCodeAt(i) ^ b.charCodeAt(i)`），`CAPTCHA_TTL = 120_000`。会话 Cookie 为 `git_admin`，payload 内为 `{role, exp}`，`role` 仅接受 `bing` / `yoren`，有效期由 `ADMIN_SESSION_TTL = 14 * 24 * 60 * 60` 决定。

~~「前端校验验证码」这种写法在这里一次都没有出现。~~

### 写入：一次保存 = 一个 commit

点击保存时，Worker 并非「改一个文件提交一次」，而是：

1. 收集本次**所有变化的板块**；
2. 通过 GitHub **Git Data API** 获取最新 tree；
3. 建 blob → 建 tree → 建 commit → 更新 ref，**合并为单个 commit**；
4. 触发 Workers Builds 自动部署。

因此 `git log` 中全是 `Update status, albums, photos (bing)` 这类批量提交，**没有「改一个字提交一次」的污染记录**。

写入前还有三道闸：

```js
ROOT_KEYS  // 仅允许 13 个板块名
BAD_KEY    = /^(?:__proto__|prototype|constructor)$/i
SECRET_KEY = /(?:password|passwd|secret|token|credential|authorization|
                api[_-]?key|amapkey|securityjscode|private[_-]?key|client[_-]?secret)/i
MAX_BYTES  = 512 * 1024
```

白名单拦截原型污染，`SECRET_KEY` 正则拦截「顺手把密钥写进内容里」，单次上限 512 KiB——Worker CPU 时间有限，超出即截断，不如提前拒绝。

## 前端：PJAX 为骨，模块为肉

```
lg-app.js         1461   配置、TimerManager、LazyLoad、AOS、Toast
lg-components.js  1401   轮播、礼花、头像交互、Masonry
lg-map.js         5147   足迹地图（体量超过任何单页）
lg-pjax.js        1055   PJAX 生命周期 + Loading
lg-chat.js         926   对话回放（打字机 + 语音 + 倍速）
lg-context-menu.js 861   自定义右键菜单
page-*.js         ~9000  各页面专属逻辑
```

**PJAX 是唯一的页面切换通道**：所有内链进入 `#pjax-container` 替换片段，脚本不重载、音频不断、地图不重建。Loading 不是转圈，而是 12 个点沿 `--r` 角度（`0deg → 330deg`，步长 30）分布在圆环上依次延迟——由 CSS 变量驱动的追逐效果。

页面模块按 `data-*` 约定接管，业务页不关心实现：

- 点赞：`data-like-target="article" data-like-id="123"`
- 浏览量：`data-view-count="article:123"`
- 浏览上报：`<body data-view-target="article" data-view-id="123">`

`lg-interaction.js` 只负责扫描这些属性、批量查询、toggle 与动画。

## 告别页：160 行，一个 `isPageRequest`

```js
const NON_PAGE_PREFIXES = ["/services/", "/api/", "/assets/", "/Style/",
  "/uploads/", "/OwO/", "/admin", "/vercount/", "/cdn-cgi/"];

export function isPageRequest(path) {
  const lower = path.toLowerCase();
  for (const prefix of NON_PAGE_PREFIXES) {
    const bare = prefix.replace(/\/$/, "");
    if (lower === bare || lower.startsWith(prefix)) return false;
  }
  if (path === "/" || path.endsWith("/")) return true;
  if (/\.(?:php|html?)$/i.test(path)) return true;
  const last = path.slice(path.lastIndexOf("/") + 1);
  return !last.includes(".");
}
```

规则很短：**资源前缀放行，无扩展名的路径按页面处理**（因此 `/messages`、`/timeline` 也进入告别页）。命中即返回一页 `#0f0d12` 底色、两层径向光斑、衬线字体的「后会有期」，并附 `no-store` 与 `noindex, nofollow`——<span style="color:#c9828a">既然已经告别，就不必留在搜索引擎里</span>。

文件头注释只保留一句运维说明：

> 想恢复时把 `index.js` 里调用 `goodbyeResponse` 的那段分支删掉即可。

==整站下线，内容代码一行未删。== 停运因此是一次可逆操作。

## 测试：25 份，185 个用例，全离线

测试已整体移出构建路径，归档在 `Old/test/`（`Old/` 整棵目录被 gitignore）。由此 `scripts/` 只剩 6 个真正参与构建的文件，`deploy/worker/` 只剩 14 个生产模块，部署上传面清晰可控，测试仍可一键运行。

```bash
node --test Old/test/*.test.js Old/test/worker/*.test.js   # 19 份 / 123 用例
for f in Old/test/*.test.py; do py -3 "$f"; done           # 6 份 / 62 用例
```

Worker 侧 14 份覆盖路由、后台会话、GitHub 写入、留言通知、日程时间、静态缓存、emoji 头像、文章页白名单、内容 schema；脚本侧 6 份覆盖后台字段契约、构建产物、富文本契约、上传契约、内容 schema、页面索引时间；另有 5 份前端模块与浏览器冒烟测试。

实地运行结果：**Node 123 / 123 通过**；Python 六份共 62 个用例，**61 通过、1 失败**。失败项是 `Old/test/static_content.test.py:175` 的 `test_baked_pages_use_the_canonical_romance_start_time`：

```
AssertionError: '2026-11-08T13:20' != '2030-01-01T00:00'
```

它断言 `head.php` 烘焙的 `startTime` 与 `site.json` 一致。下线时 `site.json` 被重置为占位值 `2030-01-01T00:00:00+08:00`，而 `head.php` 仍保留 `2026-11-08T13:20`——<span style="color:#c9828a">属于数据未同步，而非脚本失效</span>，断言本身仍然正确。

一条硬性约定写在 README 里：**测试均不写入真实仓库或线上数据**。因此 `git-admin.test.js` 有 721 行，比被测的 `git-admin.js`（612 行）更长。

<span style="font-size:22px">测试体量超过实现，是这套代码里少见的正向指标。</span>

## 目录结构

```
LikeGirl/
├── site/
│   ├── public/            239 个文件 / 32 MB —— 页面模板与静态资源
│   │   ├── lovelist.php   184 KB · 5100 行
│   │   ├── index.php      178 KB · 4694 行
│   │   ├── head.php       105 KB · 3320 行（各页共用 head 片段）
│   │   ├── assets/js/     23 个入库模块 · 21802 行
│   │   ├── Style/         26.6 MB / 166 文件（字体、图标、vendor、DPlayer）
│   │   └── uploads/       1.7 MB / 10 文件
│   ├── data/              18 个 JSON 快照 + content/ 13 个板块
│   ├── src/               4 个构建期注入脚本 · 2207 行
│   ├── serve.py           零依赖本地预览服务器，同时充当 URL 重写器
│   └── manifest.json      719 条抓取资源映射
├── deploy/
│   ├── worker/            index + 13 个业务模块（纯生产代码）
│   ├── worker/assets/     构建产物，909 个文件 / 41.5 MB（gitignore）
│   └── admin-ui/          13 个后台模块 · 6070 行
├── scripts/               构建期模块 · 1072 行（5 个 Python + 1 个 SQL）
├── assets/emoji/          648 个文件 / 8.9 MB · 6 包 · 647 个条目
├── docs/                  代码块.md · 后台使用说明.md
└── Old/                   历史存档 · test/ 25 份测试 · _scratch/ 验证残留
```

## 部署

```bash
npm install
python3 scripts/build_site.py     # 等于 npm run build
wrangler deploy                   # 等于 npm run deploy
```

需要在 `wrangler.jsonc` 中绑定：

- **D1** `DB` → `likegirl-content`（先执行 `scripts/d1-schema.sql`）
- **DO** `MESSAGES` → `Messages`、`ENGAGEMENT` → `Engagement`（migration 均为 `new_sqlite_classes`）
- **Static Assets** `ASSETS` → `./deploy/worker/assets`

以及若干环境变量：`ADMIN_SECRET`、`ADMIN_SESSION_SECRET`（HMAC 密钥）、`GITHUB_TOKEN`、`AMAP_WEB_KEY` / `AMAP_SECURITY_CODE`、`RESEND_API_KEY`。缺高德凭据只会关闭地图，缺其它会关闭对应功能，不会白屏。

~~本机 `wrangler` 的 OAuth 凭据已过期，`verify` 返回 `Invalid API Token`，因此最近两次发布通过 Git 推送触发 Workers Builds 自动构建。~~ 此为运维实况记录，并非推荐做法。

## 遗留问题

1. **`docs/代码块.md` 已过期**：仍描述单一大快照、KV token、wrangler ^3，未跟上 D1 重构。
2. **8 个 641 字节残页与一批抓取垃圾**（`sw.js`、`copy.html`、`plusone.html`、`quote.html`、`like.html`）留在 `site/public`，且被 `manifest.json` 与 `api-data.generated.js` 引用——删除时必须连同 URL 映射一并清理。
3. **`lg-map.js` 5147 行**，是最大的单体文件，宜拆分为「数据层 / 渲染层 / 交互层」。
4. **`head.php` 105 KB** 被复制进每个页面，改动一处 meta 需重新构建全站。
5. **前台仍使用 `.php` 后缀**：Worker 以 `text/html` 返回，语义上完全是静态，但 URL 形态暗示需要 PHP 运行时。

## 数字速查

| 项 | 值 |
| --- | --- |
| 提交数 / 时间跨度 | 91 次 / 2026-12-04 → 12-10 |
| PHP 文件 | 23 个 · 38690 行（8 个大页面 + 8 个残页 + 7 个片段/小页） |
| 前端 JS | 23 个入库模块 · 21802 行；部署后 26 个 |
| Worker | 14 个模块 · 3245 行（`index.js` 622 行） |
| 后台 UI | 13 个模块 · 6070 行 |
| 构建脚本 | 5 个 Python + 1 个 SQL · 1072 行；`serve.py` 365 行 |
| 资源映射 | 719 条 manifest / 725 条别名 / 909 条 `ASSET_INDEX` |
| 构建产物 | 909 个文件 · 41.5 MB（31 个 HTML 打戳、12 个页面 bust） |
| 内容板块 | 13 张 D1 行 · 64 KB JSON |
| 表情 | 6 包 · 647 个条目 · 648 个文件 · 8.9 MB |
| 离线数据键 | 28 个 |
| 测试 | 25 份 / 185 用例（19 份 JS、6 份 Python） |

## 三点可迁移的思路

这套站点值得记录的不是某个具体实现，而是**三个反复出现的判断**：

1. ==一份代码两处用== —— `serve.py` 既是 dev server 又是构建期重写器，不存在「本地正常、线上异常」的漂移。
2. ==数据在读取时归一化== —— 老格式不迁移，读取时转换，兼容逻辑集中在 59 行 schema 内。
3. ==停运要可逆== —— 下线是增加一个分支，而非删除一批文件。

## 说明和反馈

- 站点已于 2026-12-10 下线，仓库现为纯留档；模板与 Worker 可以直接部署到任何 Cloudflare 账号（记得更换 D1/DO 名称与密钥）。
- 内容为私人生活数据，`site/data/content/*.json` 中留下的是占位快照，非线上真实数据。
- 问题可开 issue，或邮件 `love[at]lonelybing.top`。

<span style="color:#8a8a8a"><span style="font-size:16px">后会有期。</span></span>
