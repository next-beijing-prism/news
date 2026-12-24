# news · 星轨计划·北京 远程资讯仓库

> 「星轨计划·北京」App 的远程资讯数据仓库：运营公告、线路调整、版本动态、配图，无需发版即可更新内容。
> 结构化存储，**每条新闻一个独立 JSON**，任何客户端/脚本都可以直接读取。

## 仓库地址（双仓完全镜像）

| 平台 | 地址 | 分支 | 用途 |
|------|------|------|------|
| Gitee（主源） | <https://gitee.com/next-studio/news> | `master` | App 首选源，国内直连 |
| GitHub（备源） | <https://github.com/next-beijing-prism/news> | `main` | 与 Gitee 内容完全镜像，Gitee 故障时兜底 |

两个仓库的文件**逐字节一致**，修改任意一份后请同步到另一份（见第 6 节）。

---

## 1. 目录结构

```
news/
├── README.md                  ← 本文件（数据规范 + 维护手册）
├── index.json                 ← 多城市清单（城市 → 各城市索引地址），一般不用
├── beijinggitee/              ← 历史遗留目录（旧批次文件，只读，请勿新增内容）
└── beijing/                   ← 北京城市数据（当前唯一城市）
    ├── index.json             ← 聚合索引：App 列表页 / 第三方调用入口
    ├── images/                ← 配图目录（文件名全局唯一，建议带主题前缀）
    │   ├── line22_new_train.jpg
    │   └── ...
    └── items/                 ← 每条新闻一个独立 JSON（按日期月份分层）
        ├── 2026-12/
        │   ├── 2026-12-22_BJ-2026-12-10.json
        │   └── ...
        └── 2026-11/
```

### 设计说明

| 需求 | 设计 |
|------|------|
| 单条维护、便于 review / 历史追溯 | `beijing/items/YYYY-MM/{date}_{id}.json`，一条新闻一个文件 |
| 一次请求拿到列表 | `beijing/index.json` 聚合全部条目，并给出每条详情文件的 `path` |
| 精确按 id 拉取单条详情 | 用 `index.json` 中的 `path` 拼接：`beijing/{path}` |
| 多城市扩展 | 新增同级目录 `shanghai/`（同构 `index.json + items/ + images/`），在根 `index.json` 的 `cities` 里登记 |
| 历史兼容 | `beijinggitee/` 只读保留，只用于旧版引用 |

> 当前 `beijing/index.json` 的 `items[]` 是**完整快照**（含 `content`），方便旧版 App 和只想拉一次的调用方；`beijing/items/` 下的独立文件才是**权威源**，两者字段必须保持一致。

---

## 2. 数据规范

### 2.1 新闻条目（item JSON）

`beijing/items/YYYY-MM/*.json` 与 `beijing/index.json` 中 `items[]` 的每一项使用同一 schema：

```json
{
  "id": "BJ-2026-12-10",
  "title": "市发改委：22号线即将开通 19号线二期、R4线一期北段等线路实现开工",
  "summary": "一句话摘要（列表页展示）",
  "content": [
    "第一段正文（详情页展示）",
    "第二段正文"
  ],
  "images": [
    "images/line22_new_train.jpg"
  ],
  "category": "运营公告",
  "date": "2026-12-22",
  "pinned": true,
  "route": "",
  "url": "https://example.com/source.html"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|:---:|------|
| `id` | string | ✅ | 全局唯一，建议 `BJ-YYYY-MM-DD` 或 `BJ-YYYY-MM-DD-序号`；App 用于收藏、去重、未读判断 |
| `title` | string | ✅ | 标题 |
| `summary` | string | ✅ | 一句话摘要，列表卡片副文字 |
| `content` | string[] | ✅ | 正文段落数组，一段一个元素；详情页逐段渲染 |
| `images` | string[] |  | 配图相对路径数组，相对 `beijing/`（如 `images/xxx.jpg`）；没有就 `[]` |
| `category` | string | ✅ | 分类：`运营公告` / `线路调整` / `活动` / `版本更新` |
| `date` | string | ✅ | 发布日期 `YYYY-MM-DD`；App 按日期倒序 |
| `pinned` | boolean |  | 是否置顶（置顶排最前，建议全站只保留 1–2 条） |
| `route` | string |  | 站内页面路径（如 `/pages/profile/changelog`），与 `url` 二选一 |
| `url` | string |  | 外部原文链接，与 `route` 二选一 |

### 2.2 聚合索引（`beijing/index.json`）

```json
{
  "version": 2,
  "updatedAt": "2026-12-23",
  "city": "beijing",
  "categories": ["运营公告"],
  "items": [
    {
      "id": "BJ-2026-12-10",
      "title": "…",
      "summary": "…",
      "content": ["…"],
      "images": ["images/line22_new_train.jpg"],
      "category": "运营公告",
      "date": "2026-12-22",
      "pinned": true,
      "route": "",
      "url": "https://…",
      "path": "items/2026-12/2026-12-22_BJ-2026-12-10.json"
    }
  ]
}
```

- `version`：数据格式版本，当前为 `2`（新增 `items[].path` 字段）
- `updatedAt`：最近更新日期 `YYYY-MM-DD`
- `items[].path`：该条详情的独立 JSON 文件相对 `beijing/` 的路径（新增字段，客户端可据此懒加载单条详情）
- App 会自动按 `pinned` 优先 + `date` 倒序排序，**写入时无需手动排序**

### 2.3 多城市清单（根 `index.json`）

```json
{
  "version": 2,
  "updatedAt": "2026-12-23",
  "cities": [
    {
      "code": "beijing",
      "name": "北京",
      "indexUrl": "https://gitee.com/next-studio/news/raw/master/beijing/index.json",
      "mirrors": [
        "https://gitee.com/next-studio/news/raw/master/beijing/index.json",
        "https://raw.githubusercontent.com/next-beijing-prism/news/main/beijing/index.json",
        "https://cdn.jsdelivr.net/gh/next-beijing-prism/news@main/beijing/index.json"
      ],
      "itemCount": 19
    }
  ]
}
```

---

## 3. 怎么新增一条新闻

1. **放配图（如有）**：图片放到 `beijing/images/`，文件名全局唯一，建议按主题命名（如 `line22_platform.jpg`）或时间戳（`20261223-142339_01.jpg`）。
2. **新建条目文件**：在 `beijing/items/YYYY-MM/` 下新建 `{date}_{id}.json`，内容按 2.1 节填写。
   - 例：`beijing/items/2026-12/2026-12-23_BJ-2026-12-23.json`（月份目录取 `date` 的 `YYYY-MM`）
3. **更新聚合索引**：把同一条目**完整字段 + `path`** 追加到 `beijing/index.json` 的 `items[]`，并更新 `updatedAt`；如出现新分类，补充到 `categories[]`。
4. **同步双仓**：同一批改动分别提交到 Gitee（`master`）和 GitHub（`main`），保证两个仓库文件一致。
   ```bash
   git add beijing/ README.md index.json
   git commit -m "news: 新增 2026-12-23 北京地铁运营公告"
   git push origin master   # Gitee
   git push github main     # GitHub
   ```

推送后 App 端最多 10 分钟自动生效（缓存 TTL），也可在「资讯」页下拉刷新立即更新。

---

## 4. 客户端 / 第三方怎么调用

### 4.1 数据地址

| 用途 | 地址 |
|------|------|
| Gitee raw（示例） | `https://gitee.com/next-studio/news/raw/master/beijing/index.json` |
| Gitee OpenAPI（带 CORS，Web 端推荐） | `https://gitee.com/api/v5/repos/next-studio/news/contents/beijing/index.json?ref=master` |
| GitHub raw | `https://raw.githubusercontent.com/next-beijing-prism/news/main/beijing/index.json` |
| jsDelivr CDN | `https://cdn.jsdelivr.net/gh/next-beijing-prism/news@main/beijing/index.json` |

- **Gitee raw 没有 CORS 头**：浏览器/WebView 里请使用 Gitee OpenAPI（返回 `{ encoding: "base64", content: "…" }`，base64 解码后即 JSON）；App 的 `<image>` 标签不受影响，可直接用 raw。
- 单条详情：把索引地址中的 `index.json` 替换为条目的 `path`，例如
  `https://raw.githubusercontent.com/next-beijing-prism/news/main/beijing/index.json`
  → `https://raw.githubusercontent.com/next-beijing-prism/news/main/beijing/items/2026-12/2026-12-22_BJ-2026-12-10.json`
- 配图：`beijing/index.json` 里 `images[]` 是相对 `beijing/` 的路径，拼接 `beijing/` 所在目录即可，例如
  `https://raw.githubusercontent.com/next-beijing-prism/news/main/beijing/images/line22_new_train.jpg`

### 4.2 「星轨计划·北京」App 的拉取策略（`utils/news.js`）

```
1. Gitee OpenAPI（主源）      → 失败则
2. GitHub raw（备源）         → 失败则
3. jsDelivr CDN（兜底）       → 失败则
4. 本地缓存（上次成功结果，10 分钟内有效）
5. 安装包内置 data/news.json（最终兜底，永不白屏）
```

- 列表页读取 `beijing/index.json`；详情页优先用索引内字段，缺失时按 `path` 懒加载单条 JSON 并本地缓存。
- **配图域名跟随当前生效的数据源**：主源成功用 Gitee 图片地址，备源成功用 GitHub 图片地址。
- 用户可在 App「设置 → 资讯源地址」填写任意兼容的 `index.json` 地址覆盖默认源。

---

## 5. 常见问题

**Q：改了数据但 App 没更新？**
A：App 有 10 分钟缓存；下拉刷新或重开 App 即可。若刚推送，GitHub raw / jsDelivr 可能有 1–5 分钟 CDN 缓存。

**Q：Gitee OpenAPI 返回的是 base64？**
A：正常。编辑时写明文 JSON 即可，OpenAPI 会自动 base64 编码，客户端负责解码。

**Q：为什么要保留 `beijinggitee/`？**
A：旧版本 App / 旧链接可能引用，只读保留，不要往里面新增内容。

**Q：如何新增版本动态？**
A：在 `beijing/items/YYYY-MM/` 新增一条，`category` 填 `版本更新`，`route` 填 `/pages/profile/changelog`，`url` 留空；同时加入 `beijing/index.json`。

**Q：图片有命名要求吗？**
A：全局唯一即可（不同条目不要重用同名文件），建议语义化命名并压缩到 300KB 以内。

---

## 6. 维护者

- 棱镜工作室（Gitee）：<https://gitee.com/next-studio>
- next-beijing-prism（GitHub 组织）：<https://github.com/next-beijing-prism>
- App 端代码：`utils/news.js`、`config/app.config.js`（`news` 配置节）

---

## 7. 许可协议

本仓库中的文字资讯、JSON 数据、配图等全部内容均采用 [CC0 1.0 通用（公共领域贡献）](https://creativecommons.org/publicdomain/zero/1.0/deed.zh-hans) 协议发布，作者已放弃全部著作权及相关权利。任何人均可自由复制、修改、分发、再发布和商用，无需署名或申请授权。

- 协议全文：[LICENSE](./LICENSE)
- 转载或引用时欢迎注明来源「星轨计划·北京 news 仓库」，但不作强制要求。
